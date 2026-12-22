# ADR-0012: LLM Integration Model

- **Status:** Accepted (revised — template-first query + six efficiency levers; ADR-0021)
- **Date:** 2026-07-10 (revised 2026-07-10)

## Context

sinan needs LLMs for two distinct task categories, and the user requires: (1) universal support for all models, (2) per-task model configuration. Additionally, Code-Graph-RAG's two-model split (orchestrator + Cypher) is confirmed for adoption.

### Revision context (2026-07-10)

A token-efficiency review (ADR-0021) found two issues: (1) the original "Cypher generation by default, template as fallback" ordering wastes LLM calls on the highest-frequency query type (structural queries, 60–70% of expected traffic), where the Cypher is a fixed pattern needing only parameter fill; (2) several no-cost, no-quality-loss optimizations (prompt caching, model tiering, structured output, evidence budgets) were unspecified. This revision **flips the template/LLM priority** and **adds six efficiency levers** that together cut query-path token usage ~40–50% and cost ~60%+ without reducing answer quality.

## Decision

### 1. Universal model support via LiteLLM

Use **LiteLLM** as the universal LLM abstraction layer. LiteLLM is the leading open-source AI gateway supporting **100+ providers** (OpenAI, Anthropic, Google Gemini, AWS Bedrock, Azure, Ollama/local, and more) through a single OpenAI-compatible interface.

- **Python SDK** for in-process integration with sinan's Python backend.
- **OpenAI-compatible API** — all models called with the same interface, no provider-specific code.
- **Provider routing, fallbacks, cost tracking** built in.

Rationale: LiteLLM is the most widely adopted open-source LLM proxy ([github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)). It eliminates vendor lock-in and lets users point sinan at any model — cloud (GPT-4o, Claude, Gemini) or local (Ollama, vLLM). This directly satisfies the "universal support for all models" requirement.

### 2. Per-task model configuration (config-driven)

sinan's config assigns models to **task roles**, not to hardcoded model names. Each role is independently configurable:

```yaml
llm:
  # Ingest-time tasks
  cross_source_association:        # LLM cross-source related_to inference
    model: "gpt-4o"
    provider: "openai"
  document_entity_extraction:      # Concept/Feature/Component extraction from docs
    model: "gpt-4o-mini"
    provider: "openai"

  # Query-time tasks (two-model split, per Code-Graph-RAG lesson)
  orchestrator:                    # Reasoning, answer synthesis, evidence assembly
    model: "gpt-4o"
    provider: "openai"
  cypher_generator:                # NL→Cypher query generation (FALLBACK only — see §6)
    model: "gpt-4o-mini"
    provider: "openai"

  # Embedding model (for vectors)
  embedding:
    model: "text-embedding-3-small"
    provider: "openai"
```

Each role maps to a LiteLLM model identifier. Users can mix providers (e.g., orchestrator on Claude, cypher on GPT-4o-mini, embedding on local Ollama). Any role can point to any LiteLLM-supported model.

**Important:** a role being defined in config does **not** mean every query invokes it. Under template-first querying (§6), `cypher_generator` is invoked only when no template matches — the majority of structural queries never call it.

### 3. Task roles (fixed set)

| Role | Phase | Purpose |
|---|---|---|
| `cross_source_association` | Ingest | Infer `related_to` edges across code/doc/data sources |
| `document_entity_extraction` | Ingest | Extract Concept/Feature/Component nodes from documents |
| `orchestrator` | Query | Reason over retrieved evidence, synthesize progressive-disclosure answers |
| `cypher_generator` | Query | Generate Cypher graph queries from natural language (fallback — §6) |
| `embedding` | Ingest + Query | Vectorize document chunks + queries for semantic search |

### 4. Two-model split (adopted from Code-Graph-RAG)

Confirmed. The query path uses a separate orchestrator model (strong reasoning) and cypher_generator model (can be cheaper/faster). This allows cost optimization: pay for strong reasoning only where needed, use cheaper models for mechanical Cypher generation.

### 5. Structured query template library (the default path — revised)

**Revised priority (was: fallback; now: default).** The original ADR defined templates as a graceful-degradation fallback when Cypher generation fails. The review found this ordering backwards: structural queries are the **majority** of expected traffic, and their Cypher is a fixed pattern needing only parameter fill. Generating such Cypher via LLM is pure token waste.

The revised ordering:

1. **Default — template match (0 LLM).** The query layer matches the user question against a library of predefined Cypher patterns (impact analysis, dependency tracing, provenance chain, find-callers, data-lineage trace, …). On match, parameters are extracted by keyword/regex and the template executes directly. No LLM call.
2. **Fallback — LLM Cypher generation.** Only when **no template matches** does the `cypher_generator` model generate freeform Cypher. This serves the long tail of novel structural questions.
3. **Semantic path.** Template non-match + semantic intent → vector search path (see ADR-0014).

This is consistent with ADR-0019 (Quality > Cost): the quality of a structural answer is determined by the graph data and the final synthesis, not by how the Cypher was produced. Templates produce identical Cypher to what a model would generate for these fixed patterns — at zero token cost.

### 6. LLM efficiency levers (new — revised)

Six levers reduce token usage and cost **without reducing output quality**. Answer quality is determined by the orchestrator's final synthesis; everything before it is context preparation, which can be made deterministic or cached freely.

| # | Lever | Token / cost effect | Quality effect |
|---|---|---|---|
| 1 | **Deterministic-first** — use templates (0 LLM) for structural queries, tree-sitter for extraction, graph traversal for resolution; LLM only for understanding/synthesis | −25–35% query tokens | None (quality = synthesis) |
| 2 | **Prompt caching** — fix the graph schema (NodeType/EdgeType catalog + relationship descriptions) at prompt start; Anthropic/OpenAI cache repeated blocks at ~10% cost | −10–15% query tokens | None |
| 3 | **Model tiering** — embedding = cheapest; Cypher gen = small/cheap; **orchestrator = strong (the only place quality matters)**; ingest association = small + batched | −40–50% cost | None (strong model at synthesis) |
| 4 | **Structured output** — orchestrator emits the progressive-disclosure JSON (ADR-0014 §3), not freeform markdown | −5–10% tokens | Positive (reliable parsing) |
| 5 | **Batched ingest tasks** — `cross_source_association` / `document_entity_extraction` process 20–50 node-pairs per call, not one-at-a-time | −60% ingest cost | None |
| 6 | **Evidence budget cap** — hard 4000-token input limit to orchestrator (evidence + question); rank-then-truncate beyond that | Caps tail risk | Slight (extreme long-tail only) |

**Combined effect:** query-path token usage ~−40–50%, cost ~−60%+, quality unchanged.

### Principle: where quality lives

This revision is fully consistent with ADR-0019 (Quality > Maintainability > Cost). The leanness targets **operational overhead and redundant LLM calls**, never the synthesis step. The orchestrator model — the sole determinant of answer quality — is never downgraded, never skipped, never budget-starved (lever 6 ensures it always gets a ranked top-N within budget). Token-saving and quality are not in conflict here because quality is localized to one step, and that step is preserved.

## Consequences

- **+** Universal model support — any LLM provider via LiteLLM, no vendor lock-in.
- **+** Per-task config — optimize cost/capability per role; mix providers.
- **+** Two-model split enables cost optimization without sacrificing reasoning quality.
- **+** Template-first (revised) cuts token usage on the majority query type by ~38%, zero quality loss.
- **+** Six efficiency levers cut query tokens ~40–50% and cost ~60%+, quality preserved.
- **−** Adds LiteLLM as a dependency. Mitigation: it's mature, widely adopted, MIT-licensed, and can run as either in-process SDK or external proxy.
- **−** Config complexity — users must configure 5 roles. Mitigation: sensible defaults (all-OpenAI or all-Ollama) out of the box; advanced users customize per-role. Note most queries invoke only `orchestrator` + `embedding`.
- **−** Template library requires maintenance as query variety grows. Mitigation: unmatched queries fall back to LLM Cypher generation; templates are added incrementally based on observed miss patterns.
