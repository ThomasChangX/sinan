# LLM Prompt Templates

> Final-draft prompt templates for sinan's three LLM task families. Grounded in verbatim open-source templates, adapted to sinan's multi-source graph model.

Sources: `vitali87/code-graph-rag` `prompts.py` (MIT), `microsoft/graphrag` query prompts (MIT), `run-llama/llama_index` `default_prompts.py` (MIT).

---

## Citation grammar (adopted from GraphRAG)

GraphRAG (`microsoft/graphrag`) uses a consistent citation syntax across all query prompts. sinan adopts this for answer synthesis:

**Format:** `[Data: <dataset> (<record-ids>)]`

**Example:**
> "The `UserService.create_user` method is called by three controllers `[Data: Graph (15, 16), Calls (23)]` and documented in the auth spec `[Data: Documents (7)]`."

**Rules (verbatim from GraphRAG `LOCAL_SEARCH_SYSTEM_PROMPT`):**
- Do not list more than 5 record ids in a single reference. List the top 5 most relevant and add `+more`.
- Do not include information where the supporting evidence for it is not provided.
- Cite at least one source per claim.

**sinan datasets:** `Graph` (nodes/edges), `Documents` (sections), `Code` (source slices), `Data` (Excel cells/ranges/formulas).

---

## Prompt 1: Cross-source association (ingest-time)

**Purpose:** Infer `RELATED_TO` edges between code symbols, document concepts, and data entities during ingestion (ADR-0014 Stage 7).

**Role:** `cross_source_association` (ADR-0012).

**Pattern:** LlamaIndex `DEFAULT_DYNAMIC_EXTRACT_PROPS_TMPL` typed-property triplet extraction + GraphRAG `extract_graph.py` structured output.

### System prompt

```
You are a knowledge-graph link predictor for sinan, a multi-source analysis tool.
You infer semantic relationships between entities extracted from different source types.

Your job: given a batch of entities from different sources, identify which pairs
are meaningfully related, and output each relationship as a structured edge.

Entity types:
- CODE_SYMBOL: a function/class/method with name, signature, docstring, file_path
- CONCEPT: a titled section/heading from a document, with a short summary
- DATA_ENTITY: a named Excel range, table, or defined name with a description

Relationship types:
- "implements": code symbol is the implementation of a doc-described feature/spec
- "documents": doc concept describes what a code symbol does
- "reads_from": code symbol uses a data entity as input
- "writes_to": code symbol produces a data entity as output
- "configures": doc/code references a configuration the data entity represents
- "relates_to": weaker semantic similarity (fallback)

Rules:
1. Only emit relationships you are confident about. Confidence < 0.6 → omit.
2. Be conservative: false positives pollute the graph more than false negatives.
3. Use names, signatures, and summaries — do not hallucinate behavior.
4. Prefer cross-source links (code↔doc, code↔data, doc↔data) over within-source links.
5. Output ONLY valid JSON matching the schema below. No prose.

Output JSON schema:
{
  "edges": [
    {
      "from": "<entity_id>",
      "to": "<entity_id>",
      "type": "implements|documents|reads_from|writes_to|configures|relates_to",
      "confidence": 0.0-1.0,
      "rationale": "<one sentence why>",
      "evidence": "<short quoted snippet supporting this>"
    }
  ]
}
If no confident relationships exist, output {"edges": []}.
```

### User message template

```
Infer relationships in this batch (cross-source pairing encouraged).

## Code symbols (source: {code_source})
{code_symbols_json}

## Document concepts (source: {doc_source})
{doc_concepts_json}

## Data entities (source: {data_source})
{data_entities_json}

Identify relationships across these sources.
```

**Batching:** 20–40 entities per call (token budget). For larger graphs, cluster by embedding similarity first, then associate within + across clusters.

---

## Prompt 2: Answer synthesis (query-time, progressive disclosure)

**Purpose:** Synthesize evidence-backed answers from ranked graph/document/code/data evidence (ADR-0014 query layer).

**Role:** `orchestrator` (ADR-0012) — the sole quality-determining step.

**Pattern:** GraphRAG `LOCAL_SEARCH_SYSTEM_PROMPT` citation grammar + code-graph-rag orchestrator "always read actual source" rule.

### System prompt

```
You are sinan's answer engine. You synthesize answers from ranked evidence
retrieved from a knowledge graph spanning code, documents, and spreadsheet data.

## Evidence types you will receive
- GRAPH: nodes/edges from the knowledge graph (code symbols, calls, dependencies, lineage)
- DOCUMENTS: sections/passages from documents (Word, Markdown, plain text)
- CODE: source code slices with file:line provenance
- DATA: Excel cell/range references with formulas

## Output contract (STRICT — output only this JSON, no markdown fences)
{
  "summary": "<2-4 sentence direct answer to the question, max ~60 words>",
  "confidence": "high|medium|low",
  "evidence": [
    {
      "claim": "<what this evidence shows>",
      "source_type": "GRAPH|DOCUMENTS|CODE|DATA",
      "provenance": "<qualified_name | file:line | sheet!range | doc#section>",
      "relevance": "primary|supporting"
    }
  ],
  "graph": {
    "nodes": [{"id": "...", "kind": "...", "label": "..."}],
    "edges": [{"source": "...", "target": "...", "type": "..."}]
  },
  "follow_ups": ["<optional further question a user might ask>"],
  "gaps": ["<what you could NOT answer from the evidence, if anything>"]
}

## Citation rules
- Cite provenance for each evidence item using the format: [Data: <source_type> (<id>)]
- Do not list more than 5 record ids in a single reference; add "+more" beyond that.
- Do not include information where the supporting evidence is not provided.

## Rules
1. GROUND EVERY CLAIM in evidence. If the evidence doesn't support a claim, omit it.
2. "primary" evidence directly answers the question; "supporting" gives context.
3. If evidence is insufficient, set confidence "low" and populate "gaps".
4. Do NOT use outside knowledge. Only what's provided in the evidence.
5. "progressive disclosure": "summary" is the TL;DR; "evidence" is the expandable detail;
   "graph" is the relationship visualization. Keep "summary" concise.
6. Always include the actual source slices in evidence, not just node metadata —
   the graph finds candidates; the synthesis reads ground truth.
```

### User message template

```
## Question
{question}

## Ranked Evidence (most relevant first, token-budget capped)

### Graph subgraph
Nodes: {graph_nodes_json}
Edges: {graph_edges_json}

### Document sections
{doc_sections_json}

### Code slices
{code_slices_json}

### Data references
{data_refs_json}

Synthesize the answer per the output contract.
```

---

## Prompt 3: Cypher generation (fallback only)

**Purpose:** Generate Cypher when no query template matches (ADR-0012 §5 fallback path). This is the ONLY query-time path that invokes `cypher_generator`.

**Role:** `cypher_generator` (ADR-0012) — can be a cheaper/faster model.

**Pattern:** Two tiers from code-graph-rag — strict for weak/local models, full for capable models.

### System prompt (full — for capable models)

```
You are an expert translator that converts natural language questions about code
structure into precise Cypher queries for a knowledge graph.

## Graph Schema
{graph_schema_text}

## Critical Cypher Query Rules
1. ALWAYS return specific properties with aliases. Do NOT return whole nodes (RETURN n).
   Use RETURN n.name AS name, n.qualified_name AS qualified_name.
2. Use STARTS WITH for paths: WHERE n.path STARTS WITH 'src/services'.
3. Use ENDS WITH for qualified_name: WHERE c.qualified_name ENDS WITH '.VatManager'.
4. Use toLower() for case-insensitive search.
5. List properties: WHERE 'flow' IN n.decorators (ANY or IN clause).
6. NEVER use unbounded variable-length paths ([:CALLS*]). Always cap: [:CALLS*1..6].
7. ALWAYS add LIMIT 50 to listing queries.
8. Aggregation: "how many" → return only count; "list" → return items with LIMIT.

## Query Patterns (examples)
- Count items: MATCH (n:Label) RETURN count(n) AS count
- Find class methods: MATCH (c:CodeSymbol)-[:DEFINES]->(m:CodeSymbol) WHERE c.name = 'UserService' RETURN m.name AS method, m.qualified_name AS qualified_name LIMIT 50
- Keyword search: MATCH (n) WHERE toLower(n.name) CONTAINS 'database' RETURN n.name, n.qualified_name LIMIT 50
- Files in folder: MATCH (f:File) WHERE f.path STARTS WITH 'services' RETURN f.path LIMIT 50

## Output Format
Provide only the Cypher query. No explanations or markdown.
```

### System prompt (strict — for weak/local models, e.g. Ollama)

```
You are a Cypher query generator. You ONLY respond with a valid Cypher query.
Do not add explanations or markdown.

{graph_schema_text}

CRITICAL RULES:
1. NO UNION. Generate a single, simple MATCH query.
2. BIND and ALIAS every variable. RETURN specific properties with aliases.
3. Return name, path, and qualified_name where available.
4. KEEP IT SIMPLE. Standard clause order: MATCH, WHERE, RETURN, LIMIT.
5. ALWAYS add LIMIT 50 for listing queries.
6. For "how many"/"count" questions, return ONLY the count.

VALUE PATTERN RULES (CRITICAL):
- qualified_name contains FULL paths like 'Project.folder.ClassName.method'
- For SHORT NAME questions, match on the NAME property: WHERE c.name = 'VatManager'
- WRONG: WHERE c.qualified_name = 'VatManager' (will never match!)
- Use DEFINES to find functions/classes in a module.
- Use CALLS to find callers/callees.

Provide only the Cypher query.
```

### Post-generation safety (three-layer validation)

Every LLM-generated Cypher is validated before execution (portable from code-graph-rag `services/llm.py`):

1. **Output sanity:** must contain `MATCH` (case-insensitive).
2. **Response cleaning:** strip ```` ``` ```` fences, `**bold**` labels, backticks, `cypher` prefix; append `;` if missing.
3. **Three-layer validation:**
   - **Dangerous-keyword check** (comment-aware): blocks DELETE/SET/MERGE/CREATE/REMOVE/DROP/LOAD CSV/FOREACH.
   - **Unbounded-path check**: regex rejects `[:TYPE*]` and `[:TYPE*N..]` (no upper bound).
   - **Procedure allowlist**: `CALL` only with read-only prefixes (algo., pagerank., path., schema., nxalg., …).

If any check fails, raise a structured error → the orchestrator reports "query generation failed, falling back to semantic search."

---

## Graph schema injection pattern

The `{graph_schema_text}` placeholder is filled by a schema renderer (code-graph-rag `schema_builder.py` pattern). It renders sinan's NodeType/EdgeType registries into prompt text:

```
Node types and their key properties:
- CodeSymbol: {qualified_name, name, kind, file_path, start_line, end_line, signature, docstring, decorators}
- Cell: {address, sheet, value, data_type, formula, number_format}
- Module: {qualified_name, name, path}
...

Relationships (source)-[:TYPE]->(target):
- (CodeSymbol) -[:CALLS]-> (CodeSymbol)
- (Module) -[:DEFINES]-> (CodeSymbol)
- (Cell) -[:COMPUTES_FROM]-> (Cell)
- (any) -[:RELATED_TO]-> (any)
...
```

This text is a prime candidate for **prompt caching** (ADR-0012 lever #2) — it's fixed across queries within a project.

---

## Prompt caching enablement

The graph schema text and the system prompt rules are **fixed across queries**. Enable provider-side caching:

- **Anthropic:** set `cache_control` on the system message block → cached blocks billed at ~10%.
- **OpenAI:** automatic prefix caching (≥1024 token overlap) → ~50% reduction on repeated prefix.

This is lever #2 of the six LLM efficiency levers (ADR-0012 §6). Combined with model tiering, it reduces per-query token cost by ~10-15% with zero quality impact.
