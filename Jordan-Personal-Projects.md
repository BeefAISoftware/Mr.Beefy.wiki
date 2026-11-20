# Jordan — Personal Projects

This document showcases Jordan's personal projects.

## Mr. Beefy — AI Infrastructure & Interactive Resume Platform

- Fully serverless AI agent hosted at https://mrbeefy.academy
- Built on AWS using Bedrock Agents, Lambda Function URL (SSE streaming), S3 with CloudFront (OAC), and Terraform for all infrastructure
- React frontend with dynamic agent interaction and knowledge‑driven routing
- Wiki-driven knowledge pipeline: a two-pass chunker turns this wiki into Knowledge Base documents, and CI/CD triggers Bedrock ingestion (Titan V2 embeddings, S3 Vector Store) for retrieval‑augmented generation
- Codebase hosted in GitHub with GitHub Actions for CI/CD, automated deployments, and environment promotion

## Your Life — Multi‑Tenant AI SaaS Platform (In Development)

- Architected around three independently scalable planes:
  - Control Plane: identity, tenant provisioning, metadata, configuration, and global orchestration
  - Tenant Plane: user‑facing APIs, private agents, ingestion endpoints, and tenant‑isolated data stores
  - AI Plane: ingestion, embeddings, analytics, and generative AI workflows
- AI Plane integrates AWS Rekognition, Translate, Transcribe, and SageMaker foundational models, exposed through TypeScript services and both TypeScript and Python SDKs
- Uses Lambda, API Gateway, S3, SNS/SQS, DynamoDB, OpenSearch/Vector DB, and Step Functions for orchestration
- React frontend for user interaction and agent experiences
- Infrastructure managed through AWS CodeCommit, CloudFormation, CodePipeline, and CodeDeploy
- Patent work in progress for core architectural concepts

## Oberrath Farms — .NET 6 Razor Pages E‑Commerce Website

- Farm‑to‑consumer e‑commerce site built with .NET 6, Razor Pages, EF Core, SQL Server, and Azure App Service
- Modular architecture using NuGet packages for DbContext, Models, Business Logic, and an API Client SDK to ensure clean layering and reusability
- Uses Azure Storage, Azure SQL, and Azure App Service for hosting
- Repo hosted in Azure DevOps with Azure Pipelines (YAML, PowerShell, Azure CLI) for CI/CD and automated deployments

## Personal Finance & Budgeting Web App — .NET 8

- Long‑running financial management application originally built in .NET Framework (2012) and modernized to .NET 8
- Modular NuGet‑based architecture (DbContext, Models, Business Logic, API Client SDK) enabling clean separation of concerns and long‑term maintainability
- Built with EF Core, SQL Server, and a Razor‑based UI, with custom forecasting and budgeting logic
- Repo hosted in Azure DevOps; application self‑hosted at home using Windows/IIS
- Used daily for budgeting, forecasting, and financial planning

## Deep Dive Into the Multi-tenant architecture of Your Life

### Overview
I’m currently designing the multi‑tenant architecture for Your Life, a SaaS platform built around the idea that every user should have their own private digital universe supported by persistent AI agents that carry context forward. Because the platform spans private, collaborative, community, and public layers, multi‑tenancy and distributed system design are central to every decision I make. The system is evolving with privacy, isolation, and predictable scaling as first‑class architectural principles.

### Isolation and data boundaries
To enforce tenant isolation, I’m using tenant‑scoped S3 prefixes, vector‑database namespaces, and row‑level isolation in relational storage. The ingestion pipeline is also tenant‑scoped, so transcription, chunking, summarization, and embedding workloads remain fully separated even though they run on shared compute. This gives each user a private data boundary without the operational and financial overhead of dedicated per‑tenant infrastructure.

### Scalability and planes
Scalability is handled by structuring the platform into independently scalable planes. The Control Plane manages identity, tenant metadata, and provisioning. The Tenant Plane handles user‑facing application logic and API surfaces. The AI Plane processes ingestion, summarization, vector search, and AI enabled features like transcription, translation, recognition, and generation capabilities. Each plane scales horizontally based on its own workload characteristics, which prevents bottlenecks and keeps the system efficient as usage grows.

### Cost, tooling, and infrastructure
Cost is a constant consideration, especially with AI workloads. I use Claude in planning mode to run cost analyses on architectural options, comparing compute footprints, storage patterns, and ingestion throughput under different scaling models. This helps me validate whether a design is financially viable before I commit to it. I’m also building the infrastructure using CDK‑driven CloudFormation stacks, which allows me to model, test, and refine the architecture programmatically while keeping costs visible and predictable.

### Trade-offs considered
Before finalizing the architecture, I evaluated several competing designs: single‑tenant versus multi‑tenant databases, monolithic versus distributed ingestion, single versus dual agent models, and shared versus per‑tenant vector stores. I documented the trade‑offs behind each option, including isolation guarantees, operational complexity, performance characteristics, and cost implications. This documentation sits alongside the infrastructure and DevOps standards I’m writing for the platform, ensuring that my future self and future contributors understand not just what the architecture is, but why it is that way.

### Result
The result is a platform that is steadily becoming a scalable, cost‑efficient, multi‑tenant SaaS system with strong privacy guarantees, clear service boundaries, and a well‑defined architectural foundation. Every major decision is guided by explicit reasoning, and the system is designed to evolve cleanly as the platform grows.
