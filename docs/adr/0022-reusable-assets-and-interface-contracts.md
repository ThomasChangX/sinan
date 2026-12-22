# ADR-0022: Reusable Assets and Interface Contracts

- **Status:** Accepted
- **Date:** 2026-07-10

## Context

ADR-0021 staged sinan to a lean MVP (SQLite + BackgroundTasks + template-first RAG). A readiness assessment scored the project ~41/100 toward "enough information to generate the MVP." The largest gaps were: (1) missing interface contracts (GraphRepository, query layer, MCP, LLM gateway existed only in prose), (2) undefined node/edge property schemas, (3) no concrete query-template content, and (4) no domain-implementation guidance (Excel graph extraction, SQLite traversal, LLM prompts, conformance tests).

This ADR fills those gaps by **extracting concrete, reusable designs from open-source projects and industry protocols**, rather than designing from scratch. Every interface, schema, template, and pattern below is grounded in a cited source. This ADR serves as the **design-level contract** that the subsequent implementation PRs will codify into Python.

### Sources surveyed (full analysis in ADR-0010 revised)

| Source | What was extracted |
|---|---|
| `vitali87/code-graph-rag` (MIT) | Storage Protocols, per-role model config, MCP tool registry (13 tools with full schemas), token-budget truncation, Cypher query rules, node property model (`schema.proto`), prompt architecture (3 system prompts verbatim), dead-code reachability query, 3-layer query safety (dangerous-keyword / unbounded-path / procedure-allowlist) |
| `microsoft/graphrag` (MIT) | **Citation grammar** (`[Data: <dataset> (<record-ids>)]`), local/map/reduce search prompts (verbatim), community-report prompt, entity-extraction prompt with pipe-delimited output |
| `modelcontextprotocol/servers` — memory server (MIT) | **Reference KG MCP server**: entity/relation/observation model, 9 tools with full Zod schemas, JSONL storage pattern |
| `modelcontextprotocol/python-sdk` (MIT) | `@mcp.tool()` decorator + Pydantic `outputSchema` pattern |
| `run-llama/llama_index` (MIT) | `BaseRetriever` / `BaseNodePostprocessor` pipeline; `NodeWithScore`; `DEFAULT_DYNAMIC_EXTRACT_PROPS_TMPL` (typed-property triplet extraction); `DEFAULT_TEXT_QA_PROMPT_TMPL`, refine/accumulate strategies |
| `BerriAI/litellm` (MIT) | `completion(response_format=Type[BaseModel])` structured output; `enable_json_schema_validation` |
| `apache/tinkerpop` (Apache-2.0) | Structure/Process API split (storage vs traversal) |
| `sourcegraph/scip` (Apache-2.0) | **Complete `scip.proto`**: `SymbolInformation.Kind` (86-value enum — the canonical code-symbol taxonomy), `Relationship` flags, `Occurrence.range`, `SymbolRole` bitset, `SyntaxKind` enum, `Language` enum (110 values), `Diagnostic`, symbol-string grammar |
| `microsoft/lsif` (MIT) | Vertex/edge graph model (document/range/moniker/packageInformation) |
| `ericgazoni/openpyxl` (MIT) | `Cell` object model — `data_type` codes, `coordinate`, `number_format`, `DataValidation` |
| `handsontable/hyperformula` (MIT) | **Production formula dependency graph**: `DependencyGraph.ts`, `TopSort.ts` (iterative Tarjan SCC), `collectDependencies.ts`, vertex subtypes (Formula/Range/Array) |
| `vinci1it2000/formulas` (EUPL — study API, reimplement) | Formula tokenizer + AST + `Cell.inputs` dependency extraction |
| `knowledgestack/excel-parser` (MIT) | Excel→citation-ready JSON with dependency graphs + token-counted chunks (RAG-oriented) |
| `dpapathanasiou/simple-graph` (MIT) | **Minimal SQLite graph schema + recursive-CTE traversal** (vendorable: `schema.sql` + `traverse.template`) |
| `justintout/go-sqlite-graph` (BSD-3) | Typed-column + JSON-properties refinement; query builder → recursive CTE; traversal benchmarks |
| tree-sitter `tags.scm` (per-grammar MIT/Apache) | `@definition.function/class/method`, `@reference.call` captures |
| `tree-sitter/tree-sitter` corpus tests (MIT) | Conformance fixture format (`===` test / `---` separator / S-expr expected) + `-u` auto-update |
| `sourcegraph/scip` test format (Apache-2.0) | Inline-annotated source fixtures (`// ^ definition <symbol>`) — alternative conformance model |
| `ast-grep/ast-grep` (MIT) | Four-quadrant conformance model (Valid/Invalid × Reported/NotReported) |

## Decision

### 1. GraphRepository interface

Adopt a single `Protocol` unifying graph + vector + metadata access, project-scoped, with upsert (MERGE) semantics. Design synthesized from code-graph-rag's split `IngestorProtocol`/`QueryProtocol` (unified here into one interface) + TinkerPop's structure/process separation.

```python
@runtime_checkable
class GraphRepository(Protocol):
    # Bulk write (upsert by qualified_name key — code-graph-rag MERGE pattern)
    def save_nodes(self, project: str, nodes: Sequence[NodeModel],
                   provenance: Provenance | None = None) -> int: ...
    def save_edges(self, project: str, edges: Sequence[EdgeModel]) -> int: ...
    def delete_by_source(self, project: str, source_id: str) -> int: ...

    # Traversal (TinkerPop-style multi-hop, direction-aware)
    def traverse(self, project: str, start_keys: Sequence[str],
                 edge_types: Sequence[EdgeType] | None = None,
                 max_depth: int = 2, direction: str = "out",
                 limit: int = 100) -> list[TraversalStep]: ...

    # Vector search (unified — code-graph-rag separates stores; we unify)
    def vector_search(self, project: str, query_embedding: list[float],
                      top_k: int = 10,
                      node_types: Sequence[NodeType] | None = None
                      ) -> list[VectorSearchHit]: ...

    # Provenance + template execution
    def get_provenance(self, project: str, node_key: str) -> Provenance | None: ...
    def query_template_execute(self, project: str, template_id: str,
                               params: dict[str, object]) -> list[dict[str, object]]: ...
```

**Key decisions:**
- `project: str` is the first parameter of every method (project-scoping is first-class — code-graph-rag pattern).
- Upsert by `qualified_name`: same key = update, not duplicate.
- SQLite MVP implements this via `nodes`/`edges` tables + recursive CTE; ArcadeDB production implements via Cypher. Both behind the same interface (ADR-0008).

### 2. Node/edge property schemas (the missing attribute layer)

ADR-0006 defines NodeType/EdgeType enums but left `properties: dict` undefined. Schemas below are grounded in SCIP (symbol properties), openpyxl (cell properties), and code-graph-rag (`schema.proto`). Full field lists for all node/edge types are in [`docs/reference/node-schemas.md`](../reference/node-schemas.md); key canonical fields:

**CODE_SYMBOL** (source: SCIP `SymbolInformation` + code-graph-rag `schema.proto`):
`name, qualified_name, kind (SCIP Kind enum), file_path, start_line, end_line, signature, docstring, decorators[], modifiers[], visibility, return_type, parameters[], parent_class, parent_module`

**CELL** (source: openpyxl `Cell`):
`address, sheet, row, column, full_ref, value, data_type (openpyxl single-letter: 's'/'n'/'b'/'f'/'e'), formula, number_format, is_date, is_merged`

**RANGE** (source: openpyxl coordinate model):
`address, sheet, first_cell, last_cell, first_row, last_row, first_col, last_col, row_count, col_count, is_named, named_scope`

**CODE_CHUNK** (source: code-graph-rag `EmbeddingQueryResult`):
`content, start_line, end_line, file_path, qualified_name, embedding_id, embedding_model, parent_symbol, chunk_index`

**Edge — CALLS** (source: SCIP `Occurrence` + code-graph-rag `JavaMethodCallInfo`):
`call_site_line, resolved ("static"|"name_based"|"semantic"|"unresolved"), confidence, argument_count`

**Edge — COMPUTES_FROM** (source: openpyxl formula model):
`formula_text, reference_type ("direct"|"range"|"named"|"indirect"|"3d"), operand_role`

**Edge — RELATED_TO** (source: sinan-specific LLM-inferred):
`confidence, inferred_by (model), inference_method, reason, relationship_subtype`

> **Convention:** line numbers are 1-based internally (openpyxl/code-graph-rag convention); convert from SCIP's 0-based at import boundary. `kind` uses SCIP's `SymbolInformation.Kind` enum (do not invent a new taxonomy).

### 3. Query template library (template-first content)

ADR-0012/0014 specify template-first querying but defined no templates. The library is adapted from code-graph-rag's `cypher_queries.py`, FalkorDB blog examples, and standard Neo4j call-graph patterns. Each template = intent-regex + param-extractors + parameterized query. **Complete Cypher text for all templates + query-safety rules + budget controls:** [`docs/reference/query-templates.md`](../reference/query-templates.md). Summary:

| Template ID | Intent pattern | Edge types traversed |
|---|---|---|
| `find-callers` | "who calls X", "callers of X" | `CALLS` (reverse) |
| `find-callees` | "what does X call" | `CALLS` (forward) |
| `impact-analysis` | "impact of changing X", "blast radius" | `CALLS`+`COMPUTES_FROM` (forward, multi-hop) |
| `dependency-trace` | "what does X depend on" | `IMPORTS`+`DEPENDS_ON` (forward, multi-hop) |
| `provenance-chain` | "trace cell to source", "how is cell computed" | `COMPUTES_FROM` (reverse, to leaf) |
| `data-lineage` | "data lineage of X", "what feeds X" | `COMPUTES_FROM`+`REFERENCES` (reverse, multi-hop) |
| `find-dead-code` | "dead code", "unused functions" | zero-inbound-edge detection |
| `circular-dependencies` | "circular dependency", "cycles" | `IMPORTS`+`DEPENDS_ON` SCC |
| `find-hubs` | "most called", "hotspots", "fan-in" | `CALLS` fan-in count |
| `shortest-path` | "path from X to Y", "connection between" | multi-type BFS |

**Query-generation guardrails** (for the LLM fallback path, from code-graph-rag `CYPHER_QUERY_RULES`): never `RETURN n` (return specific properties aliased); use `ENDS WITH` for qualified_name matching; always `LIMIT` listing queries.

### 4. SQLite traversal patterns (MVP implementation reference)

The `nodes`/`edges` table schema and recursive-CTE patterns for the SQLite MVP repository implementation. **Complete SQL (schema, indexes, all traversal queries, performance limits):** [`docs/reference/sqlite-patterns.md`](../reference/sqlite-patterns.md). Key points:

- **Schema:** `nodes(id, kind, qualified_name, source, props_json)` + `edges(id, src_id, dst_id, type, props_json)`.
- **Critical indexes:** composite `(src_id, type)` and `(dst_id, type)` on edges — the single biggest traversal-performance lever.
- **Multi-hop traversal:** recursive CTE with a `path`-string cycle guard (`instr(path, '/' || id || '/') = 0`).
- **Shortest path:** SQLite recursive CTEs cannot prune (no Dijkstra) — use bounded BFS (≤8 hops) or pull subgraph to Python + `networkx.shortest_path`.
- **Safe depth:** ≤10 hops on typical graphs (hundreds of nodes); 15–20+ hops on dense graphs (>10k edges) risks seconds-to-minutes latency.
- **When to leave SQLite:** >50k nodes/edges with traversal on hot path → DuckDB or ArcadeDB (ADR-0021 upgrade trigger).

> **This section is implementation guidance, not a contract.** The exact SQL is realized in the SQLite repository implementation PR.

### 5. Excel formula → graph extraction

- **Parser library:** `formulas` (vinci1it2000/formulas) — its `Cell.inputs` produces the dependency edge list directly; do not hand-roll formula regex parsing. openpyxl provides cell values/properties but not formula ASTs.
- **Range handling (hybrid):** expand small ranges (≤256 cells) into individual `COMPUTES_FROM` edges; keep large ranges as `RANGE` nodes (avoids 1M-edge explosion from full-column refs). TACO compression is a future optimization.
- **Shared formulas:** OOXML stores the template once; rewrite relative references (R1C1 conversion) for dependent cells.
- **Pivot caches:** model as `PIVOT_TABLE` → `READS_FROM` → source range.

### 6. MCP tool surface

Use the official MCP Python SDK's high-level `@mcp.tool()` decorator (Pydantic signature → auto-generated `inputSchema`/`outputSchema`). Reference implementation: the MCP memory server ([`docs/reference/vendorable-assets.md`](../reference/vendorable-assets.md) §Priority 3) ships 9 graph-query tools with full Zod schemas. sinan's tool set (progressive-disclosure pattern from code-graph-rag):

| Tool | Returns | Purpose |
|---|---|---|
| `query(project, question)` | `GraphQueryResult` (summaries) | Template-first graph query |
| `drilldown(project, qualified_name)` | full node detail | Expand a summary to source/properties |
| `impact(project, node, max_depth)` | `ImpactResult` | Blast-radius analysis |
| `trace_path(project, source, target)` | `TracePathResult` | Shortest/all paths |
| `semantic_search(project, query, top_k)` | `SemanticSearchResult` | Vector search |

### 7. LLM prompt architecture

Three prompt families, grounded in verbatim open-source templates. **Complete prompt text (system + user templates, citation grammar, Cypher safety rules, caching):** [`docs/reference/prompt-templates.md`](../reference/prompt-templates.md). Summary:

- **Cross-source association (ingest):** system prompt defines entity types + relationship types + confidence threshold (≥0.6); user message provides batched entities (code symbols + doc concepts + data entities); output = structured JSON edges with `confidence` + `rationale` + `evidence`. Batch 20–40 entities per call. (Pattern: LlamaIndex `DEFAULT_DYNAMIC_EXTRACT_PROPS_TMPL` typed-property triplet extraction + GraphRAG `extract_graph.py` pipe-delimited output.)
- **Answer synthesis (query):** system prompt defines the progressive-disclosure JSON output contract (`answer`, `confidence`, `evidence[]` with provenance, `follow_ups`, `gaps`); user message provides ranked evidence. Rule: ground every claim in evidence; cite provenance per item. **Citation grammar adopted from GraphRAG** (`microsoft/graphrag`): `[Data: <dataset> (<record-ids>)]` with a max-5-ids-then-`+more` rule and "do not include information where supporting evidence is not provided." GraphRAG's `LOCAL_SEARCH_SYSTEM_PROMPT` / `MAP_SYSTEM_PROMPT` / `REDUCE_SYSTEM_PROMPT` are the closest existing analogs — drop-in reference templates.
- **Cypher generation (fallback only):** when no template matches, the LLM generates Cypher under the query-safety rules extracted from code-graph-rag. Two tiers (code-graph-rag pattern): a strict `LOCAL_CYPHER_SYSTEM_PROMPT` for weak/local models (no UNION, force `name` matching, fixed clause order) and a richer `CYPHER_SYSTEM_PROMPT` for capable models. **Three-layer query safety** (directly portable from code-graph-rag): (1) dangerous-keyword regex with comment-awareness (blocks DELETE/SET/MERGE/CREATE), (2) unbounded-path detector (blocks `[:TYPE*]` and `[:TYPE*N..]`), (3) procedure-call allowlist.

Key patterns: **inject the graph schema as structured text in the system prompt** (code-graph-rag's `schema_builder.py` renders `NODE_SCHEMAS`/`RELATIONSHIP_SCHEMAS` → prompt text); **always include actual source slices, not just node metadata** (the graph finds candidates; the synthesis reads ground truth); **three separate budget controls** on query results (timeout, row cap, token cap — code-graph-rag's `truncate_results_by_tokens`).

### 8. Conformance testing (pack contract)

- **Fixture format:** tree-sitter-style — each fixture = input source file + expected nodes/edges YAML (declarative spec, not assertion code). Two format models available: tree-sitter corpus (separated input/expected) or SCIP inline-annotated (`// ^ definition <symbol>`). See [`docs/reference/vendorable-assets.md`](../reference/vendorable-assets.md) §Conformance.
- **Cross-language equivalence:** language-agnostic "concept specs" (e.g. `function_definition`) parametrized across packs — asserts "a Python function and a Java method produce equivalent `CodeSymbol` nodes (modulo syntax)."
- **Four-quadrant coverage (ast-grep):** every construct must have Valid+Reported (happy path), Invalid+Handled (graceful error), and edge-case fixtures.
- **Auto-update:** `sinan conformance --update` regenerates expected YAML (tree-sitter `-u` pattern), gated behind review.

### 9. Priority vendorable assets (second-round research)

A deeper extraction pass identified assets dense enough to **vendor or near-copy** rather than redesign. **Full index with exact repo + file paths + license notes:** [`docs/reference/vendorable-assets.md`](../reference/vendorable-assets.md). Listed by implementation priority:

| # | Asset | Source (license) | Why high-value |
|---|---|---|---|
| 1 | **SCIP `scip.proto`** — `SymbolInformation.Kind` (86-value enum), `Relationship`, `Occurrence`, `SymbolRole`, `Language` (110 values) | `sourcegraph/scip` (Apache-2.0) | The de-facto code-symbol taxonomy. Adopt wholesale for CODE_SYMBOL `kind` instead of inventing a new enum. Covers all MVP languages. |
| 2 | **GraphRAG citation grammar + query prompts** | `microsoft/graphrag` (MIT) | Final-draft `[Data: ...]` citation syntax + local/map/reduce system prompts. Drop-in reference for sinan's answer-synthesis output contract. |
| 3 | **simple-graph `schema.sql` + `traverse.template`** | `dpapathanasiou/simple-graph` (MIT) | Minimal SQLite property-graph (JSON-body nodes + edges table) + recursive-CTE traversal with cycle safety. Vendor as the SQLiteGraphRepository baseline. |
| 4 | **go-sqlite-graph typed-column refinement** | `justintout/go-sqlite-graph` (BSD-3) | Improves simple-graph with typed columns (id/name/timestamps) + JSON overflow for properties + query-builder→CTE compilation + benchmarks. |
| 5 | **HyperFormula `TopSort.ts` + `DependencyGraph.ts`** | `handsontable/hyperformula` (MIT) | Production formula dependency graph + iterative Tarjan SCC (`getTopSortedWithSccSubgraphFrom` → `{sorted, cycled}`). Directly solves "detect circular formula refs" and cell→cell lineage traversal. |
| 6 | **code-graph-rag Cypher query library + dead-code query** | `vitali87/code-graph-rag` (MIT) | 20+ complete Cypher queries (verbatim): admin/audit, export, lookup, incremental-delete, and a multi-language BFS-reachability dead-code query with protocol-stub/decorator-root detection + 3-round override expansion. The most sophisticated single query asset. |
| 7 | **code-graph-rag 3-layer query safety** | `vitali87/code-graph-rag` (MIT) | Dangerous-keyword regex (comment-aware), unbounded-path detector, procedure-call allowlist — portable Python for the LLM-Cypher fallback path. |
| 8 | **MCP memory server** (9 tools, full Zod schemas) | `modelcontextprotocol/servers` (MIT) | Reference implementation for a graph-backed MCP server (entity/relation/observation model + CRUD + search tools). Directly informs sinan's MCP tool surface (§6). |
| 9 | **excel-parser** (Excel→citation JSON with dependency graphs) | `knowledgestack/excel-parser` (MIT) | Purpose-built for the RAG+citations use case sinan targets. Worth evaluating as a dependency or reference for the Excel pipeline. |
| 10 | **tree-sitter corpus fixture format** + **SCIP inline-annotated test format** | `tree-sitter` (MIT) / `sourcegraph/scip` (Apache-2.0) | Two conformance-fixture models: separated input/expected blocks (tree-sitter) vs. inline `// ^ definition <symbol>` annotations (SCIP). sinan picks one (§8). |

> **License note:** All above are permissive (MIT/Apache/BSD), except `formulas` (EUPL — study the API, reimplement, do not vendor without checking compatibility). sinan remains Apache-2.0 compatible across all extracted assets.

## Consequences

- **+** Interface contracts are now concrete enough to implement — GraphRepository, query layer, MCP tools, LLM gateway all have method-level designs.
- **+** Property schemas eliminate the `dict` black-box — Pydantic models can be generated directly.
- **+** Query template library provides immediate content for the template-first strategy (ADR-0012/0014).
- **+** Domain guidance (Excel, SQLite, prompts, conformance) de-risks the hardest implementation areas.
- **+** Every design decision is traceable to a cited open-source source, reducing "design from scratch" effort.
- **−** This ADR is design-level; the actual Python code (Protocol definitions, Pydantic models, template registry) is not yet written — that is the implementation PR's job. The concrete content (Cypher text, prompt text, SQL, property schemas) now lives in the [`docs/reference/`](../reference/) files; this ADR is the index + decision rationale. Test `test_adr_referenced_paths_exist` constrains backticked file paths, so this ADR references future code by concept/directory, not backticked `.py` filenames.
- **−** Some schemas (DOCUMENT_SECTION, API_ENDPOINT, VALIDATION_RULE) are synthesized from less authoritative sources than SCIP/openpyxl and may need revision when first implemented.
