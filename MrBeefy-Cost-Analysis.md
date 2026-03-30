# **💰 Mr. Beefy — Cost Analysis**
*Per-service breakdown, usage-tier estimates, and architectural cost decisions*

> **Note:** All prices are approximate based on us-east-1 rates as of early 2025. Verify current pricing at [aws.amazon.com/pricing](https://aws.amazon.com/pricing) before making budget decisions. Bedrock model pricing in particular evolves frequently.

---

# **1. Per-Service Cost Breakdown**

## **1.1 Amazon Bedrock — Claude 3.5 Haiku (Dominant Cost)**

Claude 3.5 Haiku is the primary cost driver. It is charged per token regardless of caching or streaming.

| Metric | Rate |
|---|---|
| Input tokens | ~$0.0008 / 1K tokens |
| Output tokens | ~$0.0032 / 1K tokens |

**Per chat request estimate:**

A typical exchange involves:
- ~300 tokens: system instruction block
- ~800 tokens: KB context retrieved by the agent
- ~100 tokens: user message
- ~400 tokens: agent response

| Component | Tokens | Cost |
|---|---|---|
| Input (prompt + context) | ~1,200 | ~$0.00096 |
| Output (response) | ~400 | ~$0.00128 |
| **Per request total** | | **~$0.0022** |

Richer KB content and longer conversations increase this. Complex multi-turn queries can reach $0.005–$0.01 per exchange.

---

## **1.2 Amazon Bedrock — Titan V2 Embeddings (KB Ingestion)**

Titan V2 is used only during KB ingestion, not during chat.

| Metric | Rate |
|---|---|
| Embedding tokens | ~$0.00002 / 1K tokens |

**Per ingestion run:**
- Current KB: ~267 chunks × ~1,500 chars each ≈ ~100,000 tokens
- Cost per ingestion: ~$0.002

Even running ingestion daily, this is **~$0.04/month** — essentially free.

---

## **1.3 AWS Lambda**

Billed on duration × memory allocation, plus a flat per-invocation fee.

| Metric | Rate |
|---|---|
| Compute | $0.0000166667 / GB-second |
| Invocations | $0.0000002 / request |

**Per request estimate (256MB, ~10s average duration):**
- 0.25 GB × 10s = 2.5 GB-seconds × $0.0000166667 = **~$0.00004/request**
- Plus invocation: $0.0000002

Lambda is **not** a meaningful cost at personal/demo scale.

---

## **1.4 Lambda Function URL**

Lambda Function URLs have no per-request charge beyond the Lambda invocation itself. The previous API Gateway ($1.00/million requests) has been removed from the architecture.

**Cost: $0** — absorbed into the Lambda invocation cost already captured in section 1.3.

---

## **1.5 Amazon CloudFront**

| Metric | Rate |
|---|---|
| HTTPS requests | $0.0085 / 10K requests |
| Data out to internet | $0.085 / GB (first 10TB) |
| S3 → CloudFront | Free (same region) |

Static assets are small (<2MB SPA) and cached aggressively. At low traffic volumes, CloudFront costs **<$0.10/month**.

---

## **1.6 Amazon S3**

| Bucket | Storage | Est. Cost |
|---|---|---|
| Frontend assets | <10 MB | <$0.01/month |
| Knowledge Base files | <5 MB | <$0.01/month |
| Terraform state | <1 MB | <$0.01/month |

S3 storage is negligible. The main S3 cost would come from GET requests during KB ingestion, which is also negligible at this scale.

---

## **1.7 Amazon Route53**

| Metric | Rate |
|---|---|
| Hosted zone | $0.50 / month |
| DNS queries | $0.40 / million |

Fixed cost: **$0.50/month** regardless of traffic.

---

## **1.8 ACM, DynamoDB (Terraform Locks), VPC**

- ACM certificates: **Free**
- DynamoDB (state locks): **<$0.01/month** (on-demand, effectively zero)
- No VPC — fully managed services only

---

# **2. Monthly Cost Estimates by Usage Tier**

| Tier | Chat Requests/Month | Bedrock | Lambda | CloudFront | Route53 | **Total** |
|---|---|---|---|---|---|---|
| Idle | 0 | $0.00 | $0.00 | $0.00 | $0.50 | **~$0.50** |
| Light | 100 | $0.22 | $0.004 | <$0.01 | $0.50 | **~$0.75** |
| Medium | 1,000 | $2.20 | $0.04 | $0.05 | $0.50 | **~$2.80** |
| Heavy | 10,000 | $22.00 | $0.40 | $0.30 | $0.50 | **~$23.00** |

**Bedrock is 90%+ of cost at any meaningful usage level.** Everything else is noise.

---

# **3. Dev Environment Cost**

The dev workspace adds a parallel set of AWS resources, but most carry no fixed monthly cost when idle.

| Resource | Added Cost |
|---|---|
| CloudFront distribution (dev) | $0 (no per-distribution fee) |
| ACM certificate (dev subdomain) | $0 |
| S3 buckets (dev) | <$0.01/month |
| Lambda + Function URL (dev) | $0 when idle, same rate when used |
| Bedrock | Same per-token rate as prod |
| Route53 | No additional charge (same hosted zone) |

**Dev incremental cost when idle: <$0.01/month**

When actively testing, dev costs accumulate at the same per-request rate as prod. A typical dev session of 50–100 test chats adds **$0.10–$0.25** to the monthly bill.

---

# **4. Streaming Responses — Implemented**

## **4.1 What Changed**

SSE streaming is fully implemented. The Lambda handler now pipes Bedrock chunks directly to the browser as they arrive, giving the typing effect seen in modern AI chat interfaces. Users see words appear progressively rather than waiting for the full response.

## **4.2 Architecture Change: API Gateway → Lambda Function URL**

Streaming required replacing API Gateway with a Lambda Function URL. API Gateway HTTP API buffers the complete Lambda response before forwarding it — true SSE streaming is impossible through it.

Lambda Function URL with `invoke_mode = RESPONSE_STREAM` enables chunked transfer directly from Lambda to CloudFront to browser with no buffering.

## **4.3 Cost Impact**

| Component | Before | After | Delta |
|---|---|---|---|
| Bedrock tokens | Same | Same | **$0** |
| Lambda duration | ~10s | ~10s (same wall time) | **~$0** |
| API Gateway | $1.00/million requests | **Removed** | **-$1.00/M** |
| Lambda Function URL | n/a | $0 additional | **$0** |
| CloudFront | Same bytes transferred | Same bytes, incremental delivery | **$0** |

Streaming saves the API Gateway per-request charge ($1.00/million) while adding zero new cost. At personal/portfolio scale this saving is negligible, but eliminating API Gateway simplifies the architecture and removes one operational surface.

---

# **5. Cost Decisions**

These are architectural decisions where cost was an explicit factor in the choice made.

---

## **5.1 Lambda Function URL Over API Gateway**

API Gateway HTTP API costs $1.00/million requests. Lambda Function URLs cost nothing beyond the Lambda invocation. At personal/portfolio scale the difference is ~$0.001/month — negligible. The decision to switch was driven primarily by the technical requirement for streaming, not cost. But the cost saving is real and the architecture is simpler.

**Decision:** Use Lambda Function URL. Remove API Gateway entirely.

---

## **5.2 Serverless-Only Architecture**

No EC2 instances, no containers, no NAT gateways, no VPC. All services (Lambda, Bedrock, S3, CloudFront) are fully managed serverless offerings with zero idle cost except Route53 ($0.50/month fixed).

**Decision:** Serverless-only. Cost is proportional to usage. Idle cost is $0.50/month.

---

## **5.3 S3 Vector Store Over OpenSearch**

OpenSearch Serverless (the other Bedrock KB vector store option) has a minimum cost of ~$700/month for two OCUs. S3 Vector Store has no fixed cost — it charges only for storage and vector operations, which at KB size are negligible.

**Decision:** S3 Vector Store. OpenSearch is cost-prohibitive for personal/portfolio use.

---

## **5.4 Claude 3.5 Haiku for Agent Reasoning**

Claude 3.5 Haiku was chosen because it offers strong reasoning quality for agent workflows at low cost. At ~$0.0008/1K input tokens and ~$0.004/1K output tokens, it is cost-effective for a portfolio-scale deployment.

**Decision:** Claude 3.5 Haiku. Strong quality at low cost; native Bedrock integration via cross-region inference profile.

---

## **5.5 Titan V2 for Embeddings**

Titan V2 is among the cheapest embedding models on Bedrock at $0.00002/1K tokens. The full KB ingestion costs ~$0.001 per run. There is no cost incentive to use a different model, and Titan V2 integrates natively with S3 Vector Store.

**Decision:** Titan V2. Native integration + negligible cost.

---

## **5.6 Single AWS Account with Terraform Workspaces**

Multi-account setups provide stronger isolation but add cross-account IAM complexity and potential inter-account data transfer costs. For a personal project, workspaces in a single account provide sufficient isolation (separate state, separate resource names) with zero overhead.

**Decision:** Single account + workspaces. Cost and complexity overhead of multi-account is not justified.

---

# **6. Cost Controls and Best Practices**

## **6.1 Current Controls**
- No per-user rate limiting — all requests hit Bedrock directly
- No request caching — every unique question hits Claude 3.5 Haiku
- No spend alerts configured

## **6.2 Recommended Controls**

| Control | Mechanism | Cost Impact |
|---|---|---|
| AWS Budget alert | Set at $10/month, alert at 80% | No cost, early warning |
| Lambda reserved concurrency | Cap concurrent Lambda invocations | Limits runaway usage |
| CloudWatch anomaly detection | Alert on unusual Lambda invocation spikes | No cost |

At personal/portfolio scale, the risk of unexpected cost is low — a viral moment hitting 10,000 chats in a month would cost ~$23, which is acceptable. Budgets and alerts are still good hygiene.

## **6.3 What Would Drive Costs Up**

- **Long conversations:** Each turn accumulates more input tokens (conversation history fed to agent). A 10-turn conversation could be 3–5× the per-request cost of a single-turn exchange.
- **Large KB:** More retrieved context per query = more input tokens per request. Current KB size keeps context lean.
- **High traffic:** Bedrock scales linearly. There are no volume discounts at this scale.

---

# **7. Summary**

Mr. Beefy costs almost nothing at personal/portfolio scale:

- **Idle:** ~$0.50/month (Route53 only)
- **Light personal use:** ~$0.75–$1.00/month
- **Active demo traffic:** ~$2–$5/month
- **Dev environment:** <$0.01/month when idle

Bedrock Claude 3.5 Haiku token costs dominate everything else. All other services (Lambda, CloudFront, S3) are effectively rounding errors at this usage level. API Gateway has been removed from the architecture — its cost was $0.001/month at light use and it is no longer needed.

Streaming is implemented at zero additional cost. The architectural decisions documented in section 5 reflect cost awareness as a first-class engineering concern throughout the build.

---
