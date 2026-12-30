# The Mifos Initiative — Complete Research Dossier

> Ready-to-read reference pack covering what Mifos is, how it works technically, how the nonprofit sustains itself, **how businesses and developers make money from it**, its global impact, and how you can build a career or product around it.

## Reading Order

| File | What You Will Learn |
| --- | --- |
| [01-organization-and-history.md](./01-organization-and-history.md) | Origins (Grameen Foundation → independent 501(c)(3)), mission, leadership, governance, Apache Fineract split, and licensing (`Apache 2.0` vs `MPL 2.0`). |
| [02-how-mifos-works-tech-stack.md](./02-how-mifos-works-tech-stack.md) | End-to-end architecture diagram covering Apache Fineract, Mifos X (Angular, React, Mobile), Payment Hub EE, Mifos Gazelle, DPI integrations, and `mcp-mifosx` AI/MCP. |
| [03-sustainability-and-profitability.md](./03-sustainability-and-profitability.md) | Nonprofit financials (Form 990 overview), why Mifos itself isn't for-profit, and the **5 ways companies make money** on Mifos/Fineract (with real case studies like Musoni & Fiter). |
| [04-impact-dpg-and-gsoc.md](./04-impact-dpg-and-gsoc.md) | Verified reach (65M+ clients, 500+ institutions, 70+ countries), Digital Public Goods (DPG/DPI) status, and Google Summer of Code involvement. |
| [05-contributor-and-career-playbook.md](./05-contributor-and-career-playbook.md) | Practical roadmap for turning contributions in `openMF/mifos-x-web-app-react` into GSoC, fintech roles, freelance consulting, or a SaaS product. |
| [06-agentic-mifos-sandbox-overview.md](./06-agentic-mifos-sandbox-overview.md) | Local **`agentic-mifos-sandbox`** overview: running services & ports, Direct vs. Commercial lending workflows, 6-layer guardrails, real vs. simulated components, and Windows gotchas. |
| [sources.md](./sources.md) | Official links and verification notes (including what to double-check before external presentations). |

## TL;DR — 60-Second Summary

- **What it is:** A U.S. **501(c)(3) tax-exempt nonprofit** headquartered in **Crescent City, California**, building free, open-source core banking and financial inclusion infrastructure.
- **Scale:** Powers financial services reaching **65M+ end-clients** across **500+ institutions** in **70+ countries**.
- **Core split:**
  - **Apache Fineract** (`Apache 2.0`) = headless Java/Spring Boot backend core banking engine, governed by the Apache Software Foundation (TLP since April 2017).
  - **Mifos X / Ecosystem** (many frontend/client components under `MPL 2.0`) = staff web apps (Angular `web-app` & React `mifos-x-web-app-react`), mobile apps, **Payment Hub EE**, **Mifos Gazelle**, and **`mcp-mifosx`** (AI/MCP).
- **Is Mifos profitable?**
  - **Mifos Initiative itself:** No — it's a nonprofit reinvesting ~99–100% of expenses into program services (~$2.7M–$2.8M annual revenue scale in public Form 990 filings, mostly program service revenue + grants/contributions).
  - **Companies building ON Mifos:** **Yes, very viable** — zero core licensing fees vs. legacy banking cores (like Temenos or Finacle) lets partners and fintechs profit via **SaaS/managed hosting, integration consulting, SLAs/support, custom plugins/eKYC/payment connectors, or lending/neobank interest & fee margins**.
