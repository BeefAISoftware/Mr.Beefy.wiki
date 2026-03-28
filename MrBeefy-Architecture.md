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
   - API Gateway HTTP API  
   - CloudFront → API Gateway integration  
   - `/chat` endpoint mapped to Lambda  

3. **Compute Layer**  
   - Node.js 20 Lambda function  
   - Bedrock Agent Runtime client  
   - Environment variables for Agent ID + Alias ID  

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

2. **API Gateway Origin**
   - Domain: `<api-id>.execute-api.<region>.amazonaws.com`  
   - **origin_path = "/prod"** to map CloudFront `/chat` → API Gateway `/prod/chat`  
   - HTTPS enforced  
   - TLSv1.2  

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
- ACM certificate for `mrbeefy.academy`  
- SNI‑only  
- Security headers policy applied to frontend  

## **2.3 DNS**
- Route53 A‑record alias → CloudFront distribution  
- Certificate validated via DNS  

---

# **3. API Architecture**

## **3.1 API Gateway (HTTP API)**
- Protocol: **HTTP API** (not REST API)  
- Stage: **prod**  
- Stage does **not** appear in CloudFront URL due to origin_path mapping  
- CORS enabled:
  - Allowed origins: `https://mrbeefy.academy`  
  - Allowed methods: `OPTIONS, POST`  
  - Allowed headers: `content-type`  

## **3.2 Routes**
- **POST /chat**  
  - Integrated with Lambda via AWS_PROXY  
  - Payload format version: 2.0  

## **3.3 Lambda Invocation Permissions**
Lambda permission allows API Gateway to invoke the function:

```
lambda:InvokeFunction
source_arn = <api-gateway-execution-arn>/*/*
```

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
- Foundation model: **amazon.nova-pro-v1:0**  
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
- Update Lambda environment variables with alias ID  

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
- API Gateway  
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
- Forwards request to API Gateway origin  
- Prepends `/prod` via origin_path  

### **3. API Gateway receives**
```
POST /prod/chat
```

### **4. API Gateway invokes Lambda**
- Payload format v2.0  
- Lambda receives user message  

### **5. Lambda calls Bedrock Agent Runtime**
- Using Agent ID + Alias ID  

### **6. Bedrock Agent**
- Searches Knowledge Base  
- Retrieves relevant documents  
- Generates response via Nova Pro  

### **7. Response flows back**
Agent → Lambda → API Gateway → CloudFront → Browser

---

# **10. Final Architecture Summary**

Mr. Beefy is a fully serverless, production‑grade AI platform with:

- Global CDN delivery  
- Secure static hosting  
- API routing via CloudFront  
- HTTP API with clean routing  
- Lambda compute with Bedrock integration  
- Knowledge Base retrieval + embeddings  
- Vector store indexing  
- Automated CI/CD lifecycle  
- Fully IaC‑managed infrastructure  

This architecture is scalable, reproducible, cost‑efficient, and designed for long‑term maintainability.

---