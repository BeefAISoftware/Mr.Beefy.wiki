# **🛡️ Mr. Beefy — Governance Model**  
*Operational ownership, boundaries, and controls for the production system*

---

# **1. Purpose of Governance**

The governance model defines:

- **Who owns what**  
- **What processes are allowed**  
- **How changes are introduced**  
- **How stability is maintained**  
- **How risk is minimized**  
- **How the system remains predictable and maintainable over time**

This ensures the platform remains secure, consistent, and scalable as it evolves.

---

# **2. Ownership Model**

The system is governed by a clear separation of responsibilities across three domains:

## **2.1 Infrastructure Ownership (Terraform)**
Terraform owns:

- S3 buckets  
- CloudFront distribution  
- Route53 DNS records  
- ACM certificates  
- Lambda Function URL
- Lambda function definition
- IAM roles and policies  
- Bedrock Agent (DRAFT definition only)  

Terraform is the **single source of truth** for all static, long‑lived infrastructure.

Terraform does **not** own:

- Agent versions  
- Agent aliases  
- KB ingestion jobs  
- Lambda environment variable updates for alias IDs  

These are dynamic and governed by CI/CD.

---

## **2.2 Application Lifecycle Ownership (CI/CD)**

CI/CD owns all dynamic, stateful, or versioned operations:

- Building and deploying Lambda code  
- Uploading Knowledge Base files  
- Starting Knowledge Base ingestion jobs  
- Associating the KB with the agent  
- Creating the agent alias if missing  
- Updating Lambda environment variables with alias IDs  
- Invalidating CloudFront cache  

CI/CD is the **single source of truth** for runtime configuration and agent lifecycle.

---

## **2.3 Runtime Ownership (AWS Services)**

At runtime:

- **CloudFront** owns request routing and caching
- **Lambda Function URL** owns request receipt and secret validation
- **Lambda** owns request processing and Bedrock invocation
- **Bedrock Agent** owns reasoning and retrieval  
- **Bedrock Knowledge Base** owns vector search and document retrieval  

Each service is responsible for its own operational behavior, with no cross‑service responsibilities.

---

# **3. Change Management**

## **3.1 Infrastructure Changes**
All infrastructure changes must:

- Be made in Terraform  
- Pass validation (`terraform validate`)  
- Pass plan review (`terraform plan`)  
- Be deployed via CI/CD  

No manual changes are permitted in:

- CloudFront  
- IAM
- S3 bucket configuration  
- Route53  
- Lambda configuration (except environment variables updated by CI/CD)

This prevents drift and ensures reproducibility.

---

## **3.2 Agent Lifecycle Changes**
All agent lifecycle changes must be performed through CI/CD:

- Alias creation  
- Alias updates  
- KB ingestion  
- KB association  
- Lambda environment variable updates  

Terraform must not manage these resources to avoid drift and stale state.

---

## **3.3 Knowledge Base Updates**
KB updates follow a strict workflow:

1. Update machine‑readable KB files in the repo  
2. CI/CD uploads files to the KB S3 bucket  
3. CI/CD starts a new ingestion job  
4. Bedrock updates the vector index  

Manual ingestion is not permitted.

---

# **4. Security Governance**

## **4.1 IAM Governance**
IAM roles follow strict least‑privilege rules:

- Lambda role: logging + `InvokeAgent`  
- Agent execution role: model invocation + KB retrieval + vector store access  
- KB role: S3 read + vector store operations + Titan embedding model  
- CloudFront OAC: `s3:GetObject` with `AWS:SourceArn` restriction  

No role may be expanded without explicit justification.

---

## **4.2 Network Governance**
- All traffic is HTTPS-only
- CloudFront terminates TLS
- Lambda Function URL enforces HTTPS
- No public S3 access
- No public KB access
- Lambda Function URL is protected by a shared secret header — direct calls without the header return 403
- Dev CloudFront distribution is protected by CloudFront signed cookies — unauthenticated requests return 403

---

## **4.3 Secret Governance**
- `gateway_secret` comes from the `GATEWAY_SECRET` / `DEV_GATEWAY_SECRET` GitHub secrets in CI/CD, or from a gitignored `terraform.tfvars` in `backend/IaC/` and `frontend/IaC/` for local applies
- The same value must be used in both stacks
- The secret lives in Terraform state, which is encrypted at rest in S3
- The CloudFront signed-cookie private key is stored only on the developer's local machine and is never committed
- `terraform.tfvars` files must be added to `.gitignore` — committing them exposes the secret

## **4.4 Data Governance**
- KB files are stored in S3 with restricted access  
- Vector store is fully managed by Bedrock  
- No PII or sensitive data is stored in logs  
- No user messages are persisted outside CloudWatch logs  

---

# **5. Operational Governance**

## **5.1 Logging**
- Lambda logs are required
- CloudFront logs are optional but recommended

Logs must not contain:

- Secrets  
- Credentials  
- AWS account identifiers  
- Sensitive personal data  

---

## **5.2 Monitoring**
Monitoring includes:

- Lambda error rates
- CloudFront cache hit/miss ratios
- KB ingestion job status  
- Bedrock agent invocation metrics  

Alerts may be added as the system scales.

---

## **5.3 Deployment Governance**
Deployments must:

- Run through CI/CD  
- Use versioned artifacts  
- Produce deterministic infrastructure  
- Avoid manual console changes  

Manual console edits are only allowed for:

- Emergency rollback  
- Temporary debugging  
- AWS support troubleshooting  

Any manual change must be documented and reverted into Terraform if permanent.

---

# **6. Risk Governance**

## **6.1 Drift Prevention**
- Terraform manages all static resources  
- CI/CD manages all dynamic resources  
- No overlapping ownership  
- No manual edits to Terraform‑managed resources  

## **6.2 Failure Isolation**
- Frontend failures do not affect backend  
- Backend failures do not affect KB ingestion  
- KB ingestion failures do not affect existing chat functionality  
- Agent alias ensures stable versioning  

## **6.3 Rollback Strategy**
- Terraform supports infrastructure rollback  
- CI/CD supports Lambda rollback  
- Alias pinning ensures agent rollback  
- KB ingestion is versioned implicitly  

---

# **7. Compliance Governance**

## **7.1 Documentation Requirements**
All architectural changes must be documented in:

- Architecture wiki  
- Design decisions wiki  
- Workflow wiki  
- Governance wiki  

## **7.2 Code Review Requirements**
All changes must undergo:

- Jordan's review 
- CI validation  
- Terraform plan review  

## **7.3 Security Review Requirements**
Any change affecting:

- IAM  
- Network access  
- KB content  
- Agent instructions  

must undergo a security review.

---

# **8. Summary**

The governance model ensures:

- Clear ownership  
- Predictable deployments  
- Strict separation of responsibilities  
- Strong security posture  
- Minimal operational risk  
- Full reproducibility  
- Long‑term maintainability  

This governance structure supports a production‑grade AI platform that can evolve safely and efficiently.

---