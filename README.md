# Agentic Enterprise Platform
 
**A multi-tenant, air-gap-capable platform for building, running and governing AI agents, plus the Java and Python foundations that the rest of the platform runs on.**
 
Designed and built by **Dipti Murkar**, platform engineer (19+ years in distributed systems, cloud infrastructure and developer platforms).
 
![Status](https://img.shields.io/badge/status-active%20development-blue)
![Source](https://img.shields.io/badge/source-private%20%E2%80%94%20available%20on%20request-lightgrey)
![Deploy](https://img.shields.io/badge/deploy-AWS%20%7C%20Azure%20%7C%20air--gapped-informational)
 
> **This is a showcase repository.** It contains architecture documentation, diagrams and screenshots only, and no production code. The source lives in a private repository and is **available for review on request** (see [Contact](#contact)).
 
---
 
## Contents
 
- [Overview](#overview)
- [Project status](#project-status)
- [System overview](#system-overview)
  - [Component view](#component-view)
  - [A. Edge: client to BFFs](#a-edge-client-to-bffs)
  - [B. AI flow](#b-ai-flow)
  - [C. Business and event flow](#c-business-and-event-flow)
- [Part 1: AI platform](#part-1-ai-platform)
  - [1.1 Multi-agent orchestration](#11-multi-agent-orchestration)
  - [1.2 JSON workflows and guardrail plugins](#12-json-workflows-and-guardrail-plugins)
  - [1.3 Agent lifecycle](#13-agent-lifecycle)
  - [1.4 Models: provider SDK](#14-models-provider-sdk)
  - [1.5 Tools: MCP server and client](#15-tools-mcp-server-and-client)
  - [1.6 Knowledge: RAG pipeline](#16-knowledge-rag-pipeline)
  - [1.7 Human-in-the-loop](#17-human-in-the-loop)
  - [1.8 AI security and governance](#18-ai-security-and-governance)
  - [1.9 Code layout (kdr-bff-platform)](#19-code-layout-kdr-bff-platform)
- [Part 2: Java services (Kdr-JavaPlatform)](#part-2-java-services-kdr-javaplatform)
  - [2.1 Domain layout](#21-domain-layout)
  - [2.2 What every service gets](#22-what-every-service-gets)
  - [2.3 Authentication: SecurityAuth-Api](#23-authentication-securityauth-api)
  - [2.4 Security admin: tenants, regions, users, groups](#24-security-admin-tenants-regions-users-groups)
  - [2.5 Workload tiers: configurable worker priorities](#25-workload-tiers-configurable-worker-priorities)
  - [2.6 Event-driven backbone and topic convention](#26-event-driven-backbone-and-topic-convention)
  - [2.7 Config-driven workflow engine](#27-config-driven-workflow-engine)
- [Part 3: UI and API layer](#part-3-ui-and-api-layer)
  - [3.1 UI monorepo (kdr-user-interface)](#31-ui-monorepo-kdr-user-interface)
  - [3.2 Admin console](#32-admin-console)
  - [3.3 BFF layer](#33-bff-layer)
  - [3.4 Request flow and security](#34-request-flow-and-security)
- [Shared foundations: data, infrastructure, observability](#shared-foundations-data-infrastructure-observability)
- [Local development environment](#local-development-environment)
- [Source repositories](#source-repositories)
- [Tech stack](#tech-stack)
- [Design decisions](#design-decisions)
- [Contact](#contact)
 
---
 
## Overview
 
The platform has three parts that share one identity model, one event model and one observability stack:
 
| Part | What it does |
|---|---|
| **AI platform** | Runs multi-step AI workflows: a planner agent splits a task into steps for specialist agents, which use MCP tools and tenant-scoped RAG knowledge and pause for human approval at defined checkpoints |
| **Java services** | Kdr-JavaPlatform, the Spring Boot foundation every domain service is built on: a new service adds only its tables and domain logic, and inherits security, auditing, Kafka, configuration and tracing |
| **UI and API layer** | A TypeScript UI monorepo: Next.js for customer-facing sites, React + Vite for internal apps, one FastAPI BFF per domain, and Kong + Keycloak at the edge, so clients see one stable, secured API |
 
Every action runs under per-tenant identity, policy and audit.
 
### Built for existing and legacy systems
 
The layout is designed to add AI to systems a business already has, without rewriting them:
 
- **Core and AI are separated at every layer:** CoreApi and AIApi in Java, Core BFF and AI BFF in Python. AI features can be added, changed or switched off without touching business logic.
- **Business systems become tools.** A Core BFF can sit in front of an existing or legacy service and expose its operations through MCP, so agents can use it safely.
- **New domains follow one pattern.** Copy the layout, connect it to the existing system, and every layer inherits security, audit, events and observability.
 
### Design goals
 
| Goal | What it means in practice |
|---|---|
| **Multi-tenant by default** | Tenant context flows from the identity token through gateway, BFF, agents, tools and knowledge stores |
| **Air-gap capable** | Runs with no outbound internet; self-hosted OSS models sit behind the same provider SDK as hosted ones |
| **Multi-region** | Stateless services per region; Kafka clusters replicated across regions |
| **Model-agnostic** | Model provider chosen per workflow step, not hard-coded per application |
| **Governed** | RBAC on who can invoke which models, tools and data; every agent action, tool call and model call audited |
| **Cloud-portable** | Same platform on AWS (EKS), Azure (AKS) or on-prem Kubernetes, provisioned by Terraform |
 
---
 
## Project status
 
Independent project, January 2024 to present. Core capabilities are implemented and operational, and every part of the platform keeps evolving.
 
| Status | Meaning |
|---|---|
| ✅ Implemented | Works end to end today and keeps evolving |
| 🚧 In progress | Being built now |
| 🧱 Structure in place | Project and shared packages set up; screens not built yet |
 
| Part | Area | Status |
|---|---|---|
| AI | Multi-agent orchestration (LangGraph), agent lifecycle, durable state | ✅ Implemented |
| AI | RAG pipeline (ingestion → retrieval, tenant isolation) | ✅ Implemented |
| AI | MCP server and MCP client | ✅ Implemented |
| AI | Model provider SDKs (OpenAI, Anthropic, Azure, OSS) | ✅ Implemented |
| AI | Human-in-the-loop interrupt; approval requests published to a queue | ✅ Implemented |
| AI | Reference approval consumer wired to the resume API | 🚧 In progress |
| AI | JSON-defined workflows: always-on base workflow, AI-selected sub-workflows | ✅ Implemented |
| AI | Guardrails as configurable plugins | ✅ Implemented |
| AI | Reusable task-specific agent templates | 🚧 In progress |
| Java | Kdr-JavaPlatform and Python BFF SDKs | ✅ Implemented |
| Java | SecurityAuth pluggable providers and shared Redis sessions | ✅ Implemented |
| Java | Kafka components (Saga, Outbox, DLQ, idempotency) | ✅ Implemented |
| Java | Config-driven workflow engine: approvals, audit, outbox by workflow code | ✅ Implemented |
| UI and API | FastAPI BFFs, Kong gateway, Keycloak OAuth2/OIDC, RBAC | ✅ Implemented |
| UI and API | Web apps: admin, customer, vendor | ✅ Implemented (demo scope) |
| UI and API | Administrative UI integration | 🚧 In progress |
| UI and API | Desktop app (Tauri) | 🧱 Structure in place, UI not yet built |
| Shared | Observability (Prometheus, Grafana, Tempo, Loki, OTLP) | ✅ Implemented |
| Shared | Airflow + Spark batch and CDC pipelines | ✅ Implemented (demo scope) |
| Shared | Terraform modules for EKS / AKS | ✅ Implemented |
 
**Demo scope.** The focus is a working platform, not complete business features. Business flows are thin on purpose and act as touch points that prove every layer works end to end: vendors manage product categories and a catalog that syncs to Elasticsearch, and customers browse that catalog. Cart, checkout and similar features are out of scope.
 
---
 
## System overview
 
Every domain is built the same way. `<domain>` is one of **customer**, **inventory**, **vendor** or **entops**.
 
| `<domain>` | Audience | UI framework | Names end in |
|---|---|---|---|
| customer, inventory, vendor | External users | React + Next.js | `-external` |
| entops | Internal staff (operations) | React + Vite | `-internal` |
 
### Component view
 
```mermaid
flowchart LR
    UI["#lt;domain#gt; UI<br/>Next.js external · Vite internal"]
    BFF["bff-#lt;domain#gt;<br/>Core BFF · MCP server"]
    AI["ai-#lt;domain#gt;<br/>AI BFF · agents · MCP client"]
    CORE["#lt;domain#gt; CoreApi<br/>Java business service"]
    AIAPI["#lt;domain#gt; AIApi<br/>Java AI admin · config"]
    AUTH["Auth service<br/>SecurityAuth-Api"]
 
    UI --> BFF
    UI --> AI
    AI -->|MCP tools| BFF
    AI --> AIAPI
    BFF --> CORE
    BFF --> AUTH
```
 
| Component | Role |
|---|---|
| **`<domain>` UI** | The app users see |
| **`bff-<domain>`** | Core BFF: business APIs for the UI; hosts the MCP server that turns business operations into agent tools |
| **`ai-<domain>`** | AI BFF: LangGraph agents and chat; reaches business data only through MCP tools on the Core BFF |
| **`<domain>` CoreApi** | Java business logic and data |
| **`<domain>` AIApi** | Java AI admin, config and chat messages |
| **Auth service** | Sign-in and shared sessions for every domain |
 
entops has no CoreApi of its own: `bff-entops-internal` calls the customer, inventory and vendor CoreApis in admin mode.
 
### A. Edge: client to BFFs
 
```mermaid
flowchart LR
    UI["#lt;domain#gt; UI"] --> KONG["Kong gateway<br/>OAuth2/OIDC · RBAC · tenant policy"]
    KONG -.->|token validation| KC["Keycloak"]
    KONG --> BFF["bff-#lt;domain#gt;"]
    KONG --> AI["ai-#lt;domain#gt;"]
```
 
### B. AI flow
 
```mermaid
flowchart LR
    AI["ai-#lt;domain#gt;<br/>LangGraph"] --> MODEL["Model provider SDK<br/>OpenAI · Anthropic · Azure · OSS"]
    AI --> RAG["RAG<br/>pgvector"]
    AI -->|memory| PG[("PostgreSQL")]
    AI -->|MCP tools| BFF["bff-#lt;domain#gt;<br/>MCP server"]
```
 
### C. Business and event flow
 
```mermaid
flowchart LR
    BFF["bff-#lt;domain#gt;"] --> CORE["#lt;domain#gt; CoreApi"]
    CORE --> DB[("PostgreSQL · MongoDB · Redis")]
    CORE -->|outbox| KAFKA{{"Kafka"}}
    KAFKA --> WK["#lt;domain#gt; workers<br/>critical · high · medium · batch"]
    KAFKA --> AF["Airflow + Spark"] --> ES[("Elasticsearch")]
```
 
Every service sends traces, metrics and logs through OpenTelemetry to Prometheus, Tempo, Loki and Grafana.
 
---
 
## Part 1: AI platform
 
The AI platform turns a business request into a governed, multi-step agent workflow. It is split into six building blocks: orchestration, lifecycle, models, tools, knowledge and human approval, all under one security model.
 
| Building block | Technology | Purpose |
|---|---|---|
| Orchestration | LangGraph | Planner and specialist agents in a stateful graph |
| Workflow definitions | JSON + guardrail plugins | Graphs built from JSON at runtime; protection layers added or removed by config |
| Lifecycle | LangGraph checkpoints + PostgreSQL | Versioned definitions, durable state, suspend and resume |
| Models | Python provider SDK | One interface for OpenAI, Anthropic, Azure OpenAI and OSS models |
| Tools | MCP server and client | One contract for platform tools and external tool providers |
| Knowledge | Django + pgvector | Tenant-isolated RAG |
| Human approval | Graph interrupts + approval queue | Agents pause mid-run for a reviewer's decision |
 
### 1.1 Multi-agent orchestration
 
A planner decomposes the task; specialist agents execute steps with tools and knowledge scoped to their role and tenant; human review is a first-class node in the graph rather than a bolt-on.
 
- Stateful, graph-based workflows with branching, conditional routing and multi-agent collaboration
- Three specialist types: knowledge (RAG), tool (MCP) and domain (reasoning or analysis)
- Results are aggregated step by step until the plan is complete
 
```mermaid
flowchart TD
    S0(["Task submitted"]) --> PLAN["Planner agent<br/>decomposes task into steps"]
    PLAN --> ROUTE{"Route step to specialist"}
    ROUTE --> R["Knowledge specialist<br/>RAG over tenant documents"]
    ROUTE --> T["Tool specialist<br/>MCP tools scoped to this agent"]
    ROUTE --> A["Domain specialist<br/>reasoning or analysis"]
    R --> CHECK{"Approval required?"}
    T --> CHECK
    A --> CHECK
    CHECK -->|yes| HITL[/"Human-in-the-loop<br/>interrupt → approval queue"/]
    HITL -->|approved| AGG["Aggregate step results"]
    HITL -->|rejected or escalated| PLAN
    CHECK -->|no| AGG
    AGG --> MORE{"Plan complete?"}
    MORE -->|no| ROUTE
    MORE -->|yes| FINISH(["Result + audit trail"])
```
 
### 1.2 JSON workflows and guardrail plugins
 
Developers never build LangGraph graphs by hand. A workflow is defined in **JSON**, and the platform builds the LangGraph graph from it at runtime. Adding a step, an agent, a tool or a protection layer is a configuration change, not new orchestration code.
 
- **One base workflow is always on.** Every request passes through it, so identity, guardrails and audit are never skipped.
- **Sub-workflows are chosen by AI.** From the base workflow, the planner selects the sub-workflow that fits the request.
- **Guardrails are configurable plugins.** Each layer is declared in the JSON and can be added, removed or reordered per workflow: for example, protection checks on the way in and formatting or validation on the way out.
 
```mermaid
flowchart TD
    IN(["Request"]) --> GIN["Input guardrail plugins<br/>e.g. protection checks"]
    GIN --> BASE["Base workflow<br/>always on"]
    BASE --> SEL{"AI selects sub-workflow"}
    SEL --> SWA["Sub-workflow A"]
    SEL --> SWB["Sub-workflow B"]
    SWA --> GOUT["Output guardrail plugins<br/>e.g. validation · formatting"]
    SWB --> GOUT
    GOUT --> OUT(["Response + audit trail"])
```
 
The workflow set keeps evolving, but because each piece is a plugin in a JSON definition, the code scales without being rewritten.
 
### 1.3 Agent lifecycle
 
Agent definitions are versioned; execution state is persisted durably per tenant, so a run can be suspended (by an operator or a human-approval interrupt) and resumed later.
 
```mermaid
stateDiagram-v2
    [*] --> Created: create from versioned definition
    Created --> Running: execute
    Running --> Suspended: suspend or approval interrupt
    Suspended --> Running: resume
    Running --> Completed: finish
    Running --> Terminated: terminate
    Suspended --> Terminated: terminate
    Completed --> [*]
    Terminated --> [*]
```
 
### 1.4 Models: provider SDK
 
- pip-installable Python SDKs abstracting OpenAI, Anthropic, Azure OpenAI and OSS models
- The model is configurable **per workflow step**: cheap models for routine steps, stronger models for planning
- Tenants can be restricted to approved providers; air-gapped sites use self-hosted OSS models through the same interface
 
### 1.5 Tools: MCP server and client
 
- The **MCP server is mounted in each domain's Core BFF** and exposes that domain's business operations as tools
- The **MCP client lives in the AI BFF** (for example `ai-customer-external`) and is how agents call those tools, and external tool providers, through one interface
- Agents never call business services directly: every action goes through a tool, so it passes the same validation, permissions and audit as any other request
- Third-party systems without their own MCP server get one in `project-app-mcp` (for example `bff-crm-mcp`)
- Tool access is scoped per agent and per tenant
 
### 1.6 Knowledge: RAG pipeline
 
End-to-end pipeline in Django and pgvector: ingestion, chunking, embedding, indexing and semantic retrieval, with per-tenant knowledge isolation.
 
```mermaid
flowchart LR
    subgraph Ingestion
        D["Tenant documents"] --> P["Parse and clean"] --> C["Chunk"] --> E["Embed"]
    end
    E --> V[("pgvector<br/>tenant-isolated index")]
    subgraph Retrieval
        Q["Agent query + tenant context"] --> QE["Embed query"] --> S["Semantic search<br/>restricted to tenant"]
        S --> K["Top-k chunks"] --> CTX["Agent context"]
    end
    V --> S
```
 
### 1.7 Human-in-the-loop
 
Approval is decoupled from the platform on purpose: the queue is an **integration point**, so a business can connect the approval system it already uses.
 
- An agent reaches an approval node, saves its state and **pauses mid-run**
- The approval request is **published to a queue**
- Any approval system, whether the platform's own approval UI, a workflow engine or an external tool, consumes the request
- The decision comes back through a **resume API**, which continues the run from its checkpoint
- Because state is durable, a paused run holds no compute while it waits
 
The interrupt and queue publishing are implemented; the platform's reference consumer, wired to the resume API, is in progress. Business-record approvals already run end to end on the config-driven workflow engine (see 2.7).
 
### 1.8 AI security and governance
 
- Keycloak OAuth2/OIDC and RBAC control which users, agents and tenants can invoke which models, tools and data sources
- Tool access is scoped per agent and per tenant to prevent privilege escalation
- Every agent action, tool call and model interaction is written to the audit log
 
### 1.9 Code layout (kdr-bff-platform)
 
The Python side of the platform lives in one workspace with four projects:
 
```text
kdr-bff-platform/
├── app-startup/                    # Local start-up scripts
├── help/                           # Developer notes
├── project-api-ai/                 # AI BFFs, one per app: LangGraph workflows, tools, MCP client, chat
│   ├── ai-customer-external/
│   ├── ai-entops-internal/
│   ├── ai-inventory-external/
│   └── ai-vendor-external/
├── project-app-bff/                # Core BFFs, one per app, each mounting an MCP server (see Part 3)
│   ├── bff-customer-external/
│   ├── bff-entops-internal/
│   ├── bff-inventory-external/
│   └── bff-vendor-external/
├── project-app-mcp/                # Shared MCP components used by the BFFs
│   └── bff-crm-mcp/                # MCP server for a third-party system that has none of its own
└── project-lib/                    # Shared Python libraries
    ├── kdr-lib-ai/                 # Model provider SDK, agent building blocks
    ├── kdr-lib-bff/                # BFF SDK: routing, aggregation, auth propagation
    └── kdr-lib-common/             # Shared utilities
```
 
Names end in **`-external`** for customer-, vendor- and partner-facing apps and **`-internal`** for staff apps such as entops.
 
**How the AI work is split between Python and Java**
 
| Service | Language | Responsibility |
|---|---|---|
| `ai-<app>-external` or `ai-<app>-internal` (for example `ai-customer-external`) | Python | Runs the agents: LangGraph workflows, tools, the MCP client and chat; saves LangGraph memory and RAG data directly, not through the Java API |
| `<Domain>-AIApi` (for example `Customer-AIApi`) | Java | Manages AI data: admin, configuration and chat messages |
 
Python does what its AI ecosystem is best at, agent execution, while Java owns the transactional data under the same tenant, audit and Kafka patterns as every other service.
 
---
 
## Part 2: Java services (Kdr-JavaPlatform)
 
Kdr-JavaPlatform is the Java/Spring Boot foundation that every domain service in the platform is built on. Its job is to make a new service mostly a matter of writing domain logic: a developer adds their own tables, entities and business rules, and authentication, sessions, auditing, logging, messaging, configuration and observability come with it.
 
### 2.1 Domain layout
 
Each business domain is one folder with the same four services. Security is its own domain that every other service depends on.
 
| Domain | Core API | AI API | Priority workers | Batch worker |
|---|---|---|---|---|
| **Customer** | `Customer-CoreApi` | `Customer-AIApi` | `Customer-Worker-<tier>` | `Customer-Worker-batch` |
| **Vendor** | `Vendor-CoreApi` | `Vendor-AIApi` | `Vendor-Worker-<tier>` | `Vendor-Worker-batch` |
| **Inventory** | `Inventory-CoreApi` | `Inventory-AIApi` | `Inventory-Worker-<tier>` | `Inventory-Worker-batch` |
 
| Security service | Role |
|---|---|
| `SecurityAuth-Api` | Sign-in through pluggable auth providers; creates the shared session |
| `SecurityAdmin-Api` | Manages tenants, regions, users and user groups |
| `SecurityAdmin-Worker-<tier>` | Processes security-admin work from Kafka |
 
**What each service role does**
 
| Role | Responsibility |
|---|---|
| **CoreApi** | The business layer: domain rules, tables and transactions |
| **AIApi** | The AI data and admin API for the domain: AI admin and configuration, and storing chat messages. Agent execution, LangGraph memory and RAG run in the Python AI API (see 1.9) |
| **Worker-&lt;tier&gt;** | Queued work from Kafka, by priority tier (critical, high, medium), each scaled on its own |
| **Worker-batch** | Large scheduled jobs |
 
Keeping AI and core APIs separate lets AI features change, scale or be switched off without touching the business layer.
 
```text
Kdr-JavaPlatform/
├── kdr-core/                         # Shared base classes and core libraries
├── common/                           # Utilities, DTOs, logging, helpers, session validation
├── kdr-Customer/
│   ├── Customer-CoreApi/
│   ├── Customer-AIApi/
│   ├── Customer-Worker-<tier>/          # critical · high · medium, set by configuration
│   └── Customer-Worker-batch/
├── kdr-Vendor/
│   ├── Vendor-CoreApi/
│   ├── Vendor-AIApi/
│   ├── Vendor-Worker-<tier>/          # critical · high · medium, set by configuration
│   └── Vendor-Worker-batch/
├── kdr-inventory/
│   ├── Inventory-CoreApi/
│   ├── Inventory-AIApi/
│   ├── Inventory-Worker-<tier>/          # critical · high · medium, set by configuration
│   └── Inventory-Worker-batch/
├── kdr-security/
│   ├── SecurityAuth-Api/
│   ├── SecurityAdmin-Api/
│   └── SecurityAdmin-Worker-<tier>/
├── resources/                        # application.yml, application-*.yml profiles, logback.xml
├── FilesStore/                       # External files, agents and configs (e.g. OpenTelemetry agent)
├── .gitlab-ci.yml                    # CI/CD pipeline
└── root build file                   # Builds all modules together
```
 
```mermaid
flowchart TB
    subgraph SEC["kdr-security"]
        AUTH["SecurityAuth-Api<br/>pluggable auth · sessions"]
        ADMIN["SecurityAdmin-Api<br/>tenants · regions · users · groups"]
        SAW["SecurityAdmin-Worker-#lt;tier#gt;"]
    end
 
    subgraph DOM["Each domain: Customer · Vendor · Inventory"]
        AIAPI["AIApi<br/>AI admin · config · chat messages"]
        CORE["CoreApi<br/>business layer"]
        WM["Worker-#lt;tier#gt;<br/>critical · high · medium"]
        WB["Worker-batch<br/>scheduled jobs"]
    end
 
    subgraph Shared["Shared libraries"]
        KCORE["kdr-core<br/>base classes · DDD building blocks · auditing"]
        COMMON["common<br/>utilities · DTOs · logging · session validation"]
    end
 
    RDS[("Redis<br/>shared sessions")]
    KAFKA{{"Kafka"}}
 
    AIAPI --> CORE
    CORE -->|outbox events| KAFKA
    KAFKA --> WM
    KAFKA --> WB
    ADMIN --> KAFKA
    KAFKA --> SAW
    AUTH --> RDS
    DOM --> KCORE
    SEC --> KCORE
    KCORE --> COMMON
    COMMON -.->|validate session| RDS
```
 
### 2.2 What every service gets
 
- **One layout for every domain.** CoreApi, AIApi, the priority workers and Worker-batch follow one naming and folder convention. A new domain starts as a copy of an existing one and inherits every shared library and configuration pattern on day one.
- **Two shared layers.** `kdr-core` holds base classes and core libraries; `common` holds utilities, DTOs, logging, helpers and session validation. Services depend on both and add only domain logic.
- **Multi-tenancy built in.** Tenant and region come from the session and are applied by the base layer, so developers don't handle them in each service.
- **Domain-driven design.** Entities carry their own business rules; base entities and DTOs remove boilerplate, and shared utilities carry audit information between layers.
- **Shared core libraries.** Auditing, structured logging and DTO/entity transformation live in one place, so all services log, audit and map data the same way.
- **Profile-driven configuration.** Behavior and dependencies are defined centrally in `resources/`, so the same build moves between dev, test and prod without code changes.
- **Kafka built in.** Batch and real-time message handling, selected by profile, with Saga, Outbox, DLQ and idempotent consumers available to every service.
- **Observability by default.** The OpenTelemetry agent ships in `FilesStore/` and is attached through JVM parameters, so every service gets distributed tracing and structured logs without code changes.
- **One build, one pipeline.** A root build compiles all modules together and `.gitlab-ci.yml` runs CI/CD for the whole platform.
 
### 2.3 Authentication: SecurityAuth-Api
 
`SecurityAuth-Api` signs users in through **pluggable auth providers** and creates **one shared session** that every BFF and backend service trusts.
 
| Provider plugin | Typical use |
|---|---|
| JWT | Token-based sign-in from any OIDC-compliant issuer |
| Keycloak | Self-hosted identity, including air-gapped sites |
| Azure auth | Organizations that sign in with Azure identity |
| AWS auth | Organizations that sign in with AWS identity |
| Username and password | Local development and demos with test accounts |
 
The provider is chosen by configuration, so a deployment switches identity systems without code changes.
 
**Shared sessions in Redis.** After a successful sign-in, `SecurityAuth-Api` creates a session in Redis holding the user, tenant, region and roles. Every BFF and backend service reads the same session, so the user signs in once for the whole platform.
 
**Configurable session validation.** Session checks live in the `common` library, so every service validates the same way. How often a service checks is set per environment:
 
| Mode | Behaviour | When to use |
|---|---|---|
| **Validate once** (current default) | The session is checked at the start of a request and trusted for the rest of the call chain | Fastest; development, demos and trusted internal traffic |
| **Validate on every hit** | Each service checks the session in Redis on every request | Strictest; production and regulated environments, where a revoked session must stop working at once |
 
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant AU as SecurityAuth-Api
    participant P as Auth provider plugin
    participant R as Redis
    participant B as BFF
    participant S as Domain service (common)
 
    U->>AU: Sign in
    AU->>P: Authenticate (JWT · Keycloak · Azure · AWS · password)
    P-->>AU: Identity confirmed
    AU->>R: Create session (user · tenant · region · roles)
    AU-->>U: Session reference
    U->>B: Request with session
    B->>R: Validate session
    B->>S: Forward with identity context
    opt Validate on every hit (set per environment)
        S->>R: Validate session again
    end
    S-->>B: Response
```
 
### 2.4 Security admin: tenants, regions, users, groups
 
`SecurityAdmin-Api` owns the core identity entities that every API in the platform reuses; `SecurityAdmin-Worker-<tier>` processes its queued work.
 
| Entity | Meaning |
|---|---|
| **Tenant** | A customer organization; all data and access are isolated by tenant |
| **Region** | Where a tenant's data lives and is served from, for data residency |
| **User** | A person who belongs to a tenant |
| **User group** | Users who share roles, so access is granted once per group |
 
Tenant and region travel in the session, so every service applies the same isolation and access rules.
 
### 2.5 Workload tiers: configurable worker priorities
 
Workers are not fixed to one size. The tier is **configuration**: each worker is named `<Domain>-Worker-<tier>`, listens on that tier's topics (`<domain>-<purpose>-<tier>`), and is scaled on its own in production.
 
| Tier | Services | Handles |
|---|---|---|
| **API** | `*-CoreApi`, `*-AIApi`, `SecurityAuth-Api`, `SecurityAdmin-Api` | Synchronous requests that need a fast answer |
| **Worker tiers**, for example `critical`, `high`, `medium` | `*-Worker-<tier>` | Queued work by priority; critical work gets the most instances and never waits behind lower tiers |
| **Batch** | `*-Worker-batch` | Large scheduled jobs |
 
The local demo runs the `medium` and `batch` tiers. Adding a tier is a configuration change: new topics with the tier suffix and a worker instance started with that tier's profile. In production, each tier gets its own instance count, so a spike in low-priority work never slows down critical work.
 
### 2.6 Event-driven backbone and topic convention
 
Reusable Kafka components give every service the same guarantees: no dual writes, safe redelivery, and a place for poison messages to go.
 
```mermaid
flowchart LR
    subgraph SA["Service A"]
        TX["Business write + outbox row<br/>in one DB transaction"]
    end
    TX --> RELAY["Outbox relay / Debezium"]
    RELAY --> TOPIC{{"Kafka topic"}}
    TOPIC --> SB["Service B<br/>idempotent consumer"]
    SB -->|fails after retries| DLQ{{"Dead-letter topic"}}
    SB -->|step outcome| SAGA["Saga coordination"]
    SAGA -->|compensating action on failure| TX
```
 
**Topic convention.** Every domain gets the same six topics per workload tier, named `<domain>-<purpose>-<tier>`, for example `customer-request-medium`.
 
| Purpose | Partitions | Carries |
|---|---|---|
| `request` | 4 | Work for the worker to process |
| `response` | 4 | Results returned to the caller |
| `retry` | 4 | Failed messages waiting to be tried again |
| `error` | 2 | Failures recorded for investigation |
| `dlq` | 2 | Messages that failed after all retries |
| `audit` | 2 | A record of every action |
 
```mermaid
flowchart LR
    API["CoreApi"] --> REQ{{"request"}}
    REQ --> W["Worker-#lt;tier#gt;"]
    W -->|success| RES{{"response"}}
    W -->|failure| ERR{{"error"}}
    W -->|retryable failure| RET{{"retry"}}
    RET --> W
    W -->|retries exhausted| DLQ{{"dlq"}}
    API -.-> AUD{{"audit"}}
    W -.-> AUD
```
 
A new domain follows the same pattern, so monitoring, alerting and replay work identically everywhere.
 
**Why it matters:** teams spend their time on domain logic rather than plumbing, services stay consistent with each other, and engineers can move between domains without relearning conventions. The same approach is mirrored for Python services in the Python BFF SDK.
 
### 2.7 Config-driven workflow engine
 
Developers often get transaction handling, audit and approvals wrong. Kdr-JavaPlatform moves those decisions into configuration: each entity picks a **workflow code**, and the framework guarantees that the business write, the outbox event, the audit record and the approval steps stay consistent.
 
A workflow code combines an approval mode with outbox settings: `<ApprovalMode>:Outbox(<Audit>:<Workflow>)`.
 
| Workflow code | Behaviour |
|---|---|
| `DefaultAutoApprove:Outbox(NoAudit:NoWorkflow)` | Save, auto-approve and publish the event, without audit |
| `DefaultAutoApprove:Outbox(WithAudit:NoWorkflow)` | Same, with an audit record |
| `SimpleApprovalWorkflow:Outbox(WithAudit:NoWorkflow)` | Human approval steps, with audit |
| `SimpleApprovalWorkflow:Outbox(WithAudit:WithWorkflow)` | Human approval steps, with audit and the full workflow applied |
 
`NoWorkflow` exists for flexibility, for example an initial data load that must skip approval steps the first time data is loaded.
 
**Step types**
 
| Type | Steps |
|---|---|
| Start steps | `BATCH_START`, `CHUNK_START` |
| User actions | `INITIAL_DRAFT`, `SEND_FOR_REVIEW`, `START_REVIEW`, `SEND_FOR_CORRECTION` |
| System steps | `AUTO_APPROVE`, `APPROVE`, `REJECT` |
| Alerts | `APPROVAL_ALERT`, `REJECTION_ALERT` |
| End steps | `END_SUCCESS`, `END_REJECT`, `END_FAILED`, `END_ERROR`, `END_CANCEL`, `END_EXPIRED`, `END_TERMINATE`, `END_ROLL_BACK` |
 
**Simple approval workflow**
 
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> SentForReview: send for review
    SentForReview --> ReviewInProgress: start review
    ReviewInProgress --> Approved: approve
    ReviewInProgress --> Rejected: reject
    ReviewInProgress --> SentForCorrection: send for correction
    SentForCorrection --> SentForReview: send for review
    SentForCorrection --> Cancelled: cancel
    Approved --> [*]: approval alert
    Rejected --> [*]: rejection alert
    Cancelled --> [*]
```
 
Each step defines which user actions are allowed next, so the UI only offers valid actions and the backend rejects anything else. Steps and workflows are data (`UPSERT` rows), so a new workflow is added by configuration rather than code.
 
**Event delivery: critical or deferrable**
 
Each workflow also declares whether its event must go out immediately or can wait:
 
| Mode | Behavior | Example |
|---|---|---|
| **Critical** | If the event can't be sent, the whole action fails and rolls back | Password reset: no email, no password change |
| **Deferrable** | The action succeeds; the outbox relay or a batch job sends the event later | Order placed during a queue or region outage |
 
**Degraded mode.** Because the business write and the outbox row are saved in one transaction, a deferrable action is never lost when Kafka or a region is unavailable. The event is sent when the queue is back, or from the other region. If it still can't complete in the allowed time, compensation logic cancels or reverses the action cleanly.
 
**Planned for production:** daily reconciliation jobs that compare source and target data and flag anything out of sync.
 
 
---
 
## Part 3: UI and API layer
 
### 3.1 UI monorepo (kdr-user-interface)
 
One TypeScript monorepo (`kdr-app/packages`) holds every front end, separate from the BFF and AI code in `kdr-bff-platform`. Shared packages carry auth, tenant context, UI components and domain logic, so each app adds only its own screens.
 
| App type | Framework | Why |
|---|---|---|
| **Customer-facing sites** (for example `customer-site`) | Next.js + React | Server-side rendering for fast first load and search-engine visibility |
| **Internal apps** (for example `admin-web` and the `entops` apps) | React + Vite | Fast builds and a simple single-page app for signed-in staff |
 
| Group | Packages | Purpose |
|---|---|---|
| **Shared foundations** | `common-core`, `common-ui`, `common-web-nextjs`, `common-web-vite` | Core logic, UI components, the Next.js shell for customer-facing sites and the Vite shell for internal apps |
| **Shared domain logic** | `common-admin`, `common-customer`, `common-vendor` | Domain models and API clients reused across apps |
| **Admin** | `admin-web` | Platform admin console (see 3.2) |
| **Customer** | `customer-site`, `customer-entops` | Customer-facing site and operations app |
| **Vendor** | `vendor-web`, `vendor-entops` | Vendor web app and operations app |
| **Other** | `itinfra-desktop`, `portfolio-web` | IT infrastructure desktop app (Tauri) and portfolio site |
 
The web apps are the demo focus. New apps reuse the same shared packages, so adding one is mostly building its screens rather than new architecture.
 
### 3.2 Admin console
 
`admin-web` is a config-driven console for every service in the platform. An administrator picks a service (Security Admin, or the Core or AI service of Customer, Vendor and Inventory) and manages it from one place:
 
- **API config:** endpoint and service settings
- **Agent settings:** agent configuration for AI services
- **User app access:** which users and groups can use which apps
- **Master data and workflow:** reference data and workflow settings
- **Users and account settings:** user info, language and region, sign-in
 
### 3.3 BFF layer
 
Like the Java services, every domain has **two BFFs**: one for business and one for AI.
 
| BFF | Example | Responsibility |
|---|---|---|
| **Core BFF, public** | `bff-customer-external` | Business APIs for the public portal (GraphQL, REST, direct reads); calls the customer, inventory and auth services; mounts the **MCP server** so agents can use business operations as tools |
| **Core BFF, entops** | `bff-entops-internal` | The same services for the internal operations apps, in admin mode; mounts its own **MCP server**; currently shared by all domains |
| **AI BFF** | `ai-<domain>-external`, `ai-entops-internal` | AI APIs: LangGraph workflows, chat and the **MCP client**; quick to set up for each app |
 
- Core BFFs and AI BFFs exist for customer, vendor and inventory (external) and entops (internal)
- `bff-crm-mcp` shows how a third-party system without its own MCP server is wrapped so agents can use it
- All BFFs are built on **FastAPI** and the shared `kdr-lib-bff` SDK, which standardizes routing, request aggregation and auth propagation, the Python counterpart of Kdr-JavaPlatform
- The UI talks to one stable API per domain while the services behind it evolve
 
### 3.4 Request flow and security
 
Kong enforces authentication, RBAC and per-tenant policy at the edge; Keycloak issues the tokens.
 
```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as React UI
    participant KC as Keycloak
    participant K as Kong Gateway
    participant B as FastAPI BFF
    participant O as Orchestrator
    participant M as MCP tool
    participant L as Audit log
 
    U->>UI: Submit task
    UI->>KC: OIDC sign-in
    KC-->>UI: Access token with tenant and roles
    UI->>K: Request with bearer token
    K->>K: Validate JWT, apply RBAC and tenant policy
    K->>B: Forward with identity context
    B->>O: Start workflow for tenant
    O->>O: Check agent's permitted tools
    O->>M: Invoke tool
    M-->>O: Tool result
    O->>L: Record agent action, tool call and model call
    O-->>B: Status or approval interrupt
    B-->>UI: Task status
```
 
---
 
## Shared foundations: data, infrastructure, observability
 
- **Polyglot persistence:** PostgreSQL (with pgvector), MongoDB, MySQL, Redis, Elasticsearch, ChromaDB
- **Search:** Elasticsearch in the local demo; Amazon OpenSearch on AWS, behind the same search interface
- **Secrets:** Infisical, self-hosted, so no secrets live in code or `.env` files
- **Data pipelines:** Airflow + Spark batch and CDC (Debezium) pipelines for real-time data sync
- **Observability:** OpenTelemetry/OTLP, Prometheus, Grafana, Tempo, Loki and Promtail for logs, OpenSearch for log search
- **Infrastructure:** Terraform modules for AWS (EKS) and Azure (AKS); the same platform runs on on-prem Kubernetes
 
```mermaid
flowchart TB
    subgraph RA["Region A: EKS or AKS"]
        A1["Platform services"] --- KA{{"Kafka"}}
    end
    subgraph RB["Region B: EKS or AKS"]
        B1["Platform services"] --- KB{{"Kafka"}}
    end
    subgraph AG["Air-gapped site: any Kubernetes"]
        C1["Platform services"] --- LLM["Self-hosted OSS models"]
    end
    KA -.->|cross-region replication| KB
    TF["Terraform module library<br/>network · security · cluster · load balancing"]
    TF --> A1
    TF --> B1
    TF --> C1
```
 
---
 
## Local development environment
 
The whole platform runs locally on OrbStack as a set of Docker Compose stacks that mirror production:
 
| Stack | Containers |
|---|---|
| `02-kdr-localdb` | PostgreSQL 17 + pgvector, MongoDB 8, MySQL 9, Redis, ChromaDB |
| `03-kdr-kafka` | Kafka 3.7 clusters `kafka-kdr-us-east` and `kafka-kdr-us-west` (multi-region), Kafka UI |
| `04-kdr-services` | Keycloak 26, Kong 3.9 with migrations |
| `05-kdr-secret` | Infisical, behind Caddy for HTTPS |
| `06-kdr-observability-v3` | OpenTelemetry Collector, Prometheus, Grafana, Tempo, Loki, Promtail, OpenSearch and OpenSearch Dashboards |
| `kdr-gitlab-local` | Self-hosted GitLab EE and GitLab Runner for CI/CD |
 
---
 
## Source repositories
 
The code is split across six private repositories, **available for review on request**:
 
| Repository | Language | Contents |
|---|---|---|
| `kdr-java-platform` | Java | Kdr-JavaPlatform and the domain and security services (Part 2) |
| `kdr-bff-platform` | Python | BFFs, AI APIs, MCP server and client, shared Python libraries (Parts 1 and 3) |
| `kdr-user-interface` | TypeScript | UI monorepo: web, admin and desktop apps (Part 3) |
| `kdr-infra-platform` | HCL | Terraform modules for AWS, Azure and on-prem Kubernetes |
| `kdr-data-pipeline` | Python | Airflow, Spark and CDC pipelines |
| `kdr-project-info` | Docs | Project documentation and index |
 
---
 
## Tech stack
 
| Part | Technologies |
|---|---|
| **AI platform** | LangGraph, MCP (server and client), RAG, pgvector, ChromaDB, Django, OpenAI / Anthropic / Azure OpenAI / OSS models |
| **Java services** | Java, Spring Boot, Kdr-JavaPlatform, Kafka, Debezium, multi-module build, Logback |
| **UI and API** | TypeScript, React, Vite, Next.js, Tauri, FastAPI, GraphQL, REST, Kong API Gateway, Keycloak, OAuth2, OIDC, JWT, RBAC |
| **Data** | PostgreSQL, MongoDB, MySQL, Redis, Elasticsearch, OpenSearch, Airflow, Spark |
| **Observability** | OpenTelemetry (OTLP), Prometheus, Grafana, Tempo, Loki, Promtail |
| **Security and secrets** | Keycloak, Kong, Infisical, Caddy, Redis sessions |
| **Infrastructure and CI/CD** | Docker, OrbStack, Kubernetes (EKS, AKS), Terraform, AWS, Azure, self-hosted GitLab CI |
 
---
 
## Design decisions
 
Short records of the main choices and what they cost.
 
### AI platform
 
**1. LangGraph for orchestration**
*Why:* agent workflows need explicit state, branching, checkpoints and the ability to pause and resume, and a graph model makes those visible and testable. Human approval becomes a node in the graph.
*Trade-off:* more upfront structure than a free-form agent loop.
 
**2. pgvector instead of a separate vector database**
*Why:* one fewer system to run, secure and replicate, which matters most in air-gapped installs. Embeddings live next to the relational data they describe, under the same tenant isolation and backup story.
*Trade-off:* at very large scale a dedicated vector store may outperform it; the retrieval interface keeps that swap possible.
 
**3. MCP as the tool integration layer**
*Why:* one standard contract for both the platform's own tools and external tool providers. Agents don't care where a tool lives, and access control applies uniformly.
*Trade-off:* an extra protocol hop compared with direct function calls.
 
**4. A model provider SDK with per-step model selection**
*Why:* tenants differ in which providers they're allowed to use, and air-gapped sites can only use self-hosted models. Choosing the model per step also lets cheap models handle routine steps while stronger models handle planning.
*Trade-off:* the abstraction has to track provider differences in features such as tool calling and streaming.
 
**5. JSON workflow definitions with plugin guardrails**
*Why:* developers describe a workflow instead of coding a graph, so new workflows and protection layers ship as configuration, and every workflow gets the same base steps, guardrails and audit.
*Trade-off:* the JSON format covers the common patterns; anything unusual needs a new plugin or node written in code first.
 
### Java services
 
**6. Outbox, Saga and idempotent consumers instead of distributed transactions**
*Why:* services own their data, and the Outbox pattern removes the dual-write problem between the database and Kafka. Sagas with compensating actions replace two-phase commit; DLQs isolate bad messages. Each workflow chooses critical or deferrable delivery, so consistency is decided per business case.
*Trade-off:* eventual consistency, which has to be designed for in the UI and in workflows.
 
**7. Shared platform SDKs (Kdr-JavaPlatform, Python BFF SDK)**
*Why:* security, logging, auditing, messaging and tracing are solved once and inherited by every service, so new services start consistent and production-ready.
*Trade-off:* the SDKs need versioning discipline, because a change reaches every service.
 
**8. Separate API, priority-tier and batch workers**
*Why:* each workload scales on its own: critical work never waits behind lower tiers, and heavy batch jobs can't slow down interactive requests. Tiers are configuration, so adding one needs no code.
*Trade-off:* more deployable units to run and monitor.
 
### UI and API layer
 
**9. A BFF between the UI and everything else**
*Why:* the UI talks to one stable API while orchestration and business services evolve behind it, so services can be migrated incrementally without breaking clients.
*Trade-off:* another service to own; kept thin on purpose.
 
**10. Kong and Keycloak for identity and policy**
*Why:* both are self-hostable (a hard requirement for air-gapped deployment), standards-based, and keep auth out of application code. Tenant and role claims in the token drive policy all the way down.
*Trade-off:* more moving parts than a managed cloud identity service.
 
### Infrastructure
 
**11. Cloud-agnostic Terraform modules**
*Why:* the same platform has to run on AWS, Azure or on-prem Kubernetes without forks.
*Trade-off:* fewer cloud-specific managed-service shortcuts.
 
---
 
## Contact
 
The source code is in a private repository. **It is available for review on request**, for example as part of a technical interview or code walkthrough.
 
- LinkedIn: [Dipti Murkar](https://www.linkedin.com/in/dipti-murkar-19974046)
- Email: diptimurkar8@gmail.com
 
© Dipti Murkar. All rights reserved. This repository contains documentation only; no license is granted to reproduce the described system.
 
