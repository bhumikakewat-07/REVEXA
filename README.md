<div align="center">

# Revora — Revenue Recovery OS

**The operating system for revenue you've already earned.**

Proposals, invoices, AI follow-ups, and recovery analytics for Indian B2B service businesses.

[![tests](https://github.com/Abhi-mishra998/revenue-recovery-os/actions/workflows/test.yml/badge.svg)](https://github.com/Abhi-mishra998/revenue-recovery-os/actions/workflows/test.yml)
[![lint](https://img.shields.io/badge/lint-ruff-D7FF64?logo=ruff)](backend/ruff.toml)
[![python](https://img.shields.io/badge/python-3.12-blue?logo=python)](backend/requirements.txt)
[![node](https://img.shields.io/badge/node-20-339933?logo=node.js)](frontend/package.json)
[![postgres](https://img.shields.io/badge/postgres-pgvector%2Fpg16-336791?logo=postgresql)](backend/db/sql/0001_initial.sql)
[![LLM](https://img.shields.io/badge/LLM-Claude%20Haiku%204.5-D97757)](backend/services/ai/client.py)
[![demo](https://img.shields.io/badge/▶%20Watch%20the%20demo-0f172a?style=for-the-badge)](https://drive.google.com/file/d/1fYYko3czhO7s8P7IijeGuUOexBnRzTzw/view?usp=sharing)

</div>

---

## Watch it work — 90-second demo

> **"Every service business is quietly losing revenue it has already earned.  
> Revora finds it, ranks it, and drafts the follow-up — before you've had your first coffee."**

<div align="center">

<a href="https://drive.google.com/file/d/1fYYko3czhO7s8P7IijeGuUOexBnRzTzw/view?usp=sharing">
  <img src="./screenshots/dasboad.png" alt="Watch the Revora demo — 90 seconds" width="820" />
</a>

**[▶ Click to play the full walkthrough](https://drive.google.com/file/d/1fYYko3czhO7s8P7IijeGuUOexBnRzTzw/view?usp=sharing)**

*Upload → auto-mapping → dashboard → AI follow-up → signed audit chain.  
No slides. No mocks. Live product, live data, real Claude calls.*

</div>

---

## System architecture

![Revora System Architecture](./screenshots/diagram.png)

Six layers, one loop: browser → API → Postgres, with an AI service layer alongside, all wrapped in a shared observability + security surface. Deep-dive in [`archi.md`](./archi.md).

---

## Product tour

### 1. Sign in — signed audit chain visible on landing

![Sign in](./screenshots/forntpage1.png)

The login page shows a live ledger of recent proposals and the fingerprint of the ed25519 audit-signing key. Trust starts before the first click.

### 2. Create account

![Create account](./screenshots/2.png)

Email + password, or one-click Google.

### 3. Import your data — CSV, Excel, or demo

![Onboarding: import](./screenshots/3.png)

Point Revora at the CRM you already own. Revora normalises rows into clients, proposals, and invoices in seconds. No spreadsheet-shaped middleware.

### 4. Instant read-back — Revora tells you what it sees

![Post-upload analysis](./screenshots/4.pmg.png)

Before you confirm anything, Revora surfaces row counts, silent-deal counts, and total pipeline detected — so you know the upload landed right.

### 5. Column mapping with confidence scores

![Column mapping](./screenshots/5.png)

Fuzzy-matched, LLM-verified column mapping. Every field shows a confidence score; override anything with a dropdown before you commit.

### 6. Dashboard — one glance, three actions

![Dashboard](./screenshots/dasboad.png)

Morning brief (live-AI), total pipeline, overdue invoices, revenue at risk, estimated recoverable, and this-week's protected revenue — all on one screen.

### 7. Clients — the roster

![Clients](./screenshots/clinet5.png)

Every company you work with. Contact, phone, email in one card. Edit / delete inline.

### 8. Proposals — the pipeline

![Proposals list](./screenshots/proposal-list.png)

Auto-status (Active ≤ 7d · Cold 8–21d · Dead 22d+ since last contact). Value, days-silent, stage, and status at a glance. Bulk-add, filter by state, one-click to detail.

### 9. Create a proposal

![New proposal](./screenshots/proposal.png)

Client picker, title, value in ₹, stage, sent/last-contact dates, notes. Ships to the pipeline instantly.

### 10. Proposal detail + AI Follow-Up

![Proposal detail](./screenshots/followup-gen.png)

Every proposal shows value, stage, days silent, and close likelihood. One click generates a follow-up.

### 11. AI-generated WhatsApp + Email drafts

![AI Follow-Up](./screenshots/followup.png)

Claude Haiku 4.5 writes a short WhatsApp message *and* a slightly formal email side-by-side. Copy, paste, send — Revora never auto-sends. Every draft is stamped with model name, prompt version, latency, and self-reported confidence.

### 12. Invoices — receivables tracker

![Invoices](./screenshots/invoice6.pmg.png)

Overdue-first ordering. Amount, due date, days overdue, status. Bulk-add and inline edit.

### 13. Revenue Health — score + today's actions

![Revenue Health](./screenshots/revenu-health.png)

A single 0-100 score plus a ranked "Do these today" list — 3-5 actions, each with an estimated recovery amount, minutes-to-close, and a why-this-row explainer. Downloads as PDF.

### 14. Impact dashboard — where the pipeline actually sits

![Impact dashboard](./screenshots/impact-dashboard.png)

Follow-ups generated, hours saved, revenue protected, response rate. Doughnut split by state (Active / Cold / Dead). Top proposals at risk, ranked by days silent.

### 15. Account — DPDP export + delete

![Settings — DPDP](./screenshots/setting7.png)

One-click JSON export of every record we hold on you, and a one-click cascade-delete that writes a final signed entry into the audit chain before removing your account. Compliant with India's DPDP Act, 2023.

---

## Live deployment

| Surface | URL |
|---|---|
| Frontend (Vercel) | https://revenue-recovery-os1.vercel.app |
| Backend (Render)  | https://revora-backend-1in4.onrender.com |
| Database          | Neon Postgres 18 (us-east-1) |
| LLM               | Anthropic Claude Haiku 4.5 (`claude-haiku-4-5`) |

Demo login: `founder@bytehubble.com` / `<ADMIN_PASSWORD>`.

---

## Stack

| Layer | Choice |
|---|---|
| **Frontend** | React 19 · CRA + Craco · Tailwind · shadcn/ui · framer-motion · axios |
| **Backend**  | FastAPI · Uvicorn · Pydantic · asyncpg / motor (engine switch) |
| **Database** | PostgreSQL 16 + **pgvector** (prod) · MongoDB 7 (rollback path) |
| **AI**       | Provider-abstracted (Anthropic / OpenAI / Gemini) · versioned prompts · JSON-schema validation with retry · PII redact + rehydrate · output guardrails · value-tier model router |
| **Security** | Postgres RLS (per-tenant) · JWT with `tv` revocation · bcrypt · rate-limited auth + AI · ed25519-signed audit chain · admin kill-switch · CSP/HSTS headers |
| **Ops**      | Structured JSON logs · Sentry-optional · pytest matrix (mongo + postgres) in CI · Render blueprint · Vercel CI build |

---

## Quick start

```bash
# 1. Data layer (Postgres + pgvector; Mongo for rollback path)
docker compose up -d

# 2. Apply Postgres schema
docker exec -i revora-postgres psql -U revora -d revora \
  < backend/db/sql/0001_initial.sql

# 3. Backend
cd backend
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env             # then edit: JWT_SECRET, ADMIN_PASSWORD, ANTHROPIC_API_KEY
uvicorn server:app --reload --port 8000

# 4. Frontend
cd ../frontend
yarn install
yarn start                        # http://localhost:3000
```

Default admin login: `founder@bytehubble.com` / whatever you set as `ADMIN_PASSWORD`.

---

## Environment

Minimum vars in `backend/.env`:

```env
DB_ENGINE=postgres
POSTGRES_URL=postgresql://revora:revora@localhost:5432/revora
JWT_SECRET=<64-char random>
ADMIN_EMAIL=founder@bytehubble.com
ADMIN_PASSWORD=<your password>
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

Full env table in [`archi.md` §16](./archi.md#16-environment-variables-the-configuration-knobs).

---

## Test + lint

```bash
cd backend && source .venv/bin/activate

# Full suite (parallel via pytest-xdist)
pytest tests/ -v --cov=services --cov=server

# Lint + format check
ruff check . && ruff format --check .

# Direct-DB RLS proof (Postgres only)
POSTGRES_URL=postgresql://revora:revora@localhost:5432/revora \
  pytest tests/test_pg_rls.py -v

# AI eval harness (dry-run — no LLM call)
python -m services.ai.eval --dry-run
```

CI runs the suite against both engines on every push — see [`.github/workflows/test.yml`](.github/workflows/test.yml).

---

## What makes Revora different

1. **Signed audit chain** — every write is ed25519-signed and hash-chained to the previous entry. Tamper is detectable, not just discouraged.
2. **Postgres RLS multi-tenancy** — the DB refuses cross-tenant reads even if the app forgets a `WHERE`.
3. **PII redact before LLM** — emails, phones, PAN, GSTIN, Aadhaar never leave your infra in cleartext.
4. **Value-tier model routing** — cheap proposals → Haiku; high-value proposals → stronger model. Cost stays proportional to stakes.
5. **AI kill-switch** — one admin toggle disables every LLM endpoint (outage / cost runaway / jailbreak).
6. **Dual-engine DB** — Postgres in prod, Mongo warm as rollback. Env-flip cutover.
7. **DPDP export + delete** — one-click data export and cascade-delete, both audit-signed.

Each buys real trust for a small tax in complexity — that's the project's character.

---

## Documentation

| Doc | What |
|---|---|
| [`archi.md`](./archi.md) | Architecture in plain English — every layer, every choice, why it exists |
| [`SETUP.md`](./SETUP.md) | Step-by-step setup + demo script |
| [`DEPLOY.md`](./DEPLOY.md) | Render + Vercel + Neon deploy playbook |
| [`docs/data-schema.md`](./docs/data-schema.md) | Every table, column, index, RLS policy |
| [`docs/runbook-pg-cutover.md`](./docs/runbook-pg-cutover.md) | Mongo → Postgres cutover + rollback |
| [`docs/production-readiness.md`](./docs/production-readiness.md) | 10-item go-live checklist |

---

## Repository layout

```
revenue-recovery-os/
├── backend/          FastAPI server, services (auth, audit, AI), Postgres schema, pytest suite
├── frontend/         React 19 app (CRA + Craco), Tailwind, shadcn/ui
├── docs/             Deep-dive docs (schema, runbooks, checklists)
├── docker-compose.yml    Postgres + Mongo containers (dev)
├── render.yaml       Render Blueprint (backend deploy)
├── archi.md          Architecture reference
├── SETUP.md          Setup + demo script
└── DEPLOY.md         Prod deploy playbook
```

---
