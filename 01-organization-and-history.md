# 01 — Organization, History, Governance & Licensing

## 1. Mission & Vision

- **Official Mission:** *"To speed the elimination of poverty by coordinating a global community that builds, supports, and uses Mifos X, a free and open source platform that enables financial service providers to more effectively and efficiently deliver responsible financial services to the world's poor and unbanked."*
- **Guiding Vision:** Often framed around reaching **"3 Billion Maries"** — extending responsible, affordable digital financial services to the world's unbanked and underbanked population by replacing expensive proprietary banking cores with open-source building blocks.

## 2. Legal Status & Headquarters

- **Entity Type:** U.S. **501(c)(3)** tax-exempt public charity (nonprofit).
- **Headquarters:** Legally registered in the United States, with administrative operations based in **Crescent City, California**, operating as a globally distributed remote community.
- **Leadership:** Led by **Edward Cable** (President and CEO), with oversight from a Board of Directors (historically chaired by Paul Maritz during its early independent years) and technical/advisory boards.

## 3. Historical Timeline

| Year | Milestone |
| --- | --- |
| **2004** | Started inside the **Grameen Foundation**, conceptualized by James Dailey and Tapan Parikh. |
| **2006** | Officially launched as open-source software (*Micro Finance Open Source*). |
| **Oct 2011** | Grameen Foundation ended direct management; project spun out independently (initially incorporated in Washington State as *The Community for Open Source Microfinance / COSM*). Temporarily fiscally sponsored by the Software Freedom Conservancy. |
| **2013** | Secured direct **501(c)(3)** nonprofit public charity status. Rewrote the platform from scratch as **Mifos X** (API-first, cloud-native). |
| **Dec 2015** | Donated the core backend platform to the **Apache Software Foundation** Incubator, where it became **Apache Fineract**. |
| **Apr 2017** | Apache Fineract graduated to an **Apache Top-Level Project (TLP)** under independent ASF meritocratic governance. |
| **2020s–Present** | Expanded beyond microfinance into full **Digital Public Infrastructure (DPI)** — adding **Payment Hub EE**, **Mifos Gazelle**, **OpenG2P/MOSIP/Mojaloop** integrations, **React web app** modernization (`openMF/mifos-x-web-app-react`), and AI/agentic banking (`openMF/mcp-mifosx`). |

## 4. Mifos Initiative vs. Apache Fineract (Crucial Distinction)

Many newcomers confuse the two. Here is how they split cleanly:

| Dimension | Apache Fineract | The Mifos Initiative / Mifos X |
| --- | --- | --- |
| **Governance** | Apache Software Foundation (ASF) — independent TLP | The Mifos Initiative (501(c)(3) nonprofit) |
| **What it owns** | Headless backend core banking engine (REST APIs, ledgers, loans, savings, accounting, multi-tenancy) | User-facing distributions & ecosystem (Angular `web-app`, React `mifos-x-web-app-react`, mobile apps, Payment Hub EE, Gazelle, `mcp-mifosx`) |
| **Primary License** | **Apache License 2.0** (permissive — commercial closed-source extensions allowed) | **MPL 2.0** on many frontend/client repos (file-level copyleft — modifications to MPL files stay open, separate new files/services can have other terms; always check each repo's `LICENSE`) |
| **Role** | System of record / banking engine | Ready-to-use products, payment orchestration, DPI packaging, community & partner coordination |

## 5. How Governance Works Day-to-Day

- **Community-driven, not corporate top-down:** Contributors, local IT partners, financial institutions, and maintainers collaborate in public via Slack (`#web-app`, etc.), mailing lists, Jira (`mifosforge.jira.com`, e.g., project `MXWAR`), and GitHub (`github.com/openMF`).
- **Partner-led delivery:** Instead of hiring thousands of consultants internally, Mifos certifies and coordinates a global network of local IT partners and system integrators who deploy and customize Mifos on the ground.
- **Open standards & safeguards:** Aligns with the Digital Public Goods Alliance (DPGA) and the UN's Universal DPI Safeguards Framework.
