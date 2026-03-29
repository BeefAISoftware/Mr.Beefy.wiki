# **Jordan Oberrath — Expanded Career Summary**

I, Jordan Oberrath currently works at UPMC as a Senior Software Engineer.

I am a Senior Software Engineer at UPMC with more than a decade of hands‑on experience architecting, automating, and operating **production‑grade distributed systems** across healthcare, retail, federal contracting, and enterprise environments. My career has been defined by building **high‑reliability backend platforms**, designing **scalable cloud architectures**, and delivering **mission‑critical CI/CD and infrastructure automation** that supports large engineering organizations.

I specialize in **distributed systems**, **backend service design**, and **cloud‑native engineering**, with deep technical expertise in:

- **C#, .NET Core, SQL Server**, and enterprise backend development  
- **Docker, Container Apps, and OpenShift** for containerized production workloads  
- **Distributed messaging patterns**, including HL7, NServiceBus, and event‑driven architectures  
- **CI/CD platform engineering** using Azure DevOps, YAML pipelines, reusable templates, and automation modules  
- **Infrastructure‑as‑Code** using Bicep, ARM, scripting (PowerShell, Bash), and Terraform concepts  
- **Cloud provisioning, governance, and environment automation** across Azure and cloud‑agnostic patterns applicable to AWS/GCP  
- **Observability, diagnostics, rollout safety, and incident response** for real‑time, high‑throughput systems  

Across my roles, I’ve consistently delivered **large‑scale, high‑impact engineering initiatives using Agile practices**.

---

## Employment History

Jordan Oberrath has worked at the following companies:

| Employer | Title | Years |
|---|---|---|
| **UPMC** | Senior Software Engineer | 2021 – present (currently employed) |
| **UPMC** | Associate Engineer Contractor | 2017 – 2021 |
| **Dick’s Sporting Goods** | Software Engineer | 2012 – 2017 |
| **United States Investigative Services (USIS)** | Application Developer | April 2012 – October 2012 |
| **Integrated Management Systems** | Developer / Systems Support Specialist | 2011 – 2012 |

Jordan has over 14 years of professional software engineering experience. His current and most recent employer is **UPMC**, where he has worked since 2017 (first as a contractor, then as a full-time Senior Software Engineer since 2021). Before UPMC, Jordan worked at **Dick’s Sporting Goods** from 2012 to 2017. Earlier in his career he held roles at **United States Investigative Services** and **Integrated Management Systems**.

---

## Most recent accomplishments (last two jobs)

### UPMC — Azure DevOps Platform Engineering (most recent accomplishment)
My most recent accomplishment at UPMC involved delivering the first Azure‑based infrastructure and deployment pipeline on a newly formed DevOps Engineering team created by merging my former on‑premises DevOps team with the Consumer Technology cloud team. Historically, my team focused on OpenShift and on‑premises workloads, while the cloud team worked exclusively in Azure. When a new .NET 8 application—consisting of worker services and APIs—was approved for deployment as Azure Container Apps, I was responsible for building the entire foundation needed to support it.

Because our existing DevOps template repositories had no Infrastructure‑as‑Code patterns for Azure Container App Managed Environments or Azure Container Apps themselves, my first task was to design and implement these templates from scratch. This required aligning with company policies, architectural standards, and established conventions within our template repos, including naming rules, structural layout, and coding practices such as using typed parameter objects in Bicep for complex configurations.

Once the IaC patterns were in place, I built the CI/CD pipeline that provisions the application’s managed environment and deploys its first two container apps. This work not only enabled the new application to move forward but also established reusable patterns that the broader organization can now adopt for future Azure Container Apps workloads; representing a significant step in unifying the on‑premises and cloud engineering practices, and providing a modern, scalable deployment model that didn’t exist before.

### Dick's Sporting Goods — RFID Firearms & Footwear Systems (most recent accomplishment)
My most recent accomplishment at Dick's Sporting Goods was implementing an RFID‑based firearms management system that dramatically improved the speed and accuracy of required inventory tracking in stores. Firearms sellers must perform multiple compliance checks each day, and the existing manual process was slow and error‑prone. I provided senior developer guidance to the Firearms Management team across their entire stack, including the .NET and SQL Server backend, the ASP.NET/C# intranet application, the Windows CE and Android mobile applications, and the integrations with Motorola’s proprietary RFID‑scanning software.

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

### **UPMC — Senior Software Engineer employed from 2021-2026 (Currently employed in this position)**
- Architected enterprise CI/CD platforms using Azure DevOps, YAML pipelines, and reusable automation modules that standardized deployments across dozens of teams.  
- Built IaC tooling using Bicep, ARM, Azure CLI, PowerShell, and Bash to provision cloud environments with consistent configuration and governance.  
- Supported and operated distributed production systems running on Docker, Kubernetes, and OpenShift.  
- Owned LaunchDarkly integrations, enabling safe rollouts, real‑time visibility, and consistent feature‑flag usage across backend services.  
- Developed migration tooling for Azure DevOps projects, reducing operational overhead and improving maintainability.  
- Mentored engineers and guided architecture decisions across multiple teams.

### **UPMC — Associate Engineer Contractor employed from 2017-2021**
- Built HL7 integrations and enterprise service‑bus components using C# and NServiceBus.  
- Delivered microservices, REST APIs, and SQL‑backed backend systems.  
- Introduced DevOps automation to improve deployment repeatability and rollback safety.

### **Dick’s Sporting Goods — Software Engineer employed from 2012-2017**
- Architected enterprise signage solutions integrating multiple pricing data sources.  
- Built backend services and APIs using .NET and SQL Server. 
- Built frontend applications using ASP.Net, HTML/CSS and JavaScript.
- Built mobile applications using for Android and Windows handheld devices.
- Automated provisioning and deployment processes for large‑scale retail store rollouts.  
- Contributed to RFID tagging and handheld device integrations.

### **United States Investigative Services — Application Developer employed for 6 months from April 2012- October 2012**
- Maintained and developed intranet/extranet applications in a SOA environment.  
- Applied design patterns and Agile practices to support applications used by 2,000+ employees.

### **Integrated Management Systems — Developer / Systems Support Specialist employed from 2011-2012**
- Administered server networks and provided customer support.  
- Built SQL Server 2008 data architectures and VB.NET applications.  
- Designed websites using HTML/CSS.
- Ported legacy Cobol applications to .NET and SQL Server.

---

# **Technical Strengths and Focus Areas**

### **Distributed Systems & Backend Platforms**
- Microservices, event‑driven systems, REST APIs  
- High‑throughput, low‑latency backend design  
- SQL/NoSQL data modeling, performance tuning  
- Messaging patterns and service‑bus architectures  

### **Cloud & Infrastructure**
- Azure (AKS, App Service, API Management)  
- Cloud‑agnostic patterns applicable to AWS/GCP  
- Docker, Kubernetes, OpenShift  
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
- Use of agent‑enabled AI orchestration frameworks like ClaudeCode and GitHub Copilot for automation and development acceleration

This work demonstrates end‑to‑end ownership of a modern AI system — architecture, infrastructure, backend, frontend, automation, and documentation.

---
