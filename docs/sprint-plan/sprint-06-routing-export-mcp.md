# Sprint 6 — Semantic Router, Bulk CSV Export & MCP Tool Offload

| | |
|---|---|
| **Sprint** | 6 |
| **Duration** | ~2 weeks (Phase A: 3 days, Phase B: 4 days, Phase C: 3 days + buffer) |
| **Milestone** | M6 — regex routing replaced by embedding classifier; >5k-row results exported as CSV; tools callable via MCP behind a feature flag |
| **Goal** | Fix the three known POC pain points: (A) brittle regex intent routing, (B) no sane path for returning 12,000-record results, (C) tools hard-wired into the RAG process. |
| **Depends on** | Sprints 0–5 complete. All three pipelines work end-to-end. Golden set (30 queries) seeded in `EvalQueries`. |

---

## Agent Execution Notes (read first)

This sprint file is self-contained and written to be executed by Claude Code. Before starting:

1. Read `CLAUDE.md` at the repo root — MCP usage rules (Context7, Serena, Sequential Thinking) apply to every task below.
2. **Use Context7 before writing code against these APIs** (all are version-sensitive):
   - `Elastic.Clients.Elasticsearch` 9.x — `search_after` + point-in-time (PIT) APIs (Phase B).
   - `ModelContextProtocol` C# SDK — server attributes, client connection, `McpClientTool` (Phase C).
   - `CsvHelper` — only if chosen over the hand-rolled writer in T6.B2.
3. Phases are independent: **A → B → C is the recommended order**, but B does not depend on A, and C is optional — treat C as a spike that can be dropped if time runs out.
4. Run `dotnet test` after every task group; the global Definition of Done in `docs/sprint-plan/README.md` §6 applies.

### Current state (what you will find in the repo)

| Concern | Where it lives today |
|---|---|
| Intent routing | `src/RagServer/Router/IntentRouter.cs` — 3 compiled regex rules + business-entity regex + `ConcurrentDictionary` cache + Qwen3 one-word fallback. The regexes are the part being replaced. |
| Follow-up handling | `FollowUpPattern` in the same file ("elaborate", "tell me more" → reuse `lastPipeline`). **Keep this behaviour.** |
| Embeddings | Unkeyed `IEmbeddingGenerator<string, Embedding<float>>` resolves to `EmbeddingCache` (LRU wrapper over keyed `"embeddings"` Ollama client) — see `src/RagServer/Program.cs` (~line 161). all-minilm, 384 dims. |
| Chat client | Keyed `[FromKeyedServices("chat")] IChatClient`. |
| Data pipeline | `src/RagServer/Pipelines/DataPipeline.cs` — `ExecuteAsync(string query, HttpResponse response, CancellationToken ct)`; formats "Found {N} {entity} records" from ES hits. |
| Result metadata | `src/RagServer/Pipelines/PipelineResult.cs` — record with `TotalResultRows` etc. |
| Options | `src/RagServer/Options/RagOptions.cs`, bound from env vars in `Program.cs`. |
| Tools | `src/RagServer/Tools/CatalogTools.cs` — plain DI-injected methods exposed to M.E.AI function calling (UC-2). |
| Golden set | `EvalQueries` table (EF Core, 30 queries with `UseCase` UC1/UC2/UC3) — see `src/RagServer.Tests/Evaluation/GoldenSetRunner.cs`. |
| Router tests | `src/RagServer.Tests/Router/IntentRouterTests.cs`. |

---

## Environment Variables (Sprint 6 additions to `.env`)

```dotenv
# ── Phase A: semantic router ──────────────────────────────────────────────────
RAG_ROUTER_CONFIDENCE_THRESHOLD=0.65
RAG_ROUTER_TOP_K=5
RAG_ROUTER_EXAMPLES_PATH=Router/route-examples.json

# ── Phase B: bulk export ──────────────────────────────────────────────────────
RAG_EXPORT_DISPLAY_MAX_ROWS=50
RAG_EXPORT_MAX_ROWS=100000
RAG_EXPORT_DIR=/data/exports
RAG_EXPORT_TTL_MINUTES=120
RAG_EXPORT_PAGE_SIZE=1000

# ── Phase C: MCP tool offload ─────────────────────────────────────────────────
MCP_TOOLS_ENABLED=false
MCP_TOOLS_URL=http://mcp-tools:8090
```

---

## Phase A — Replace Regex Routing with an Embedding Classifier (3 days)

### Rationale

The regex tier in `IntentRouter` already shows the failure pattern: rule-ordering hacks, a hardcoded `BusinessEntityPattern` entity list, and generic question words ("what is") that misfire across pipelines. Paraphrases the regexes don't anticipate fall through to a full Qwen3 call (slow) or match the wrong rule (wrong pipeline, worse).

Replacement: a **semantic router**. Embed a labeled example corpus once at startup with the already-running all-minilm model; classify each query by cosine similarity + top-k vote. One embedding call is single-digit ms (and frequently a cache hit via `EmbeddingCache`), versus a full LLM generation. Routing stays deterministic and unit-testable: dot products and a vote, no prompt.

New tier order inside `RouteAsync`:

```
follow-up check (unchanged) → semantic router (confidence ≥ threshold) → exact-match cache → Qwen3 fallback (unchanged prompt)
```

### Day 1 — Example corpus + classifier core

- [ ] **T6.A1** Create `src/RagServer/Router/route-examples.json` — labeled example queries, **minimum 40 per pipeline**, `{ "examples": [ { "text": "...", "pipeline": "docs|metadata|data" } ] }`. Sources, in priority order:
  1. The 30 golden-set queries (their `UseCase` column maps UC1→docs, UC2→metadata, UC3→data).
  2. Every example already embedded in the Qwen3 fallback prompt in `IntentRouter.cs`.
  3. Paraphrase variants covering the patterns the regexes targeted: "give me / list / show me / how many …" (data), "attributes / rules / CDE / schema of …" (metadata), "what is / how does / explain …" (docs).
  Mark the file `CopyToOutputDirectory=PreserveNewest` in `RagServer.csproj`.
- [ ] **T6.A2** Add to `RagOptions`: `RouterConfidenceThreshold` (default `0.65`), `RouterTopK` (default `5`), `RouterExamplesPath`. Bind the three env vars in `Program.cs` following the existing pattern.
- [ ] **T6.A3** Create `src/RagServer/Router/SemanticRouter.cs`:
  ```csharp
  public sealed class SemanticRouter(
      IEmbeddingGenerator<string, Embedding<float>> embeddings, // unkeyed → EmbeddingCache
      IOptions<RagOptions> opts)
  {
      // Lazy async init: load JSON, embed all examples once, store float[][] in memory.
      // 120+ examples × 384 dims is trivially small — no index structure needed.
      public Task<(PipelineKind Kind, double Confidence)> ClassifyAsync(string query, CancellationToken ct);
  }
  ```
  Classification: embed query → cosine similarity against every example → take top `RouterTopK` → majority vote on pipeline → confidence = mean similarity of the votes for the winning pipeline. Normalise example vectors at init so per-query scoring is a dot product.
- [ ] **T6.A4** Unit tests `src/RagServer.Tests/Router/SemanticRouterTests.cs` with a **fake `IEmbeddingGenerator`** (deterministic vectors — do not call Ollama in unit tests): vote majority wins; tie goes to highest mean similarity; confidence below threshold reported correctly; init runs once under concurrent calls.

**Acceptance:** `SemanticRouterTests` pass; corpus has ≥120 examples covering all three pipelines.

### Day 2 — Integrate into `IntentRouter`

- [ ] **T6.A5** Rewrite `IntentRouter.RouteAsync`:
  1. `FollowUpPattern` + `lastPipeline` check stays first (verbatim).
  2. Call `SemanticRouter.ClassifyAsync`. If `Confidence >= RouterConfidenceThreshold` → return.
  3. Else: existing exact-match cache, then existing Qwen3 fallback (cache the result as today).
  4. **Delete** the `Rules` array and `BusinessEntityPattern`.
- [ ] **T6.A6** Telemetry on the `rag.route` activity: `rag.route.method` = `follow_up|semantic|cache|llm`, `rag.route.confidence` (double), keep `rag.pipeline`. Remove the now-dead `rule_matched`/`entity_matched` tags.
- [ ] **T6.A7** Update `IntentRouterTests`: replace regex-specific cases with semantic-tier cases (use the fake embedding generator); keep follow-up and LLM-fallback tests. Verify the chat client is **not** called when confidence is above threshold.

**Acceptance:** all router tests pass; a trace in Aspire shows `rag.route.method=semantic` for a plain data query.

### Day 3 — Evaluation + threshold tuning

- [ ] **T6.A8** Add a golden-set routing eval (xUnit, may be `[Trait("Category","Integration")]` since it needs Ollama): run all 30 `EvalQueries` through `RouteAsync`, assert pipeline matches `UseCase` mapping. **Target ≥90% (27/30).**
- [ ] **T6.A9** Tune: for each misroute, first add 2–3 examples to `route-examples.json` near the failing phrasing; only adjust `RAG_ROUTER_CONFIDENCE_THRESHOLD` if low-confidence misroutes should be falling through to the LLM instead.
- [ ] **T6.A10** Document the corpus-maintenance loop in `docs/AI-assistant.md` routing section: every observed misroute in demos becomes a new labeled example — the router improves by data, not by code.

**Acceptance:** routing eval ≥90% on the golden set; misroutes documented with the fix applied.

---

## Phase B — Bulk Result Export to CSV (4 days)

### Rationale

A 12,000-record result must never enter the LLM context or the chat transcript: it blows the context window, takes minutes to "generate", and is unreadable on screen. The pattern: when a result exceeds a display threshold, **stream the full result server-side into a CSV file** and give the model only a summary envelope (count, columns, small sample, download link). The model answers naturally; the user clicks the link.

Two source-specific gotchas the implementation must handle:

- **Elasticsearch:** `from`+`size` is capped by `index.max_result_window` (default **10,000**) — a 12k export *will* fail with naive paging. Use **point-in-time (PIT) + `search_after`** with a stable sort tiebreaker. Confirm exact 9.x client API via Context7 before coding.
- **Corporate REST API:** 5,000-records-per-call cap with `afterid` cursor pagination. The export service must consume sources as `IAsyncEnumerable` so both ES and REST sources stream page-by-page without materialising the full set in memory.

### Day 1 — Export service + options

- [ ] **T6.B1** Add to `RagOptions` (bind env vars in `Program.cs`): `ExportDisplayMaxRows` (50), `ExportMaxRows` (100_000 hard cap), `ExportDir`, `ExportTtlMinutes` (120), `ExportPageSize` (1000).
- [ ] **T6.B2** Create `src/RagServer/Infrastructure/Export/CsvExportService.cs`:
  ```csharp
  public sealed record ExportResult(string ExportId, string FileName, long RowCount, IReadOnlyList<string> Columns);

  public interface ICsvExportService
  {
      Task<ExportResult> ExportAsync(
          string entity,
          IReadOnlyList<string> columns,
          IAsyncEnumerable<IReadOnlyDictionary<string, object?>> rows,
          CancellationToken ct);
      FileInfo? Resolve(string exportId);          // null if expired/unknown
  }
  ```
  - Stream rows → `StreamWriter` page-by-page; never hold more than one page in memory.
  - CSV encoding must be RFC 4180-correct: quote fields containing `,` `"` or newlines, double embedded quotes, empty string for null. (Hand-rolled is acceptable at this size; if pulling in CsvHelper instead, check its API via Context7 first.)
  - `ExportId` = URL-safe random token (`Guid` is fine for POC); file at `{ExportDir}/{ExportId}.csv`; write UTF-8 **with BOM** so Excel opens it correctly.
  - Enforce `ExportMaxRows`: stop and mark the export truncated rather than running unbounded.
- [ ] **T6.B3** Unit tests: escaping matrix (comma, quote, CRLF, null, unicode), truncation at `ExportMaxRows`, `Resolve` returns null for unknown id.

**Acceptance:** export service tests pass; a 12k-row fake source exports in < 5 s with flat memory.

### Day 2 — Streaming sources (ES `search_after` + REST `afterid`)

- [ ] **T6.B4** **Context7 first** (`/elastic/elasticsearch-net`): PIT open/close + `search_after` usage in `Elastic.Clients.Elasticsearch` 9.x.
- [ ] **T6.B5** Create `src/RagServer/Infrastructure/Export/EsStreamingSource.cs`: given the compiled `SearchRequest` from `IrToDslCompiler`, yield all hits as `IAsyncEnumerable<IReadOnlyDictionary<string, object?>>` via PIT + `search_after`, page size `ExportPageSize`, appending `_shard_doc` (or `_id`) as sort tiebreaker. Always close the PIT in a `finally`.
- [ ] **T6.B6** Create `src/RagServer/Infrastructure/Export/RestApiStreamingSource.cs` for the corporate REST API: loop `GET …&afterid={cursor}&limit={min(ExportPageSize, 5000)}` until a short page is returned, yielding rows. Base URL/auth from env vars (follow the `<SERVICE>_<CONCERN>_<DETAIL>` convention, e.g. `CORPAPI_BASE_URL`, `CORPAPI_API_TOKEN`). *If the REST API client does not exist in this repo yet, build this source against an `HttpClient` + the documented contract (max 5000 records, `afterid` cursor) and cover it with a mocked-handler unit test.*
- [ ] **T6.B7** Integration-style tests with mocked transport: 3 pages then short page → all rows yielded exactly once, cursor passed correctly, PIT closed even on exception.

**Acceptance:** both sources stream a 12k mocked result fully and lazily (assert page-by-page enumeration, not up-front buffering).

### Day 3 — Pipeline integration + download endpoint

- [ ] **T6.B8** In `DataPipeline`: after `_search` returns the total, if `Total > ExportDisplayMaxRows` switch to export mode:
  1. Run `EsStreamingSource` with the already-compiled query → `CsvExportService.ExportAsync`.
  2. Feed the **model/answer formatter only**: total count, column list, first 10 sample rows, and the export URL `/exports/{id}` — never the full rowset.
  3. Answer shape: *"Found 12,340 settlement records — showing the first 10. Full result: [Download CSV](/exports/{id}) (expires in 2 h)."*
  4. Add `ExportId` (string?) to `PipelineResult`.
- [ ] **T6.B9** New endpoint in `src/RagServer/Endpoints/` (follow `HealthEndpoint.cs` style): `GET /exports/{id}` → `Results.File(path, "text/csv", fileDownloadName: $"{entity}-{date}.csv")`; 404 when `Resolve` returns null. Validate `id` against the token format — **no path characters** (path-traversal guard).
- [ ] **T6.B10** TTL cleanup: extend an existing `IHostedService` or add a small timer service deleting files older than `ExportTtlMinutes`; `Resolve` must also check age (lazy expiry) so cleanup timing is not load-bearing.
- [ ] **T6.B11** Blazor chat UI: render the markdown link as a download button/anchor with `download` attribute (the chat already renders markdown — verify the link survives sanitisation).
- [ ] **T6.B12** OTel: `rag.export` span with `rag.export.rows`, `rag.export.bytes`, `rag.export.source` (`es|rest`) tags, child of the pipeline span.

**Acceptance:** end-to-end: a UC-3 query matching >50 rows yields a chat answer with sample + working download link; the CSV opens in Excel; the file 404s after TTL.

### Day 4 — Aggregation-first nudge + polish

- [ ] **T6.B13** Prompt nudge in the UC-3 NL→IR prompt: when the user's intent is analytical ("how many", "per country", "average …"), prefer `Aggregations` in `QuerySpec` over raw row retrieval — an aggregation answer beats a 12k-row export the user didn't actually want. Add 1–2 few-shot examples.
- [ ] **T6.B14** Golden-set additions: ≥3 new UC-3 eval queries exercising export mode (large result) and aggregation-instead-of-export.
- [ ] **T6.B15** `docker-compose.yml`: mount a volume for `RAG_EXPORT_DIR`; update `.env.example` with all Phase B vars.

**Acceptance:** demo runbook (`docs/demo-runbook.md`) gains a "large result export" demo step that passes on a clean `docker compose up`.

---

## Phase C — Offload Tools to an MCP Server (3 days, optional spike)

### Rationale

MCP does **not** require Ollama support: the model only emits tool calls; the *host application* (RagServer) is the MCP client that executes them. Since the official `ModelContextProtocol` C# SDK builds on `Microsoft.Extensions.AI` and its `McpClientTool` derives from `AIFunction`, MCP-discovered tools drop directly into the existing `ChatOptions.Tools` function-calling loop used by `MetadataPipeline` — no pipeline rewrite.

Value: tools become reusable from other MCP hosts (Claude Code, VS Code, future agents) and independently deployable. Cost: one more container and a network hop per tool call. Hence: **feature-flagged, in-process remains the default.**

- [ ] **T6.C1** **Context7 first**: resolve the `ModelContextProtocol` C# SDK; query server-side attributes (`[McpServerTool]`, `[McpServerToolType]`), HTTP transport hosting in ASP.NET Core, and client connection + `ListToolsAsync`.
- [ ] **T6.C2** New project `src/RagServer.Tools.Mcp/` (net10.0, minimal ASP.NET Core host, port 8090): expose the `CatalogTools` operations (`ResolveEntity`, `GetEntityAttributes`, `GetEntityExtensions`, `ListCDE`, `GetEntityRelationships`) as MCP tools. **Refactor, don't fork:** extract the tool implementations into a shared class library (`RagServer.Tools.Core`) referenced by both RagServer (in-process path) and the MCP server, so there is exactly one implementation. Keep tool descriptions verbatim — they are model-facing prompt surface.
- [ ] **T6.C3** docker-compose: add `mcp-tools` service (same network, env-driven SQL/Mongo/ES connection strings, `OTEL_EXPORTER_OTLP_ENDPOINT` set so its spans land in the same Aspire dashboard).
- [ ] **T6.C4** RagServer client side, behind `MCP_TOOLS_ENABLED`:
  - `false` (default) → register in-process `AIFunction`s exactly as today.
  - `true` → at startup connect `McpClient` to `MCP_TOOLS_URL`, `ListToolsAsync()`, pass the returned tools to `MetadataPipeline`'s `ChatOptions.Tools`. Fail fast with a clear log if the server is unreachable.
- [ ] **T6.C5** Verify trace context propagates RagServer → mcp-tools (HTTP transport should carry W3C traceparent; confirm the tool-call span parents correctly in Aspire).
- [ ] **T6.C6** Run the UC-2 golden-set queries with the flag on and off; pass rates must match. Document the comparison + per-call latency delta in `docs/AI-assistant.md` (new "MCP tool hosting" subsection).

**Acceptance:** UC-2 golden set passes with `MCP_TOOLS_ENABLED=true` at the same rate as in-process; flag off restores today's behaviour with zero diff.

---

## Definition of Done (sprint-specific, on top of global DoD)

- [ ] No regex-based pipeline classification remains in `IntentRouter` (follow-up pattern exempt).
- [ ] Routing accuracy ≥90% on the golden set, measured by the Phase A eval.
- [ ] A 12,000-row result completes as a CSV download without raising `max_result_window` errors and without the rowset entering the LLM prompt.
- [ ] `MCP_TOOLS_ENABLED=false` path is byte-for-byte the pre-sprint behaviour (Phase C is additive only).
- [ ] `.env.example`, `docker-compose.yml`, `docs/AI-assistant.md`, and `docs/demo-runbook.md` updated.

---

## Risk Register

| Risk | Phase | Mitigation |
|---|---|---|
| all-minilm separates docs/metadata poorly (both are "question-shaped") | A | More contrastive examples per class; threshold tuned so ambiguous queries fall to the LLM tier rather than misroute |
| Confidence threshold too high → LLM fallback fires often → latency regression | A | Track `rag.route.method` distribution in Aspire; tune on golden set + demo queries |
| ES PIT/`search_after` API shape differs from memory | B | Context7 (`/elastic/elasticsearch-net`) **before** coding T6.B5 |
| Export endpoint leaks files across users | B | POC accepts shared-token access; note in docs that production needs per-user authorization on `/exports/{id}` |
| Disk fill from abandoned exports | B | `ExportMaxRows` hard cap + TTL cleanup + lazy expiry in `Resolve` |
| MCP SDK still pre-1.0; API churn | C | Feature flag + shared `Tools.Core` library means the MCP host is a thin shell that can be rebuilt cheaply |
| Qwen3 tool-calling quality drops via MCP | C | It shouldn't (same tool schemas reach the model), but T6.C6 A/B run verifies before adopting |
