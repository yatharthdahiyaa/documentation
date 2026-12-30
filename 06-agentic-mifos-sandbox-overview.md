# 06 — Agentic Mifos Sandbox Overview (`openMF/mcp-mifosx`)

> Practical guide to the local **`agentic-mifos-sandbox`** stack (`projects/mcp-mifosx/agentic-mifos-sandbox/`): what each service does, how loans move through it, what is real vs. simulated, and Windows setup gotchas.

---

## 1. Big Picture

The sandbox is a self-contained, local **AI-assisted loan origination environment** built on top of Mifos X / Apache Fineract. It demonstrates how AI agents can participate in lending while **deterministic rules, RBAC guardrails, and a human loan officer** keep final control.

```mermaid
flowchart LR
  You(["You / Loan Officer"]) --> WebApp["Mifos X Web App (:4200)"]
  You --> GW["Agentic Gateway (:8080)"]
  You --> LOSUI["LOS API Docs (:8090/docs)"]
  WebApp --> Fineract["Apache Fineract (Core Bank)"]
  GW --> Lightning["OpenFn Lightning (:4000)"]
  Lightning --> Worker["OpenFn Worker"]
  Worker --> LOS["LOS (Leads & Pre-Fineract)"]
  Worker --> Fineract
  Worker -. "optional (--profile ollama)" .-> AI["Pi Agent + MCP + Ollama"]
```

---

## 2. Services, Ports & Logins

All secrets live in `projects/mcp-mifosx/agentic-mifos-sandbox/.env` (never commit `.env`).

| Service / URL | Containers | Role | Login (`.env` key) |
| --- | --- | --- | --- |
| **`http://localhost:4200/`** | `web-app`, `fineract`, `fineract-db` | **Core banking system of record** — clients, loans, savings, accounting, roles, and audit trail (no external IdP; nginx proxies to `https://fineract:8443`, tenant `default`). | `mifos` / `FINERACT_ADMIN_PASSWORD` (line 13) |
| **`http://localhost:4000/`** | `lightning`, `lightning-worker`, `lightning-db` | **Workflow orchestrator (OpenFn Lightning)** — runs multi-step lending jobs, webhooks, retries, and run history. | `LIGHTNING_ADMIN_EMAIL` / `LIGHTNING_ADMIN_PASSWORD` |
| **`http://localhost:8080`** | `gateway` | **Agentic Gateway (Loan API & human-review gate)** — tracks case state and exposes `/api/loans/*` and `/actuator/health`. | None (bound to `127.0.0.1` only) |
| **`http://localhost:8090/docs`** | `los`, `los-db` | **Loan Origination Service (LOS)** — manages leads/opportunities *before* Fineract, consents, ID uploads, dedup checks, and token-scoped audit logs. Health: `/health`. | **Authorize** → `LOS_OFFICER_TOKEN` |
| One-shot init jobs | `state-init`, `lightning-setup`, `bootstrap`, `lightning-webhook-auth` | Run once at startup and exit `0` — create the USD loan product (`1,000–100,000`, `1–60` months), scoped Fineract agent users/roles, OpenFn workflows, and webhook API keys. | — |
| Optional profiles (off by default) | `ollama`, `agent-decision`, `mcp-decision`, `conductor*` | Local LLM + vision model (`--profile ollama`) and alternate Conductor OSS engine on `:8100` (`--profile conductor`). | — |

---

## 3. Two Lending Workflows

### A. Direct Loan Flow (via Gateway `:8080`)
1. **Submit** (`POST /api/loans/submit`) → `OPENFN_TRIGGERED`
2. **Gather** → normalizes application and fetches simulated bank/credit data (`GATHERING_DATA`)
3. **Documents** → skipped on gateway path (no document volume mounted; handled in commercial flow instead)
4. **Assess** → deterministic income/expense/credit rules
5. **Decide** → `agent-decision` looks up Fineract history (`LLM_DECISION`), guarded by:
   - **Evidence gate** (answer counts only if Fineract was queried)
   - **Guardrail** (agent can never be more lenient than the rules)
   - **Fallback** (rules decide if the agent is off, unreachable, slow, or malformed)
6. **Human review** (`PENDING_HUMAN_REVIEW`) → officer approves/rejects via `POST /api/loans/{id}/review`
7. **Write-back** (`WRITING_TO_FINERACT` → `COMPLETED`) → creates client, loan, approval, and decision note as restricted `agent-writeback` user (cannot disburse or manage users)
8. **Stall** → cases with no progress for 15 minutes turn `FAILED`

### B. Commercial Flow (via LOS `:8090` + Lightning `:4000`)
Stages: `new → contacting → qualifying → documents → assessing → pre_approved → qualified → registered` (plus `paused` / `discarded` with reason codes).

- **Intake:** validates and deduplicates leads transactionally under advisory locks (`already_received`, `discarded` / `no_contact`, `possible_duplicate`, or `created`).
- **Eligibility:** reads loan product limits (`USD 1,000–100,000`, `1–60` monthly repayments) and checks Fineract arrears/open applications as `agent-eligibility`.
- **Identity document:** CURP image upload (PNG/JPEG ≤ 5 MB) + optional vision-model check (uses optimistic `compared` concurrency checks).
- **Assessment:** requires recorded bureau consent (`consent_missing` otherwise), runs rules + optional `agent-decision` with fallback.
- **Registration:** claims opportunity (15-min lease preventing conflicting edits/discards), writes client + CURP doc + *pending* loan application (never auto-approved — maker-checker stays with Credit), and links Fineract IDs back in LOS.

---

## 4. Six Defense-in-Depth Layers (Inside-Out)

1. **Agent runtime (`Pi`):** sees only its MCP server's tools (no shell, no files, no session files).
2. **MCP tool profile (`python/profiles.toml`):** allowlists exposed tools (`decision` is read-only).
3. **Fineract RBAC (`fineract-rbac.json`):** enforces per-agent permissions server-side (HTTP `403`).
4. **Network isolation:** internal Docker networks restrict which services reach Fineract, Ollama, and Postgres.
5. **OpenFn job logic:** evidence gate, guardrail, and deterministic fallback in code.
6. **Human approval:** humans approve every loan (and final disbursement/Credit approval).

---

## 5. What Is Real vs. Simulated (Without `--profile ollama`)

- **Real:** Apache Fineract + Postgres, OpenFn Lightning workflows & webhook API keys, LOS state machine/locking/consent checks/audit trail, Mifos X Web App, and Fineract RBAC roles.
- **Simulated / Disabled:**
  - `ollama`, `agent-decision`, and `mcp-decision` are **off** by default (saves ~15–20 GB disk and ~3–4 GB RAM) — deterministic rules decide automatically.
  - Credit bureau and bank data are **simulated** (in the commercial flow, the simulated bureau score depends on the CURP's last character).
  - **Not for production:** `.env` holds plaintext secrets, internal container traffic has no TLS, and `:8080` has no auth on `127.0.0.1`.

---

## 6. Local Commands & Windows Setup Gotchas

```powershell
# Start stack (no Ollama)
cd "agentic-mifos-sandbox"
docker compose up -d --build --wait

# Check status / logs / stop (keeps DB data)
docker compose ps -a
docker compose logs -f fineract   # or gateway, lightning, los
docker compose down
```

**Windows gotchas discovered locally (2026-12-30):**
1. **CRLF on `.sh` files:** Git on Windows checked out `*/postgresql-init.sh`, `pi-agent/entrypoint.sh`, `scripts/gen-secrets.sh`, and `.env.example` with `CRLF`. Convert to `LF` before booting Postgres/Linux containers.
2. **`scripts/gen-secrets.sh` `\r` bug:** `openssl rand -base64 64 | tr -d '\n'` does not strip `\r` on Windows/MSYS, splitting `LIGHTNING_SECRET_KEY_BASE` across two lines at 64 chars (corrupting `.env`). Re-join into the single 88-char key (good candidate bug ticket for `openMF/mcp-mifosx`).
3. **Hardware:** Without Ollama, the stack needs ~`2.6 GB` RAM (on a 15.8 GB host, ~1.9 GB remained free after boot). Avoid enabling `--profile ollama` under tight RAM/disk on `C:`.
