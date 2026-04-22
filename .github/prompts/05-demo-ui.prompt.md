---
description: "Phase 5 — Build the Streamlit demo harness. Retriever picker, streaming answer, visible Cypher."
mode: "agent"
---

# /05-demo-ui

You are implementing Phase 5 of `PLAN.md`. This file is what the audience watches. Optimize every pixel for legibility over an HDMI cable.

## What to produce

### `src/ui/app.py`

One file. Single-page Streamlit app. Launch with `streamlit run src/ui/app.py`.

### Layout spec

```
┌─ sidebar ────────────────────────┐   ┌─ main ──────────────────────────────────┐
│  📘 Demo questions (presets)      │   │  Title: Thrivent Graph-RAG demo          │
│  • What is the current surrender │   │  Retriever: [dropdown ▾]                 │
│    charge for ThriveFlex?        │   │  Query: [textbox              ]          │
│  • Does R-401 apply in MN?       │   │  As-of date: [2024-01-01]  Jurisdiction: │
│  • What was the rule on          │   │    [WI ▾]  (disabled unless applicable)  │
│    March 15, 2023?               │   │  [  Run  ]                                │
│  • (CRM mini-demo tab)           │   │                                          │
│                                  │   │  ── Retrieved chunks ─────────────────── │
│                                  │   │  ┌──────────────────────────────────┐   │
│                                  │   │  │ score │ source_id │ explanation  │   │
│                                  │   │  │ 0.87  │ chunk_42  │ Rider R-401…│   │
│                                  │   │  │ …     │           │              │   │
│                                  │   │  └──────────────────────────────────┘   │
│                                  │   │                                          │
│                                  │   │  ── Generated answer ──────────────────  │
│                                  │   │  (streamed Claude Sonnet 4.5 response)   │
│                                  │   │                                          │
│                                  │   │  ▸ Cypher that ran (click to expand)     │
│                                  │   │     ┌─────────────────────────────────┐  │
│                                  │   │     │ // highlighted cypher block     │  │
│                                  │   │     └─────────────────────────────────┘  │
└──────────────────────────────────┘   └──────────────────────────────────────────┘
```

### Behavior

1. **Retriever dropdown** lists: `vector_baseline`, `graph_supersession`, `graph_jurisdiction`, `graph_temporal`, and a 5th option `all_four_side_by_side`.
2. **Conditional inputs**:
   - `as_of_date` (date picker) only enabled when retriever is `graph_temporal` or `all_four_side_by_side`.
   - `jurisdiction` (dropdown: `WI`, `MN`, `US`) only enabled when retriever is `graph_jurisdiction` or `all_four_side_by_side`.
3. **Sidebar presets**: clicking a preset populates the query textbox AND pre-selects the retriever that showcases the answer best. Presets come from `docs/demo-narrative.md`.
4. **Run button**:
   - Retrieves top-5 chunks.
   - Displays chunks in a `st.dataframe` with columns: `score` (formatted to 3 decimals), `source_id`, `explanation`, `content preview` (first 120 chars).
   - Assembles a prompt: `"Answer the question using only the provided context. If the context does not contain the answer, say so. Context:\n\n{chunks joined}\n\nQuestion: {query}"`.
   - Streams the answer from `BedrockLLM.stream(...)` using `st.write_stream`.
   - Shows the full Cypher from `retriever.cypher_source` in `st.expander("Cypher that ran", expanded=False)` with `st.code(..., language="cypher")`.
5. **Side-by-side mode** (retriever = `all_four_side_by_side`):
   - Four columns via `st.columns(4)`, each showing that retriever's chunks + generated answer in compressed form.
   - Useful for the climactic slide where all four answers appear simultaneously.
6. **Second tab — "CRM mini-demo"**:
   - Only if Phase 6 is complete. Otherwise a placeholder `st.info("Not yet implemented")`.

### Implementation notes for Copilot

- Cache the Neo4j driver and Bedrock clients using `@st.cache_resource`. Retrievers wrap these — also `@st.cache_resource`.
- Do NOT use `@st.cache_data` for retrieval calls. Every query must hit the DB live — the point is to demo the system, not a cache.
- Handle Bedrock throttling gracefully: wrap the stream in `try/except ClientError` and surface the error in `st.error` without crashing the app.
- Display vector scores to 3 decimal places. When the retriever is graph-filtered, note in a caption below the table: "Scores are cosine similarity before graph filtering; filtering may remove high-scoring but superseded / out-of-jurisdiction / out-of-date chunks."
- Title bar: include a small Neo4j + AWS logo row. Keep minimal — one row, small icons.

### What to test before calling it done

1. Run `streamlit run src/ui/app.py`.
2. Click each preset. Each produces retrieved chunks + a streamed answer + visible Cypher (except vector baseline which shows "No Cypher — pure vector search" in the expander).
3. Switch retriever; confirm conditional inputs enable/disable correctly.
4. `all_four_side_by_side` mode renders four columns without overflow.

## Non-goals

- No auth.
- No session persistence.
- No "chat" UI. Every query is stateless. The presenter controls the narrative.
