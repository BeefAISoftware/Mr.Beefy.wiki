\# \*\*architecture.md\*\*  

\### \*System Architecture for the Public AWS Bedrock Agent\*



\## \*\*1. Purpose of the System\*\*

This system exists to demonstrate the real-world engineering skills of \*\*Jordan Oberrath\*\*, a Senior Software Engineer with 13+ years of experience in DevOps, cloud automation, backend engineering, and distributed systems.  

The architecture is intentionally designed to showcase:



\- AI infrastructure engineering  

\- Cloud architecture on AWS  

\- DevOps automation and CI/CD  

\- Retrieval‑augmented generation (RAG)  

\- Cost‑optimized serverless design  

\- Documentation‑driven engineering  



The agent serves as a \*\*public, interactive portfolio\*\* that allows potential employers to “pre‑interview” Jordan by asking questions about his background, experience, and technical decisions.



A key design principle is that \*\*Jordan maintains only one set of human‑authored documentation\*\*.  

The GitHub wiki is the \*\*single source of truth\*\*, and a CI/CD pipeline automatically extracts structured information from the wiki and updates the `/knowledge` directory. This ensures the agent always has accurate, up‑to‑date information about Jordan’s certifications, project progress, and career history without requiring duplicate updates.



---



\## \*\*2. High-Level Architecture Overview\*\*

The system is composed of the following major components:



1\. \*\*Single‑Page Application (SPA)\*\*  

&nbsp;  - Public-facing UI  

&nbsp;  - Hosted on S3  

&nbsp;  - Delivered globally via CloudFront  

&nbsp;  - Communicates with backend through HTTPS API calls  



2\. \*\*API Gateway\*\*  

&nbsp;  - Public entry point for all agent requests  

&nbsp;  - Handles routing, throttling, and request validation  



3\. \*\*AWS Lambda (Backend Orchestration Layer)\*\*  

&nbsp;  - Stateless execution environment  

&nbsp;  - Calls Bedrock Agent Runtime  

&nbsp;  - Manages session context and error handling  

&nbsp;  - Logs interactions to CloudWatch  



4\. \*\*AWS Bedrock Agent\*\*  

&nbsp;  - Core reasoning and orchestration engine  

&nbsp;  - Executes the system prompt  

&nbsp;  - Performs tool-calling and retrieval  

&nbsp;  - Selects the appropriate foundation model  



5\. \*\*Bedrock Knowledge Base (RAG Layer)\*\*  

&nbsp;  - Stores embedded documentation  

&nbsp;  - Backed by S3 Vector Store  

&nbsp;  - Automatically re-indexes when new documents are uploaded  

&nbsp;  - Contains information about Jordan’s career, skills, architecture decisions, and project documentation  

&nbsp;  - Receives structured updates from the wiki via automated pipelines  



6\. \*\*S3 Vector Store\*\*  

&nbsp;  - Stores chunked and embedded text  

&nbsp;  - Low-cost, serverless vector storage  

&nbsp;  - Ideal for low-traffic public agents  



7\. \*\*IAM Roles and Policies\*\*  

&nbsp;  - Lambda → Bedrock  

&nbsp;  - Bedrock → S3  

&nbsp;  - API Gateway → Lambda  

&nbsp;  - Principle of least privilege  



8\. \*\*CloudWatch Logging and Metrics\*\*  

&nbsp;  - Request logs  

&nbsp;  - Error logs  

&nbsp;  - Usage metrics  

&nbsp;  - Cost monitoring  



---



\## \*\*3. Data Flow\*\*

1\. User opens the SPA hosted on CloudFront.  

2\. User submits a message.  

3\. API Gateway receives the request.  

4\. Lambda processes the request and forwards it to Bedrock Agent Runtime.  

5\. Bedrock Agent:  

&nbsp;  - Runs the system prompt  

&nbsp;  - Retrieves relevant information from the Knowledge Base  

&nbsp;  - Calls the selected foundation model  

6\. Model generates a response.  

7\. Lambda returns the response to the SPA.  

8\. SPA displays the message to the user.



---



\## \*\*4. Why This Architecture Was Chosen\*\*

The architecture reflects Jordan’s professional strengths and career goals:



\### \*\*4.1 Serverless-first design\*\*

Jordan has extensive experience with automation, IaC, and distributed backend systems.  

A serverless architecture demonstrates:



\- Cost efficiency  

\- Scalability  

\- Operational simplicity  

\- Modern cloud-native patterns  



\### \*\*4.2 Retrieval-Augmented Generation\*\*

Jordan’s engineering style emphasizes:



\- Transparency  

\- Documentation  

\- Reproducibility  



Using a vector knowledge base allows the agent to answer questions about:



\- Jordan’s career  

\- His technical decisions  

\- The system architecture  

\- Cost considerations  

\- CI/CD pipelines  

\- Engineering philosophy  



\### \*\*4.3 GitHub as the Source of Truth\*\*

Jordan values:



\- Version control  

\- Documentation discipline  

\- Reproducible workflows  



To avoid maintaining duplicate documentation, the system uses the GitHub wiki as the \*\*single source of truth\*\*.  

A GitHub Action extracts structured information from the wiki and automatically updates the `/knowledge` directory.  

This ensures:



\- Every update is tracked  

\- The agent always reflects the latest information  

\- Jordan only writes documentation once  

\- The system remains self-documenting and low-maintenance  



\### \*\*4.4 Cost Optimization\*\*

Jordan’s background includes designing cost-efficient cloud systems.  

This architecture uses:



\- Small foundation models  

\- S3 vector storage  

\- Serverless compute  

\- Minimal idle cost  



This keeps the public agent affordable while still production-grade.



---



\## \*\*5. Foundation Model Selection\*\*

The system uses small, efficient models such as:



\- Claude 3 Haiku  

\- Llama 3.1 8B  

\- Amazon Nova Lite  



These models were chosen because they provide:



\- Low inference cost  

\- Fast response times  

\- Strong reasoning for RAG workflows  

\- Predictable billing for public access  



---



\## \*\*6. CI/CD Integration\*\*

The system uses CI/CD to demonstrate Jordan’s DevOps expertise:



\- GitHub Actions for linting, testing, and build steps  

\- AWS CodePipeline for deployment orchestration  

\- CodeBuild for packaging Lambda and IaC  

\- Automatic syncing of `/knowledge` to S3  

\- Automatic re-indexing of the Knowledge Base  

\- Automated extraction of structured content from the GitHub wiki into `/knowledge`  



This pipeline proves Jordan’s ability to automate:



\- Frontend deployments  

\- Backend deployments  

\- Infrastructure updates  

\- Knowledge Base ingestion  

\- Documentation synchronization  



---



\## \*\*7. Information About Jordan Included in the Knowledge Base\*\*

The Knowledge Base contains curated information about:



\- Jordan’s career history  

\- Technical skills  

\- Cloud and DevOps experience  

\- ML experimentation background  

\- Engineering philosophy  

\- Resume highlights  

\- Project summaries  

\- Architecture decisions  

\- Cost reasoning  

\- CI/CD design choices  

\- Certifications and learning progress (automatically extracted from the wiki)  

\- Project milestones and status (automatically extracted from the wiki)  



This allows the agent to answer questions such as:



\- “Who built you?”  

\- “What is Jordan’s background?”  

\- “Why was this architecture chosen?”  

\- “How much does this system cost to run?”  

\- “What skills does Jordan bring to an AI infrastructure role?”  

\- “What certifications has Jordan earned?”  

\- “What is the current progress of the project?”  



---



\## \*\*8. Future Enhancements\*\*

Planned improvements include:



\- Adding analytics for user interactions  

\- Expanding the knowledge base with more career content  

\- Adding optional authentication for private modes  

\- Supporting multiple model backends  

\- Adding a model-switching capability for benchmarking  

\- Extending wiki-to-knowledge extraction rules  



---

