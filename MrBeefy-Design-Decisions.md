# **🧩 Mr. Beefy — Design Decisions (Final Architecture Rationale)**  
*Technical justification for the system’s structure, components, and responsibilities*

---

# **1. Guiding Principles**

The design of Mr. Beefy followed a consistent set of engineering principles:

- **Separation of concerns** between static infrastructure, dynamic agent lifecycle, and runtime behavior  
- **Deterministic deployments** using Terraform for infrastructure and CI/CD for dynamic operations  
- **Minimal surface area** for IAM permissions  
- **Serverless-first architecture** for scalability and cost efficiency  
- **Explicitness over convention**, especially with AWS services that have hidden or implicit state  
- **Simplicity at the edges, intelligence at the core** — the frontend stays thin, the backend stays predictable, and Bedrock handles reasoning  

These principles shaped every decision documented below.

---

# **2. Infrastructure Ownership Model**

## **2.1 Terraform Owns Static Infrastructure**
Terraform manages all resources that are:

- Declarative  
- Long‑lived  
- Stable  
- Not subject to frequent versioning  

This includes:

- S3 buckets (frontend + knowledge)
- CloudFront distribution
- Route53 records
- ACM certificate
- Lambda function definition
- Lambda Function URL
- IAM roles and policies
- Bedrock Agent (DRAFT definition only)

Terraform **does not** manage:

- Agent versions  
- Agent aliases  
- KB ingestion jobs  
- Lambda environment variable updates for alias IDs  

These are dynamic and would cause drift if managed declaratively.

## **2.2 CI/CD Owns Dynamic Lifecycle**
GitHub Actions handles:

- KB ingestion  
- Agent alias creation (if missing)  
- Lambda environment variable updates  
- Deployment of Lambda code  
- Uploading KB files  

This ensures:

- No stale alias IDs  
- No Terraform drift  
- No accidental recreation of agents  
- Clean, predictable updates  

---

# **3. API Design Decisions**

## **3.1 Lambda Function URL Instead of API Gateway**

API Gateway was the original API layer. It was replaced with a Lambda Function URL when streaming was added.

**Why API Gateway could not stay:**
API Gateway HTTP API buffers the complete Lambda response before forwarding it to the client. This makes true SSE streaming impossible — the browser receives one large payload at the end rather than tokens as they arrive.

**Why Lambda Function URL:**
- `invoke_mode = RESPONSE_STREAM` enables chunked transfer directly from Lambda to CloudFront to browser
- No stages, no routing rules, no CORS configuration needed — the Function URL is a direct HTTPS endpoint consumed only by CloudFront
- Simpler: one fewer AWS service, one fewer IaC module to manage
- Same security posture: the gateway secret header check in Lambda replaces API Gateway auth

**Cost:** Lambda Function URLs have no per-request charge beyond the Lambda invocation itself. Removing API Gateway saves $1.00/million requests — negligible at this scale but a simplification win.

## **3.2 Single Endpoint: `POST /chat`**
The system exposes only one route. This keeps the attack surface minimal, the contract simple, and the frontend integration straightforward. The Function URL receives all requests; Lambda routes internally by HTTP method if needed.

## **3.3 SSE Over WebSocket for Streaming**
Two real-time delivery options were considered:

| Option | Why rejected |
|---|---|
| WebSocket (API Gateway) | Bidirectional connection management, connection state, and reconnect logic are unnecessary overhead for one-way server→client delivery, and API Gateway WebSocket adds cost per connection-minute on top of per-message fees |

SSE (Server-Sent Events) over a regular `POST` request is the right fit here:
- One-way delivery (server → browser) matches the use case exactly
- Works with standard `fetch` + `ReadableStream` — no special browser API
- No persistent connection state to manage
- CloudFront handles it natively when `compress = false` is set on the behavior

---

# **4. CloudFront Design Decisions**

## **4.1 CloudFront as the Routing Layer**
CloudFront was chosen to:

- Serve static assets globally
- Terminate TLS
- Route `/chat` to the Lambda Function URL origin
- Apply security headers
- Enforce caching policies
- Protect S3 via OAC

## **4.2 Two-Origin Architecture**
CloudFront uses:

1. **S3 Origin**
   - For static frontend assets
   - Protected by OAC
   - No public access

2. **Lambda Function URL Origin**
   - For dynamic `/chat` requests
   - HTTPS-only
   - No `origin_path` — requests go directly to the function
   - `compress = false` — required to prevent SSE stream buffering

## **4.3 Behavior Design**
- Default behavior → S3
- Ordered behavior → `/chat` → Lambda Function URL

This ensures:

- The SPA loads instantly  
- API calls bypass caching  
- Only the intended path hits the backend  

---

# **5. Lambda Design Decisions**

## **5.1 Node.js 20 Runtime**
Chosen for:

- Fast cold starts  
- Native AWS SDK v3 support  
- Simple JSON handling  
- Lightweight deployment package  

## **5.2 Minimal Responsibility**
Lambda does not:

- Perform retrieval  
- Perform embeddings  
- Manage KB ingestion  
- Manage agent versions  

Lambda only:

- Accepts user input  
- Calls Bedrock Agent Runtime  
- Returns the response  

This keeps the function small, predictable, and low-maintenance.

## **5.3 Environment Variables**
Lambda receives:

- `AGENT_ID`
- `AGENT_ALIAS_ID`
- `KB_ID`
- `GATEWAY_SECRET`

`AGENT_ALIAS_ID` and `KB_ID` are placeholders in Terraform; CI/CD overwrites them with real values after alias creation and KB setup. Because that update replaces the whole variable set, CI/CD re-supplies `AGENT_ID` and `GATEWAY_SECRET` at the same time.

---

# **6. Bedrock Agent Design Decisions**

## **6.1 Claude 3.5 Haiku for Reasoning**
Claude 3.5 Haiku was selected because:

- Strong reasoning capabilities for agent workflows
- Low per-token cost at portfolio scale
- Native Bedrock integration via cross-region inference profile (`us.anthropic.claude-3-5-haiku-20241022-v1:0`)

## **6.2 Titan V2 for Embeddings**
Titan V2 was chosen because:

- High-quality text embeddings  
- Native integration with S3 Vector Store  
- Optimized for retrieval tasks  

## **6.3 Knowledge Base as the First Source of Truth**
The agent is instructed to:

- Always search the KB first  
- Only answer from KB when relevant  
- Avoid hallucination  
- Fall back to out-of-domain only when KB is empty  

This ensures accuracy and consistency.

---

# **7. Knowledge Base Design Decisions**

## **7.1 S3 Vector Store**
Chosen because:

- Fully managed
- Scales automatically
- Integrates with Titan embeddings
- No infrastructure to maintain

## **7.2 Explicit Ingestion**
KB ingestion is triggered manually via CI/CD because:

- AWS does not auto-ingest
- Ingestion should be deterministic
- KB updates should be intentional

## **7.3 Two-Pass Chunker (`scripts/chunker.py`)**
The chunker uses a two-pass algorithm to produce high-quality chunks:

- **Pass 1** splits markdown by heading, building `[Source: X | Section: Y]` context prefixes from the full heading hierarchy — so every chunk knows exactly where in the document it came from.
- **Pass 2** merges undersized sections forward. Header-only sections and sections with fewer than 200 content chars are absorbed into the next sibling. This eliminates useless heading-only chunks without losing context.
- Merges never cross `##` boundaries, preserving major topic groupings.
- `MAX_CHARS = 2000` (up from 1500) gives Bedrock more context per retrieved chunk.

## **7.4 Retrieval Count: 15**
The Lambda `InvokeAgentCommand` passes `numberOfResults: 15` via `sessionState.knowledgeBaseConfigurations`. The default (without explicit config) was lower, which caused the agent to miss relevant chunks on multi-part questions. 15 results provides enough surface area for the agent to reason over without exceeding Claude 3.5 Haiku's context window at typical chunk sizes.

---

# **8. IAM Design Decisions**

## **8.1 Least Privilege**
Each role has only the permissions required for its function.

### **Lambda Role**
- Logging  
- `bedrock:InvokeAgent`  

### **Agent Execution Role**
- Model invocation  
- KB retrieval  
- S3 read access  
- Vector store operations  

### **KB Role**
- S3 read  
- s3vectors operations  
- Titan embedding model invocation  

### **CloudFront OAC**
- `s3:GetObject` with `AWS:SourceArn` condition  

This structure isolates responsibilities and minimizes blast radius.

---

# **9. Frontend Design Decisions**

## **9.1 React SPA**
Chosen for:

- Fast development  
- Simple deployment  
- Easy integration with CloudFront + Lambda Function URL

## **9.2 Clean API Contract**
Frontend only calls:

```
POST /chat
```

No other endpoints are exposed.

## **9.3 CloudFront + S3 Hosting**
Provides:

- Global caching  
- Instant invalidation  
- Zero server maintenance  
- Strong security posture  

---

# **10. Deployment Design Decisions**

## **10.1 Terraform for Infrastructure**
Ensures:

- Reproducibility  
- Version control  
- Clear diffs  
- Safe rollbacks  

## **10.2 CI/CD for Dynamic Operations**
Ensures:

- No stale alias IDs  
- No Terraform drift  
- Clean agent lifecycle  
- Automated KB ingestion  

---

# **11. Knowledge Base Lifecycle Design Decisions**

## **11.1 Dual‑Path Ingestion Model**
The system now supports two ingestion paths:

1. **Backend Deployment Ingestion**  
   - Runs automatically during backend deploys  
   - Ensures the KB is refreshed whenever infrastructure or agent configuration changes  
   - Acts as a safety net to guarantee consistency after releases  

2. **Dedicated KB Ingestion Pipeline**  
   - Runs independently of backend deploys  
   - Allows documentation updates to be ingested without requiring a backend rollout  
   - Provides a safe, isolated ingestion workflow  

This separation reflects the reality that **knowledge evolves faster than infrastructure**.

---

## **11.2 Why a Separate KB Pipeline Was Introduced**
Originally, KB ingestion was tied to backend deployments. This created friction:

- Documentation updates required a full backend deploy  
- KB ingestion failures could block infrastructure releases  
- Terraform outputs were tightly coupled to ingestion  
- No safe way to update the KB independently  

The dedicated pipeline resolves these issues by giving the KB its own lifecycle.

---

## **11.3 SSM as the Source of Truth**
The backend pipeline now publishes:

- KB bucket name  
- KB ID  

…into SSM parameters.

The KB pipeline reads these values at runtime, ensuring:

- No Terraform coupling  
- No querying the KB for data source ARNs  
- No brittle assumptions about resource recreation  
- A stable, explicit contract between pipelines  

SSM becomes the **canonical interface** between backend deploys and KB ingestion.

---

## **11.4 Non‑Destructive S3 Sync**
The KB pipeline intentionally avoids destructive sync flags.

This prevents:

- Metadata loss  
- Embedding corruption  
- Ingestion failures caused by missing files  

Only new or updated files are uploaded, preserving the integrity of the vector store.

---

## **11.5 Explicit, Isolated Ingestion Jobs**
The KB pipeline triggers ingestion directly via the Bedrock API.

This ensures:

- Deterministic ingestion  
- Clear failure boundaries  
- No interference with backend deploys  
- A clean, minimal workflow focused solely on knowledge updates  

The backend still performs ingestion during deploys, but the KB pipeline owns ingestion during day‑to‑day updates.

---

# **12. Frontend UI Design Decisions**

## **12.1 Rich Response Rendering**
Markdown rendering was added to support:

- Bold
- Lists
- Headings
- Multi-paragraph responses

This improves readability and matches modern LLM output patterns.

---

## **12.2 Auto-Scrolling**
The chat scrolls automatically to the latest message, improving conversational flow and eliminating manual scrolling after long responses.

---

## **12.3 Improved Input Behavior**
The input box supports:

- Enter → send
- Shift+Enter → newline
- Auto-resizing

These changes align with modern chat UX expectations and make multi-line prompts natural to write.

---

## **12.4 Brand Identity: Beef AI Software Logo**
The Beef AI Software logo is displayed prominently above the title in the hero section. The logo PNG is also used as the browser favicon. The black background was removed from the PNG using a custom Node.js script that makes near-black pixels transparent, allowing the logo to sit cleanly against the dark site background.

---

## **12.5 Dark Theme with Teal Accent Palette**
The site uses a dark theme derived directly from the logo's color palette:

- **Background:** pure black (`#000`)
- **Shell:** dark teal-tinted (`rgba(12,18,18,0.88)`) with a subtle teal border
- **Content card:** slightly lifted dark teal (`rgba(22,36,36,0.97)`) — distinct from the background without being obviously colored
- **Accent:** `#5b9090` — sampled from the "BEEF AI SOFTWARE" logo text
- **User bubble:** muted teal (`rgba(61,107,107,0.75)`)
- **Assistant bubble:** near-black with teal border

This palette creates a cohesive, branded aesthetic that flows directly from the logo.

---

## **12.6 Typography: Permanent Marker + Nunito**
Two fonts were chosen to match the logo's hand-drawn personality:

- **Permanent Marker** (Google Fonts) — used for the page title and section headings. Matches the brush-lettered style of the logo text.
- **Nunito** — used for body text, input, and button labels. Clean and friendly, complements the display font without competing with it.

---

## **12.7 Message Bubble Design**
User and assistant messages have distinct visual treatments:

- **User:** right-aligned, teal-tinted bubble with teal border
- **Assistant:** left-aligned, dark bubble with subtle teal border

Both support Markdown formatting and long-form content.

---

## **12.8 Minimal Scrollbar**
A modern, unobtrusive scrollbar with a teal thumb matches the accent palette without drawing attention.

---

# **13. Security Design Decisions**

## **13.1 Lambda Function URL Protection: CloudFront Secret Header**

The raw Lambda Function URL (`https://{id}.lambda-url.us-east-1.on.aws`) is publicly reachable by default. Anyone who discovers the URL can POST to it and invoke Bedrock directly, bypassing CloudFront entirely.

**Approach chosen:** CloudFront injects a shared secret as the `x-cloudfront-secret` custom header on every request forwarded to the Function URL origin. Lambda checks for this header before doing anything else and returns 403 if it is absent or wrong.

**Alternatives considered:**

| Option | Why rejected |
|---|---|
| Lambda Function URL `authorization_type = "AWS_IAM"` | Requires SigV4-signed requests — cannot be called directly from the browser |
| Lambda authorizer (separate function) | Adds cold start and billing surface for a simple secret check |
| WAF on Function URL | Not supported — WAF cannot be attached to Lambda Function URLs |
| IP allowlist | CloudFront edge IPs change constantly and are not suitable for static allowlists |

The secret header is simple, free, and effective for a single-API use case.

## **13.2 Secret Management: GitHub Secrets (CI/CD) + Gitignored tfvars (Local)**

In CI/CD, the `gateway_secret` value comes from the `GATEWAY_SECRET` (prod) or `DEV_GATEWAY_SECRET` (dev) GitHub secret and is passed to Terraform with `-var`. For local applies, it is set via a gitignored `terraform.tfvars` in each IaC directory. Neither is ever committed. The value is stored in Terraform state (already encrypted at rest in S3 with DynamoDB locking) and injected into the Lambda environment by Terraform.

This avoids SSM costs and complexity for a personal project while keeping the secret out of source control.

## **13.3 Dev Access Control: CloudFront Signed Cookies**

The dev environment (`dev.mrbeefy.academy`) should be accessible only to the developer, not the public internet.

**Approach chosen:** CloudFront signed cookies with an RSA key pair.

**Why signed cookies over alternatives:**

| Option | Why rejected |
|---|---|
| WAF IP allowlist | IP changes break access (home, office, mobile); requires manual updates |
| HTTP Basic Auth via Lambda@Edge | Adds a Lambda@Edge function and associated cost/complexity |
| Signed URLs | Per-object scope — doesn't work well for a SPA with many assets |
| Cognito + Lambda@Edge | Significant complexity for sole-developer access |

Signed cookies work for the whole distribution with a single browser cookie. The private key never leaves the developer's machine. The public key is uploaded to CloudFront via Terraform — it is not a secret and is safe to store in state.

## **13.3.1 CloudFront Public Key Stability: `ignore_changes`**

Terraform was recreating the CloudFront public key on every frontend deploy, invalidating signed cookies. The root cause was that the PEM value passed via `-var="cloudfront_public_key_pem=..."` in the GitHub Actions shell contained whitespace differences (trailing newlines, line ending variations) from the value stored in Terraform state, causing Terraform to treat it as a change.

**Approach chosen:** `ignore_changes = [encoded_key]` on the `aws_cloudfront_public_key` resource, combined with `trimspace()` on the `encoded_key` attribute.

- `trimspace()` normalizes PEM whitespace before Terraform compares it to state — eliminates false positives from formatting differences
- `ignore_changes` ensures Terraform never updates the key material after initial creation — routine frontend deploys leave the CloudFront key group untouched and cookies remain valid for their full lifespan
- Deliberate key rotation (after a private key loss) requires `terraform taint aws_cloudfront_public_key.signed_cookies[0]` to force a one-time replacement

## **13.4 Multi-Environment Strategy: Terraform Workspaces**

Terraform workspaces were chosen over separate directories or separate accounts because:

- **Same account:** No cross-account IAM complexity for a personal project
- **Workspace-aware naming:** `terraform.workspace` drives the resource prefix, keeping dev and prod fully isolated by name
- **Automatic state isolation:** Each workspace gets its own state key in S3 with no extra configuration
- **Minimal code duplication:** One set of Terraform files serves all environments

The `default` workspace maps to prod, preserving all existing resource names with no migration needed.

---

# **14. Final Summary**

The completed architecture reflects a coherent set of engineering principles and the mature system that emerged from them. Every layer of Mr. Beefy was shaped by intentional choices: keeping infrastructure declarative, keeping dynamic state out of Terraform, minimizing Lambda responsibilities, letting Bedrock handle intelligence, routing everything through CloudFront, and using CI/CD to manage all lifecycle operations. These principles ensured a system that is simple, explicit, secure by default, and easy to evolve.

The resulting platform is now fully aligned with those goals — including the multi-environment model and security controls added after initial production deployment:

- **Infrastructure** remains declarative, stable, and reproducible  
- **Dynamic operations** such as agent aliasing and KB ingestion are handled cleanly by CI/CD  
- **Knowledge ingestion** is decoupled, safe, and independently deployable through a dedicated pipeline  
- **The frontend** is polished, expressive, and aligned with modern chat UX patterns  
- **The agent** is backed by a reliable retrieval pipeline and high‑quality embeddings  
- **The system** as a whole is maintainable, cost‑efficient, and ready for long‑term evolution  

This final summary closes the document and captures both the philosophy that guided the architecture and the production‑ready system that resulted from it.

---