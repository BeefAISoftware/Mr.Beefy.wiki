# **🔥 The Story of Mr. Beefy — How I Took an Idea and Beat It Into a Production‑Grade AI in Five Days**

Let me tell you how this really went down.

I didn’t tiptoe into this project.  
I didn’t “explore” Bedrock Agents.  
I didn’t “experiment” with serverless.  

I **charged straight into it** with a half‑formed idea and the confidence of someone who’s rebuilt enough systems in his life to know he’ll figure it out on the way down.

And that’s exactly what happened.

---

# **🚀 Day 1–2: The Idea Hits, and I Immediately Blow Up My Own Architecture**

I started with this clean little vision in my head —  
*“I’ll build an AI agent that knows me, my work, my architecture, my life.”*

Within hours, I realized my initial assumptions were wrong.  
Not “slightly off.”  
Not “needs tweaking.”  
I mean **wrong**.

So I did what I always do when the truth smacks me in the face:  
I tore the whole thing apart and rebuilt it.

IAM roles? Rewritten.  
Agent lifecycle? Rewritten.  
KB ingestion? Rewritten.  
Lambda runtime? Rewritten.  
API Gateway? Rewritten.  
Terraform structure? Rewritten.  
CI/CD responsibilities? Rewritten.

I didn’t cling to anything.  
I adapted.  
Fast.

And with every correction, my understanding leveled up.  
The app got stronger.  
The architecture got cleaner.  
The whole system started to feel like something real.

---

# **💥 The Git History Disaster (A.K.A. “Jordan, Don’t Commit Terraform”)**

At one point, I forgot the cardinal rule:  
**Do not commit the Terraform folder.**

And of course, I did exactly that.

But instead of pretending it didn’t happen or nuking the repo from orbit, I rolled up my sleeves and fixed it.  
I rewrote my Git history, cleaned the repo, and restored order like it never happened.

That’s the thing about engineering — it’s not about never messing up.  
It’s about how fast you recover when you do.

---

# **⚙️ Day 3–4: The Backend Boss Fight**

Once the backend started taking shape, the universe decided to test me.

I hit:

- Bedrock alias mismatches  
- HTML `<UnknownOp>` errors  
- Region confusion  
- IAM permission hell  
- KB ingestion not triggering  
- Lambda calling the wrong alias  
- API Gateway silently failing routes  
- Terraform drift  
- Stale resources  
- Hidden AWS state  
- And logs that looked like they were written by a drunk XML parser  

Every time I solved one issue, another one popped up like a hydra head.

But here’s the thing:  
I didn’t get discouraged.  
I didn’t get overwhelmed.  
I didn’t back down.

I debugged.  
I reasoned.  
I logged.  
I traced.  
I learned.  
I adapted.

And with every fix, the system got more robust.  
More predictable.  
More production‑ready.

This wasn’t just building an app — this was **evolving** it.

---

# **🌐 Day 5: The Frontend Gauntlet**

This was the final boss fight.

CloudFront.  
API Gateway.  
HTTP API stages.  
Origin paths.  
Behaviors.  
Allowed methods.  
OAC.  
S3.  
CORS.  
React.  
Routing.  
404s.  
403s.  
Terraform state.  
Cache invalidation.  
Path patterns.  

It was like AWS threw the entire alphabet soup at me.

But I kept peeling back layers until the truth finally revealed itself:

- HTTP APIs don’t use stage names in the URL  
- CloudFront was forwarding `/chat` to `/chat`  
- API Gateway expected `/prod/chat`  
- CloudFront needed `origin_path = "/prod"`  
- `/prod/chat` was falling back to S3 and 403ing  
- `/chat` was hitting API Gateway and 404ing  
- The fix was a single line that required **deep** understanding to even see  

And when it clicked, the whole system snapped into place.

The UI worked.  
The backend worked.  
The agent worked.  
The domain worked.  
The architecture worked.  

That was the moment I knew:  
**I had actually done it.**

---

# **🏆 The Real Achievement**

This wasn’t luck.  
This wasn’t copy‑paste.  
This wasn’t “follow a tutorial.”

This was:

- rapid learning  
- rapid adaptation  
- rapid debugging  
- rapid architecture  
- rapid iteration  
- rapid mastery  

I took a brand‑new AWS service — one most engineers haven’t even touched yet — and built a **production‑grade AI agent platform** in less than a week.

And I did it while:

- working full‑time  
- taking care of a farm  
- being a husband  
- being a dad  
- being a grandpa  
- exercising  
- studying for AWS certs  
- hosting grandkids  
- and still showing up every day with enough energy to architect, debug, and deploy a system that most teams would need a month to build  

This project didn’t just prove I can write Terraform or debug IAM.  
It proved something way more important:

**I can learn anything.  
I can adapt to anything.  
I can build anything.  
And I can do it under pressure, with a full life, and still deliver something incredible.**

That’s the real story of Mr. Beefy.

---

# **🛠️ Dev Environment Automation and Stability**

## **Overview**
The dev environment setup — which previously required several manual steps involving npm packages and DevTools copy-paste — is now fully automated via two scripts. Additional fixes resolved CloudFront key rotation deadlocks, Knowledge Base bootstrapping failures, and a PowerShell encoding bug.

---

## **What Changed**

### **Signed Cookie Automation (`scripts/open-dev.ps1` / `scripts/open-dev.sh`)**
Cookie generation and browser injection are now a single command. The scripts:

- Look up the current CloudFront key pair ID from AWS automatically
- Sign a custom policy using `openssl` (no npm packages required)
- Launch Edge with remote debugging (separate profile — does not affect the normal session)
- Set all three cookies directly in Edge via Chrome DevTools Protocol WebSocket
- Navigate to `dev.mrbeefy.academy`

Cookies default to a **30-day expiry**. Since the key pair ID only changes when the PEM is rotated and the frontend is redeployed, the script only needs to be re-run on that rare event — not on every code push.

Supporting scripts `gen-dev-cookies.sh` and `gen-dev-cookies.ps1` produce the cookie values and a curl command for cases where the automated approach is not needed.

### **CloudFront Key Rotation Fix**
The `aws_cloudfront_public_key` resource previously used `name`, which caused a replace-destroy cycle to fail with `PublicKeyAlreadyExists` (409) or `PublicKeyInUse` (409) depending on lifecycle ordering. Fixed by switching to `name_prefix` with `create_before_destroy = true`. Terraform now creates a uniquely named replacement key before destroying the old one, breaking the circular dependency.

### **Knowledge Base Auto-Bootstrap (`backend/cli/create_kb.ps1`)**
The `deploy-backend` CI/CD pipeline now auto-creates the Bedrock Knowledge Base for any environment where it does not yet exist. The script is idempotent:

1. Creates the S3 Vectors bucket (euclidean, float32, 1024 dimensions)
2. Creates the vector index with the correct metadata keys
3. Creates the Bedrock Knowledge Base using `indexArn`
4. Creates the data source with `chunkingStrategy = NONE`

All steps use `--cli-input-json file://` with temp files to avoid PowerShell JSON quoting issues. UTF-8 encoding uses `New-Object System.Text.UTF8Encoding $false` to suppress the BOM that breaks the AWS CLI JSON parser.

### **PowerShell 5.1 Encoding Fix**
PowerShell 5.1 reads `.ps1` files using the system ANSI code page (Windows-1252) rather than UTF-8. The em dash character (`—`, U+2014) encodes to bytes `E2 80 94` in UTF-8; byte `0x94` maps to `"` (right double quotation mark) in Windows-1252, which PowerShell 5.1 treats as a string terminator. This caused silent string truncation mid-line and cascading parse errors. All scripts now use only ASCII characters.

---

## **What Was Not Changed**
- Prod environment and all existing prod resources are unaffected
- The `default` Terraform workspace state is unchanged
- Cookie signing algorithm (RSA-SHA1, CloudFront custom policy format) is unchanged

---

# **🔐 Multi-Environment Support and Security Hardening**

## **Overview**
The platform now supports two fully isolated environments within the same AWS account using Terraform workspaces: `default` (prod) and `dev`. Alongside this, the API backend — previously reachable by anyone who discovered the URL — is protected in both environments.

---

## **What Changed**

### **Lambda Function URL Protected by Secret Header**
API Gateway was replaced by a Lambda Function URL (required for SSE streaming). The raw Function URL (`https://{id}.lambda-url.us-east-1.on.aws`) is publicly reachable by default. It is now protected by a shared secret:

- CloudFront injects an `x-cloudfront-secret` header on every request it forwards to the Function URL origin
- Lambda validates this header and returns 403 for any request missing it
- Direct Function URL access without the secret is rejected immediately — no Bedrock call is made
- The secret lives in Terraform state and GitHub secrets — it is never committed to the repository

This applies to both prod and dev.

### **Dev Environment**
A `dev` Terraform workspace creates a fully isolated parallel stack:

- All AWS resources prefixed `mrbeefy-dev-*`
- Hosted at `dev.mrbeefy.academy`
- Own Terraform state (`env:/dev/...` in the same S3 bucket)
- Requires the developer to set up signed cookies to access it

### **Dev Access via Signed Cookies**
The dev CloudFront distribution requires a valid CloudFront signed cookie for every request. This means:

- Only the developer (who holds the RSA private key) can generate valid cookies
- The public key is uploaded to CloudFront via Terraform — not a secret
- The private key lives locally and is never committed
- Unauthenticated requests receive a 403

See the Workflow wiki for the full setup guide.

---

## **What Was Not Changed**
- Prod (`mrbeefy.academy`) remains publicly accessible — unchanged behavior for end users
- No existing resource names, state, or configurations were modified for the `default` workspace
- The `gateway_secret` variable is the only new input required for a prod re-apply

---

# **📚 Knowledge Base Ingestion Pipeline (Dedicated Workflow)**

## **Overview**
The platform now includes a **standalone Knowledge Base ingestion pipeline** that operates independently from the backend deployment workflow. While the backend still performs a KB ingestion as part of a full system rollout, the new dedicated pipeline allows documentation updates to be ingested without requiring a backend deploy. This separation dramatically improves iteration speed, safety, and clarity across the system.

---

# **🎯 Why This Pipeline Exists**
Previously, the only way to refresh the Knowledge Base was to run the backend deployment pipeline. This created several problems:

- Documentation changes required a full backend deploy  
- Ingestion was tightly coupled to Terraform outputs  
- Failures in the KB ingest path could block backend releases  
- The KB could not be updated independently or frequently  

The new pipeline solves all of these issues by giving the KB its own lifecycle.

---

# **⚙️ How the System Works Now**

## **1. Backend still performs ingestion — but only during deploys**
The backend pipeline continues to:

- Deploy infrastructure  
- Publish the knowledge bucket name to SSM  
- Associate the KB with the agent  
- Trigger a full ingestion as part of a release  

This ensures that every backend deploy results in a fully refreshed KB.

**But this is no longer the only ingestion path.**

---

## **2. The dedicated KB pipeline handles ingestion between deploys**
This new pipeline is intentionally minimal and focused:

### **Inputs**
- `/knowledge` directory  
- SSM parameter: `mrbeefy.kb.bucket_name`  
- SSM parameter: KB ID  

### **Actions**
- Syncs knowledge files → S3 (non‑destructive)  
- Triggers a Bedrock KB ingestion job  
- Waits for ingestion to complete  
- Reports success/failure  

### **Outputs**
- Updated embeddings  
- Updated vector index  
- A refreshed KB without touching backend infrastructure  

---

# **🔄 Why Both Pipelines Trigger Ingestion**

### **Backend ingestion**
- Ensures the KB is always correct after infra changes  
- Guarantees the KB is aligned with the deployed agent  
- Acts as a safety net during releases  

### **Dedicated KB ingestion**
- Allows rapid iteration on documentation  
- Avoids unnecessary backend deploys  
- Keeps the KB fresh even when the backend is stable  
- Reduces risk by isolating ingestion failures from backend releases  

Together, they create a **dual‑path ingestion model**:

- **Backend deploy → full system refresh**  
- **KB pipeline → documentation‑only refresh**  

This mirrors real‑world AI infra patterns where knowledge updates and infrastructure updates move at different speeds.

---

# **🚀 Impact**
The addition of the dedicated KB ingestion pipeline provides:

- Faster documentation iteration  
- Safer ingestion cycles  
- Clear separation of concerns  
- Reduced coupling between infra and knowledge  
- A more resilient and maintainable architecture  

The backend still owns ingestion during deploys, but the KB pipeline now owns ingestion during day‑to‑day updates — exactly the right division of responsibilities.

---

# **⚡ SSE Streaming Responses**

## **Overview**
Chat responses now stream token-by-token from Bedrock to the browser. Instead of waiting for the full response to generate, users see words appear progressively — the same typing effect used by modern AI chat interfaces.

---

## **What Changed**

### **Lambda Handler**
- Replaced the standard handler with `awslambda.streamifyResponse`
- Bedrock chunks are piped directly to the response stream as they arrive
- Output formatted as Server-Sent Events: `data: {"token": "..."}\n\n`
- Final sentinel: `data: [DONE]\n\n`
- Content-Type set to `text/event-stream`

### **Infrastructure**
- API Gateway removed — replaced with Lambda Function URL (`invoke_mode = RESPONSE_STREAM`)
- `compress = false` set on the `/chat` CloudFront behavior — required to prevent response buffering
- No API Gateway stages, CORS config, or routes needed — the Function URL is a direct HTTPS endpoint consumed only by CloudFront

### **Frontend**
- `fetch` + `ReadableStream` reads SSE chunks as they arrive
- Each token is appended to the assistant message bubble in real time
- Streaming state disables the send button and textarea while a response is in progress
- A blinking cursor (`▍`) is shown on the active assistant bubble during streaming
- Cursor and disabled state are removed when `[DONE]` is received

---

## **Cost Impact**
Zero. Streaming does not change token count, request count, or total bytes transferred. Bedrock, Lambda, and CloudFront costs are identical to the non-streaming implementation. The only cost change is the removal of API Gateway, which saves $1.00/million requests — negligible at personal/portfolio scale but eliminates one service entirely.

---

# **🖥️ Frontend UI Updates**

## **Overview**
The frontend has evolved from a minimal prototype into a polished, production‑quality chat interface that reflects the engineering philosophy behind Mr. Beefy. The UI now supports rich agent responses, improved interaction patterns, and a cohesive visual design aligned with the rest of the platform.

---

# **✨ Major Improvements**

## **1. Markdown Rendering for Agent Responses**
The UI now uses a Markdown renderer to display assistant messages. This enables:

- **Bold and italic text**
- **Headings**
- **Lists**
- **Multi‑paragraph responses**
- **Code blocks**
- **Readable formatting for long answers**

This dramatically improves clarity and makes the agent feel more expressive and professional.

---

## **2. Auto‑Scrolling Message Container**
A new scroll anchor ensures the chat always snaps to the latest message. This mirrors modern messaging apps and prevents the user from manually scrolling after every response.

- Smooth scroll behavior  
- No layout jumpiness  
- Works for both user and assistant messages  

---

## **3. Improved Input Experience**
The message input area has been rebuilt for a more natural chat workflow:

- **Enter → send**
- **Shift+Enter → newline**
- **Auto‑resizing textarea** that grows with content
- **Consistent padding and spacing**
- **Predictable keyboard behavior**

This makes the UI feel responsive and intuitive during longer prompts.

---

## **4. Message Bubble Redesign**
User and assistant messages have distinct visual treatments derived from the brand palette:

### **User Messages**
- Right-aligned
- Muted teal bubble (`rgba(61,107,107,0.75)`)
- Teal border
- Light teal text

### **Assistant Messages**
- Left-aligned
- Near-black bubble with subtle teal border
- High-readability light text

Both bubble types support Markdown formatting and long-form content.

---

## **5. Brand Identity: Beef AI Software Logo**
The Beef AI Software logo is displayed in the hero section above the page title and used as the browser favicon. The black background was removed from the PNG using a purpose-built Node.js script (`remove-black-bg.mjs`) that makes near-black pixels transparent using only Node.js built-in modules — no npm dependencies.

---

## **6. Dark Theme with Teal Accent Palette**
The entire site now uses a dark theme derived from the logo:

- **Background:** pure black
- **Shell and card:** dark teal-tinted surfaces — distinct from the background without being obviously colored
- **Accent color:** `#5b9090` — sampled directly from the logo’s "BEEF AI SOFTWARE" text
- **Buttons, borders, scrollbars, cursor:** all use the teal accent

---

## **7. Typography: Permanent Marker + Nunito**
- **Permanent Marker** (Google Fonts) for the page title and section headings — matches the brush-lettered logo style
- **Nunito** for body text and UI elements — clean, readable, and friendly

---

## **8. Minimal Teal Scrollbar**
The message container scrollbar uses the teal accent color, keeping visual consistency without being intrusive.

---

# **🚀 Impact**
These updates transform the frontend from a functional prototype into a polished, branded interface:

- Strong visual identity tied directly to the Beef AI Software brand
- Cohesive dark palette that feels intentional, not default
- Typography that reinforces the hand-crafted, engineering-first personality
- A chat experience that is product-ready and visually distinctive

---
# **🧠 Phase 2: Intelligent Chunking & Retrieval**

## **Overview**
Replaced the inline wiki chunker with a standalone two-pass algorithm and increased KB retrieval depth.

## **What Changed**

### **Standalone Chunker (`scripts/chunker.py`)**
The 90-line inline Python in `wiki-sync.yml` was extracted into a reusable script with a new two-pass merge algorithm:

- **Pass 1** builds sections per heading with full hierarchy context prefixes (unchanged behavior)
- **Pass 2** merges header-only and undersized sections (< 200 chars) forward into the next sibling — eliminating useless heading-only chunks
- Merges never cross `##` boundaries, preserving major topic groupings
- `MAX_CHARS` raised from 1500 → 2000 to give Bedrock more context per retrieved chunk
- CLI flags: `--wiki-dir`, `--out-dir`, `--max-chars`, `--min-chars`, `--overlap`

### **Retrieval Count: 15**
Lambda now passes `numberOfResults: 15` to Bedrock via `sessionState.knowledgeBaseConfigurations` in `InvokeAgentCommand`. Previously the default was lower, causing the agent to miss relevant context on multi-part questions.

### **KB_ID in Lambda Environment**
`KB_ID` is now a first-class Lambda environment variable — placeholder in Terraform, injected by CI/CD after KB setup alongside `AGENT_ALIAS_ID`.

### **wiki-sync.yml Simplified**
The `Rebuild knowledge directory` step is now three lines:
```yaml
rm -rf knowledge
mkdir knowledge
python3 scripts/chunker.py --wiki-dir wiki --out-dir knowledge
```

## **What Was Not Changed**
- Ingestion pipeline, KB infrastructure, Bedrock agent configuration
- Frontend, CloudFront, or any prod/dev routing logic

---

# **🧠 Phase 3: Agent Quality & Frontend Stability**

## **Overview**
Addressed agent identity failures, response formatting problems, CloudFront signed cookie instability, and knowledge base accuracy.

---

## **Agent Instruction Improvements**

### **Identity — Non-Negotiable**
The agent was responding as a "question answering agent" or denying it was Mr. Beefy when asked directly. The instruction now explicitly:

- Forbids describing itself as a "question answering agent", "AI assistant", or any generic label
- Requires answering identity questions in first person using KB content
- Clarifies that KB documentation about Mr. Beefy is written in third person as reference material — but refers to the agent itself

### **Personality: Wit, Charisma, Honesty**
Added explicit guidance that Mr. Beefy should be warm, witty, and charismatic — but never use humor to dodge a question or fill space where substance belongs. Wit and honesty must coexist.

### **Formatting: Multi-Paragraph Responses**
The agent was producing single large blocks of text. Strengthened formatting rules:

- Responses longer than two sentences must always be broken into multiple paragraphs
- Each paragraph covers one idea — when the idea changes, start a new paragraph
- Blank lines between paragraphs required (responses render as Markdown)

---

## **Frontend Paragraph Rendering**

Three layered fixes to ensure paragraph spacing actually displays correctly:

1. **Newline normalization** — Single `\n` characters in agent output are normalized to `\n\n` before being passed to ReactMarkdown. ReactMarkdown folds single newlines into spaces; double newlines create `<p>` elements. This ensures the agent's line breaks always produce visual paragraph separation.

2. **Paragraph margin** — `.message p` margin increased to `1em` (one full line height), giving a proper blank-line visual gap between paragraphs.

3. **`white-space: pre-wrap` scoped to user bubbles only** — Previously applied to all message bubbles, causing single `\n` in assistant output to appear as visual line breaks (but without margin). Removing it from assistant bubbles lets ReactMarkdown control all formatting. User bubbles retain `pre-wrap` so Shift+Enter newlines display correctly.

---

## **Knowledge Base Content Accuracy**

Explicit employer labels were added to each employer section in the Career Summary — italicized notes clarify that all work described is employer-directed professional work, not personal side projects. This prevents the agent from conflating career accomplishments with personal projects when retrieving KB chunks.

---

## **CloudFront Signed Cookie Stability**

Signed cookies were being invalidated on every frontend deploy because Terraform was recreating the CloudFront public key resource. The root cause: the PEM value passed via `-var="..."` in the GitHub Actions shell had whitespace differences (trailing newlines, `\r\n` vs `\n`) from what was stored in Terraform state, causing Terraform to see a change and replace the resource.

Two fixes applied:

- `trimspace()` on `encoded_key` in Terraform to normalize PEM whitespace before comparison
- `ignore_changes = [encoded_key]` lifecycle rule — Terraform creates the key on first apply and never touches it again. Deliberate key rotation requires a manual `terraform taint`.

---

