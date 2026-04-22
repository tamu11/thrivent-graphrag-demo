# Graph vs tabular: why flattening structured data into embeddings throws away the signal

This document backs up the second teaching moment in [`demo-narrative.md`](./demo-narrative.md) and defines the optional Phase 6 mini-demo (`tabular_comparison/`). The claim is specific and falsifiable:

> **When your data has explicit relationships — `account_id`, `host_id`, `deployment_id`, `parent_ticket_id` — converting that data to natural-language text and embedding it discards the relationships as a retrieval signal. A graph preserves them.**

This is not an anti-embedding argument. Embeddings are excellent at finding semantically similar text. The argument is that **structured data already has a better-than-semantic signal available for free**, and the common RAG pattern of "serialize rows to text → embed" actively destroys it.

## The two classic examples

### Salesforce CRM data

A typical Salesforce schema, simplified:

```
Account         Opportunity            Contact              User
──────          ──────────────         ──────               ────
id              id                     id                   id
name            account_id  ──────►    account_id           name
industry        owner_id    ──────►    title                role
parent_id       stage                  email
created_at      close_date
                amount
                renewal_of_id ──► Opportunity
```

An AE asks: *"Which accounts in healthcare closed-won last quarter with a renewal opportunity opening in the next 90 days, where the account owner changed since the original deal?"*

This is a five-hop query:
1. `Account.industry = 'healthcare'`
2. `Opportunity.stage = 'closed-won' AND close_date IN last_quarter`
3. Group by `account_id`
4. `Opportunity.renewal_of_id IN (results of 2)` and `close_date IN next 90 days`
5. Compare `Opportunity.owner_id` across time

**The flattened-embedding approach** (how most RAG-over-CRM demos work today):

```python
# Serialize each opportunity to a natural-language string
for opp in opportunities:
    text = (
        f"Opportunity '{opp.name}' for account '{opp.account.name}' "
        f"in the {opp.account.industry} industry, owned by {opp.owner.name}, "
        f"closed {opp.stage} on {opp.close_date} for ${opp.amount:,}. "
    )
    embedding = titan.embed(text)
    vector_db.upsert(opp.id, embedding, metadata=opp.to_dict())
```

Now a user asks the question above. The RAG system:
- Embeds the query string.
- Returns opportunities whose serialized text is cosine-similar.
- Passes them to the LLM, which attempts to reason about renewal timing and owner changes from prose.

Failure modes, in order of severity:

1. **The temporal filter ("next 90 days") doesn't exist in the embedding space.** The embedding encodes "opportunity closed 2024-10-15" as a string. It doesn't let you range-query dates. Top-k retrieval may miss the 90-day window entirely if the most cosine-similar opportunities are from 2022.
2. **The "renewal_of" relationship is a foreign key, not text.** Unless you explicitly serialize "this is a renewal of opportunity XYZ-123" into every row, the link isn't in the embedding. And even if you do serialize it, cosine search can't follow it.
3. **The "owner changed" signal requires comparing two opportunities.** Embeddings retrieve one opportunity at a time. There's no way to express "show me the row where this field differs from the same field on a related row."
4. **The LLM hallucinates plausibly.** Given a handful of retrieved opportunities, Claude will produce a confident, well-formatted answer. Some of it will be correct by accident. You will not know which.

**The graph approach**: `tabular_comparison/salesforce_as_graph.py` loads the same 20 rows into Neo4j:

```cypher
(:Account {industry})-[:OWNS_OPPORTUNITY]->(:Opportunity {stage, close_date, amount})
(:Opportunity)-[:RENEWAL_OF]->(:Opportunity)
(:User)-[:OWNS]->(:Opportunity)
```

Then the five-hop question is a single Cypher query:

```cypher
MATCH (a:Account {industry: 'healthcare'})-[:OWNS_OPPORTUNITY]->(orig:Opportunity)
WHERE orig.stage = 'closed-won'
  AND orig.close_date >= date('2024-10-01') AND orig.close_date < date('2025-01-01')
MATCH (renewal:Opportunity)-[:RENEWAL_OF]->(orig)
WHERE renewal.close_date >= date() AND renewal.close_date < date() + duration('P90D')
MATCH (orig_owner:User)-[:OWNS]->(orig)
MATCH (new_owner:User)-[:OWNS]->(renewal)
WHERE orig_owner <> new_owner
RETURN a.name, orig.id AS original, renewal.id AS renewal,
       orig_owner.name AS was_owner, new_owner.name AS now_owner
```

Deterministic. Auditable. No LLM required — though you might still want one to narrate the results to the AE. The LLM becomes a presentation layer over an exact answer, not a reasoning engine trying to fake one from fuzzy snippets.

The mini-demo in `tabular_comparison/` runs both paths on the same 20 rows and shows the output side by side. The vector-RAG path returns "relevant-looking" opportunities that often fail one or more of the filter criteria. The graph path returns the exact set or an empty set.

### Datadog telemetry data

A typical observability schema:

```
Service         Host              Deployment          Incident
───────         ────              ──────────          ────────
name            hostname          id                  id
version         ip                service_name  ──►   service_name ──►
team            datacenter        deployed_at         started_at
owner_email     cluster           git_sha             severity
                                  version             alert_ids
```

An on-call engineer asks: *"The checkout service just paged. Which other services share a host with it in production, and which of those had a deployment in the last 30 minutes?"*

This is three hops:
1. Find hosts running `checkout` in `prod`.
2. Find all other services running on those hosts.
3. Intersect with deployments in the last 30 minutes.

**Flattened-embedding approach**: Serialize deployment events to strings ("Service checkout v4.2.1 deployed at 2024-11-14 13:45 to host prod-web-042, git SHA abc123..."), embed, top-k search on "services sharing hosts with checkout."

This fails because:

1. **"Sharing a host" is not a semantic property.** Two services on the same host have no textual similarity unless their names or owners happen to match. `checkout` and `billing` sharing `prod-web-042` is indistinguishable to cosine similarity from `checkout` and `billing` being on different continents.
2. **"Last 30 minutes" is a range query.** Embeddings don't range-query. You'd have to pre-filter by timestamp, which means you're already using the structured data — at which point the embedding is just decoration.
3. **The intersection of two sets is a join, not a similarity.** There is no embedding-space operation that means "and also."

**Graph approach**: Model the fleet as:

```cypher
(:Service)-[:DEPLOYED_ON {at: datetime}]->(:Host)
(:Host)-[:IN_ENVIRONMENT]->(:Environment {name: 'prod'})
(:Deployment)-[:OF_SERVICE]->(:Service)
(:Deployment)-[:TARGETED_HOST]->(:Host)
```

The question becomes:

```cypher
MATCH (checkout:Service {name: 'checkout'})-[:DEPLOYED_ON]->(h:Host)
      -[:IN_ENVIRONMENT]->(:Environment {name: 'prod'})
MATCH (neighbor:Service)-[:DEPLOYED_ON]->(h)
WHERE neighbor <> checkout
MATCH (d:Deployment)-[:OF_SERVICE]->(neighbor)
WHERE d.at > datetime() - duration('PT30M')
RETURN DISTINCT neighbor.name AS service,
                collect(DISTINCT h.hostname) AS shared_hosts,
                max(d.at) AS most_recent_deploy
ORDER BY most_recent_deploy DESC
```

At 2 AM with an incident open, that Cypher is the difference between "we fixed it in 5 minutes" and "we fixed it in an hour by guessing."

## When is flattening-to-embeddings the right call anyway?

To be fair to the vector-RAG pattern: it shines when the structured data is thin and the meaning is in free-text fields.

| Field | Flattening-to-embeddings is good | Graph modeling is better |
|---|---|---|
| `description`, `body`, `comments`, `notes` | ✅ the meaning is in the prose | — |
| `title`, `subject`, `summary` | ✅ short semantic snippets | — |
| Foreign keys (`account_id`, `host_id`, `parent_id`) | ❌ becomes unqueryable | ✅ edges |
| Timestamps with range semantics | ❌ ranges don't embed | ✅ node/edge properties |
| Categorical enums (`stage`, `severity`, `region`) | ❌ exact matching as semantic similarity is lossy | ✅ property filters |
| Numeric thresholds (`amount > $100k`) | ❌ embeddings don't range-compare numbers | ✅ property filters |

The useful question is never *"graph OR vector?"* It's *"which fields go where?"* The answer is almost always:

- **Prose fields → embed them as chunks attached to nodes.** This is exactly what the policy-document side of this demo does.
- **Structured fields → model as properties or edges.** This is what the graph side does.
- **Retrieval combines both.** `VectorCypherRetriever` is literally this — vector similarity on chunk text, then Cypher filtering on graph structure.

The demo's policy-documents story and the Salesforce/Datadog story are the same story at different scales:

- Insurance riders have prose ("the surrender charge schedule is…") AND structure (`SUPERSEDES`, `APPLIES_IN`).
- Salesforce opportunities have prose (free-text `description`) AND structure (`account_id`, `renewal_of_id`).
- Datadog deployments have prose (commit messages, alert descriptions) AND structure (`service`, `host`, `timestamp`).

In every case, the mistake most current RAG implementations make is to flatten everything into prose and let semantic similarity carry the whole load.

## The Phase 6 mini-demo specification

`tabular_comparison/salesforce_as_rows.py`:

1. Define 20 fake `Opportunity` dicts with realistic fields including `account_id`, `renewal_of_id`, `owner_id`, dates, amounts, stages, and industries. Include at least:
   - 6 opportunities in healthcare
   - 3 closed-won in Q4 2024
   - 2 of those with renewals opening in the next 90 days
   - 1 of those where the owner changed
2. Serialize each to a natural-language string. Embed with Titan v2. Store in a Neo4j vector index `salesforce_rows` (separate from the policy-documents index).
3. At query time: embed the question, top-10 cosine search, pass to Claude Sonnet 4.6 with the instruction to identify the opportunity matching all criteria.
4. Show the result. Typically: a confident answer that's wrong in at least one dimension.

`tabular_comparison/salesforce_as_graph.py`:

1. Load the same 20 dicts as nodes and edges (`Account`, `Opportunity`, `User`, relationships as described above).
2. At query time: run the five-hop Cypher above.
3. Return results as structured data. If desired, pass them to Claude for narration, but the retrieval is exact.

In the Streamlit UI's CRM tab: render both results side by side, highlight the diff, and display the Cypher in an expander.

Optional — Datadog equivalent:

`tabular_comparison/datadog_as_rows.py` and `datadog_as_graph.py` — same pattern, different domain. 30 deployment events, 15 services, 10 hosts. The "services sharing a host with checkout" question. Include if time permits; Salesforce alone is a sufficient teaching example and resonates more with a commercial audience than an SRE audience.

## The one-sentence version

> **Embeddings turn text into geometry so you can ask geometric questions. If your data already has graph structure, keep the graph — embedding it away converts a precise answer into a fuzzy guess.**
