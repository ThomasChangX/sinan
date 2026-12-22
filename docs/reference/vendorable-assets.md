# Vendorable Assets Index

> Priority-ranked index of open-source assets dense enough to vendor or near-copy, with exact repo + file locations. All permissively licensed (MIT/Apache/BSD), except `formulas` (EUPL — study API, reimplement).

---

## Priority 1: Adopt wholesale

### SCIP `scip.proto` — the code-symbol schema standard
- **Repo:** [sourcegraph/scip](https://github.com/sourcegraph/scip) (Apache-2.0)
- **File:** `scip.proto`
- **What to extract:**
  - `SymbolInformation.Kind` enum — **86 values**, the canonical code-symbol taxonomy. Adopt directly for CODE_SYMBOL `kind`.
  - `SymbolRole` bitset — Definition/Import/WriteAccess/ReadAccess/Generated/Test/ForwardDefinition.
  - `Relationship` — `{symbol, is_reference, is_implementation, is_type_definition, is_definition}`.
  - `Occurrence.range` — `[startLine, startChar, endChar]` or `[startLine, startChar, endLine, endChar]`.
  - `Language` enum — canonical spelling of 110 language names.
  - `SyntaxKind` enum — 36 values for syntax highlighting categories.
  - `Diagnostic` — `{severity, code, message, source, tags}`.
- **See:** [node-schemas.md](node-schemas.md) for the applied schema.

### simple-graph `schema.sql` + `traverse.template`
- **Repo:** [dpapathanasiou/simple-graph](https://github.com/dpapathanasiou/simple-graph) (MIT)
- **Files:** `sql/schema.sql`, `sql/traverse.template`
- **What to vendor:** The minimal SQLite property-graph schema (JSON-body nodes + edges table with FKs + indexes) and the recursive-CTE traversal query with `UNION`-based cycle safety.
- **Refinement:** Adopt `go-sqlite-graph` typed-column model (id/name/timestamps as real columns, JSON for overflow).
- **See:** [sqlite-patterns.md](sqlite-patterns.md) for the sinan-adapted schema + CTE queries.

---

## Priority 2: Drop-in reference templates

### GraphRAG citation grammar + query prompts
- **Repo:** [microsoft/graphrag](https://github.com/microsoft/graphrag) (MIT)
- **Files:**
  - `packages/graphrag/graphrag/prompts/query/local_search_system_prompt.py` — `LOCAL_SEARCH_SYSTEM_PROMPT`
  - `.../query/global_search_map_system_prompt.py` — `MAP_SYSTEM_PROMPT`
  - `.../query/global_search_reduce_system_prompt.py` — `REDUCE_SYSTEM_PROMPT`
  - `.../index/community_report.py` — `COMMUNITY_REPORT_PROMPT`
  - `.../index/extract_graph.py` — `GRAPH_EXTRACTION_PROMPT` (pipe-delimited entity/relationship output)
- **What to adopt:** The `[Data: <dataset> (<record-ids>)]` citation grammar with max-5-then-`+more` rule. The local-search prompt is the closest analog to sinan's answer synthesis.
- **See:** [prompt-templates.md](prompt-templates.md) for the adapted synthesis prompt.

### code-graph-rag Cypher query library
- **Repo:** [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) (MIT)
- **Files:**
  - `codebase_rag/cypher_queries.py` — 20+ complete Cypher queries (admin, audit, export, lookup, incremental delete)
  - `codebase_rag/constants/graph.py` — incremental-update Cypher (delete module/file/calls, inbound edges, inherits)
- **What to extract:** The `build_dead_code_query()` function is the most valuable single asset — a multi-language BFS-reachability query with protocol-stub/decorator-root detection + 3-round override expansion.
- **See:** [query-templates.md](query-templates.md) for sinan-adapted templates.

### code-graph-rag three-layer query safety
- **Repo:** [vitali87/code-graph-rag` `codebase_rag/services/llm.py` (MIT)
- **What to port (Python, directly):**
  - `_validate_cypher_read_only()` — dangerous-keyword regex with comment-awareness (`CYPHER_DANGEROUS_KEYWORDS` + `_COMMENT_OR_WS` pattern).
  - `_validate_no_unbounded_paths()` — `_VARLEN_PATTERN` regex rejecting `[:TYPE*]` and `[:TYPE*N..]`.
  - `_validate_call_procedures()` — `_PROCEDURE_CALL_PATTERN` + `CYPHER_ALLOWED_PROCEDURE_PREFIXES` allowlist.
- **See:** [query-templates.md](query-templates.md) §"Three-layer query safety".

---

## Priority 3: Architecture / API reference

### MCP memory server — reference KG MCP server
- **Repo:** [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (MIT)
- **File:** `src/memory/index.ts`
- **What to extract:**
  - Entity/Relation/Observation graph data model (trivially adaptable to sinan's NodeModel/EdgeModel).
  - 9 tools with full Zod input/output schemas: `create_entities`, `create_relations`, `add_observations`, `delete_entities`, `delete_relations`, `delete_observations`, `read_graph`, `search_nodes`, `open_nodes`.
  - JSONL storage pattern (adapt to SQLite).
  - `registerTool()` call pattern with `title`/`description`/`inputSchema`/`outputSchema`/`structuredContent`.

### HyperFormula — production formula dependency graph
- **Repo:** [handsontable/hyperformula](https://github.com/handsontable/hyperformula) (MIT, v2+)
- **Files:**
  - `src/DependencyGraph/DependencyGraph.ts` — `setFormulaToCell()`, `processCellDependencies()`, `getAdjacentNodesAddresses()` (lineage query).
  - `src/DependencyGraph/TopSort.ts` — iterative Tarjan SCC (`getTopSortedWithSccSubgraphFrom` → `{sorted, cycled}`). ~180 lines, self-contained. Solves "detect circular formula refs."
  - `src/parser/collectDependencies.ts` — `collectDependencies(ast, functionRegistry)` → `CellDependency[]`.
  - Vertex subtypes: `FormulaVertex`, `ValueCellVertex`, `RangeVertex`, `ArrayFormulaVertex`.
- **What to use as reference:** The dependency-graph architecture and Tarjan SCC algorithm. Port the algorithm to Python (the TS is type-erased easily).

### go-sqlite-graph — typed-column SQLite graph
- **Repo:** [justintout/go-sqlite-graph](https://github.com/justintout/go-sqlite-graph) (BSD-3)
- **What to extract:** The 3-table schema (`nodes` + `node_labels` multi-label + `edges`) with typed columns + JSON properties. The query-builder → recursive CTE compilation pattern. README benchmarks (chain/fanout/dense traversal ns/op).

---

## Priority 4: Evaluation candidates

### excel-parser — Excel→citation JSON
- **Repo:** [knowledgestack/excel-parser](https://github.com/knowledgestack/excel-parser) (MIT, 2026)
- **Description:** "Turns Excel into citation-ready JSON with formulas, charts, dependency graphs, and token-counted chunks."
- **Action:** Evaluate as a dependency or reference for sinan's Excel pipeline. Purpose-built for the RAG+citations use case.

### formulas — Python formula dependency extraction
- **Repo:** [vinci1it2000/formulas](https://github.com/vinci1it2000/formulas) (**EUPL** — study API, reimplement, do not vendor)
- **Files:** `formulas/cell.py` (`Cell.inputs` / `update_inputs`), `formulas/excel/cycle.py` (`simple_cycles`).
- **Action:** Study the `Cell.inputs` API for dependency extraction. Reimplement extraction logic to avoid EUPL contamination.

---

## Conformance test format references

### tree-sitter corpus format
- **Repo:** [tree-sitter/tree-sitter-python](https://github.com/tree-sitter/tree-sitter-python) (MIT)
- **Dir:** `test/corpus/` — `=== title ===` / input source / `---` separator / expected S-expression.
- **Feature:** `tree-sitter test -u` auto-updates expected output.

### SCIP inline-annotated test format
- **Repo:** [sourcegraph/scip](https://github.com/sourcegraph/scip) (Apache-2.0)
- **File:** `docs/test_file_format.md`
- **Pattern:** Source file IS the test — inline `// ^ definition <symbol>` annotations point at ranges. `scip test` validates.

### ast-grep four-quadrant model
- **Repo:** [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) (MIT)
- **Guide:** `https://ast-grep.github.io/guide/test-rule.html`
- **Model:** Valid/Invalid × Reported/NotReported = {Validated, Noisy, Missing, Reported}.

---

## License compatibility summary

| Asset | License | sinan (Apache-2.0) compatible? |
|---|---|---|
| SCIP | Apache-2.0 | ✅ same license |
| simple-graph | MIT | ✅ |
| go-sqlite-graph | BSD-3 | ✅ |
| GraphRAG | MIT | ✅ |
| code-graph-rag | MIT | ✅ |
| MCP servers | MIT | ✅ |
| HyperFormula | MIT (v2+) | ✅ |
| LlamaIndex | MIT | ✅ |
| tree-sitter grammars | MIT/Apache (per grammar) | ✅ |
| **formulas** | **EUPL** | ⚠️ study API only, reimplement |
