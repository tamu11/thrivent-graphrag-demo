---
description: "Phase 4 — Build the vector baseline + three HybridCypher retrievers with Cypher in standalone .cypher files."
mode: "agent"
---

# /04-retrievers

You are implementing Phase 4 of `PLAN.md`. This is where the demo's teaching artifacts get built. Each retriever MUST have its Cypher in a separate `.cypher` file that can be opened on screen during the demo.

## What to produce

### Common interface

`src/retrievers/base.py`:

```python
from pydantic import BaseModel
from typing import Protocol

class RetrievedChunk(BaseModel):
    content: str
    score: float
    source_id: str
    explanation: str | None = None  # e.g., "Rider R-401, effective 2024-06-01, jurisdiction WI"

class Retriever(Protocol):
    name: str
    cypher_source: str | None  # path to .cypher file for UI display; None for vector baseline
    def retrieve(self, query: str, top_k: int = 5, **params) -> list[RetrievedChunk]: ...
```

### 1. `src/retrievers/vector_baseline.py` — pure vector, no graph

Wraps `neo4j_graphrag.retrievers.VectorRetriever` against `VECTOR_INDEX_NAME`. Returns chunks ranked by cosine similarity only. `explanation` is `None`. This is the control arm.

### 2. `src/retrievers/cypher/supersession.cypher`

```cypher
// Bound: $query_vec (list[float]), $top_k (int)
CALL db.index.vector.queryNodes($index_name, $top_k * 5, $query_vec)
YIELD node AS chunk, score
MATCH (d:Document)-[:HAS_CHUNK]->(chunk)
OPTIONAL MATCH (d)-[:DESCRIBES]->(r:Rider)
WHERE r IS NULL OR NOT EXISTS { (newer:Rider)-[:SUPERSEDES]->(r) }
RETURN chunk.content AS content,
       score,
       chunk.id AS source_id,
       CASE
         WHEN r IS NOT NULL THEN 'Rider ' + r.id + ', effective ' + toString(r.effective_from) + ' (current version)'
         ELSE 'Non-rider document'
       END AS explanation
ORDER BY score DESC
LIMIT $top_k;
```

The `top_k * 5` over-fetch is deliberate: vector top-k might be dominated by superseded chunks, so we cast a wider net and filter.

### 3. `src/retrievers/graph_supersession.py`

Loads the Cypher file at import time, wraps `HybridCypherRetriever` OR `VectorCypherRetriever` (choose `VectorCypherRetriever` for this retriever — it's pure vector + Cypher, no fulltext needed, and it's simpler to explain).

```python
from neo4j_graphrag.retrievers import VectorCypherRetriever

class SupersessionRetriever:
    name = "graph_supersession"
    cypher_source = "src/retrievers/cypher/supersession.cypher"

    def __init__(self, driver, embedder):
        self._cypher = Path(self.cypher_source).read_text()
        self._retriever = VectorCypherRetriever(
            driver=driver,
            index_name=VECTOR_INDEX_NAME,
            retrieval_query=self._cypher,
            embedder=embedder,
        )

    def retrieve(self, query: str, top_k: int = 5, **_) -> list[RetrievedChunk]:
        res = self._retriever.search(query_text=query, top_k=top_k)
        return [RetrievedChunk(**self._row_to_dict(r)) for r in res.items]
```

### 4. `src/retrievers/cypher/jurisdiction.cypher`

```cypher
// Bound: $query_vec, $top_k, $jurisdiction
CALL db.index.vector.queryNodes($index_name, $top_k * 5, $query_vec)
YIELD node AS chunk, score
MATCH (d:Document)-[:HAS_CHUNK]->(chunk)
OPTIONAL MATCH (d)-[:DESCRIBES]->(r:Rider)-[:APPLIES_IN]->(j:Jurisdiction)
WHERE j.code = $jurisdiction OR j.code = 'US' OR r IS NULL
RETURN chunk.content AS content,
       score,
       chunk.id AS source_id,
       CASE
         WHEN r IS NOT NULL THEN 'Rider ' + r.id + ' — applies in ' + j.code
         ELSE 'Non-jurisdiction document'
       END AS explanation
ORDER BY score DESC
LIMIT $top_k;
```

### 5. `src/retrievers/graph_jurisdiction.py`

Same wrapping pattern. Accepts `jurisdiction="WI"` etc. as a kwarg passed through to `query_params`.

### 6. `src/retrievers/cypher/temporal.cypher`

```cypher
// Bound: $query_vec, $top_k, $as_of_date (date)
CALL db.index.vector.queryNodes($index_name, $top_k * 5, $query_vec)
YIELD node AS chunk, score
MATCH (d:Document)-[:HAS_CHUNK]->(chunk)
WHERE d.effective_from <= date($as_of_date)
  AND (d.effective_until IS NULL OR d.effective_until > date($as_of_date))
RETURN chunk.content AS content,
       score,
       chunk.id AS source_id,
       'Document ' + d.id + ' effective ' + toString(d.effective_from) +
         coalesce(' until ' + toString(d.effective_until), ' (current)') AS explanation
ORDER BY score DESC
LIMIT $top_k;
```

### 7. `src/retrievers/graph_temporal.py`

Same wrapping pattern. Accepts `as_of_date="2023-03-15"`.

## Side-by-side driver

`src/retrievers/compare.py` — a small helper the Streamlit UI will call:

```python
def run_all(query: str, *, as_of_date: str | None = None, jurisdiction: str | None = None) -> dict[str, list[RetrievedChunk]]:
    ...
```

Returns a dict keyed by retriever name. Used in demos where you want to run 4 retrievers at once and compare.

## Hard rules

- Cypher lives in `.cypher` files, not in Python string literals. The UI will `Path(...).read_text()` and display it.
- Every retriever returns `RetrievedChunk` — same shape. UI is retriever-agnostic.
- Parameters are passed as `query_params={"jurisdiction": "WI"}` to the `VectorCypherRetriever.search()` call — verify the exact kwarg name in the installed `neo4j-graphrag` version before finalizing.
- Do NOT add re-ranking, cross-encoders, or query rewriting in this phase. The point is that the graph does the heavy lifting.

## Verify before moving on

`python -c "from src.retrievers.compare import run_all; import json; print(json.dumps({k: [c.model_dump() for c in v] for k, v in run_all('what is the current surrender charge for ThriveFlex?').items()}, indent=2, default=str))"`

You should see the vector baseline returning some chunks from the superseded `R-315`, while the supersession retriever returns only `R-401` chunks. That contrast is the demo.
