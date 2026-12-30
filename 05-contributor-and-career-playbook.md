# 05 — Contributor & Career Playbook (Turning This Into Results)

Since you are already actively contributing to **`openMF/mifos-x-web-app-react`** (e.g., `MXWAR-520` / PR `#451` and `MXWAR-487` / PR `#452`), here is how to turn that momentum into real career or business upside.

## 1. Short-Term (Weeks 1–4): Build Trust Fast
- Follow the exact `CONTRIBUTING.md` 7-step workflow: Slack `#web-app` → Jira `MXWAR-*` → 1 clean squashed commit per PR targeting `dev` → Before/After screenshots → unit tests.
- Focus on **high-signal, clean PRs**: bug fixes with Vitest tests, Playwright specs, and completing Angular-to-React migration gaps.
- Leave helpful code review comments when you spot real bugs in open PRs (e.g., the `FrequentPostings.tsx` `createGLJournalEntry(formData.office, payload)` argument bug).
- **Avoid** clicking GitHub's "Update branch" button — rebase locally so `single-commit-check.yml` stays green.

## 2. Medium-Term (Months 2–4): Stand Out Across the Ecosystem
Pick **one high-leverage track** alongside React contributions:

| Track | Repos to Learn | Career / Income Path |
| --- | --- | --- |
| **GSoC / Fellowship** | `mifos-x-web-app-react`, `mcp-mifosx`, `fineract` | Stipend + strong open-source resume credential + mentorship from core maintainers. |
| **Fintech Frontend Engineer** | `mifos-x-web-app-react`, `web-app`, OpenAPI SDK | Roles at neobanks, lending startups, and Fineract partners (real domain fluency in loans, accounting, RBAC, 2FA/OIDC). |
| **AI + Banking Engineer** | `openMF/mcp-mifosx` + React Copilot panel | One of the rarest intersections right now: **MCP + core banking + safety guardrails + agentic workflows**. |
| **Fineract Integrator / Freelancer** | `apache/fineract`, `ph-ee-*`, `mifos-gazelle` | Paid deployments, custom connectors, data migrations, and SLA retainers for MFIs/SACCOs/NBFCs. |

## 3. Long-Term (6–18 Months): Startup / Agency Angles
If you want to build a **profitable business** on Mifos:
1. **Pick a narrow geography + vertical** (e.g., small cooperative societies, SME invoice lenders, or micro-NBFCs in one country).
2. **Automate deployment** using Docker/Kubernetes + `mifos-gazelle` + monitoring + backups so onboarding a new client takes hours instead of weeks.
3. **Add one proprietary differentiator** clients happily pay monthly for (local KYC/UPI/M-Pesa integration, automated WhatsApp collections, AI credit/statement analysis via `mcp-mifosx`, or regulatory reporting templates).
4. **Charge recurring SaaS + SLA**, not just one-off setup hours.
5. **Join the partner ecosystem** once you have a working production reference deployment.

## 4. Active Mifos References
- Active React repo: `https://github.com/openMF/mifos-x-web-app-react`
- Open PRs submitted so far:
  - PR `#451` — `MXWAR-520: Use preference id when navigating from Account Number Preferences`
  - PR `#452` — `MXWAR-487: Hide Applications menu for non-active clients`
