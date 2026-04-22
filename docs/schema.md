# Graph schema

The schema is small — six node labels, six relationship types — because the audience must be able to hold it in their head after one slide.

## Node labels

| Label | Primary key | Key properties |
|---|---|---|
| `Document` | `id` | `title`, `doc_type`, `effective_from` (date), `effective_until` (date \| null) |
| `Chunk` | `id` | `content` (text), `document_id`, `position` (int), `embedding` (list[float], 1024 dim) |
| `Product` | `id` | `name`, `category` (e.g., "annuity", "term-life") |
| `Rider` | `id` | `name`, `product_id`, `effective_from` (date), `effective_until` (date \| null), `supersedes_id` (str \| null — denormalized for convenience, authoritative edge is `SUPERSEDES`) |
| `Regulation` | `id` | `name`, `citation` (e.g., "NAIC Model 275 § 4.A"), `effective_from` (date) |
| `Jurisdiction` | `code` | `name` — codes are ISO-style: `WI`, `MN`, `US`, etc. |

## Relationship types

| Edge | From → To | Purpose |
|---|---|---|
| `HAS_CHUNK` | `Document` → `Chunk` | Structural ownership of chunked content. Carries `position` (int) so chunks can be reassembled in order. |
| `DESCRIBES` | `Document` → `Rider \| Regulation \| Product` | Which entity a document is authoritative documentation for. |
| `BELONGS_TO` | `Rider` → `Product` | Every rider attaches to exactly one product. |
| `SUPERSEDES` | `Rider` (newer) → `Rider` (older) | Directional. Newer rider explicitly supersedes older one. Absence of an incoming `SUPERSEDES` edge means the rider is current. |
| `APPLIES_IN` | `Rider` → `Jurisdiction` | Many-to-many. A rider can apply in multiple jurisdictions. Jurisdiction code `US` is the shorthand for "nationwide." |
| `REFERENCES` | `Document` → `Regulation` | A document cites a regulation. Used by the jurisdiction retriever to trace chains of applicability. |

## Why these edges and not an auto-extracted ontology

The entire demo rests on three question types that vector search cannot answer:

1. **Supersession** — "What is the *current* surrender charge for ThriveFlex?"
   Resolved by: `WHERE NOT EXISTS { (newer:Rider)-[:SUPERSEDES]->(r) }` on the rider attached to the document that owns the candidate chunk.

2. **Jurisdiction** — "Does rider R-401 apply in Minnesota?"
   Resolved by: `MATCH (r)-[:APPLIES_IN]->(j:Jurisdiction) WHERE j.code IN ['MN', 'US']`.

3. **As-of temporal** — "What rule was in effect on March 15, 2023?"
   Resolved by: `WHERE d.effective_from <= date($as_of) AND (d.effective_until IS NULL OR d.effective_until > date($as_of))`.

An LLM-extracted graph would, at best, recover these edges probabilistically. At worst, it hallucinates `SUPERSEDES` relationships that don't exist, and the demo's authoritative claim evaporates. The value proposition **is** authored edges.

## Required data shape in the corpus (for `/03-schema-ingestion`)

For the demo to make its three points, the hand-authored corpus MUST contain:

### Supersession chain

```
Rider R-315 (effective 2020-01-01, surrender charge schedule A)
   ↑ SUPERSEDES
Rider R-401 (effective 2024-06-01, surrender charge schedule B)
```

Both riders attached to the same `Product` (e.g., `ThriveFlex`). Documents describing each rider contain chunks with *semantically similar* language about surrender charges but *materially different* schedules. A naive vector search on "What is the surrender charge for ThriveFlex?" will return chunks from both riders, interleaved. Only the supersession retriever consistently returns R-401 chunks only.

### Jurisdictional variation

```
Rider R-210 --APPLIES_IN--> Jurisdiction {code: 'WI'}
Rider R-220 --APPLIES_IN--> Jurisdiction {code: 'MN'}
Rider R-300 --APPLIES_IN--> Jurisdiction {code: 'US'}   // nationwide
Regulation REG-A --APPLIES_IN--> Jurisdiction {code: 'US'}
```

A question like "Does the enhanced death benefit apply in MN?" pulls chunks from all three riders on vector similarity alone — even though only `R-220` and `R-300` should qualify. The jurisdiction retriever filters correctly.

### Temporal amendment

```
Regulation REG-275 v1
   effective_from: 2020-01-01
   effective_until: 2023-06-30

Regulation REG-275 v2
   effective_from: 2023-07-01
   effective_until: null
```

Modeled as **two `Regulation` nodes** with the same `citation` but different `id` and different date windows, plus a `SUPERSEDES` edge between them (riders carry supersession, so do regulations). A question "What was NAIC 275 § 4.A on March 15, 2023?" must return v1 chunks, not v2.

## Constraints (enforced by `src/ingestion/cypher/schema.cypher`)

Uniqueness constraints on all primary keys. No existence or property-type constraints — Neo4j 5.x Community supports them but the demo gains nothing from enforcing "effective_from must be a date" at the DB level; Pydantic validates at the Python boundary.

## Indexes

| Index name | Type | On | Used by |
|---|---|---|---|
| `chunk_embeddings` | VECTOR (1024, cosine) | `Chunk.embedding` | All retrievers |
| `chunk_fulltext` | FULLTEXT | `Chunk.content` | Reserved for `HybridCypherRetriever` if added later; not used by `VectorCypherRetriever` |

## Schema diagram (ASCII)

```
         ┌────────────┐
         │ Jurisdiction│◄─────APPLIES_IN─────┐
         │ code, name  │                      │
         └────────────┘                      │
                                              │
  ┌──────────┐    BELONGS_TO     ┌──────────┐
  │ Product  │◄──────────────────│  Rider   │
  │  id,     │                   │  id,     │
  │  name    │                   │  eff_…   │◄───┐
  └──────────┘                   └──────────┘    │
        ▲                             ▲          │ SUPERSEDES
        │                             │          │ (self)
        │ DESCRIBES                   │ DESCRIBES│
        │                             │          │
        │         ┌──────────┐        │          │
        │         │ Document │────────┘          │
        └────────►│  id,     │                   │
                  │  eff_…   │───────────────────┘
                  └─────┬────┘      (describes / REFERENCES)
                        │
                   HAS_CHUNK
                        ▼
                  ┌──────────┐
                  │  Chunk   │
                  │  content,│
                  │  embedding│◄──── vector index
                  └──────────┘
```
