# Bedrock setup

This guide gets you from "I have an AWS account" to "`python -m src.test_bedrock` prints an embedding vector and a Claude response." Plan on ~30 minutes the first time.

## 0. Region choice

Pick **one** region and use it consistently. Recommended for this demo:

- **`us-east-1`** (N. Virginia) — broadest model availability, including Claude Sonnet 4.6 and Titan Embeddings v2.
- **`us-west-2`** (Oregon) — also fully supported.

Other regions may have Claude Sonnet 4.6 but require a geo or global cross-region inference profile. If you are in `eu-west-2` or similar, proceed but verify model availability in the Bedrock console first. GovCloud has separate quotas and a separate model-access flow — out of scope for this demo.

Set `AWS_REGION` in your `.env` to your chosen region. Do not mix regions across LLM and embeddings calls.

## 1. Enable Bedrock model access

Bedrock foundation models are opt-in per account per region. As of Feb 2026, many models auto-enable by default, but **Anthropic models still require accepting the Anthropic First-Time Use (FTU) form**.

1. Open the AWS console → Amazon Bedrock → your chosen region.
2. Left nav → **Model access** (under "Bedrock configurations").
3. Click **Modify model access** (or **Manage model access** on older UI).
4. Request access for these models — check the box next to each:
   - **Anthropic → Claude Sonnet 4.6** (primary)
   - **Anthropic → Claude Sonnet 4.5** (fallback, optional)
   - **Amazon → Titan Text Embeddings V2**
5. For Anthropic models, a "Submit use case details" dialog appears (the FTU form). Fill in honestly. Approval for Claude models is typically immediate for individual developers; enterprise accounts with Service Control Policies may need internal approval first.
6. Wait for the status to flip from "In progress" to **"Access granted."** Refresh after a minute or two.

**Verify from the CLI**:

```bash
aws bedrock list-foundation-models \
  --region us-east-1 \
  --query "modelSummaries[?contains(modelId, 'sonnet-4-6') || contains(modelId, 'titan-embed-text-v2')].[modelId, modelLifecycle.status]" \
  --output table
```

You should see both listed with status `ACTIVE`. If you see `LEGACY`, that model is still usable but being sunset — acceptable for a fallback.

## 2. Inference profiles — the critical gotcha

**This is the single most common setup failure.** Starting with Sonnet 4.5, Anthropic models on Bedrock cannot be invoked with the bare model ID on on-demand throughput. You must use a **cross-region inference profile**, which is a prefixed version of the model ID:

| Profile type | Prefix | Example | When to use |
|---|---|---|---|
| Global | `global.` | `global.anthropic.claude-sonnet-4-6-v1` | No data-residency constraint; ~10% cheaper; best availability. Requests may be served by any supported AWS region worldwide. |
| Geographic (US) | `us.` | `us.anthropic.claude-sonnet-4-6-v1:0` | US data residency; routed across US regions. |
| Geographic (EU) | `eu.` | `eu.anthropic.claude-sonnet-4-6-v1:0` | EU data residency. |
| Regional | none | `anthropic.claude-sonnet-4-6` | Only works with provisioned throughput (commitment required). Not what you want for a demo. |

**For a Thrivent demo, `us.` is the right choice** — it keeps inference within US regions without requiring a commitment.

**List the inference profiles available in your account**:

```bash
aws bedrock list-inference-profiles --region us-east-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'sonnet-4-6')].[inferenceProfileId, status]" \
  --output table
```

Copy the exact `inferenceProfileId` from that output into `src/config.py` as `BEDROCK_LLM_MODEL_ID`. Do not type it by hand — IDs include a version suffix that may update over time.

**Titan Embeddings v2 does NOT need an inference profile.** Use `amazon.titan-embed-text-v2:0` directly.

## 3. IAM permissions

Whether you're using an IAM user, SSO role, or EC2 instance role, you need these actions. Attach a policy with:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockInvoke",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:Converse",
        "bedrock:ConverseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-sonnet-4-6*",
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-sonnet-4-5-20250929-v1:0",
        "arn:aws:bedrock:*::foundation-model/amazon.titan-embed-text-v2:0",
        "arn:aws:bedrock:*:*:inference-profile/us.anthropic.claude-sonnet-4-6*",
        "arn:aws:bedrock:*:*:inference-profile/us.anthropic.claude-sonnet-4-5-20250929-v1:0"
      ]
    },
    {
      "Sid": "BedrockListAndDescribe",
      "Effect": "Allow",
      "Action": [
        "bedrock:ListFoundationModels",
        "bedrock:ListInferenceProfiles",
        "bedrock:GetFoundationModel",
        "bedrock:GetInferenceProfile"
      ],
      "Resource": "*"
    }
  ]
}
```

If your org enforces Service Control Policies (SCPs) that restrict Bedrock, request an exception citing the demo scope.

## 4. Credentials

Use one of these, in order of preference:

1. **AWS SSO / IAM Identity Center**: `aws configure sso`, then `export AWS_PROFILE=your-profile-name`.
2. **Named profile with temporary credentials** from your identity provider.
3. **Long-lived access keys** in `~/.aws/credentials`. Discouraged — do not commit.

The code uses `boto3.client("bedrock-runtime", region_name=AWS_REGION)` with no explicit credentials — `boto3` walks the default credential chain. `.env` supplies `AWS_REGION` and optionally `AWS_PROFILE`. **Do not hardcode keys in any Python file.**

Verify:

```bash
aws sts get-caller-identity
# should print your account ID and role/user ARN
```

## 5. Smoke test

The smoke test in `src/smoke_test.py` (Phase 1) makes one call to each service. Expected output:

```
✓ Neo4j reachable at bolt://localhost:7687
✓ APOC loaded, version 5.25.1
✓ Bedrock reachable
  LLM:        us.anthropic.claude-sonnet-4-6-v1:0 → "bedrock ok"
  Embedding:  amazon.titan-embed-text-v2:0 → vector[1024], first3=[0.012, -0.046, 0.078]
```

## 6. Likely failures and how to diagnose

| Error | Cause | Fix |
|---|---|---|
| `AccessDeniedException: You don't have access to the model with the specified model ID` | Model access not granted in this region. | Step 1. Verify status is "Access granted" in Bedrock console. |
| `ValidationException: Invocation of model ID anthropic.claude-sonnet-4-6 with on-demand throughput isn't supported` | You used the bare model ID, not an inference profile. | Step 2. Use `us.anthropic...` prefix. |
| `ResourceNotFoundException: Could not resolve the foundation model` | Typo in model ID, or model not available in this region. | Run the `list-foundation-models` query from Step 1. Copy-paste the ID. |
| `UnrecognizedClientException: The security token included in the request is invalid` | Credentials not loaded. | `aws sts get-caller-identity` — if it fails, your profile is not active. |
| Embedding vector length is 1536 instead of 1024 | You're hitting Titan G1 (v1), not v2. | Verify `BEDROCK_EMBEDDING_MODEL_ID = "amazon.titan-embed-text-v2:0"` (the `-v2:0` suffix is mandatory). |
| Embedding vector length is 512 or 256 | You passed `dimensions` explicitly to something other than 1024. | In `BedrockEmbeddings.embed_query`, set `"dimensions": 1024` in the JSON body. |
| `ThrottlingException` during ingestion | You're hitting the default 20 req/sec burst on Titan embeddings. | Add a small `time.sleep(0.05)` between calls during ingestion, or batch — but with 30–80 chunks the naive path should work fine. |

## 7. Cost ballpark (you will be asked)

- **Titan v2 embeddings**: $0.02 per 1M input tokens. 80 chunks × ~300 tokens = ~24k tokens = **well under a cent** for the one-time ingestion.
- **Claude Sonnet 4.6** (global cross-region profile): $3/M input tokens, $15/M output tokens (regional profiles are ~10% higher). A demo query with ~2k tokens of context and a 500-token answer = ~**$0.014 per query**. 50 queries in a demo session = ~$0.70.

Total demo cost, end to end: **under $2** including practice runs. Swap to Sonnet 4.5 fallback if you hit quota issues — pricing is similar.

## 8. Production considerations (flag if asked, don't build)

- Enable Bedrock invocation logging to S3 + CloudWatch for audit.
- Set CloudWatch alarms on `ModelInvocationLatency` and `ThrottledCount`.
- If this ever ships: consider Provisioned Throughput for predictable latency, which removes the inference-profile requirement.
