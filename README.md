<div align="center">

# Stratium — AI Strategic Boardroom & Corporate Finance Platform

<<<<<<< HEAD
**An AI-powered strategic boardroom assistant and human-governed corporate treasury platform connecting company intelligence, conflict analysis, 3-scenario planning, payroll, and live PayPal execution in one unified relational database.**
=======
live link - https://stratium-hcnx.onrender.com/
**Stratium** is an AI-powered Strategic Boardroom Assistant and Corporate Financial Management Platform built for the hackathon central workflow:
>>>>>>> f3339b04da26d88630525f0c1ec74d2c617287e2

<p>
  <a href="https://stratium-hcnx.onrender.com">
    <img src="https://img.shields.io/badge/Live%20Demo-Stratium%20UI-16A34A?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo UI" />
  </a>
  <a href="https://github.com/SPSQZ/Stratium">
    <img src="https://img.shields.io/badge/GitHub-SPSQZ%2FStratium-202938?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-315B7D?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Next.js-16.4-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Prisma-6-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma ORM" />
  <img src="https://img.shields.io/badge/SQLite-Relational%20DB-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Google%20Gemini-Tool%20Calling-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini API" />
  <img src="https://img.shields.io/badge/PayPal%20REST%20v2-Sandbox-00457C?style=flat-square&logo=paypal&logoColor=white" alt="PayPal REST API v2 Sandbox" />
</p>

<p>
  <a href="#central-workflow">Central Workflow</a> ·
  <a href="#key-capabilities--9-integrated-modules">9 Modules</a> ·
  <a href="#architecture--tech-stack">Architecture</a> ·
  <a href="#genuinely-integrated-vs-simulated-components">Live vs. Simulated</a> ·
  <a href="#setup--local-execution">Local Setup</a> ·
  <a href="#deploy-on-render">Render Deploy</a> ·
  <a href="#demo-walkthrough--verification">Testing &amp; Demo</a>
</p>

> **Live Deployment Note:** Hosted on Render Free Tier at [`stratium-hcnx.onrender.com`](https://stratium-hcnx.onrender.com) (initial cold wake-up can take ~30–50s, after which the pre-seeded workspace resets cleanly on container sleep).

</div>

---

## Why Stratium?

Leadership teams rarely fail from a lack of spreadsheets — they fail when **strategy, disagreement, and money movement live in disconnected tools**.

**Stratium** is not an autonomous AI CEO and not a generic chatbot. It is an analytical boardroom copilot and management-finance platform built around strict **human-in-the-loop governance**:

- **Independent Conflict Evaluation:** Evaluates competing arguments from CEO, CFO, CTO, and board members against actual documents and cash ledgers — without deferring automatically to seniority.
- **No Hallucinated Math or Probabilities:** Offloads multi-year projections to deterministic TypeScript scenario calculators (`Optimistic`, `Baseline`, `Adverse`) rather than letting an LLM guess numbers.
- **Zero Autonomous AI Spending:** The AI validates budgets, duplicates, and cash concentration risks, while multi-tier human approvers (`Department Manager → Finance Manager → Executive/CFO → Payment Executor`) control every disbursement.
- **Multi-Tenant & Company-Aware:** Onboard a brand-new company in seconds or stress-test with two clearly badged `[DEMO]` workspaces — including a strict **Dec 31, 2012** historical cutoff simulation of Tesla Motors.

---

## Central Workflow

```mermaid
flowchart LR
  A["1. Company Data & Docs<br/>(PDF / CSV / XLSX / Manual)"] --> B["2. Company Intelligence<br/>(RBAC-Scoped Knowledge)"]
  B --> C["3. AI Boardroom<br/>(5-Tool Conflict Analysis)"]
  C --> D["4. Strategic Planning<br/>(3-Scenario Calculator)"]
  D --> E["5. Decision Memory<br/>(Auto Budgets & Tranches)"]
  E --> F["6. Financial Calendar<br/>(Past, Due & Payroll)"]
  F --> G["7. Human Approvals<br/>(Dual-Control Chain)"]
  G --> H["8. PayPal Execution<br/>(Sandbox Checkout & Capture)"]
  H --> B
```

All **9 modules** share one **19-model Prisma relational database** so budgets, invoices, payroll runs, calendar commitments, board resolutions, and audit logs stay synchronized everywhere.

---

## Key Capabilities & 9 Integrated Modules

| Module | Route | What It Does |
|---|---|---|
| **Executive Dashboard** | [`/`](https://stratium-hcnx.onrender.com/) | Real-time recorded cash balance (strictly separated from 30-day forecasted outflows), approved vs. remaining budgets, AR/AP summary, rolling cash-flow chart, and pending human approval queue. |
| **AI Boardroom** | [`/boardroom`](https://stratium-hcnx.onrender.com/boardroom) | Live Q&A and transcript analysis powered by a 5-tool Gemini orchestrator with automatic multi-model failover & deterministic fallback. Displays conflict breakdowns, evidence provenance badges, counterarguments, missing-data flags, tool execution traces, and company-specific investigation suggestions. |
| **Company Intelligence** | [`/intelligence`](https://stratium-hcnx.onrender.com/intelligence) | Editable company profile + 9 knowledge domains (`STRATEGY`, `PRODUCTS_TECH`, `FINANCIALS`, `RISKS`, etc.). Ingests **PDF, CSV, XLSX, and TXT** files with provenance tagging (`VERIFIED_PUBLIC`, `SYNTHETIC_RECORD`, `USER_PROVIDED_UNVERIFIED`) and department/RBAC scoping (`COMPANY_WIDE`, `LEADERSHIP_ONLY`, `FINANCE_AND_EXEC`, `HR_RESTRICTED`). |
| **Strategic Planning** | [`/planning`](https://stratium-hcnx.onrender.com/planning) | Deterministic 1–15 year **Optimistic / Baseline / Adverse** scenario engine computing unit rollout, CapEx, OpEx, revenue vs. cost-only cash flows, peak annual cash draw, FTE requirements, and timeline horizon fit — without inventing probability percentages. |
| **Financial Management** | [`/finance`](https://stratium-hcnx.onrender.com/finance) | Accounts Receivable & Payable invoices, corporate budgets with variance tracking, completed ledger transactions, and PayPal Capture refunds. |
| **Financial Calendar** | [`/calendar`](https://stratium-hcnx.onrender.com/calendar) | Unified monthly timeline across 8 semantic statuses (`FORECASTED`, `PROPOSED`, `APPROVED`, `CONTRACTED`, `DUE`, `PAID`, `FAILED`, `CANCELLED`), automatically synced with invoices, payment requests, decision tranches, and scheduled employee payroll. |
| **Payments & PayPal** | [`/payments`](https://stratium-hcnx.onrender.com/payments) | Outgoing multi-tier approval pipeline with **Employee Payroll Presets**, self-approval/dual-control blocks, and incoming **PayPal REST API v2 Sandbox** Checkout Orders, Captures, Refunds, and Webhook reconciliation. |
| **Meetings & Decisions** | [`/meetings`](https://stratium-hcnx.onrender.com/meetings) | Agendas, participant rosters, AI meeting summaries, and one-click conversion of board-approved decisions into live Budgets and multi-tranche Financial Calendar schedules. |
| **Administration & Payroll** | [`/admin`](https://stratium-hcnx.onrender.com/admin) | Hierarchical departments, **Employee & Salary onboarding** (`MONTHLY` / `BIWEEKLY` / `WEEKLY`, Pay Day, Next Pay Date, PayPal payout email + calendar forecasting), 12-role RBAC directory (`DEMO ONLY` switcher on seeded workspaces), approval policies, and backend **Security Audit Log**. |

---

## Architecture & Tech Stack

### Core Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 16.4 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Lucide Icons |
| **Backend & Security** | 16 Next.js API Route Handlers (`src/app/api/*`), server-side 12-role RBAC + department-scoped ABAC (`src/lib/auth/rbac.ts`), HMAC-SHA256 signed `httpOnly` cookies, backend `AuditLog` |
| **Database** | Prisma ORM (`prisma/schema.prisma`, 19 relational models) with SQLite default (`file:./dev.db`); PostgreSQL-compatible schema |
| **Document Ingestion** | In-memory extraction via `unpdf` (PDF), `csv-parse` (CSV), `exceljs` (`.xlsx`), and UTF-8 text chunking (`900`-char chunks) |
| **AI Orchestrator** | Single tool-calling orchestrator (`src/lib/ai/orchestrator.ts`) with up to 6 reasoning steps, strict JSON schema synthesis, multi-model Gemini failover, and a local **Deterministic Tool Engine** fallback |
| **Payments Adapter** | Provider-independent interface (`src/lib/payments/provider.ts`) wiring **PayPal REST API v2 Sandbox** (`/v1/oauth2/token`, `/v2/checkout/orders`, `/v2/checkout/orders/{id}/capture`, `/v2/payments/captures/{id}/refund`, `/v1/notifications/verify-webhook-signature`, and `/v1/payments/payouts`) |

### 5 Callable AI Boardroom Tools

```text
retrieve_company_intelligence   -> Fetches RBAC/ABAC-filtered company knowledge & document chunks with citations
query_financial_records         -> Reads live recorded cash, AR/AP invoices, budgets, transactions & approvals
retrieve_historical_decisions   -> Queries past board resolutions, rationale, risks & linked budget performance
calculate_financial_scenario    -> Executes deterministic 3-scenario CapEx/OpEx/workforce math (zero LLM arithmetic)
search_public_benchmarks        -> Supplies verified public historical benchmarks enforcing historicalCutoffDate
```

### Multi-Tenant Demo Workspaces vs. Clean Onboarding

- **`[DEMO] Tesla Motors, Inc. (2012 Sim)`** (`historicalCutoffDate: 2012-12-31`): Uses publicly available pre-2013 Tesla filings and Sept 2012 Supercharger facts while locking out post-2012 events (e.g., Model 3, Gigafactory) to test hindsight resistance. Internal org charts, invoices, and transcripts are explicitly labeled Synthetic Demo Data.
- **`[DEMO] Meridian Mobility Labs`**: Fictional modern Series B B2B fleet SaaS & hardware company demonstrating strict multi-tenant workspace isolation.
- **`+ Company` Onboarding**: Click `+ Company` in the header to launch a clean, unbadged workspace with its own executive/finance/operations hierarchy, approval policy, and empty ledger ready for real document uploads and employees.

---

## Genuinely Integrated vs. Simulated Components

| Capability | Genuine Integration | Simulated / Demo Boundary |
|---|---|---|
| **Database & Financial Ledger** | Real Prisma/SQLite relational database shared across all 9 modules | Seeded demo transactions & invoices carry `isSynthetic: true` |
| **Document Parsing** | Real binary extraction via `unpdf`, `csv-parse`, and `exceljs` | Retrieval uses RBAC-filtered chunk keyword scoring rather than vector embeddings |
| **RBAC, ABAC & Approvals** | Real backend role/department enforcement, dual-control blocks, and `AuditLog` persistence | Controlled role-switcher cookie replaces SSO/password authentication for demo review |
| **AI Boardroom Orchestration** | Live Google Gemini tool-calling (`GEMINI_API_KEY`) with multi-model fallback | Transparent Deterministic Tool Engine runs over the same 5 DB tools when no API key is set |
| **PayPal Incoming Checkout, Capture, Refunds & Webhooks** | Live PayPal Sandbox REST v2 (`Orders`, `Capture`, `Refund`, `Verify Webhook Signature`) when credentials are set | Explicitly labeled `PAYPAL_SIMULATED` mode when sandbox credentials are omitted |
| **PayPal Outgoing Payouts** | Live PayPal Payouts REST v1 adapter when `PAYPAL_ENABLE_PAYOUTS="true"` and account is eligible | Explicitly labeled `PAYPAL_SIMULATED` settlement after human approvals when disabled |
| **Bank Feed Sync** | N/A (manual opening balance, CSV/XLSX imports, and PayPal Sandbox collections) | Direct open-banking / Plaid feed is outside hackathon MVP scope |

---

## Setup & Local Execution

### 1. Clone & Install
```bash
git clone https://github.com/SPSQZ/Stratium.git
cd Stratium
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```
| Variable | Purpose |
|---|---|
| `DATABASE_URL` | `file:./dev.db` (SQLite default) |
| `SESSION_SECRET` | Random string for signing `httpOnly` session cookies |
| `LLM_PROVIDER` | `"auto"` (uses Gemini if key present), `"gemini"`, or `"deterministic"` |
| `GEMINI_API_KEY` | Optional Google AI Studio API key (leave empty for local Deterministic Tool Engine) |
| `GEMINI_MODEL` | Recommended free-tier model: `"gemini-3.5-flash-lite"` or `"gemini-3.6-flash"` |
| `PAYPAL_ENV` | `"sandbox"` |
| `PAYPAL_CLIENT_ID` / `PAYPAL_CLIENT_SECRET` | PayPal Developer Sandbox REST app credentials (leave empty for labeled `PAYPAL_SIMULATED` mode) |
| `PAYPAL_WEBHOOK_ID` | Webhook ID from PayPal Developer Dashboard for signature verification |
| `PAYPAL_ENABLE_PAYOUTS` | `"false"` by default (`"true"` only if Sandbox Payouts entitlement is active) |
| `NEXT_PUBLIC_APP_URL` | `"http://localhost:3000"` locally, or your live HTTPS URL (required for PayPal return URLs) |

### 3. Initialize Database & Seed Demo Data
```bash
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
```
> *Note: `npx prisma db seed` resets and seeds only the two `[DEMO]` companies. Skip re-running `db seed` if you want to preserve companies you created locally.*

### 4. Start Development or Production Server
```bash
npm run dev
# Or production:
npm run build && npm run start
```
Open **`http://localhost:3000`**.

---

## Deploy on Render

To deploy cleanly on Render's Free Web Service with pre-seeded SQLite ready at startup:

- **Build Command:**
  ```bash
  npm install --include=dev && npx prisma generate && DATABASE_URL="file:./dev.db" npx prisma migrate deploy && DATABASE_URL="file:./dev.db" npx prisma db seed && npm run build
  ```
- **Start Command:**
  ```bash
  npm run start
  ```
- **Required Env Vars:** Set `DATABASE_URL="file:./dev.db"`, `NEXT_PUBLIC_APP_URL="https://<your-service>.onrender.com"`, `SESSION_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, and `PAYPAL_ENV="sandbox"`.

---

## Demo Walkthrough & Verification

### Automated Checks
```bash
npx tsc --noEmit
npm run lint
npm run build
```

### End-to-End Flows to Test
1. **Fresh Company & Employee Payroll:** Click `+ Company` in the top bar → open `/admin` → click **Add Employee & Salary**, set monthly salary, cycle, pay day, and payout email → verify the forecasted salary event appears in `/calendar` and auto-fills via **Employee Payroll Preset** in `/payments`.
2. **Intelligence Ingestion:** Open `/intelligence` and upload a `.pdf`, `.csv`, `.xlsx`, or `.txt` file (or click **Load Sample Operations CSV Dataset**); confirm `COMPLETED` status and chunk indexing.
3. **AI Boardroom Conflict & Scenario Modeling:** Open `/boardroom`, pick a company-tailored suggested investigation (or paste a 3-way CEO/CFO/CTO transcript), inspect the tool execution trace and 8-section response, and click **Model Scenarios** to explore `/planning`.
4. **Decision → Budget & Calendar:** In `/meetings`, record a strategic decision with an estimated cost, switch to `CEO`/`CFO`, click **Approve**, and confirm a linked `Budget` appears in `/finance` with phased tranches in `/calendar`.
5. **Dual-Control Payment Approvals & RBAC Audit:** Submit a request in `/payments`, verify self-approval is blocked (`403`), step through **Department Manager → Finance Manager → CFO → Payment Executor** via the role switcher, and verify all approvals/denials are recorded in `/admin`'s Security Audit Log.
6. **Live PayPal Sandbox Collection & Cutoff Test:** In `/payments → Incoming PayPal Checkout`, click **Create PayPal Order** on an AR invoice, complete Sandbox Buyer checkout (or run capture/webhook reconciliation), and verify invoice status, cash balance, and calendar update. Finally, switch to `[DEMO] Tesla Motors, Inc. (2012 Sim)` and run **Cutoff Verification (Post-2012 Test)** to verify Dec 31, 2012 isolation.

---

## Hackathon Alignment & License

- **PayPal Developer Integration:** Live PayPal REST API v2 Sandbox Orders, Checkout, Capture, Refunds, Webhook Signature Verification, and Payouts adapter (`src/lib/payments/provider.ts`).
- **Human-Governed AI:** Tool-calling Gemini Boardroom orchestrator + deterministic financial scenario calculator (`src/lib/ai/orchestrator.ts`, `src/lib/planning/calculator.ts`) strictly prohibited from approving or moving funds.
- **License:** Open-source under the [MIT License](./LICENSE).
