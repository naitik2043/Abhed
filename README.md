# Abhed (अभेद)
### AI Agent Governance & Accountability Platform

> **A governance gateway for autonomous AI agents — policy checks, human approvals, and tamper-evident audit trails.**

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![TypeScript](https://img.shields.io/badge/TypeScript-first-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![Tests](https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest)

**Live application:** [abhed.vercel.app](https://abhed.vercel.app)  
**Repository:** [github.com/naitik2043/Abhed](https://github.com/naitik2043/Abhed)

Abhed is an AI agent governance layer that sits between an agent and the application or system it wants to use. It evaluates proposed actions against deterministic policies, checks the agent's identity and delegated permissions, routes sensitive operations to a human, and records decisions in a hash-chained audit ledger.

The goal is to make agent-driven workflows more controlled, explainable, and auditable without requiring every organization to build its own governance layer from scratch.

> **Demo notice:** NovaBank, Sanjeevani, Bazaar and Zentro are fictional demonstration environments. Their company operations use simulated adapters; for example, demo refunds do not move real money.

---

## Contents

- [Product preview](#product-preview)
- [Why Abhed?](#why-abhed)
- [Core capabilities](#core-capabilities)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Integration options](#integration-options)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Run locally](#run-locally)
- [Tests and quality checks](#tests-and-quality-checks)
- [Deployment](#deployment)
- [Security model](#security-model)
- [Current limitations](#current-limitations)
- [Project documentation](#project-documentation)
- [License](#license)

---

## Product preview

The screenshots below show the Fleet monitor and the live governance demo. The demo organizations and records are fictional; their connected services use simulated adapters.

| Fleet monitor | Live governance demo |
|:---:|:---:|
| [![Abhed Fleet dashboard showing governed demo companies, agents, and policy outcomes](preview/Fleet.png)](https://abhed.vercel.app/fleet) | [![Abhed live demo showing approval, attack prevention, and incident response scenarios](preview/LiveDemo.png)](https://abhed.vercel.app/demo) |
| Monitor connected companies, agent activity, approvals, and policy outcomes. | Explore human approvals, blocked attacks, and auditable decisions. |

[Open the live application](https://abhed.vercel.app) · [Launch the live demo](https://abhed.vercel.app/demo) · [View the integration guide](#integration-options)

---

## Why Abhed?

AI agents can do more than generate text. When connected to business tools, they can issue refunds, send messages, export records, modify data, or operate services.

That creates an important question:

**How can an organization control what an AI agent is allowed to do — and prove what happened afterward?**

Abhed addresses this with an independent governance layer.

| Challenge | Abhed's approach |
|---|---|
| An agent attempts an unauthorized operation | Verify its identity, key, and delegated permissions |
| An action exceeds an organization's risk threshold | Evaluate it against deterministic policies |
| A sensitive action needs human judgment | Create an approval checkpoint for an authorized person |
| An agent attempts to approve its own action or change its rules | Block self-governance attempts |
| An agent behaves unexpectedly or violates a critical policy | Pause the agent and revoke its key |
| An organization needs to investigate a decision | Inspect the associated audit record and ledger history |

Abhed is designed to govern **actions**, not just AI-generated responses.

## Core capabilities

### 1. Policy-based action governance
Every supported action is evaluated by a deterministic rule engine. Rules can allow, block, or require approval based on action type, amount, data sensitivity, actor type, and other available context.

### 2. Human-in-the-loop approvals
High-impact or policy-sensitive operations can be held for an authorized human reviewer. Approval requests include action context and are bound to a SHA-256 hash of the requested action.

### 3. Agent identity and delegation
Agents are registered with an owner and an individual key. Abhed checks identity, agent status, and delegated permissions before allowing an action to proceed.

### 4. Tamper-evident audit ledger
Governance decisions are recorded in sequence. Each record includes a hash linked to the previous record, allowing ledger integrity to be checked. Sensitive parameters are masked before being written to the ledger.

### 5. Emergency pause and key revocation
An agent can be paused when an owner or governance control requires intervention. Its key is revoked at the gateway so subsequent requests are refused.

### 6. Security checks
The codebase includes prompt-injection scanning, data-loss-prevention checks, security event tracking, and restrictions against agents approving their own actions or changing governance rules.

### 7. Agent and organization visibility
The application provides views for connected companies, agents, approvals, incidents, ledger activity, and governance insights.

### 8. Multiple integration paths
Organizations can connect through an OpenAI-compatible gateway or use the Abhed SDK for explicit action-level integration.

---

## How it works

Example: a banking support agent proposes a refund of ₹40,000.

```text
Agent proposes an action
          |
          v
   Abhed Gateway
          |
          v
   Identity check
          |
          v
 Delegation / scope check
          |
          v
 Deterministic rule engine
          |
     +----+----------------+
     |                     |
   ALLOW              NEEDS_APPROVAL
     |                     |
     |               Human review
     |                     |
     |                +----+----+
     |                |         |
     |              APPROVE   REJECT
     |                |
     +----------------+
              |
              v
     Connected application
              |
              v
       Audit ledger
```

The exact path depends on the action, the configured rules, and the integration being used. A blocked action is not forwarded for execution.

### Example policy

| Condition | Example decision |
|---|---|
| A routine, permitted read operation | Allow |
| A refund within the configured delegation and policy limit | Allow |
| A refund above the configured threshold | Require human approval |
| An unregistered agent makes a request | Block |
| An agent attempts to approve an action or change a rule | Block |

These are illustrative policy examples. Actual decisions are determined by the active rules and sector configuration.

---

## Architecture

Abhed is organized around a Next.js application, a governance engine, shared persistence, and connected company demo services.

```text
Company applications / AI agents
             |
      +------+------+
      |             |
 No-code Gateway   SDK API
 /api/gw/v1        /api/v1
      |             |
      +------+------+
             |
      Governance layer
      - Identity and delegation
      - Policy evaluation
      - Approval checkpoints
      - Security checks
      - Agent pause / revocation
             |
      +------+------+
      |             |
 Human reviewers  Audit ledger
      |             |
      +------+------+
             |
      Shared application state
          Supabase
```

### Key implementation areas

| Module | Responsibility |
|---|---|
| `lib/engine.ts` | Core governance flow, policy evaluation, approvals, ledger records, agent controls, and incidents |
| `lib/gateway.ts` | OpenAI-compatible gateway and tool-call governance |
| `lib/store.ts` | Shared application state and persistence coordination |
| `lib/planner.ts` | Demo-agent planning, with an LLM path and offline fallback |
| `lib/llm.ts` | LLM provider routing, inference, usage and cost handling |
| `lib/security.ts` | Prompt-injection and data-loss-prevention checks |
| `lib/sealer.ts` | Ledger sealing support |
| `lib/people.ts` | Human roles and decision permissions |
| `agents/run.mjs` | Runtime for the demonstration agents |
| `sites/` | Fictional company demo applications and SDK |
| `tests/` | Automated tests for core application behavior |

---

## Integration options

### Option A — OpenAI-compatible gateway

Use this path for agents that can be configured with an OpenAI-compatible base URL and API key.

1. Create an Abhed account and open **Connect → No code**.
2. Register the company and generate its gateway credentials. Copy the key when it is displayed.
3. Configure the agent's OpenAI-compatible client:

```bash
OPENAI_BASE_URL=https://abhed.vercel.app/api/gw/v1
OPENAI_API_KEY=kv_gw_your_key_here
```

4. Verify the gateway:

```bash
curl https://abhed.vercel.app/api/gw/v1/models \
  -H "Authorization: Bearer kv_gw_your_key_here"
```

5. Send requests using tool calls. The gateway evaluates proposed tool calls before they can be passed back for execution.

**Current gateway note:** streaming is not supported yet; use `stream: false`.

### Option B — Abhed SDK

Use the SDK path when an application wants to explicitly send its operations through Abhed.

1. Open **Connect → Abhed SDK** and generate a pairing code.
2. Redeem the code from the application server using `POST /api/connect/pair` and the site descriptor.
3. Configure the generated `kv_live_*` credential on the server.
4. Use the SDK in the application:

```javascript
const result = await abhed.call(session, tool, params);

if (result.decision === "NEEDS_APPROVAL") {
  const outcome = await abhed.waitForApproval(result.approvalId);
  // Handle the final approval outcome in your application.
}
```

The SDK flow exposes governance outcomes such as approval required, executed, blocked, or rejected. Refer to the [Connect Guide](docs/Abhed_Connect_Guide.pdf) and [SDK implementation](sites/abhed-sdk.mjs) for the integration details.

---

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Next.js 16 |
| Language | TypeScript, JavaScript |
| Application runtime | Node.js |
| Database / shared state | Supabase, PostgreSQL |
| AI inference | Groq-compatible API; optional Gemini integration |
| Security and integrity | bcrypt, SHA-256, hash-chained ledger |
| Testing | Vitest |
| Main application hosting | Vercel |
| Demo service hosting | Render |

---

## Repository structure

```text
Abhed/
├── agents/          # Agent runtime
├── app/
│   ├── (auth)/      # Authentication pages
│   ├── (home)/      # Home and product introduction
│   ├── (os)/        # Governance workspace
│   └── (site)/      # Public product pages
├── components/      # Shared UI components
├── docs/            # Product, gateway, demo and deployment PDFs
├── lib/             # Governance engine and application logic
├── scripts/         # Utility and maintenance scripts
├── sites/           # Demo company apps and SDK
├── supabase/        # Supabase-related configuration
├── tests/           # Vitest test suite
├── .env.example     # Environment variable template
├── deployment.imp   # Deployment rules / configuration
├── render.yaml      # Render Blueprint for demo services
├── package.json
└── README.md
```

---

## Run locally

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase project for shared database-backed state
- An LLM provider key if you want live model-backed agent planning

### 1. Clone the repository

```bash
git clone https://github.com/naitik2043/Abhed.git
cd Abhed
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env.local
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Set the values required by your selected setup. The main variables are:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Supabase publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase secret for shared state |
| `ABHED_AGENT_SECRET` | Optional stable signing secret for agent/admin keys and approver sessions |
| `GROQ_API_KEY` | Optional Groq API key for LLM-backed agent planning |
| `GEMINI_API_KEY` | Optional Gemini integration key |
| `DIRECTOR_KEY` | Optional protection for the demo director endpoint |

Keep `.env.local` private. Never commit real credentials or expose server-only keys to browser code. See [.env.example](.env.example) for the complete list and setup notes.

### 4. Start the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Useful commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm test` | Run the Vitest suite |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run agents` | Start the demo agent processes |
| `npm run start:sites` | Start the demo company site server |
| `npm run start:zentro` | Start the Zentro demo site |

---

## Tests and quality checks

Abhed uses Vitest for automated tests. The repository includes tests covering areas such as:

- Governance engine and policy decisions
- Gateway behavior and gateway routes
- Accounts and connection flows
- Human roles and permissions
- Live and offline agent planning
- Demo arena and agent runs

Run the checks locally:

```bash
npm test
npm run typecheck
npm run build
```

A passing test suite is useful evidence of expected behavior, but it is not a substitute for security review, end-to-end testing against real integrations, or production readiness validation.

---

## Deployment

The repository is configured for a split deployment:

| Component | Platform | Configuration |
|---|---|---|
| Main Abhed application | Vercel | `vercel.json` |
| Demo company applications | Render | `render.yaml` |
| Shared database state | Supabase | Environment variables and Supabase configuration |

High-level deployment process:

1. Configure the Supabase project and server-side environment variables.
2. Deploy the main Next.js application to Vercel.
3. Deploy the demo services through the Render Blueprint.
4. Connect each demo company through the pairing flow or no-code gateway.
5. Verify application health, agent connectivity, approvals, and ledger behavior.

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete deployment procedure.

---

## Security model

Security-related implementation areas include:

- Password hashing with bcrypt.
- Hashed session-token storage.
- Production cookies configured with `HttpOnly`, `SameSite=Lax`, and `Secure`.
- Per-agent credentials that can be revoked.
- Server-side handling of provider credentials.
- Agent identity, scope, and delegation checks.
- Prompt-injection and data-loss-prevention checks.
- Hash-linked ledger records and integrity verification.

**Security note:** A hash-chained ledger is tamper-evident: it helps detect changes to recorded history. It should not be interpreted as an absolute guarantee that a privileged database operator can never rewrite data. Stronger production assurance requires protected signing keys, independently stored checkpoints, access controls, monitoring, and external verification.

---

## Current limitations

Abhed is an evolving project. The following limitations are important when evaluating or extending it:

- Demo company operations use simulated adapters; they do not move real money or operate real production infrastructure.
- The no-code gateway does not currently support streaming responses.
- The demo environments and their business data are fictional.
- Production use with real external systems requires robust idempotency, durable execution and retry handling, reconciliation, operational monitoring, and a deployment-specific security review.
- Governance behavior depends on the rules configured for the connected organization and the actions exposed by its integration.

---

## Project documentation

- [Connect Guide](docs/Abhed_Connect_Guide.pdf)
- [Gateway Explained](docs/Abhed_Gateway_Explained.pdf)
- [Solution Brief](docs/Abhed_Solution_Brief.pdf)
- [Deployment Guide](docs/Abhed_Deployment_Guide.pdf)
- [Demo Cheatsheet](docs/Abhed_Demo_Cheatsheet.pdf)
- [Round 1 Presentation](docs/Abhed_Round1_Deck.pdf)
- [Demo Script](DEMO_SCRIPT.md)
- [Presenter Script](PRESENTER_SCRIPT.md)
- [Demo Cheatsheet — Markdown](DEMO_CHEATSHEET.md)
- [Deployment Instructions](DEPLOYMENT.md)
- [Environment Variables](.env.example)

---

## License

This project is licensed under the [MIT License](LICENSE).
