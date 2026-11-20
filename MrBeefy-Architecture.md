# **🏗️ Mr. Beefy — System Architecture (Final Production Design)**  
*Comprehensive technical overview of the deployed system*

---

# **1. High‑Level Architecture Overview**

Mr. Beefy is a fully serverless, event‑driven AI agent platform built on AWS.  
The system consists of four major layers:

1. **Frontend Delivery Layer**  
   - CloudFront distribution  
   - S3 static hosting with Origin Access Control (OAC)  
   - Custom domain + ACM certificate + Route53  

2. **API Layer**
   - Lambda Function URL with response streaming (`invoke_mode = RESPONSE_STREAM`)
   - CloudFront → Function URL integration
   - `/chat` routed directly to Lambda with no intermediate gateway

3. **Compute Layer**
   - Node.js 20 Lambda function with `awslambda.streamifyResponse`
   - Bedrock Agent Runtime client streaming SSE chunks as they arrive
   - Environment variables for Agent ID, Alias ID, and Gateway Secret

4. **AI Layer**  
   - Bedrock Agent  
   - Bedrock Knowledge Base  
   - Titan V2 embeddings  
   - S3 Vector Store  
   - IAM roles for agent execution + KB ingestion  

All infrastructure is deployed via **Terraform**, with dynamic agent lifecycle operations handled by **GitHub Actions CI/CD**.

---

# **2. Frontend Architecture**

## **2.1 Static Hosting**
- React SPA built and uploaded to an S3 bucket:
  - Bucket name pattern: `mrbeefy-frontend-<random>`  
  - Public access fully blocked  
  - Access controlled exclusively through CloudFront OAC  

## **2.2 CloudFront Distribution**
CloudFront serves as the global CDN and routing layer.

### **Origins**
1. **S3 Frontend Origin**
   - Uses Origin Access Control (OAC)  
   - Only CloudFront can read from the bucket  
   - S3 bucket policy restricts access via `AWS:SourceArn`  

2. **Lambda Function URL Origin**
   - Domain: `<url-id>.lambda-url.us-east-1.on.aws`
   - No `origin_path` — requests go directly to the function
   - HTTPS enforced, TLSv1.2
   - `compress = false` on the `/chat` behavior — required for SSE streaming (compression forces buffering)

### **Behaviors**
- **Default behavior** → S3 frontend  
- **Ordered behavior**:
  - `path_pattern = "/chat"`  
  - Allowed methods:  
    `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`  
  - Cached methods:  
    `GET, HEAD`  
  - Cache policy: API no‑cache policy  
  - Origin request policy: forwards `Content-Type` header + all query strings  

### **Security**
- ACM certificate for `mrbeefy.academy` (prod) / `dev.mrbeefy.academy` (dev)
- SNI‑only
- Security headers policy applied to frontend
- **Dev only:** Signed cookies required — CloudFront returns 403 to any request without a valid signed cookie  

## **2.3 DNS**
- Route53 A‑record alias → CloudFront distribution  
- Certificate validated via DNS  

---

# **3. API Architecture**

## **3.1 Lambda Function URL**
- `authorization_type = "NONE"` — Lambda validates all access itself via the gateway secret header
- `invoke_mode = "RESPONSE_STREAM"` — enables true SSE streaming; Lambda writes chunks to the response as Bedrock produces them
- No API Gateway, no stages, no managed CORS — the Function URL is a direct HTTPS endpoint consumed only by CloudFront

## **3.2 Gateway Secret**
CloudFront injects `x-cloudfront-secret` as a custom header on every request forwarded to the Function URL origin. Lambda checks this header before doing anything else and returns 403 if it is absent or wrong.

The raw Function URL (`https://<id>.lambda-url.us-east-1.on.aws`) is publicly reachable by anyone who discovers it, but without the secret header every request is rejected immediately.

## **3.3 Streaming Response Format**
Lambda streams responses as **Server-Sent Events (SSE)**:

```
data: {"token": "Hello"}\n\n
data: {"token": ", world"}\n\n
data: [DONE]\n\n
```

The browser reads chunks via `fetch` + `ReadableStream` and appends tokens to the message bubble as they arrive. Errors stream as `data: {"error": "..."}` before the stream closes.

---

# **4. Compute Architecture (Lambda)**

## **4.1 Lambda Function**
- Runtime: **Node.js 20.x**
- Handler: `index.handler`
- Timeout: 30 seconds
- Deployed via CI/CD (zip artifact)
- Environment variables:
  - `AGENT_ID`
  - `AGENT_ALIAS_ID` (updated by CI/CD after alias creation)
  - `KB_ID` (updated by CI/CD after KB setup)
  - `GATEWAY_SECRET` (from the `GATEWAY_SECRET` / `DEV_GATEWAY_SECRET` GitHub secret, passed to Terraform by CI/CD; `terraform.tfvars` only for local applies; never committed)

## **4.2 Lambda IAM Role**
Permissions include:

### **Logging**
- `logs:CreateLogGroup`  
- `logs:CreateLogStream`  
- `logs:PutLogEvents`  

### **Bedrock Agent Runtime**
- `bedrock:InvokeAgent`  

Lambda does **not** need direct access to S3 or vector store — the agent handles retrieval.

---

# **5. AI Architecture (Bedrock)**

## **5.1 Bedrock Agent**
- Foundation model: **anthropic.claude-3-5-haiku-20241022-v1:0** (via US cross-region inference profile)
- Instruction block defines:
  - KB usage rules  
  - Response rules  
  - Action rules  
- Agent resource role attached  

## **5.2 Agent Execution Role**
Permissions include:

### **Model Invocation**
- `bedrock:InvokeModel`  
- `bedrock:InvokeModelWithResponseStream`  

### **Knowledge Base Retrieval**
- `bedrock:Retrieve`  
- `bedrock:RetrieveAndGenerate`  

### **KB S3 Access**
- `s3:ListBucket`  
- `s3:GetObject`  

### **Vector Store**
- `s3vectors:CreateIndex`  
- `s3vectors:DeleteIndex`  
- `s3vectors:GetIndex`  
- `s3vectors:ListIndexes`  
- `s3vectors:PutVectors`  
- `s3vectors:GetVectors`  
- `s3vectors:DeleteVectors`  
- `s3vectors:QueryVectors`  

---

# **6. Knowledge Base Architecture**

## **6.1 Storage**
- S3 bucket containing machine‑readable KB files  
- Terraform generates bucket  
- CI/CD uploads KB files  

## **6.2 Vector Store**
- Backed by **S3 Vector Store**  
- Embedding model: **amazon.titan-embed-text-v2:0**  
- Index created and managed by Bedrock  

## **6.3 KB Ingestion**
- Triggered explicitly via CI/CD  
- Uses KB role with:
  - S3 read permissions  
  - s3vectors permissions  
  - Titan embedding model permissions  

---

# **7. CI/CD Architecture**

## **7.1 Responsibilities**
CI/CD handles all dynamic operations:

- Build Lambda bundle  
- Deploy Terraform  
- Upload KB files  
- Trigger KB ingestion  
- Associate KB with agent  
- Create alias if missing  
- Update Lambda environment variables (AGENT_ID, AGENT_ALIAS_ID, KB_ID, GATEWAY_SECRET)
- Store `function_url_domain` in SSM for frontend pipeline consumption

## **7.2 Why CI/CD Owns This**
- Bedrock agent versions and aliases are dynamic  
- Terraform cannot safely manage them without drift  
- CI/CD ensures clean, deterministic updates  

---

# **8. Terraform Architecture**

## **8.1 Terraform Owns**
- S3 buckets
- IAM roles and policies
- Lambda function (static definition)
- Lambda Function URL
- CloudFront
- Route53
- ACM certificate
- Bedrock Agent (DRAFT definition only)

## **8.2 Terraform Does NOT Own**
- Agent versions  
- Agent aliases  
- KB ingestion jobs  
- Lambda environment variable updates for alias IDs  

These are handled by CI/CD to avoid drift and stale state.

---

# **9. End‑to‑End Request Flow**

### **1. User sends message from UI**
```
POST https://mrbeefy.academy/chat
```

### **2. CloudFront behavior matches `/chat`**
- Forwards request to the Lambda Function URL origin
- Injects `x-cloudfront-secret` custom header
- `compress = false` — ensures CloudFront does not buffer the streaming response

### **3. Lambda Function URL receives**
```
POST https://<url-id>.lambda-url.us-east-1.on.aws
```
- Lambda validates the `x-cloudfront-secret` header → 403 if missing or wrong
- Lambda opens an SSE response stream

### **4. Lambda calls Bedrock Agent Runtime**
- Using Agent ID + Alias ID
- Bedrock streams response chunks back to Lambda

### **5. Lambda streams SSE chunks**
- Each Bedrock chunk is written to the response stream immediately as `data: {"token": "..."}\n\n`
- Browser receives and renders tokens progressively — no waiting for full response

### **6. Bedrock Agent**
- Searches Knowledge Base
- Retrieves relevant documents
- Generates response via Claude 3.5 Haiku (streamed)

### **7. Response flows back**
Agent (streaming) → Lambda (SSE) → CloudFront → Browser (live render)

---

# **10. Multi-Environment Architecture**

The system uses **Terraform workspaces** to maintain isolated environments within the same AWS account.

| Workspace | Domain | Access | Function URL |
|---|---|---|---|
| `default` (prod) | `mrbeefy.academy` | Public | Secret header required |
| `dev` | `dev.mrbeefy.academy` | Signed cookies required | Secret header required |

## **10.1 Workspace Naming**
All resource names are prefixed by workspace:
- prod: `mrbeefy-*`
- dev: `mrbeefy-dev-*`

State is automatically isolated: prod state lives at `global/terraform.tfstate`, dev at `env:/dev/global/terraform.tfstate`.

## **10.2 Dev Access Control**
The dev CloudFront distribution enforces **signed cookies**:

1. Developer generates an RSA key pair locally (private key never leaves the machine)
2. Public key is uploaded to CloudFront via Terraform as a trusted key group
3. Developer generates a signed cookie offline using the private key (valid window of their choice)
4. Cookie is set in the browser once — all requests to `dev.mrbeefy.academy` are then authorized
5. Anyone without a valid signed cookie receives a 403

See the Workflow wiki for the step-by-step signed cookie setup.

## **10.3 Function URL Protection (Both Environments)**
The raw Lambda Function URL (`https://{id}.lambda-url.us-east-1.on.aws`) is protected in both environments:

- CloudFront injects `x-cloudfront-secret` on every request forwarded to the API origin
- Lambda validates the header and returns 403 if it is absent or does not match `GATEWAY_SECRET`
- The secret comes from GitHub secrets in CI/CD (or a gitignored `terraform.tfvars` for local applies) and is never committed to the repository

---

# **11. Final Architecture Summary**

Mr. Beefy is a fully serverless, production‑grade AI platform with:

- Global CDN delivery
- Secure static hosting
- API routing via CloudFront to Lambda Function URL
- SSE streaming responses — tokens appear as Bedrock generates them
- Lambda compute with Bedrock integration
- Knowledge Base retrieval + embeddings
- Vector store indexing
- Automated CI/CD lifecycle
- Fully IaC‑managed infrastructure
- Multi-environment support via Terraform workspaces
- Lambda Function URL protected by CloudFront secret header (both environments)
- Dev environment gated by CloudFront signed cookies

This architecture is scalable, reproducible, cost‑efficient, and designed for long‑term maintainability.

---