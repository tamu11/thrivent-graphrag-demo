# Demo narrative

This is the script. It assumes a ~20-minute slot plus Q&A, Streamlit up on a second monitor, and the Neo4j Browser already signed in at `http://localhost:7474` as a backup visualization.

The structure is deliberate: **two teaching moments, three live demos, one climactic side-by-side.** Each live demo maps to one preset button in the sidebar of the Streamlit app.

---

## Opening (2 min) — frame the question

> "Everyone knows what vector RAG is: chunk your documents, embed them, cosine-search at query time, stuff the top-k into a prompt. It works well for 'find me content that talks about X.' It fails predictably for questions like 'what is the *current* rule,' 'what applies in *this* jurisdiction,' and 'what was the rule *on this date*.' Those aren't semantic-similarity questions. They're graph traversal questions. Today I'm going to show you three of those failure modes on a small hand-crafted corpus, then I'll show you how the same pattern applies to your structured data in Salesforce or Datadog."

**Show**: a single slide with the three failure modes listed: supersession, jurisdiction, temporal.

**Do not show code yet.** Resist the urge.

---

## Teaching moment 1 (3 min) — the graph

Open Neo4j Browser side-by-side with Streamlit. Run:

```cypher
MATCH (n) RETURN n LIMIT 100
```

> "This is the entire demo corpus. Six node types: Document, Chunk, Product, Rider, Regulation, Jurisdiction. Six edge types, all of them hand-authored — no LLM invented these. A human — me — wrote the `MERGE` statements. Everything you're about to see depends on this being true, because the payoff of graph RAG is only as trustworthy as the edges."

Zoom into the supersession chain:

```cypher
MATCH p = (:Rider)-[:SUPERSEDES*]->(:Rider) RETURN p
```

> "Here is Rider R-401. It supersedes R-315, which was in force until June 2024. Both riders describe surrender-charge schedules, but the numbers are different. If you asked a vector-RAG system 'what's the surrender charge?', it would return chunks from *both* — because they're semantically near-identical — and the LLM would have to guess which one is current. It usually guesses wrong, and more importantly, it guesses silently."

---

## Demo 1 (4 min) — supersession

Switch to Streamlit. Click preset: **"What is the current surrender charge for ThriveFlex?"**

**Step 1.** Select retriever `vector_baseline`. Click Run.

> "Top three chunks. Look at the source IDs: two from R-315, one from R-401. Scores are all above 0.8. By pure cosine, R-315 is *more similar* to my question than R-401 — because R-315 has been around longer and its surface language happens to be a closer match. If I let Claude answer from these, it'll paraphrase R-315's 7% schedule, which is wrong."

Let the answer stream. It will almost certainly cite the wrong schedule. That's the point — don't hide it.

**Step 2.** Same query. Switch retriever to `graph_supersession`. Click Run.

> "Same embeddings, same Neo4j, same vector index. The only difference is the Cypher that runs *after* the vector search."

Open the Cypher expander. Read this line out loud:

```cypher
WHERE r IS NULL OR NOT EXISTS { (newer:Rider)-[:SUPERSEDES]->(r) }
```

> "That one clause is the entire difference. We over-fetch by 5x on vector similarity, then filter out any chunk whose rider has a newer version. What's left is current-version-only. The LLM now answers from R-401, correctly."

**The teaching moment**: the vector search wasn't *wrong* — it found relevant content. It just couldn't distinguish "relevant" from "authoritative." The graph encodes authority.

---

## Demo 2 (3 min) — jurisdiction

Click preset: **"Does the enhanced death benefit apply in Minnesota?"**

**Step 1.** Retriever `vector_baseline`. Run. Show that chunks from WI-only, MN-only, and nationwide riders all come back interleaved.

> "Vector search doesn't know that 'enhanced death benefit' means something different depending on which state's form the rider is filed under. Every state's rider talks about enhanced death benefits. All semantically similar. None of them filtered."

**Step 2.** Switch to `graph_jurisdiction`. Set jurisdiction dropdown to `MN`. Run.

Open the Cypher expander:

```cypher
OPTIONAL MATCH (d)-[:DESCRIBES]->(r:Rider)-[:APPLIES_IN]->(j:Jurisdiction)
WHERE j.code = $jurisdiction OR j.code = 'US' OR r IS NULL
```

> "Two states of the world: the rider explicitly applies in Minnesota, or the rider is nationwide (`US`). Anything filed only in Wisconsin is dropped before it ever reaches the LLM. The answer is factual, not a best-guess paraphrase."

---

## Demo 3 (3 min) — temporal / as-of-date

Click preset: **"What was NAIC 275 § 4.A on March 15, 2023?"**

**Step 1.** Retriever `vector_baseline`. Run.

> "Both versions of the regulation are in the index. Both match. The LLM will likely cite the current one — because it's more recent, it has more context around it, and it ranks slightly higher. But we asked what the rule was *in March 2023*, before the July 2023 amendment. The current version is the wrong answer to this question."

**Step 2.** Switch to `graph_temporal`. Set as-of-date to `2023-03-15`. Run.

Open the Cypher expander:

```cypher
WHERE d.effective_from <= date($as_of_date)
  AND (d.effective_until IS NULL OR d.effective_until > date($as_of_date))
```

> "We asked for the rule on March 15, 2023. Only documents in force that day come back. Version 1 of REG-275 shows up; version 2 doesn't — it wasn't effective yet."

**The teaching moment**: this is the one regulated-industry auditors will fixate on. "What did the policy say at the moment of the event?" A vector index of all versions over all time has no answer to that. A graph with `effective_from` / `effective_until` does.

---

## Side-by-side climax (3 min) — the money shot

Switch retriever to `all_four_side_by_side`. Run each preset in turn. Four columns fill the screen simultaneously — vector, supersession, jurisdiction, temporal — with different chunks, different scores, different answers.

> "One corpus. One vector index. One embedding model. One LLM. The only thing that changes is ~10 lines of Cypher per failure mode. That's graph RAG — not a different model, not a different database, not a different paradigm. Just: use your schema."

Leave this on screen while you transition.

---

## Teaching moment 2 (2 min) — beyond policy documents

> "Everything I just showed you used unstructured text — policy PDFs chunked into paragraphs. But the *pattern* — 'vector search finds things that look similar, graph traversal finds things that *are* related' — applies everywhere you have structured enterprise data."

**Show**: a split-screen or switch to the CRM mini-demo tab.

> "Salesforce. Every row of your opportunities table has relationships baked in: `account_id`, `owner_id`, `parent_opportunity_id`, `renewal_contract_id`. Today's common pattern is to flatten those rows into text, embed them, and pretend they're documents. That works for 'find me opportunities that mention cybersecurity.' It catastrophically fails for 'which accounts closed-won last quarter have a renewal due in 90 days whose AE changed.' That's four joins. It's trivially a Cypher query. It's effectively impossible via embedding search — because the relationships aren't in the text."

**Point to**: `docs/graph-vs-tabular.md` for the written version. Run the mini-demo if Phase 6 is complete.

> "Same story for Datadog. Events, services, hosts, deployments — those have structure. A vector index of log lines will find you 'logs that look like an error.' A graph of `(Service)-[:DEPLOYED_ON]->(Host)-[:RUNS]->(Service)` answers 'which services share a host with the one that just paged me.' Different question. Different tool."

---

## Close (1 min)

> "Two things to take away. First: vector RAG is a great default, and you should keep it — but it is **not** the answer to every retrieval question, and it silently gives bad answers to the questions it can't handle. Second: if you already have structured data — policy metadata, CRM relationships, service topology — flattening it into embeddings throws away the most valuable signal you have. Model it as a graph. Use Cypher. The code is ten lines and the audit trail is the code itself."

Done. Q&A.

---

## Preset buttons in the Streamlit sidebar

Wire these up in `src/ui/app.py`. Clicking a preset populates the query box AND pre-selects the best retriever to start the story with (always the baseline — you *want* the vector baseline to fail in front of the audience, then switch to the graph retriever for the save).

| Label | Query text | Default retriever | Default filters |
|---|---|---|---|
| 📌 Supersession: current charge | "What is the current surrender charge for ThriveFlex?" | `vector_baseline` | — |
| 📌 Supersession: which version is live | "Which version of rider R-315 is currently in force?" | `vector_baseline` | — |
| 📌 Jurisdiction: MN applicability | "Does the enhanced death benefit apply in Minnesota?" | `vector_baseline` | jurisdiction=MN (for the graph arm) |
| 📌 Jurisdiction: WI-only feature | "Is the premium-waiver rider available to Wisconsin policyholders?" | `vector_baseline` | jurisdiction=WI |
| 📌 Temporal: as of March 2023 | "What was NAIC 275 § 4.A on March 15, 2023?" | `vector_baseline` | as_of=2023-03-15 |
| 📌 Temporal: as of today | "What is NAIC 275 § 4.A today?" | `vector_baseline` | as_of=today |
| 📌 Side-by-side showdown | "What is the current surrender charge for ThriveFlex?" | `all_four_side_by_side` | as_of=today, jurisdiction=US |

---

## Rehearsal checklist

- [ ] Time the full run end-to-end. Target: 18 minutes of talking, 2 minutes of buffer.
- [ ] Run every preset once against live Bedrock. Note latencies — if any query takes >10 seconds, either warm the cache or prepare a "while this runs..." transition line.
- [ ] Have `docker compose ps` in a terminal tab in case Neo4j is slow and you need to prove it's up.
- [ ] Screenshot every Cypher expander output for a fallback PDF. If Bedrock is throttled mid-demo, you can still show the Cypher.
- [ ] Pre-open Neo4j Browser tabs for each supporting visualization (supersession chain, jurisdiction graph, temporal regulations).
- [ ] Practice saying "and the critical thing here is that a human wrote this edge" at least once per demo. That sentence is the whole pitch.

## Q&A prep — likely questions

**"Could you use an LLM to extract the graph automatically?"**
Yes, and frameworks like LightRAG and Microsoft GraphRAG do. For a regulatory/financial domain, the answer depends on whether you trust a model to correctly identify "Rider R-401 supersedes R-315" from prose — and whether you can tolerate the probabilistic nature of that extraction. For this demo, we deliberately chose the authored-edge path because it makes the authority of each answer auditable.

**"How does this scale to 10,000 documents?"**
The retrieval side scales fine — Neo4j's vector index handles millions of chunks, and the Cypher post-filters are O(top_k × expansion_factor). The ingestion side is where investment is needed: at 10k documents you'd want a hybrid approach — authoritative edges (supersession, jurisdiction) still curated, but topical cross-references (`REFERENCES`, `RELATES_TO`) proposed by an LLM and reviewed.

**"Why Neo4j and not {pgvector, Pinecone, OpenSearch}?"**
Those are great vector databases. None of them run Cypher. The demo *is* the Cypher. You could replicate the vector half in any of them, but you'd lose the graph half — which is the whole point.

**"What about Graphiti? It has bi-temporal edges natively."**
Good fit for the supersession/temporal pattern, and on the roadmap to evaluate as a phase-8 extension. It's extraction-first by default, which is the opposite of the premise of this demo. Fine for v2, wrong for v1.

**"What's the latency of a typical query?"**
End to end — query embedding + Cypher + LLM generation — typically 2-4 seconds on Sonnet 4.6 via `us.` inference profile. The graph traversal itself is a few milliseconds; the LLM dominates. If latency matters, switch to Haiku for non-complex answers.
