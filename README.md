<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Eduardo Maytorena - Software Engineer | Full-Stack & Mobile" src="./assets/header-dark.svg" width="100%">
</picture>

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Eduardomr1-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Eduardomr1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eduardo%20Maytorena-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eduardo-maytorena)
[![Portfolio](https://img.shields.io/badge/Portfolio-eduardomr1.github.io-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://eduardomr1.github.io)
[![Email](https://img.shields.io/badge/Email-Direct%20Contact-0078D4?style=for-the-badge)](mailto:eduardo_maytorenar@outlook.com)

<br/>

![.NET 9](https://img.shields.io/badge/.NET%209-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white)
![Angular 19](https://img.shields.io/badge/Angular%2019-DD0031?style=flat-square&logo=angular&logoColor=white)
![React 19](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Flutter 3](https://img.shields.io/badge/Flutter%203-02569B?style=flat-square&logo=flutter&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)

![Clean Architecture](https://img.shields.io/badge/Architecture-Clean%20%7C%20Local--First%20%7C%20Multi--Tenant-4338CA?style=flat-square)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Grafana%20%7C%20SLO-0F766E?style=flat-square)
![Availability](https://img.shields.io/badge/Status-Open%20to%20Software%20Engineering%20Roles-10B981?style=flat-square)

</div>

---

## Engineering Profile

**Full-Stack & Mobile Software Engineer** specializing in production enterprise architectures with **.NET 9 (C#), ASP.NET Core, Blazor, Angular 19, React 19, Flutter 3, and Microsoft SQL Server**, complemented by **TypeScript and Node.js** for high-throughput network systems and static analysis tooling.

My approach combines **clean architecture, transactional integrity, and production observability**:

- **Enterprise & Clean Architecture:** Strict layer separation (`Domain`, `Application`, `Infrastructure`, `Api`/`Web`), `FluentValidation` contracts, standardized **RFC 7807 (`ProblemDetails`)** error responses, and reproducible migrations with EF Core + Dapper.
- **Data & Transactional Integrity:** SQL Server with ACID transactions, indexed views, concurrent bulk ingestion using **Table-Valued Parameters (TVP)**, multi-tenant isolation, and exact decimal precision across financial workflows.
- **Real-Time, Offline-First & Observability:** Live streaming via **SignalR**, statistical anomaly detection (Z-Score), **Local-First** mobile synchronization (Drift SQLite + conflict resolution), and **OpenTelemetry + Prometheus/Grafana** instrumentation backed by unit, integration, and **Playwright E2E** test suites.

---

## Flagship Projects (.NET 9 · Web · Mobile · SQL Server)

| Project | Core Stack | Key Engineering Capabilities | CI Status |
| :--- | :--- | :--- | :---: |
| **[OpsCore — Enterprise Operations Portal](https://github.com/Eduardomr1/enterprise-operations-portal)** | `.NET 9` · `Blazor` · `EF Core + Dapper` · `SQL Server` · `OpenTelemetry` · `Playwright` | Operational & financial ERP featuring JWT + Refresh Token rotation, vendor governance, burn-rate forecasting, multi-level approval policies, HMAC webhooks (Monday/Wrike), Audit Trail, and `/metrics` | [![OpsCore CI](https://github.com/Eduardomr1/enterprise-operations-portal/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/enterprise-operations-portal/actions/workflows/ci.yml) |
| **[PulseTrack Telemetry Engine](https://github.com/Eduardomr1/pulsetrack-telemetry-engine)** | `.NET 9` · `Worker Services` · `SignalR` · `React 19` · `SQL Server TVP` · `Prometheus/Grafana` | Real-time API and TCP socket telemetry platform: concurrent TVP batch ingestion, SLO / Error-Budget Burn-Rate tracking, maintenance windows, Z-Score anomaly detection, HMAC alerts, and CSV export | [![PulseTrack CI](https://github.com/Eduardomr1/pulsetrack-telemetry-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/pulsetrack-telemetry-engine/actions/workflows/ci.yml) |
| **[FieldSync — Flutter Offline Sync Suite](https://github.com/Eduardomr1/flutter-offline-sync-suite)** | `Flutter 3` · `Drift SQLite` · `Riverpod` · `.NET 9` · `SQL Server` · `OpenTelemetry` | Local-First mobile app for field operations: idempotent offline sync queue, delta pull with tombstones, SHA-256 attachment verification, device heartbeat, and conflict-resolution audit log | [![FieldSync CI](https://github.com/Eduardomr1/flutter-offline-sync-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/flutter-offline-sync-suite/actions/workflows/ci.yml) |
| **[FinOpsCore — Cloud Cost Governance Engine](https://github.com/Eduardomr1/cloud-finops-governance-engine)** | `.NET 9` · `Angular 19 (Signals)` · `EF Core + Dapper` · `SQL Server` · `OpenTelemetry` | Multi-cloud FinOps platform (AWS, Azure, GCP): FOCUS/CSV ingestion, cost-center budgets, orphaned resource detection engine, savings recommendations, and executive exports | [![FinOpsCore CI](https://github.com/Eduardomr1/cloud-finops-governance-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/cloud-finops-governance-engine/actions/workflows/ci.yml) |
| **[DocIntel — Multi-Tenant Document Intelligence & RAG](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag)** | `.NET 9` · `React 19` · `Hybrid BM25 + Vector RRF` · `SQL Server` · `OpenTelemetry` | Multi-tenant RAG engine with strict isolation (`X-Tenant-Id` + Global Query Filters), semantic chunking, Reciprocal Rank Fusion (RRF) hybrid search with page-level citations, and token quota enforcement (`429`) | [![DocIntel CI](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag/actions/workflows/ci.yml) |

---

## Core Technologies

| Domain | Stack & Technologies | Architectural Focus |
| :--- | :--- | :--- |
| **Backend & Enterprise** | ![.NET 9](https://img.shields.io/badge/.NET%209-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Clean Architecture, Worker Services, SignalR, RFC 7807, FluentValidation, asynchronous concurrency |
| **Web Frontend** | ![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white) ![Angular](https://img.shields.io/badge/Angular%2019-DD0031?style=flat-square&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) | Feature-based modular components, Angular Signals, real-time dashboards, predictable state management |
| **Mobile Engineering** | ![Flutter](https://img.shields.io/badge/Flutter%203-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![SQLite / Drift](https://img.shields.io/badge/SQLite%20%2F%20Drift-003B57?style=flat-square&logo=sqlite&logoColor=white) | Local-First architecture, deterministic offline synchronization, Outbox queues, Riverpod |
| **Databases & Storage** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square) ![EF Core](https://img.shields.io/badge/EF%20Core%209-512BD4?style=flat-square) ![Dapper](https://img.shields.io/badge/Dapper-1E293B?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis / RESP2](https://img.shields.io/badge/Redis%20%2F%20RESP2-DC382D?style=flat-square&logo=redis&logoColor=white) | Idempotent T-SQL, indexed views, TVP batching, ACID transactions, AOF/RDB persistence |
| **Observability, QA & DevOps** | ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) | `/metrics` endpoints, provisioned dashboards, automated CI/CD, Unit + Integration + E2E testing |

---

## Low-Level Systems, Compilers & Tooling

Beyond the `.NET 9` enterprise suite, I build network engines, static analyzers, and developer CLI tools:

- **[RESP Key-Value Storage Engine](https://github.com/Eduardomr1/resp-kv-store):** In-memory key-value engine compatible with the **RESP2** protocol over native TCP sockets (`35,152 ops/sec` pipelined, zero external dependencies, SkipList, Streams, AOF/RDB v11 with CRC64, `MULTI`/`EXEC`/`WATCH`, and probabilistic data structures).
- **[Vigía](https://github.com/Eduardomr1/vigia):** Static analysis CLI built on the **TypeScript Compiler API (AST)** emitting **OASIS SARIF v2.1.0** diagnostics integrated with GitHub Code Scanning.
- **[AgentGuard](https://github.com/Eduardomr1/agentguard):** TypeScript library, CLI, and **MCP (JSON-RPC 2.0)** server for auditing LLM prompts and outputs (prompt injection detection, secrets/PII scanning, JSON Schema validation, and SARIF reporting).
- **[Control de Gastos (Expense Tracker)](https://github.com/Eduardomr1/control-de-gastos) & [AgendaCitas (Appointment Scheduler)](https://github.com/Eduardomr1/agendacitas):** Local-First and multi-tenant SaaS applications focused on exact integer-cent financial arithmetic and atomic collision-free scheduling.

---

## Engineering Metrics & Guarantees

| Dimension | Verified Capability | Reference Systems |
| :--- | :--- | :--- |
| **Coverage & CI/CD** | Automated **GitHub Actions** pipelines (`.NET 9`, `Blazor`, `Angular 19`, `React 19 / Vitest`, `Flutter 3`) + **Playwright E2E** | `OpsCore`, `PulseTrack`, `FieldSync`, `FinOpsCore`, `DocIntel` |
| **Production Observability** | **OpenTelemetry** instrumentation (`/metrics` Prometheus), provisioned **Grafana** dashboards, SLO Burn-Rate, and **Z-Score** alerts | `PulseTrack`, `OpsCore`, `FieldSync` |
| **SQL Server Integrity** | **2x idempotent** `.sql` scripts, indexed views, ACID transactions, and concurrent **TVP** batching | `OpsCore`, `PulseTrack`, `FieldSync`, `FinOpsCore` |
| **Throughput (TCP Pipelining)** | **35,152 ops/sec** (~28 µs/op across 50,000-command batches) with zero external dependencies | `RESP Key-Value Engine` |
| **Static Analysis & Security** | AST traversal via *TypeScript Compiler API* and **OASIS SARIF v2.1.0** reports for PRs and LLM pipelines | `Vigía` & `AgentGuard` |

---

## Professional Contact

Open to opportunities as a **Senior Software Engineer**, **Full-Stack Developer (.NET / C# / Blazor / Angular / React)**, or **Mobile Engineer (Flutter)** on teams focused on clean architecture, performance, and scalability.

- **Email:** [eduardo_maytorenar@outlook.com](mailto:eduardo_maytorenar@outlook.com)
- **LinkedIn:** [linkedin.com/in/eduardo-maytorena](https://www.linkedin.com/in/eduardo-maytorena)
- **Portfolio:** [eduardomr1.github.io](https://eduardomr1.github.io)
- **GitHub:** [github.com/Eduardomr1](https://github.com/Eduardomr1)
- **Location:** Culiacán, Sinaloa, Mexico (MST / UTC-7) — *Remote, Hybrid, or On-site*
- **Languages:** Spanish (Native) · English (Professional Technical)

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=60a5fa&text_color=94a3b8">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=default&hide_border=true&bg_color=f8fafc&title_color=0284c7&icon_color=2563eb&text_color=475569">
  <img src="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Eduardo Maytorena's GitHub Stats" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=94a3b8">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=default&hide_border=true&bg_color=f8fafc&title_color=0284c7&text_color=475569">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" width="49%">
</picture>

</div>
