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
[![Email](https://img.shields.io/badge/Email-Contacto%20Directo-0078D4?style=for-the-badge)](mailto:eduardo_maytorenar@outlook.com)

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

## Perfil de Ingeniería

Ingeniero de software **Full-Stack & Mobile** especializado en arquitecturas empresariales de producción con **.NET 9 (C#), ASP.NET Core, Blazor, Angular 19, React 19, Flutter 3 y Microsoft SQL Server**, complementado con **TypeScript y Node.js** para sistemas de red de alto rendimiento y herramientas de análisis estático.

Mi enfoque combina **arquitectura limpia, integridad transaccional y observabilidad en producción**:

- **Arquitectura empresarial y Clean Architecture:** Separación estricta de capas (`Domain`, `Application`, `Infrastructure`, `Api`/`Web`), contratos con `FluentValidation`, errores estandarizados **RFC 7807 (`ProblemDetails`)** y migraciones reproducibles con EF Core + Dapper.
- **Datos y consistencia transaccional:** SQL Server con transacciones ACID, vistas indexadas, inserciones masivas concurrentes con **Table-Valued Parameters (TVP)**, aislamiento multi-tenant y precisión decimal exacta en flujos financieros.
- **Tiempo real, Offline-First y Observabilidad:** Streaming en vivo con **SignalR**, detección estadística de anomalías (Z-Score), sincronización móvil **Local-First** (Drift SQLite + resolución de conflictos) e instrumentación **OpenTelemetry + Prometheus/Grafana** con pruebas unitarias, integración y **Playwright E2E**.

---

## Proyectos Estrella (.NET 9 · Web · Móvil · SQL Server)

| Proyecto | Stack Principal | Capacidades Clave de Ingeniería | Estado CI |
| :--- | :--- | :--- | :---: |
| **[OpsCore — Enterprise Operations Portal](https://github.com/Eduardomr1/enterprise-operations-portal)** | `.NET 9` · `Blazor` · `EF Core + Dapper` · `SQL Server` · `OpenTelemetry` · `Playwright` | ERP operativo y financiero con JWT + Refresh Token rotation, gobierno de proveedores, pronóstico de burn-rate, políticas de aprobación multinivel, webhooks HMAC (Monday/Wrike), Audit Trail y `/metrics` | [![OpsCore CI](https://github.com/Eduardomr1/enterprise-operations-portal/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/enterprise-operations-portal/actions/workflows/ci.yml) |
| **[PulseTrack Telemetry Engine](https://github.com/Eduardomr1/pulsetrack-telemetry-engine)** | `.NET 9` · `Worker Services` · `SignalR` · `React 19` · `SQL Server TVP` · `Prometheus/Grafana` | Plataforma de telemetría de APIs y sockets TCP en tiempo real: ingesta concurrente por lotes TVP, SLO / Error-Budget Burn-Rate, ventanas de mantenimiento, detección de anomalías Z-Score, alertas HMAC y exportación CSV | [![PulseTrack CI](https://github.com/Eduardomr1/pulsetrack-telemetry-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/pulsetrack-telemetry-engine/actions/workflows/ci.yml) |
| **[FieldSync — Flutter Offline Sync Suite](https://github.com/Eduardomr1/flutter-offline-sync-suite)** | `Flutter 3` · `Drift SQLite` · `Riverpod` · `.NET 9` · `SQL Server` · `OpenTelemetry` | App móvil Local-First para operaciones de campo: cola de sincronización offline idempotente, delta pull con tombstones, adjuntos por SHA-256, heartbeat de dispositivos y auditoría de resolución de conflictos | [![FieldSync CI](https://github.com/Eduardomr1/flutter-offline-sync-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/flutter-offline-sync-suite/actions/workflows/ci.yml) |
| **[FinOpsCore — Cloud Cost Governance Engine](https://github.com/Eduardomr1/cloud-finops-governance-engine)** | `.NET 9` · `Angular 19 (Signals)` · `EF Core + Dapper` · `SQL Server` · `OpenTelemetry` | Plataforma FinOps multi-cloud (AWS, Azure, GCP): ingesta FOCUS/CSV, presupuestos por centro de costos, motor de detección de recursos huérfanos, recomendaciones de ahorro y exportación ejecutiva | [![FinOpsCore CI](https://github.com/Eduardomr1/cloud-finops-governance-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/cloud-finops-governance-engine/actions/workflows/ci.yml) |
| **[DocIntel — Multi-Tenant Document Intelligence & RAG](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag)** | `.NET 9` · `React 19` · `Hybrid BM25 + Vector RRF` · `SQL Server` · `OpenTelemetry` | Motor RAG multi-tenant con aislamiento estricto (`X-Tenant-Id` + Global Query Filters), chunking semántico, búsqueda híbrida Reciprocal Rank Fusion (RRF) con citas por página y control de cuotas de tokens (`429`) | [![DocIntel CI](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardomr1/multitenant-doc-intelligence-rag/actions/workflows/ci.yml) |

---

## Tecnologías Clave

| Área | Stack y Tecnologías | Enfoque Arquitectónico |
| :--- | :--- | :--- |
| **Backend & Enterprise** | ![.NET 9](https://img.shields.io/badge/.NET%209-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Clean Architecture, Worker Services, SignalR, RFC 7807, FluentValidation, concurrencia asíncrona |
| **Frontend Web** | ![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white) ![Angular](https://img.shields.io/badge/Angular%2019-DD0031?style=flat-square&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) | Componentes modulares por features, Angular Signals, dashboards en tiempo real, estado predecible |
| **Desarrollo Móvil** | ![Flutter](https://img.shields.io/badge/Flutter%203-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![SQLite / Drift](https://img.shields.io/badge/SQLite%20%2F%20Drift-003B57?style=flat-square&logo=sqlite&logoColor=white) | Arquitectura Local-First, sincronización offline determinista, colas Outbox, Riverpod |
| **Bases de Datos & Storage** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square) ![EF Core](https://img.shields.io/badge/EF%20Core%209-512BD4?style=flat-square) ![Dapper](https://img.shields.io/badge/Dapper-1E293B?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis / RESP2](https://img.shields.io/badge/Redis%20%2F%20RESP2-DC382D?style=flat-square&logo=redis&logoColor=white) | T-SQL idempotente, vistas indexadas, TVP batching, transacciones ACID, persistencia AOF/RDB |
| **Observabilidad, QA & DevOps** | ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) | Métricas `/metrics`, dashboards aprovisionados, CI/CD automatizado, pruebas Unit + Integration + E2E |

---

## Sistemas de Bajo Nivel, Compiladores y Tooling

Además de la suite empresarial en `.NET 9`, desarrollo motores de red, análisis estático y herramientas CLI:

- **[RESP Key-Value Storage Engine](https://github.com/Eduardomr1/resp-kv-store):** Motor clave-valor en memoria compatible con protocolo **RESP2** sobre sockets TCP nativos (`35,152 ops/sec` con pipelining, cero dependencias externas, SkipList, Streams, AOF/RDB v11 con CRC64, `MULTI`/`EXEC`/`WATCH` y estructuras probabilísticas).
- **[Vigía](https://github.com/Eduardomr1/vigia):** CLI de análisis estático sobre la **TypeScript Compiler API (AST)** con emisión de diagnósticos **OASIS SARIF v2.1.0** integrado a GitHub Code Scanning.
- **[AgentGuard](https://github.com/Eduardomr1/agentguard):** Librería TypeScript, CLI y servidor **MCP (JSON-RPC 2.0)** para auditoría de prompts y salidas de LLMs (inyección de prompts, detección de secretos/PII, validación JSON Schema y salida SARIF).
- **[Control de Gastos](https://github.com/Eduardomr1/control-de-gastos) & [AgendaCitas](https://github.com/Eduardomr1/agendacitas):** Aplicaciones Local-First y SaaS multi-tenant enfocadas en aritmética exacta en centavos enteros y reservas atómicas anti-colisión.

---

## Métricas y Garantías de Ingeniería

| Dimensión | Capacidad Verificada | Sistemas de Referencia |
| :--- | :--- | :--- |
| **Cobertura y CI/CD** | Suites automatizadas en **GitHub Actions** (`.NET 9`, `Blazor`, `Angular 19`, `React 19 / Vitest`, `Flutter 3`) + **Playwright E2E** | `OpsCore`, `PulseTrack`, `FieldSync`, `FinOpsCore`, `DocIntel` |
| **Observabilidad de Producción** | Instrumentación **OpenTelemetry** (`/metrics` Prometheus), dashboards **Grafana** aprovisionados, SLO Burn-Rate y alertas **Z-Score** | `PulseTrack`, `OpsCore`, `FieldSync` |
| **Integridad SQL Server** | Scripts `.sql` **2x idempotentes**, vistas indexadas, transacciones ACID y batching concurrente con **TVP** | `OpsCore`, `PulseTrack`, `FieldSync`, `FinOpsCore` |
| **Throughput (Pipelining TCP)** | **35,152 ops/sec** (~28 µs/op en lotes de 50,000 comandos) con cero dependencias externas | `RESP Key-Value Engine` |
| **Análisis Estático y Seguridad** | Recorrido AST en *TypeScript Compiler API* y reportes **OASIS SARIF v2.1.0** para PRs y LLMs | `Vigía` & `AgentGuard` |

---

## Contacto Profesional

Disponible para oportunidades como **Senior Software Engineer**, **Full-Stack Developer (.NET / C# / Blazor / Angular / React)** o **Mobile Engineer (Flutter)** en equipos enfocados en arquitectura limpia, rendimiento y escalabilidad.

- **Email:** [eduardo_maytorenar@outlook.com](mailto:eduardo_maytorenar@outlook.com)
- **LinkedIn:** [linkedin.com/in/eduardo-maytorena](https://www.linkedin.com/in/eduardo-maytorena)
- **Portafolio:** [eduardomr1.github.io](https://eduardomr1.github.io)
- **GitHub:** [github.com/Eduardomr1](https://github.com/Eduardomr1)
- **Ubicación:** Culiacán, Sinaloa, México (MST / UTC-7) — *Remoto, Híbrido o Presencial*
- **Idiomas:** Español (Nativo) · Inglés (Profesional técnico)

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=60a5fa&text_color=94a3b8">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=default&hide_border=true&bg_color=f8fafc&title_color=0284c7&icon_color=2563eb&text_color=475569">
  <img src="https://github-readme-stats.vercel.app/api?username=Eduardomr1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Estadísticas de GitHub de Eduardo Maytorena" width="49%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=94a3b8">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=default&hide_border=true&bg_color=f8fafc&title_color=0284c7&text_color=475569">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Eduardomr1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Lenguajes principales" width="49%">
</picture>

</div>
