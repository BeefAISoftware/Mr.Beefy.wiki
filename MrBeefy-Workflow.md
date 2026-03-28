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
1. CloudFront matches the `/chat` behavior.  
2. CloudFront forwards the request to the API Gateway origin.  
3. CloudFront prepends the stage path using:

```
origin_path = "/prod"
```

Resulting in:

```
POST /prod/chat
```

### **3.3 API Gateway Processing**
1. API Gateway receives the request.  
2. CORS validation occurs.  
3. Route `POST /chat` is matched.  
4. API Gateway invokes the Lambda function using AWS_PROXY integration.

### **3.4 Lambda Execution**
1. Lambda receives the event (payload format v2.0).  
2. Lambda extracts:
   - User message  
   - Agent ID  
   - Agent Alias ID  
3. Lambda initializes the Bedrock Agent Runtime client.  
4. Lambda sends the user message to the Bedrock Agent using `InvokeAgent`.

### **3.5 Bedrock Agent Workflow**
1. The agent receives the request.  
2. The agent performs a Knowledge Base search:
   - Embeds the query using Titan V2  
   - Queries the S3 Vector Store  
   - Retrieves relevant documents  
3. The agent generates a response using Nova Pro.  
4. The agent returns the structured output to Lambda.

### **3.6 Lambda Response**
1. Lambda receives the agent output.  
2. Lambda formats the response for the UI.  
3. Lambda returns the response to API Gateway.

### **3.7 CloudFront Return Path**
1. API Gateway returns the response to CloudFront.  
2. CloudFront forwards the response to the browser.  
3. UI renders the assistant message.

---

# **4. Knowledge Base Workflow**

### **4.1 KB File Management**
1. Machine‑readable KB files are stored in a dedicated folder in the repository.  
2. CI/CD uploads these files to the Knowledge Base S3 bucket.

### **4.2 Ingestion Workflow**
**Exact behavior (no vague phrasing):**

1. CI/CD calls the Bedrock Knowledge Base ingestion API to start a new ingestion job.  
2. Bedrock performs the ingestion process:
   - Reads documents from the KB S3 bucket  
   - Generates embeddings using Titan V2  
   - Writes vectors to the S3 Vector Store  
   - Updates the vector index  

### **4.3 Retrieval Workflow**
During a chat request:

1. The agent embeds the user query.  
2. The agent queries the vector index.  
3. Relevant documents are returned.  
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
7. Update Lambda environment variables with the alias ID.  
8. Invalidate CloudFront cache.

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
- API Gateway  
- CloudFront  
- Route53  
- ACM certificate  
- Bedrock Agent (DRAFT)  

### **7.2 Dependency Ordering**
Terraform ensures:

- ACM certificate validated before CloudFront  
- CloudFront created before Route53 alias  
- Lambda created before API Gateway integration  
- IAM roles created before Bedrock Agent  

### **7.3 Outputs to CI/CD**
Terraform outputs:

- Agent ID  
- KB ID  
- Lambda ARN  
- API ID  
- CloudFront distribution ID  

These values are consumed by CI/CD for dynamic operations.

---

# **8. Security Workflow**

### **8.1 Access Control**
- S3 frontend bucket locked behind OAC  
- KB bucket restricted to KB role  
- Lambda role restricted to logging + InvokeAgent  
- Agent execution role restricted to model + KB access  
- CloudFront restricted via `AWS:SourceArn`  

### **8.2 TLS**
- ACM certificate for domain  
- CloudFront enforces HTTPS  
- API Gateway enforces HTTPS  

### **8.3 IAM Separation**
Each component has a dedicated role with least‑privilege permissions.

---

# **9. Monitoring Workflow**

### **9.1 CloudWatch**
- Lambda logs  
- API Gateway access logs  
- API Gateway execution logs  

### **9.2 CloudFront**
- Cache hit/miss metrics  
- Optional standard logs  

### **9.3 Bedrock**
- KB ingestion job status  
- Agent invocation metrics  

---

# **10. Summary**

The Mr. Beefy workflow is a fully serverless, tightly integrated system that:

- Delivers a global frontend  
- Routes chat requests through CloudFront  
- Executes logic in Lambda  
- Delegates reasoning to Bedrock  
- Retrieves context from a vectorized Knowledge Base  
- Automates lifecycle operations via CI/CD  
- Maintains infrastructure via Terraform  

This workflow ensures the system is scalable, maintainable, secure, and production‑ready.

---