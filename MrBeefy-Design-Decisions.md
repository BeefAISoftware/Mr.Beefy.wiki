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
- API Gateway HTTP API  
- Lambda function definition  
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

## **3.1 HTTP API Instead of REST API**
HTTP API was chosen because:

- Lower latency  
- Lower cost  
- Simpler routing  
- Native support for Lambda proxy integration  
- Cleaner CORS configuration  

REST API was unnecessary and would add complexity.

## **3.2 Single Route: `POST /chat`**
The system intentionally exposes only one public API route:

```
POST /chat
```

This keeps:

- The attack surface minimal  
- The API contract simple  
- The frontend integration straightforward  

## **3.3 Stage Handling**
HTTP APIs do not expose stages in the URL by default.  
To maintain clean frontend URLs, CloudFront uses:

```
origin_path = "/prod"
```

This maps:

```
/chat → /prod/chat
```

without exposing stage names to the user.

---

# **4. CloudFront Design Decisions**

## **4.1 CloudFront as the Routing Layer**
CloudFront was chosen to:

- Serve static assets globally  
- Terminate TLS  
- Route `/chat` to API Gateway  
- Apply security headers  
- Enforce caching policies  
- Protect S3 via OAC  

## **4.2 Two-Origin Architecture**
CloudFront uses:

1. **S3 Origin**  
   - For static frontend assets  
   - Protected by OAC  
   - No public access  

2. **API Gateway Origin**  
   - For dynamic `/chat` requests  
   - Uses HTTPS-only  
   - Uses origin_path to map to stage  

## **4.3 Behavior Design**
- Default behavior → S3  
- Ordered behavior → `/chat` → API Gateway  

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

These are updated by CI/CD to avoid Terraform drift.

---

# **6. Bedrock Agent Design Decisions**

## **6.1 Nova Pro for Reasoning**
Nova Pro was selected because:

- Strong reasoning capabilities  
- Fast response times  
- High-quality output for agent workflows  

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
- Easy integration with API Gateway  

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
- Multi‑paragraph responses  

This improves readability and matches modern LLM output patterns.

---

## **12.2 Auto‑Scrolling**
The chat now scrolls automatically to the latest message, improving conversational flow and eliminating manual scrolling after long responses.

---

## **12.3 Improved Input Behavior**
The input box now supports:

- Enter → send  
- Shift+Enter → newline  
- Auto‑resizing  

These changes align with modern chat UX expectations and make multi‑line prompts natural to write.

---

## **12.4 Message Bubble Redesign**
User and assistant messages now have distinct, polished visual treatments:

- Clear speaker separation  
- High readability  
- Soft shadows and rounded corners  
- Harmonized color palette  

This makes the chat feel intentional and professional.

---

## **12.5 Glassy, Cohesive Chat Container**
The chat UI now matches the aesthetic of the rest of the site, using:

- Semi‑transparent backgrounds  
- Blur effects  
- Rounded corners  
- Soft shadows  

This creates a unified visual identity across the entire page.

---

## **12.6 Minimal Scrollbar**
A modern, unobtrusive scrollbar improves visual polish without sacrificing usability.

---

# **13. Final Summary**

The completed architecture reflects a coherent set of engineering principles and the mature system that emerged from them. Every layer of Mr. Beefy was shaped by intentional choices: keeping infrastructure declarative, keeping dynamic state out of Terraform, minimizing Lambda responsibilities, letting Bedrock handle intelligence, routing everything through CloudFront, and using CI/CD to manage all lifecycle operations. These principles ensured a system that is simple, explicit, secure by default, and easy to evolve.

The resulting platform is now fully aligned with those goals:

- **Infrastructure** remains declarative, stable, and reproducible  
- **Dynamic operations** such as agent aliasing and KB ingestion are handled cleanly by CI/CD  
- **Knowledge ingestion** is decoupled, safe, and independently deployable through a dedicated pipeline  
- **The frontend** is polished, expressive, and aligned with modern chat UX patterns  
- **The agent** is backed by a reliable retrieval pipeline and high‑quality embeddings  
- **The system** as a whole is maintainable, cost‑efficient, and ready for long‑term evolution  

This final summary closes the document and captures both the philosophy that guided the architecture and the production‑ready system that resulted from it.

---