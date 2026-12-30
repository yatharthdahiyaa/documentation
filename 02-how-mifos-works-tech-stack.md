# 02 — How Mifos Works: Architecture & Tech Stack

Mifos follows an **API-first, headless, modular architecture**. Instead of one locked-in monolith, institutions combine open-source building blocks depending on whether they are a microfinance institution (MFI), cooperative/SACCO, neobank, digital lender, or government cash-transfer (G2P) program.

## 1. End-to-End Architecture

```mermaid
flowchart TB
    subgraph Channels["User & AI Channels"]
        WebAng["openMF/web-app (Angular Staff UI)"]
        WebReact["openMF/mifos-x-web-app-react (React 19 Staff UI)"]
        Mobile["openMF/mifos-mobile & Android/KMP Clients"]
        Copilot["Copilot / Claude / n8n via openMF/mcp-mifosx"]
    end

    subgraph Orchestration["Interoperability & Orchestration"]
        PH["Payment Hub EE (Zeebe / Kafka / Connectors)"]
    end

    subgraph Core["System of Record"]
        Fineract["Apache Fineract (Java / Spring Boot REST API)"]
        DB["PostgreSQL (primary) / MySQL / MariaDB"]
    end

    subgraph DPI["External Rails & DPI Stack"]
        Switch["Mojaloop / GSMA Mobile Money / QR / Bulk Rails"]
        ID["MOSIP (Digital Identity) & OpenG2P / OpenSPP"]
    end

    Channels --> Fineract
    Copilot --> PH
    Fineract --> DB
    PH <--> Fineract
    PH <--> Switch
    PH <--> ID
    Gazelle["Mifos Gazelle (Bash/Python/Docker/K8s Deployment Layer)"] -. deploys .-> Core
    Gazelle -. deploys .-> Orchestration
```

## 2. Core Building Blocks

### A. Apache Fineract (Core Banking Engine)
- **Role:** Authoritative system of record — manages clients, groups, centers, loans, savings, fixed/recurring deposits, shares, charges, and real-time double-entry accounting.
- **Architecture:** Headless REST API, multi-tenant data isolation (separate tenant databases on a shared cluster), containerized for Docker/Kubernetes.
- **Stack:** Java, Spring Boot, Gradle/Maven, PostgreSQL (primary upstream standard; MySQL/MariaDB also supported).

### B. Mifos X Frontends (`openMF`)
- **`openMF/web-app`:** Mature Angular-based staff portal currently used in production deployments.
- **`openMF/mifos-x-web-app-react`:** Modern React 19 + TypeScript + Vite + Tailwind CSS v4 + ShadCN UI rewrite (started as GSoC 2025; actively migrating features from Angular). Auto-generates its Axios TypeScript client directly from Fineract's OpenAPI spec (`fineract.yaml`).
- **`openMF/mifos-mobile` & Android/KMP clients:** End-client self-service mobile banking and wallet apps (Kotlin / Kotlin Multiplatform).

### C. Payment Hub EE (Interoperability & Payment Orchestration)
- **Role:** Middleware sitting between core banking systems (Fineract), external channels, and real-time payment switches (Mojaloop, GSMA Mobile Money, QR, bulk/G2P disbursements).
- **Architecture:** Microservices, event-driven, BPMN workflow orchestration with async routing and failure compensation.
- **Stack:** Camunda Zeebe (workflow engine; Netflix Conductor also used in some DPG configurations), RocksDB (embedded orchestrator state), Apache Kafka (event streaming), Java connector microservices (`ph-ee-connector-*`), MySQL (transaction tracking), Elasticsearch (search/audit), Prometheus (monitoring).

### D. Mifos Gazelle (DPI-as-a-Service Deployment)
- **Role:** One-command infrastructure orchestrator packaging Fineract, Payment Hub EE, and companion DPGs (such as OpenG2P / OpenSPP) together.
- **Stack:** Bash, Python, Docker Compose / Kubernetes operators, INI/YAML profile configurations.

### E. `openMF/mcp-mifosx` (AI & Agentic Banking Layer)
- **Role:** Bridges Mifos X / Apache Fineract data with LLMs and autonomous agents using Anthropic's **Model Context Protocol (MCP)**.
- **Stack:** Multi-language MCP server implementations (including Python/FastMCP, Java/Quarkus, Go, Rust) + Agentic Gateway supporting `stdio` / `SSE` transports for Copilot chat panels, Claude Code, and automation tools like n8n.

## 3. Typical Transaction Flow (Example: G2P Transfer or Repayment)
1. Request enters from a staff web app, mobile wallet, or government G2P channel.
2. **Payment Hub EE** starts an async BPMN workflow in Zeebe and tracks transaction state/errors.
3. Connectors call **Apache Fineract** REST APIs to validate balances, apply rules, and record double-entry bookkeeping entries in PostgreSQL.
4. External switches (e.g., Mojaloop / mobile money) settle funds if crossing institutions.
5. **Gazelle** handles provisioning the containers, networking, brokers, and databases as a cohesive stack.
