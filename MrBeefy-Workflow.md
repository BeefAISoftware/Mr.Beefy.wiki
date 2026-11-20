# **🔄 Mr. Beefy — System Workflow (End‑to‑End Operational Flow)**  
*Detailed description of how data, requests, and processes move through the system*

---

# **1. Overview**

The Mr. Beefy platform operates through coordinated workflows across:

- **Frontend delivery**  
- **API request handling**  
- **Lambda compute execution**  
- **Bedrock Agent orchestration**  
- **Knowledge Base retrieval**  
- **CI/CD automation**  
- **Infrastructure provisioning**

Each workflow below describes the exact sequence of operations and the responsibilities of each component.

---

# **2. Frontend Delivery Workflow**

### **2.1 Build**
1. The React application is compiled into a static asset bundle.  
2. Output includes `index.html`, JavaScript bundles, CSS, and static assets.

### **2.2 Deployment**
1. CI/CD uploads the build artifacts to the S3 frontend bucket.  
2. CI/CD issues a CloudFront invalidation to propagate updates globally.

### **2.3 User Access**
1. User navigates to `https://mrbeefy.academy`.  
2. Route53 resolves the domain to CloudFront.  
3. CloudFront retrieves static assets from S3 using OAC.  
4. The browser loads the SPA and initializes the UI.

---

# **3. Chat Request Workflow**

### **3.1 User Action**
1. User enters a message in the UI.
2. The UI sends a `POST` request to:

```
https://mrbeefy.academy/chat
```

### **3.2 CloudFront Routing**
1. CloudFront matches the `/chat` ordered behavior.
2. CloudFront forwards the request to the Lambda Function URL origin.
3. CloudFront injects the `x-cloudfront-secret` custom header on the outbound request.
4. `compress = false` is set on this behavior — CloudFront does not buffer the response, enabling SSE streaming.

### **3.3 Lambda Validates and Opens Stream**
1. Lambda Function URL receives the request.
2. Lambda checks the `x-cloudfront-secret` header against the `GATEWAY_SECRET` environment variable.
3. If the header is missing or wrong, Lambda returns 403 immediately — no Bedrock call is made.
4. Lambda opens an SSE response stream using `awslambda.streamifyResponse`.

### **3.4 Lambda Calls Bedrock**
1. Lambda initializes the Bedrock Agent Runtime client.
2. Lambda invokes the Bedrock Agent using the stored `AGENT_ID` and `AGENT_ALIAS_ID`.
3. The agent call returns an async event stream.

### **3.5 Bedrock Agent Workflow**
1. The agent receives the request.
2. The agent performs a Knowledge Base search:
   - Embeds the query using Titan V2
   - Queries the S3 Vector Store
   - Retrieves relevant documents
3. The agent generates a response using Claude 3.5 Haiku, streamed back in chunks.

### **3.6 Lambda Streams SSE Chunks**
1. Each Bedrock chunk is written to the response stream immediately:

```
data: {"token": "Hello"}\n\n
data: {"token": ", world"}\n\n
data: [DONE]\n\n
```

2. The stream stays open until Bedrock signals completion.
3. Lambda sends `data: [DONE]\n\n` as the terminal sentinel.

### **3.7 Browser Receives Tokens in Real Time**
1. The browser reads the response via `fetch` + `ReadableStream`.
2. Each SSE line is parsed and the token appended to the assistant message bubble immediately.
3. A blinking cursor is shown while streaming is in progress.
4. When `[DONE]` arrives, the cursor is removed and the send button is re-enabled.

---

# **4. Knowledge Base Workflow**

### **4.1 KB File Management**
KB files are generated from the GitHub wiki using a standalone two-pass chunker (`scripts/chunker.py`):

**Pass 1 — Build sections:** Parses each wiki page by heading, capturing the full heading hierarchy as a context prefix (`[Source: X | Section: Y]`) on every chunk.

**Pass 2 — Merge undersized sections:** Sections below 200 content characters are merged forward into the next sibling. Header-only sections (heading line with no body) are always merged. Merges never cross `##` boundaries. After merging, the prefix is promoted to the common ancestor heading.

Constants: `MAX_CHARS = 2000`, `MIN_CONTENT_CHARS = 200`, `OVERLAP_CHARS = 150`.

The chunker is called by `wiki-sync.yml` on every wiki update:
```bash
python3 scripts/chunker.py --wiki-dir wiki --out-dir knowledge
```

It is also reusable by other projects via `--wiki-dir` and `--out-dir` flags.

### **4.2 Ingestion Workflow**
**Exact behavior (no vague phrasing):**

1. CI/CD uploads the `/knowledge` directory to the KB S3 bucket.
2. CI/CD calls the Bedrock Knowledge Base ingestion API to start a new ingestion job.
3. Bedrock performs the ingestion process:
   - Reads documents from the KB S3 bucket
   - Generates embeddings using Titan V2
   - Writes vectors to the S3 Vector Store
   - Updates the vector index

### **4.3 Retrieval Workflow**
During a chat request:

1. The agent embeds the user query.
2. Lambda passes `numberOfResults: 15` via `sessionState.knowledgeBaseConfigurations` in the `InvokeAgentCommand`.
3. The agent queries the vector index and retrieves up to 15 relevant chunks.
4. The agent uses retrieved content to generate the final answer.

---

# **5. Agent Lifecycle Workflow**

### **5.1 Agent Definition**
Terraform defines the agent in DRAFT state, including:

- Instruction block  
- Execution role  
- Foundation model  

### **5.2 Alias Lifecycle**
1. CI/CD checks whether the alias exists.  
2. If the alias does not exist, CI/CD creates it.  
3. CI/CD updates Lambda environment variables with:
   - `AGENT_ID`  
   - `AGENT_ALIAS_ID`  

### **5.3 Versioning**
- Bedrock automatically creates implicit versions.  
- Terraform does not manage versions or aliases.  
- CI/CD ensures the alias always points to the correct version.

---

# **6. CI/CD Workflow**

### **6.1 Trigger Conditions**
Pipeline runs on:

- Push to main  
- Manual dispatch  
- KB file changes  
- Lambda code changes  

### **6.2 Pipeline Steps**
1. Build Lambda bundle.  
2. Deploy Terraform.  
3. Upload KB files to the KB S3 bucket.  
4. **Start a Knowledge Base ingestion job using the Bedrock ingestion API.**  
5. Associate the KB with the agent if needed.  
6. Create the agent alias if missing.  
7. Update Lambda environment variables: `AGENT_ID`, `AGENT_ALIAS_ID`, `GATEWAY_SECRET`.
8. Write `function_url_domain` and `knowledge_bucket` to SSM Parameter Store for downstream pipeline consumption.

### **6.3 Outputs**
- Updated infrastructure  
- Updated KB index  
- Updated agent alias  
- Updated Lambda runtime  
- Updated frontend  

---

# **7. Infrastructure Provisioning Workflow**

### **7.1 Terraform Apply**
Terraform provisions:

- S3 buckets
- IAM roles
- Lambda function definition
- Lambda Function URL
- CloudFront
- Route53
- ACM certificate
- Bedrock Agent (DRAFT)

### **7.2 Dependency Ordering**
Terraform ensures:

- ACM certificate validated before CloudFront  
- CloudFront created before Route53 alias  
- Lambda created before Function URL is configured
- IAM roles created before Bedrock Agent  

### **7.3 Outputs to CI/CD**
Terraform outputs:

- Agent ID
- KB ID
- Lambda function name
- Lambda Function URL domain
- CloudFront distribution domain

These values are consumed by CI/CD for dynamic operations.

---

# **8. Security Workflow**

### **8.1 Access Control**
- S3 frontend bucket locked behind OAC
- KB bucket restricted to KB role
- Lambda role restricted to logging + InvokeAgent
- Agent execution role restricted to model + KB access
- CloudFront restricted via `AWS:SourceArn`
- Lambda Function URL protected by `x-cloudfront-secret` header (both environments)
- Dev CloudFront protected by signed cookies

### **8.2 TLS**
- ACM certificate for domain
- CloudFront enforces HTTPS
- Lambda Function URL enforces HTTPS

### **8.3 IAM Separation**
Each component has a dedicated role with least‑privilege permissions.

---

# **9. First-Time Manual Setup**

This section is the complete checklist of every manual step required to stand up Mr. Beefy from scratch. These steps are performed once per environment and are **not automated by CI/CD**. Do them in order — each step depends on the one before it.

> **Prod vs Dev:** Steps 9.1–9.5 are required for **both** environments. Steps 9.6–9.9 are **dev only** — the dev CloudFront distribution requires signed cookies; prod does not.

---

## **9.1 Generate the Gateway Secret**

> **What it is:** A shared secret that Lambda checks on every request. Any call to the raw Lambda Function URL without this header returns 403 immediately — Bedrock is never reached. CloudFront injects it automatically, so legitimate browser requests always pass.

Run this once in any terminal (PowerShell, Git Bash, WSL, or macOS/Linux shell — openssl is available in all of them):

```bash
openssl rand -hex 32
```

Copy the output. You will paste this same value into three places in the next two steps. **It must be identical in all three.**

---

## **9.2 Add GitHub Repository Secrets**

> **What these are:** GitHub Actions injects these into every CI/CD run. Without them the pipelines cannot authenticate to AWS or protect the Lambda endpoint.

Go to: **GitHub repo → Settings → Secrets and Variables → Actions → New repository secret**

Add all three:

| Secret Name | Where to get the value |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user in AWS Console → Security credentials |
| `AWS_SECRET_ACCESS_KEY` | Same IAM user — only shown once at creation |
| `GATEWAY_SECRET` | The value you generated in step 9.1 (prod) |
| `DEV_GATEWAY_SECRET` | A separate value generated the same way, for the dev environment |

> **Never** put these values in code or commit them to the repository.

---

## **9.3 Create Local Terraform Variable Files** *(only needed for manual local deploys)*

> **What these are:** The CI/CD pipelines receive `gateway_secret` directly from GitHub secrets and pass it to Terraform via `-var` flags — no local file needed for pipeline runs. These `terraform.tfvars` files are only required if you run `terraform apply` manually from your own machine. If you always deploy through CI/CD, you can skip this step entirely.

If you do want to run Terraform locally, create these files. They must never be committed.

**`backend/IaC/terraform.tfvars`:**
```hcl
gateway_secret = "paste-your-value-from-9.1-here"
```

**`frontend/IaC/terraform.tfvars`:**
```hcl
gateway_secret      = "paste-your-value-from-9.1-here"
function_url_domain = ""
```

> Leave `function_url_domain` blank for now. You will fill it in after the first backend deploy in step 9.5.

---

## **9.4 Verify .gitignore Covers the Secret Files**

> **Why:** If `terraform.tfvars` is accidentally committed, the gateway secret is exposed in git history. Verify this before running any git commands.

In both `backend/IaC/` and `frontend/IaC/`, confirm `.gitignore` contains at minimum:

```
terraform.tfvars
.terraform/
*.tfstate
*.tfstate.backup
```

If these lines are missing, add them before doing anything else.

---

## **9.5 First-Time Production Deploy Sequence**

> **Why this order matters:** The frontend Terraform needs the Lambda Function URL domain as an input variable. That value only exists after the backend is deployed. Do backend first, capture the output, then deploy frontend. After this first time, CI/CD handles the handoff via SSM automatically.

**Step 1 — Initialize and select the prod workspace (default):**
```bash
cd backend/IaC
terraform init
terraform workspace list        # confirm "default" exists
terraform workspace select default
```

**Step 2 — Deploy the backend:**
```bash
terraform apply
# Review the plan, type "yes" when prompted
```

**Step 3 — Capture the Lambda Function URL domain:**
```bash
terraform output function_url_domain
# Output looks like: abc123xyz.lambda-url.us-east-1.on.aws
# Copy this value — you need it in the next step
```

**Step 4 — Update the frontend tfvars with the captured domain:**

Open `frontend/IaC/terraform.tfvars` and fill in the value:
```hcl
gateway_secret      = "your-secret"
function_url_domain = "abc123xyz.lambda-url.us-east-1.on.aws"
```

**Step 5 — Deploy the frontend:**
```bash
cd frontend/IaC
terraform init
terraform workspace select default
terraform apply
```

After this first successful deploy, the backend pipeline writes `function_url_domain` to SSM on every run. The frontend pipeline reads it from SSM. You never need to copy it manually again.

---

## **9.6 Generate RSA Key Pair for Dev Signed Cookies** *(Dev only)*

> **What this is:** The dev CloudFront distribution rejects all requests that don't carry a valid signed cookie. You sign cookies with your private key. CloudFront verifies them using the public key uploaded via Terraform. The private key never leaves your machine — not in the repo, not in AWS.

Run once from any directory. Store the private key in a secure local folder.

```bash
# Generate a 2048-bit RSA private key
openssl genrsa -out dev-cf-private.pem 2048

# Extract the public key from it
openssl rsa -pubout -in dev-cf-private.pem -out dev-cf-public.pem
```

**Add the public key as a GitHub secret:**

Go to: **GitHub repo → Settings → Secrets and Variables → Actions → New repository secret**

| Secret Name | Value |
|---|---|
| `DEV_CF_PUBLIC_KEY` | Full contents of `dev-cf-public.pem` (including `-----BEGIN PUBLIC KEY-----` header/footer) |

The CI/CD frontend pipeline reads this secret and passes it to Terraform when deploying the dev environment.

> `dev-cf-public.pem` is not a secret — it goes into CloudFront via Terraform. `dev-cf-private.pem` is a secret — keep it safe and never commit it. The repo `.gitignore` excludes all `*.pem` files.

---

## **9.7 Deploy the Dev Environment** *(Dev only)*

The dev workspace creates a fully isolated parallel stack (`mrbeefy-dev-*`) at `dev.mrbeefy.academy`.

**Via CI/CD (recommended):**

1. Go to **GitHub Actions → deploy-backend → Run workflow**. Set `environment: dev`. This creates all backend resources including the `mrbeefy-dev-kb` Knowledge Base.
2. Go to **GitHub Actions → deploy-frontend → Run workflow**. Set `environment: dev`. This creates the CloudFront distribution, uploads the public key, and creates the key group.

Pushes to the `dev` branch trigger both pipelines automatically.

**Via Terraform locally (alternative):**

```bash
# Backend first
cd backend/IaC
terraform workspace new dev   # first time only
terraform workspace select dev
terraform apply

# Frontend
cd frontend/IaC
terraform workspace new dev   # first time only
terraform workspace select dev
terraform apply \
  -var="cloudfront_public_key_pem=$(cat /path/to/dev-cf-public.pem)"
```

---

## **9.8 Open Dev in Browser with Signed Cookies** *(Dev only)*

> **What this does:** Generates three CloudFront signed cookies using your private key and sets them directly in Edge via Chrome DevTools Protocol — no manual copy-paste required. Cookies default to a **30-day expiry**, so you only need to re-run this when the key pair rotates (i.e., when you change the PEM and redeploy the frontend). Pushing code to dev does not require new cookies.

**Requirements:** Node.js, `openssl.exe` (included with Git for Windows), AWS CLI configured.

Run from PowerShell in the repo root:

```powershell
powershell -File scripts/open-dev.ps1 -PrivateKeyPath "C:\path\to\dev-cf-private.pem"
```

Or from Git Bash:

```bash
bash scripts/open-dev.sh /c/path/to/dev-cf-private.pem
```

The script:
1. Looks up the CloudFront key pair ID from AWS
2. Signs a custom policy using openssl
3. Launches a fresh Edge instance with remote debugging enabled (separate profile — does not affect your normal Edge session)
4. Sets the three cookies via CDP WebSocket
5. Navigates Edge to `https://dev.mrbeefy.academy`

**To generate cookies only** (without opening Edge), use `scripts/gen-dev-cookies.sh` or `scripts/gen-dev-cookies.ps1` — they print the values and a ready-to-use curl command.

---

## **9.9 Manual Cookie Setup (Fallback)** *(Dev only)*

If the automated script is unavailable, set cookies manually via DevTools.

Run the generator to get the values:

```powershell
# PowerShell 7+ (pwsh) — required; gen-dev-cookies.ps1 uses .NET RSA APIs not available in Windows PowerShell 5.1
pwsh -File scripts/gen-dev-cookies.ps1 -PrivateKeyPath "C:\path\to\dev-cf-private.pem"
```

```bash
# Git Bash
bash scripts/gen-dev-cookies.sh /c/path/to/dev-cf-private.pem
```

Then open Edge, navigate to `https://dev.mrbeefy.academy`, open **DevTools** (`F12`) → **Application** → **Cookies** → `https://dev.mrbeefy.academy`, and add each cookie:

| Name | Value | Domain | Path | Secure |
|---|---|---|---|---|
| `CloudFront-Policy` | (from script output) | `dev.mrbeefy.academy` | `/` | ✓ |
| `CloudFront-Signature` | (from script output) | `dev.mrbeefy.academy` | `/` | ✓ |
| `CloudFront-Key-Pair-Id` | (from script output) | `dev.mrbeefy.academy` | `/` | ✓ |

Hard-refresh (`Ctrl+Shift+R`).

> **When to re-run:** Only when the CloudFront public key is rotated (new PEM generated + frontend redeployed). Pushing code to dev does not invalidate cookies.

---

# **10. Monitoring Workflow**

### **10.1 CloudWatch**
- Lambda logs
- CloudFront access logs (optional)

### **10.2 CloudFront**
- Cache hit/miss metrics
- Optional standard logs

### **10.3 Bedrock**
- KB ingestion job status
- Agent invocation metrics

---

# **11. Summary**

The Mr. Beefy workflow is a fully serverless, tightly integrated system that:

- Delivers a global frontend
- Routes chat requests through CloudFront to Lambda Function URL
- Validates every request via secret header before touching Bedrock
- Streams responses token-by-token via SSE
- Delegates reasoning to Bedrock
- Retrieves context from a vectorized Knowledge Base
- Automates lifecycle operations via CI/CD
- Maintains infrastructure via Terraform

This workflow ensures the system is scalable, maintainable, secure, and production-ready.

---