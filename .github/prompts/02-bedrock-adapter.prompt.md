---
description: "Phase 2 — Implement Bedrock LLM + embeddings adapters conforming to neo4j-graphrag-python interfaces."
mode: "agent"
---

# /02-bedrock-adapter

You are implementing Phase 2 of `PLAN.md`. The goal is two adapter classes that let `neo4j-graphrag-python` retrievers and pipelines use Amazon Bedrock as their model provider.

## Context

`neo4j-graphrag-python` ships `AnthropicLLM` that targets the Anthropic public API directly. It does NOT ship a first-class Bedrock class in v1.14. We build our own by subclassing `neo4j_graphrag.llm.LLMInterface` and `neo4j_graphrag.embeddings.Embedder`.

Read `docs/bedrock-setup.md` for account/IAM prerequisites and how to confirm the current Sonnet 4.5 model ID in the user's region. Do not hardcode a model ID that may have rotated — pull from `src/config.py`.

## What to produce

### 1. `src/llm/bedrock_llm.py`

```python
# Pseudocode — fill in real implementation
import boto3
from neo4j_graphrag.llm import LLMInterface, LLMResponse
from src.config import BEDROCK_LLM_MODEL_ID, AWS_REGION

class BedrockLLM(LLMInterface):
    def __init__(self, model_id: str = BEDROCK_LLM_MODEL_ID, region: str = AWS_REGION, **kwargs):
        super().__init__(model_name=model_id, model_params=kwargs)
        self._client = boto3.client("bedrock-runtime", region_name=region)
        # boto3 uses default credential chain — do NOT pass keys

    def invoke(self, input: str, message_history=None, system_instruction=None) -> LLMResponse:
        # Build messages list (convert message_history if provided)
        # Call self._client.converse(modelId=..., messages=..., system=[{"text": system_instruction}] if system_instruction else None)
        # Extract response text from resp["output"]["message"]["content"][0]["text"]
        # Return LLMResponse(content=text)
        ...

    async def ainvoke(self, input: str, message_history=None, system_instruction=None) -> LLMResponse:
        # Simplest path: run sync invoke in a thread via asyncio.to_thread
        ...
```

**Hard rules**:
- Use `converse`, NOT `invoke_model`. The `converse` API handles Anthropic's message format natively.
- Honor the `LLMInterface` contract exactly — check the installed version's base class at `neo4j_graphrag/llm/base.py` before finalizing signatures. If the signatures differ, match what's installed.
- Do not accept or store an `aws_access_key_id` parameter. Credentials come from the AWS SDK default chain only.
- Support streaming via a separate `stream(input) -> Iterator[str]` method using `converse_stream`. The Streamlit UI in Phase 5 will call this.

### 2. `src/embeddings/bedrock_embeddings.py`

```python
# Pseudocode
import json
import boto3
from neo4j_graphrag.embeddings import Embedder
from src.config import BEDROCK_EMBEDDING_MODEL_ID, AWS_REGION, EMBEDDING_DIM

class BedrockEmbeddings(Embedder):
    def __init__(self, model_id: str = BEDROCK_EMBEDDING_MODEL_ID, region: str = AWS_REGION):
        self._client = boto3.client("bedrock-runtime", region_name=region)
        self._model_id = model_id

    def embed_query(self, text: str) -> list[float]:
        body = json.dumps({"inputText": text, "dimensions": EMBEDDING_DIM, "normalize": True})
        resp = self._client.invoke_model(modelId=self._model_id, body=body, contentType="application/json")
        payload = json.loads(resp["body"].read())
        vec = payload["embedding"]
        assert len(vec) == EMBEDDING_DIM, f"Expected {EMBEDDING_DIM}, got {len(vec)}"
        return vec
```

**Hard rules**:
- Titan v2 takes `dimensions` and `normalize` in its body. `dimensions` must match `EMBEDDING_DIM = 1024`.
- The embeddings API uses `invoke_model`, NOT `converse`. (`converse` is chat-only.)
- `normalize=True` is recommended — lets us use cosine or dot-product interchangeably in Neo4j.
- Assert the returned vector length. Fail loud if it's wrong.

### 3. `src/test_bedrock.py`

A small executable script that:
- Instantiates `BedrockLLM`, calls `invoke("Say 'bedrock ok'.")`, prints the response.
- Instantiates `BedrockEmbeddings`, calls `embed_query("hello world")`, prints `len(vec)` and the first 5 components.

Expected output shape:
```
LLM: bedrock ok
Embeddings: len=1024, first5=[0.0123, -0.0456, ...]
```

## Non-goals for this phase

- No retrieval logic. No graph loading. No Streamlit.
- Do not add retry logic beyond `boto3`'s default config. Keep adapters thin.
- Do not add caching. Embeddings are computed once at ingestion and stored in Neo4j.

## Verify before moving on

`python -m src.test_bedrock` prints both lines above.
