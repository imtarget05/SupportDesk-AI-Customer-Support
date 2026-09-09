# Plan: SupportDesk MVP

> **Status**: Active
> **Spec**: docs/spec.md (Reviewed Draft v1)
> **Updated**: 2026-09-09

## Goal

Build SupportDesk as a credible support ticket system with AI assisting agents (suggestion-only AI), delivered in reviewed increments: Backend core → AI services → Frontend → Engineering proof (tests/evaluation/CI).

## Review Gates (user-requested)

Work stops for user review after each major step:

1. **Gate 1 — Backend core** (this plan, steps 1–4)
2. **Gate 2 — AI services** (steps 5–6)
3. **Gate 3 — Frontend** (step 7)
4. **Gate 4 — Engineering proof** (steps 8–10)

## Task Breakdown

### Step 1 — Backend scaffold
- [x] `backend/` layout: `api/`, `services/`, `models/`, `schemas/`, `tests/`
- [x] FastAPI app factory + config via env (`DATABASE_URL`, `JWT_SECRET`, `AI_PROVIDER`)
- [x] SQLAlchemy models for all 6 tables (users, tickets, messages, ticket_embeddings, ai_predictions, ai_evaluations)
- [x] SQLite default for dev/test; Postgres via `DATABASE_URL`

### Step 2 — Auth
- [x] `POST /api/auth/login` → JWT (sub, role, name)
- [x] PBKDF2 password hashing, seed script with demo agent + customer + sample tickets

### Step 3 — Ticket domain
- [x] `POST /api/tickets` (customer or anonymous with email/name)
- [x] `GET /api/tickets` (filters: status/priority/category + pagination)
- [x] `GET /api/tickets/{id}` (with messages)
- [x] `PATCH /api/tickets/{id}` status/priority — agent only, backend state machine (409 on illegal transition)
- [x] `POST /api/tickets/{id}/messages` — customer reply on WAITING → IN_PROGRESS; CLOSED rejects messages
- [x] `GET /api/dashboard/stats`

### Step 4 — Backend tests
- [x] `test_auth.py`, `test_tickets.py`, `test_ticket_status.py` covering acceptance scenarios 1 and 3
- [x] pytest green in a clean venv

### Step 5 — AI service (Gate 2)
- [x] `services/ai_service.py`: `analyze_ticket()`, `suggest_response()` with LLM provider abstraction + stub mode
- [x] Endpoints: `POST /api/tickets/{id}/ai/analyze`, `POST /api/tickets/{id}/ai/suggest`
- [x] Schema-validated LLM JSON; malformed output → 502 + ticket untouched (acceptance scenario 2)
- [x] `test_ai_service.py`

### Step 6 — Retrieval (Gate 2)
- [x] `services/retrieval_service.py`: embeddings + cosine similarity over resolved tickets
- [x] `GET /api/tickets/{id}/similar`
- [x] `test_retrieval.py`

### Step 7 — Frontend (Gate 3)
- [ ] React app: `/support` create form, agent dashboard, ticket detail with AI panels (suggestion use/edit/dismiss)
- [ ] Wire to REST API

### Step 8 — Evaluation (Gate 4)
- [ ] `evaluation/tickets.json` (~100 labeled tickets), `evaluation/evaluate.py` (accuracy, macro-F1, per-category F1)

### Step 9 — CI + README (Gate 4)
- [ ] GitHub Actions: pytest + build on push
- [ ] README with quickstart + short "AI-Assisted Development" section

### Step 10 — Harness sync
- [ ] Update `.ai/harness/handoff/current.md`, `tasks/current.md`, close plan

## Acceptance Criteria

- Spec §10 scenarios 1, 3, 5 verified at Gate 1 (2, 4 at Gate 2; 6 at Gate 4; 7 at Gate 4).
- Illegal ticket transitions return 409; AI never mutates lifecycle.
- pytest passes with no LLM API key and no external services.

## Out of Scope

See spec §11. Deferred items go to `tasks/todos.md` with a revisit trigger.