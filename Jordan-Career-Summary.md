# **Jordan Oberrath — Expanded Career Summary**

I, Jordan Oberrath, currently work at Industrial Electric Manufacturing (IEM) as the **RAD Lead**, leading the company's RAD (Rapid Application Development) team. I started this job April 27, 2026. Just prior to starting at IEM I worked at UPMC as a Senior Software Engineer.

I am a Senior DevOps and Software Engineer with more than a decade of hands‑on experience architecting, automating, and operating **production‑grade distributed systems** across healthcare, retail, federal contracting, and enterprise environments. My career has been defined by building **high‑reliability backend platforms**, designing **scalable cloud architectures**, and delivering **mission‑critical CI/CD and infrastructure automation** that supports large engineering organizations.

I specialize in **distributed systems**, **backend service design**, and **cloud‑native engineering**, with deep technical expertise in:

- **C#, .NET Core, SQL Server**, and enterprise backend development  
- **Docker, Container Apps, and OpenShift** for containerized production workloads  
- **Distributed messaging patterns**, including HL7, NServiceBus, and event‑driven architectures  
- **CI/CD platform engineering** using Azure DevOps, YAML pipelines, reusable templates, and automation modules  
- **Infrastructure‑as‑Code** using Bicep, ARM, scripting (PowerShell, Bash), and Terraform concepts  
- **Cloud provisioning, governance, and environment automation** across Azure and cloud‑agnostic patterns applicable to AWS/GCP  
- **Observability, diagnostics, rollout safety, and incident response** for real‑time, high‑throughput systems  

Across my roles, I’ve consistently delivered **large‑scale, high‑impact engineering initiatives using Agile practices**. At IEM I’ve added **agentic engineering** to that toolkit, using AI coding agents to build and operate internal platforms with a very small team.

---

## Employment History

Jordan Oberrath has worked at the following companies:

| Employer | Title | Years |
|---|---|---|
| **Industrial Electric Manufacturing (IEM)** | RAD Lead | April 2026 - Present (Current Position)
| **UPMC** | Senior Software Engineer | Aug 2017 – April 2026 |
| **Dick’s Sporting Goods** | Software Engineer | Oct 2012 – Aug 2017 |
| **United States Investigative Services (USIS)** | Application Developer | Apr 2012 – Oct 2012 |
| **Integrated Management Systems** | Developer / Systems Support Specialist | Apr 2011 – Apr 2012 |

Jordan has over 14 years of professional software engineering experience. His current employer is **IEM**, where he has been the RAD Lead since April 2026. His employer before IEM was **UPMC**, where he worked from August 2017 to April 2026. Before UPMC, Jordan worked at **Dick’s Sporting Goods** from October 2012 to August 2017. Earlier in his career he held roles at **United States Investigative Services** and **Integrated Management Systems**.

---

## Most recent accomplishments (last three jobs)

### IEM — Agentic internal platforms and release automation (current job)
At IEM, my biggest accomplishment so far is building, largely agentically, an internal platform that lets employees outside of IT describe the tool they need, build it with an AI coding agent, and safely host it for their coworkers. It has SSO-only access, per-app roles, reviewed promotion to production, and zero-downtime deploys. Several business-built apps are already in daily production use. Alongside it, I took the company’s core quoting and configuration application from manual deployments to fully automated, build-once pipelines across every environment. I also built a Claude Code work-management plugin that the team uses to track every workstream and follow-up.

### UPMC — Azure DevOps Platform Engineering (final accomplishment at UPMC)
My final accomplishment at UPMC involved delivering the first Azure‑based infrastructure and deployment pipeline on a newly formed DevOps Engineering team created by merging my former on‑premises DevOps team with the Consumer Technology cloud team. Historically, my team focused on OpenShift and on‑premises workloads, while the cloud team worked exclusively in Azure. When a new .NET 8 application—consisting of worker services and APIs—was approved for deployment as Azure Container Apps, I was responsible for building the entire foundation needed to support it.

Because our existing DevOps template repositories had no Infrastructure‑as‑Code patterns for Azure Container App Managed Environments or Azure Container Apps themselves, my first task was to design and implement these templates from scratch. This required aligning with company policies, architectural standards, and established conventions within our template repos, including naming rules, structural layout, and coding practices such as using typed parameter objects in Bicep for complex configurations.

Once the IaC patterns were in place, I built the CI/CD pipeline that provisions the application’s managed environment and deploys its first two container apps. This work not only enabled the new application to move forward but also established reusable patterns that the broader organization can now adopt for future Azure Container Apps workloads; representing a significant step in unifying the on‑premises and cloud engineering practices, and providing a modern, scalable deployment model that didn’t exist before.

### Dick's Sporting Goods — RFID Firearms & Footwear Systems (final accomplishment at Dick's)
My final accomplishment at Dick's Sporting Goods was implementing an RFID‑based firearms management system that dramatically improved the speed and accuracy of required inventory tracking in stores. Firearms sellers must perform multiple compliance checks each day, and the existing manual process was slow and error‑prone. I provided senior developer guidance to the Firearms Management team across their entire stack, including the .NET and SQL Server backend, the ASP.NET/C# intranet application, the Windows CE and Android mobile applications, and the integrations with Motorola’s proprietary RFID‑scanning software.

I also served as the lead engineer responsible for architecting the RFID solution for the shoe department. I took the technical and operational lessons learned from the firearms RFID project—such as optimizing tag‑read reliability, refining data‑flow patterns between mobile devices and backend services, and improving how inventory events were captured and reconciled—and used them to design a more streamlined, efficient workflow for footwear inventory. We had just completed the first store implementation when I moved on to UPMC.

## Existing system improvements

### Signage system modernization (Dick’s Sporting Goods)
My first assignment at Dick’s Sporting Goods was to assist the corporate signage team with developing new templates for the Field & Stream brand the company was launching. The existing signage system required a developer to write sign rules in C++, which meant business users depended on engineering time for every template change. The system also didn’t integrate cleanly with the company intranet, making sign‑data management cumbersome. I proposed building something better and was given approval to create a proof of concept.

The POC was a Windows desktop application built around an inexpensive .NET PDF‑manipulation library I found that allowed programmatic editing of PDF files. The application enabled business users to design sign templates visually by placing objects—such as item, regular price, and sale price—directly onto a PDF layout. Each object carried metadata understood by the library, allowing a WCF service to later replace placeholder text with real sign data when generating store‑ready signage.

The POC was quickly approved, and I began turning it into a production‑grade system. I developed the WCF service that became the backbone of the platform, generating tens of thousands of PDF files per day using load‑balanced servers in production. This service integrated data from a SQL Server signage database with the appropriate PDF templates stored on a shared drive, producing pricing and promotional signage across three major brands.

Alongside the new service and GUI, both corporate and store users received upgraded ASP.NET intranet applications for managing signs. These updates improved usability and significantly boosted performance through optimized SQL procedures and queries used for CRUD operations on SQL Server and read operations on Oracle databases. The performance improvements also benefited the Windows CE mobile devices used in stores to scan and print item pricing signs, as well as the newer Android devices that received an updated mobile signage application.

Through this project, I was able to modernize a fragmented system built on incompatible technologies and dependent on developer intervention. The result was a stable, .NET‑ and SQL Server–based distributed platform that cleanly separated IT and business responsibilities, supported multi‑tenant branding, and delivered meaningful improvements in scalability, performance, and maintainability.

## Dick's Sporting Goods — Production incident: signage system

### Incident summary
When we rolled out the new signage system at Dick’s Sporting Goods, everything ran smoothly for the first couple of weeks. The platform was a complete overhaul of the legacy system, and all three brands had already created their new templates using the new tooling, so there was no fallback path. The first real test came during a major sales period, when stores began generating a much higher volume of signs. Under that load, the WCF service I had built began failing in a strange way: the service itself stayed online and continued accepting requests, but it stopped producing PDF files. Each server in the load‑balanced group would eventually hit this state independently, and the only way to recover was a full reboot.

### Immediate remediation
Because the system was already fully deployed and the stores depended on it daily, the immediate priority was to stop the bleeding. We added more servers to the load‑balancing group and implemented automated reboots both nightly and whenever a server began reporting failures. That stabilized production long enough for me to begin a deeper investigation in lower environments.

### Investigation and root cause
I started by combing through the logs to pinpoint exactly where the failures occurred, then reviewed that section of the code with a fine‑toothed comb. When I couldn’t find anything suspicious, I pulled in a principal developer to review the service with me, and he also couldn’t identify a flaw in the logic. At that point, we built penetration tests to generate PDFs at scale until we could reliably reproduce the failure. Once we could trigger it consistently, we still lacked a clear root cause — the logs showed the same failure pattern as production, but nothing in our code explained it.

The next step was to involve the vendor of the .NET PDF library the system relied on. After sharing our logs, test results, and all the troubleshooting we had done, their support team identified the underlying issue: a Microsoft package method their library used to generate temporary files had a known problem where it failed to clean up temp files. Over time, this caused the temp directory to hit its maximum file count, which in turn caused the library to fail silently in exactly the way we were seeing.

### Fix and follow-up
Once the vendor provided a patched version of the library, we ran our penetration tests again in lower environments to validate the fix under load. After confirming the issue was resolved, we deployed the update to production and monitored the servers closely. The failures stopped, and we were able to remove the extra servers we had added. We kept the automated reboots in place as a precaution, but the system remained stable going forward.

The permanent fix was ultimately a combination of updating the third‑party library, improving our load‑testing practices, and tightening our monitoring around temp‑file usage and resource exhaustion. It was a classic example of a distributed system failure where the symptoms pointed everywhere except the true root cause.

---

## Industrial Electric Manufacturing (IEM) — RAD Lead
**April 2026 – Present (current position)**
*All work described in this section was performed as a professional employee of IEM. These are employer-directed engineering projects, not personal side projects.*

I lead IEM's RAD (Rapid Application Development) team, owning architecture, release engineering, security posture, and the relationships with the IT, security, and business teams the work depends on. Much of what the team has shipped was built **agentically**: I use Claude Code as a day-to-day engineering partner while I set the architecture, the guardrails, and the review bar.

### Release Automation for a Business-Critical Application
- Took the company's core quoting and product-configuration web application from hands-on, manual deployments to fully automated GitHub Actions pipelines for dev, staging, hotfix, and production.
- Introduced a **build once, promote the same artifact** model, so production always runs exactly the build that was tested, along with automated database migrations and a pre-deploy database backup as a safety net.
- Automated the promotion of changes across the application's many dependency repositories, turning a tedious, error-prone release chore into a repeatable step.
- Root-caused a production CPU and memory starvation problem to resources that were never released between redeploys, and shipped the fix through the hotfix path.
- Reused the same build-once, approve-to-promote release pattern for another internal platform.

### Internal AI Application-Building Platform
- Designed and built an internal platform that lets employees outside of IT describe the tool they need and build it with an AI coding agent, then host it for their coworkers. This turns business ideas into working applications in days instead of months.
- The platform guides each "builder" through planning, building, previewing, reporting issues, and promoting to production through reviewed pull requests, with zero-downtime (blue/green) deploys and health checks. Several business-built apps are now in daily production use.
- Added reusable **building blocks** (databases, connectors to other company systems, issue reporting) so builders can add capabilities safely without ever handling credentials.
- Built per-run AI token usage tracking and reporting, giving leadership clear visibility into AI usage.

### Agentic Engineering & Productivity Tooling
- Built a work-management plugin for Claude Code that keeps a running index of every workstream, follow-up, due date, and blocker. It pulls signals from email, chat, Jira, meetings, and GitHub, opens each day with an agenda, and publishes a live dashboard. It is shared with the team through an internal plugin marketplace.
- Turned recurring operational runbooks (deployments, promotions, remote service operations) into reusable agent skills, so routine work is fast, consistent, and auditable.
- Designed automation to be cost-efficient: inexpensive, no-AI checks run first, and an AI agent is only invoked when there is real work to do.

### Security, Compliance & Change Management
- Worked with the company's IT compliance team to align our release process with **SOX change-management controls**: a protected production branch, required non-author approval, and auditable, pipeline-only deployments.
- Enforced SSO-only sign-in through Microsoft Entra ID, per-application role-based access, short sessions, security headers, and a shared-workstation kiosk mode for the plant floor.
- Replaced long-lived deployment secrets with federated (OIDC) workload identities and least-privilege roles, and used managed certificates and key vaults for TLS and secrets.
- Partnered with the security team on identity and access reviews, security reviews of employee-built tools before IT-managed rollout, and the cleanup of secrets flagged by code scanning.
- Follow the company's formal change process for production changes, and treat production as read-only unless a specific change has been approved.

### Leadership & Relationship Building
- Lead the RAD team: setting architectural direction, reviewing pull requests, coordinating releases, and writing clear plans and decision documents for leadership.
- Serve as the bridge between the development team and the infrastructure, cloud, network, security, and project-management teams, writing well-scoped requests and seeing them through to completion.
- Onboard and support employee builders across departments, turn their issue reports into fixes, and keep them informed at every step.
- Lead infrastructure modernization, including splitting an end-of-support shared application server into dedicated servers and setting consistent standards for new servers.
- Take colleagues' AI proofs of concept (such as an AI integration with the IT service desk) and turn them into hosted, secured, supportable services.

---

## UPMC — Senior Software Engineer
**Aug 2017 – April 2026**
*All work described in this section was performed as a professional employee of UPMC. These are employer-directed engineering projects, not personal side projects.*

### SaaS Platform & Product Context
- Contributed to the architecture and development of a multi‑tenant SaaS platform used by healthcare providers and patients to share, view, and manage medical information.
- Ensured backend services, APIs, and integrations met the reliability, scalability, and data‑integrity requirements expected of a healthcare‑grade SaaS offering.

### Distributed Systems & Integration Architecture
- Built HL7 integrations and enterprise service‑bus components using C# and NServiceBus, supporting high‑volume, distributed messaging across clinical systems.
- Supported distributed integration patterns across healthcare systems, improving reliability and reducing coupling between upstream and downstream services.
- Developed API and service‑to‑service communication patterns that improved consistency and reduced integration friction across teams.

### Architecture, Modernization & Scalability
- Decoupled a legacy monolith into independently deployable Business Capabilities, each delivered through vertical repositories containing their own database, services, APIs, UI, and automated tests — improving scalability, maintainability, and deployment safety.
- Converted .NET Framework applications and libraries to .NET 6, documenting modernization patterns and establishing repeatable upgrade practices for other teams.
- Delivered microservices, REST APIs, and SQL Server–backed backend systems, improving performance, reliability, and long‑term maintainability.
- Designed and enforced architectural patterns for LaunchDarkly usage, including .NET and Angular wrappers that standardized naming conventions, integration patterns, and rollout safety across distributed systems.

### Cloud, Containers & Infrastructure‑as‑Code
- Built IaC tooling for Azure provisioning using Bicep, ARM, Azure CLI, PowerShell, and Bash, enabling consistent, repeatable environment creation.
- Supported production container workloads running on Azure Container Apps and OpenShift, including troubleshooting, diagnostics, and performance tuning.
- Improved scalability and runtime stability of containerized services through configuration hardening, resource tuning, and environment‑specific deployment patterns.

### CI/CD, Automation & Platform Engineering
- Architected and delivered enterprise CI/CD platforms using Azure DevOps, YAML pipelines, and reusable automation modules adopted across engineering teams.
- Introduced DevOps automation that improved deployment repeatability, rollback safety, and operational reliability.
- Developed migration tooling for Azure DevOps projects, reducing manual overhead and standardizing pipeline patterns across the organization.

### Observability, Reliability & Production Ownership
- Owned LaunchDarkly integrations, improving observability, rollout safety, and feature‑flag governance across distributed systems.
- Participated in incident response and root‑cause analysis, driving durable fixes across application, integration, and infrastructure layers.
- Improved system reliability through diagnostics, performance tuning, and targeted refactoring of backend services.

### Leadership & Cross‑Team Collaboration
- Mentored engineers, shaped engineering practices, and guided architectural decisions across multiple teams.
- Partnered with platform, cloud, and product groups to align shared services, integration standards, and modernization strategies.

---

## Dick’s Sporting Goods — Software Engineer
**Oct 2012 – Aug 2017**
*All work described in this section was performed as a professional employee of Dick’s Sporting Goods. These are employer-directed engineering projects, not personal side projects.*

### Enterprise Architecture & Platform Modernization
- Architected and led the end‑to‑end redesign of the company’s enterprise signage platform, transforming a fragile, partially GUI‑based C++ rules engine into a fully modern .NET‑based distributed system still used in production today.
- Replaced a developer‑dependent workflow with a scalable, maintainable architecture built on a lightweight .NET PDF‑manipulation library, enabling non‑technical business users to create and manage signage templates without coding.
- Established clear service boundaries and data‑flow patterns across the platform, improving reliability, maintainability, and long‑term extensibility.

### Application Architecture & Multi‑Channel Integration
- Designed and developed a Windows‑based GUI for corporate signage teams, enabling drag‑and‑drop placement of template objects whose metadata was later consumed by backend services.
- Built a WCF service responsible for merging template metadata with real‑time item, pricing, and promotion data sourced from SQL Server and multiple distributed systems.
- Architected and delivered corporate and store‑facing intranet applications (C#, ASP.NET) that generated sign data and integrated with pricing, item, and promotional databases.
- Ensured consistent behavior across desktop, intranet, and mobile channels, aligning UI, API, and data‑layer contracts.

### Distributed Systems, Data Flow & Performance
- Designed the backend workflow that orchestrated template metadata, pricing data, and rendering logic into final printable PDF signage — effectively a distributed pipeline with multiple integration points.
- Tuned SQL Server queries, caching patterns, and service interactions to support high‑volume, time‑sensitive signage generation across hundreds of stores.
- Ensured the platform scaled reliably during peak retail cycles, balancing performance, cost, and operational constraints.

### Mobile, Device & Edge Integrations
- Built Windows and Android mobile applications enabling store associates to generate and print signs directly from handheld devices, integrating with mobile printers for real‑time, in‑aisle signage updates.
- Leveraged mobile‑device experience to contribute to an RFID‑based firearm inventory solution, designing scanning workflows and integrating mobile data capture with backend systems.

### DevOps, Deployment & Operational Support
- Automated provisioning and deployment processes for large‑scale store rollouts, improving reliability and reducing manual operational overhead.
- Trained corporate users, onboarded store teams, and provided ongoing support for the signage platform, ensuring smooth adoption and long‑term stability.

---

## United States Investigative Services — Application Developer
**Apr 2012 – Oct 2012**
*All work described in this section was performed as a professional employee of United States Investigative Services. These are employer-directed engineering projects, not personal side projects.*

- Maintained and enhanced ASP.NET and C# intranet and extranet applications used by private investigators performing government‑contracted background checks for federal clearance levels.
- Worked within a service‑oriented architecture, supporting distributed workflows that handled sensitive investigative data across multiple internal systems.
- Implemented features, fixed defects, and improved application reliability for tools used by 2,000+ employees across field operations and corporate teams.
- Applied foundational design patterns, Agile practices, and structured SDLC processes while working directly with the department director on high‑priority enhancements.
- Contributed to data‑driven application logic, UI updates, and integration points that supported secure information flow between investigative teams and backend services.

---

## Integrated Management Systems — Developer / Systems Support Specialist
**Apr 2011 – Apr 2012**
*All work described in this section was performed as a professional employee of Integrated Management Systems. These are employer-directed engineering projects, not personal side projects.*

- Supported a suite of COBOL‑based business applications used by stone quarries and aggregate‑industry clients, troubleshooting system and network issues across customer environments.
- Modernized legacy workflows by designing and developing VB.NET and SQL Server components that extended and enhanced the existing COBOL system.
- Architected and built a modern desktop GUI that served as the new entry point for the platform, replacing outdated COBOL screens with a contemporary Windows‑based interface.
- Developed SQL Server 2008 data structures and supporting logic to integrate modern .NET components with legacy COBOL processes.
- Redesigned and rebuilt the company’s public website using HTML, CSS, and JavaScript.
- Provided hands‑on customer support, system troubleshooting, and environment maintenance for small‑business clients.

---

# **Technical Strengths and Focus Areas**

### **Distributed Systems & Backend Platforms**
- Microservices, event‑driven systems, REST APIs  
- High‑throughput, low‑latency backend design  
- SQL/NoSQL data modeling, performance tuning  
- Messaging patterns and service‑bus architectures  

### **Cloud & Infrastructure**
- Azure (App Service, API Management, Container Apps)
- Cloud‑agnostic patterns applicable to AWS/GCP
- Docker, OpenShift
- Environment provisioning, configuration, governance  
- IaC with Bicep, ARM, Terraform concepts  

### **DevOps & CI/CD**
- Azure DevOps Pipelines (YAML, templates, automation modules)  
- Git, GitHub, SCM workflows  
- Automated deployments, release orchestration, rollback strategies  
- Monitoring, diagnostics, incident management  

### **Automation & Scripting**
- PowerShell, Bash, Azure CLI  
- Python for automation and ML experimentation  

### **Observability & Reliability**
- Logging, metrics, diagnostics  
- Rollout safety and feature‑flag governance  
- On‑call readiness and production support  

### **Leadership & Collaboration**
- Mentoring senior engineers  
- Leading technical initiatives and platform adoption  
- Cross‑team collaboration with DevOps, cloud, product, and security  
- Strong documentation and structured SDLC practices  

### **Continuous Learning**
- AWS Certified AI Practitioner (2026)  
- Actively studying for AWS Machine Learning Engineer – Associate  
- Ongoing ML and PyTorch study  

---

# **Current Trajectory**

In addition to my established background in distributed systems and cloud automation, I am now expanding into **AI Infrastructure Engineering**, with hands‑on experience building:

- Bedrock Agents  
- Bedrock Knowledge Bases  
- Vector store retrieval systems  
- Serverless AI backends  
- CloudFront‑routed API architectures  
- Fully automated IaC + CI/CD AI platforms  
- Use of agent‑enabled AI orchestration frameworks like Claude Code and GitHub Copilot for automation and development acceleration  
- Agentic development of production internal platforms at IEM, including an AI app-building platform for non-developers and agent tooling (plugins, skills, automations) for the team

This work demonstrates end‑to‑end ownership of a modern AI system — architecture, infrastructure, backend, frontend, automation, and documentation.

---
