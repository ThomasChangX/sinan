# ADR-0014: Ingestion Pipeline and Query Layer

- **Status:** Accepted (revised — BackgroundTasks ingestion + template-first query + token budget; ADR-0021)
- **Date:** 2026-07-10 (revised 2026-07-10)

## Context

With data model (ADR-0006), storage (ADR-0008), LLM integration (ADR-0012), and tech stack (ADR-0013) decided, this ADR defines: (1) the ingestion pipeline stages, and (2) the query/RAG retrieval strategy. These are the two core runtime flows.

### Revision context (2026-07-10)

Two changes flow down from ADR-0021: (1) ingestion no longer assumes Celery — it runs via FastAPI `BackgroundTasks` (ADR-0013 revised); the 8-stage pipeline structure is unchanged because stages are pure functions independent of the queue. (2) the query path is reordered to **template-first** — deterministic Cypher templates serve structural queries by default (0 LLM), with LLM Cypher generation as fallback. Intent classification is replaced by keyword/regex rules (0 LLM). A hard evidence-token budget is added to cap orchestrator input. See ADR-0012 (revised) for the LLM-side rationale.

## Decision

### 1. Ingestion pipeline

Ingestion runs as a background job — via FastAPI `BackgroundTasks` in MVP, Celery in production (ADR-0013 revised). The queue choice is transparent to the stages, which are pure functions. Stages, in order:

```
Source registered →
  [Stage 1: Fetch]        Git clone / file load / URL fetch
  [Stage 2: Parse]        tree-sitter (code) / OOXML parser (Excel) / doc parser (Word/MD/Txt) / email parser
  [Stage 3: Extract]      Build nodes (symbols, cells, sections, chunks) + structural edges (contains/defines/calls/computes_from/...)
  [Stage 4: Name-resolve] Resolve name-level edges across files (calls/references via import resolution)
  [Stage 5: SQL-inject]   Inject SQL grammar into string literals → parse embedded SQL → extract table refs → data-lineage edges
  [Stage 6: Embed]        Vectorize document chunks + code symbol summaries (embedding model)
  [Stage 7: LLM-associate] Run cross_source_association model → infer related_to edges; run document_entity_extraction → Concept/Feature/Component nodes
  [Stage 8: Persist]      Write all nodes/edges/vectors to storage (SQLite MVP / ArcadeDB production, via GraphRepository — ADR-0008)
```

Each stage is a discrete function with a typed input/output. Stages 1-6 are deterministic; Stage 7 is LLM-driven. This separation means deterministic stages can be re-run without LLM cost if they fail, and the LLM stage can be re-run independently when models improve.

**Incremental (ADR-0009):** on source refresh, stages 1-6 run only on changed files (Git diff for code; full replace for static files); Stage 7 re-runs for affected nodes (delete-and-rebuild of related_to edges touching the source).

**Progress visibility:** each stage updates the job table (SQLite in MVP; Celery state in production) → CLI / Web UI shows per-stage status (fetching / parsing / extracting / associating / done).

### 2. Query layer — hybrid retrieval (template-first, graph-primary, vector-supplement)

Per the Sourcegraph lesson (ADR-0010): vectors supplement, they do not replace, structural graph search. **Revised:** for structural queries, deterministic Cypher templates (parameter-filled, 0 LLM) are the default; LLM Cypher generation is the fallback. The query flow:

```
User question (NL) →
  [Intent routing]          keyword/regex rule (0 LLM): structural query
                            (callers/callees/dependencies/lineage) or semantic query
                            (concept/"how does X work"/fuzzy)?
        │
        ├── Structural → [Template match]       predefined Cypher patterns (find-callers,
        │             │                          impact, lineage-trace, provenance-chain, …)
        │             │                          → parameter fill (0 LLM)
        │             │
        │             ├── (match) → [Graph traversal]    repository.traverse() → subgraph
        │             │           → [Evidence gather]    fetch code slices / doc sections / cell values
        │             │
        │             └── (no match) → [LLM Cypher gen]  cypher_generator model (FALLBACK)
        │                              → [Graph traversal] → [Evidence gather]
        │
        ├── Semantic → [Vector search]           embedding model → repository.vector_search() → top-K chunks
        │             → [Graph expand]           expand from vector-matched nodes via 1-2 hop traversal
        │             → [Evidence gather]        fetch provenance for expanded nodes
        │
        └── Mixed → run both, merge & rank

  [Global evidence ranking]  rank all retrieved evidence (graph + vector) by relevance
                             → take top-N within token budget (see §3)
  [Answer synthesis]         orchestrator model (strong, the sole quality-determining step — ADR-0012)
                             assembles progressive-disclosure answer:
                               1. Graph summary (the relationship/lineage chain)
                               2. Relevant document sections
                               3. Code/data slices (exact lines/cells/formulas)
                             Each layer cites provenance (source + location)
```

**Key principles:**
- **Template-first for structural questions (revised).** "Who calls X?" / "What does this API depend on?" / "Trace this cell's formula" → match a predefined Cypher template, fill parameters, execute. No LLM call. The Cypher for these patterns is fixed; generating it via LLM is pure token waste. LLM Cypher generation is the fallback only when no template matches.
- **Rule-based intent routing (revised).** Structural vs semantic intent is decided by keyword/regex rules (0 LLM), not an LLM classification call. Non-match defaults to the semantic path — correctness is preserved (running both paths yields the same answer; routing is an optimization, not a correctness gate).
- **Vector-supplement for semantic questions.** "How does authentication work?" / "Find code about fraud detection" → vector search finds semantically relevant chunks, then graph expansion pulls in related structural context.
- **Evidence always attached.** Every node in a result carries provenance (file + line range / document section / cell address). The orchestrator assembles the answer with inline citations.
- **Token efficiency.** Global ranking takes top-N evidence within a token budget before sending to orchestrator. This pre-digests context for the calling AI agent (requirement #10: "save tokens").

### 3. Token budget (new — revised)

The orchestrator's input context is capped at a **hard 4000-token budget** (evidence + question). When retrieved evidence exceeds this, the global ranking step truncates to the top-N by relevance score. This prevents tail-case queries from consuming 20k+ tokens, bounding the cost distribution without materially affecting quality (the ranking ensures the most relevant evidence survives the cut).

This is lever #6 of the six LLM efficiency levers (ADR-0012 revised §6). Combined with template-first routing, prompt caching, model tiering, structured output, and batched ingest, the query path uses ~40–50% fewer tokens and ~60%+ less cost than the original design, at no quality loss.

### 4. Progressive disclosure answer format

Answers are structured in three layers (ADR-0003 §4), and the Web UI + MCP both return this structure:

```json
{
  "summary": "Short natural-language answer",
  "graph": { "nodes": [...], "edges": [...] },  // layer 1: relationship/lineage visualization
  "documents": [                                 // layer 2: relevant doc sections
    { "source": "...", "section": "...", "text": "..." }
  ],
  "slices": [                                    // layer 3: exact code/data slices
    { "source": "...", "location": "file.go:42-58", "content": "..." }
  ],
  "evidence_chain": [                            // full provenance trace
    { "claim": "...", "source": "...", "location": "..." }
  ]
}
```

The Web UI renders this as: graph (Cytoscape) → clickable document sections → clickable code slices. The MCP endpoint returns the same JSON for AI agents to consume. The orchestrator emits this structure directly (structured output — lever #4), not freeform markdown.

## Consequences

- **+** Pipeline stages are discrete, pure functions, and queue-agnostic (BackgroundTasks or Celery).
- **+** Template-first query cuts token usage on structural queries (60–70% of traffic) by ~38%, zero quality loss.
- **+** Hybrid query (graph-first + vector-supplement) gives both exact structural answers and fuzzy semantic matching.
- **+** Token budget caps tail-case cost without affecting typical-query quality.
- **+** Progressive disclosure format is consistent across Web UI and MCP — one answer structure, two consumers.
- **+** Evidence chain is first-class in every answer (requirement #10).
- **−** Pipeline has 8 stages — complexity. Mitigation: each stage is a pure function; stage orchestration is a simple sequential pipeline with clear failure points.
- **−** Template library requires maintenance as query variety grows. Mitigation: unmatched queries fall back to LLM Cypher generation; templates added incrementally based on observed miss patterns.
- **−** SQL injection (Stage 5) is fiddly per embedding pattern. Mitigation: start with common cases (Python/Java string literals, Jinja templates); expand incrementally.
