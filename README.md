# SupportDesk — AI Customer Support Ticket System (WIP)

> **Status**: Backend MVP done, Frontend + Eval next. Honest WIP, not a finished product.

A support ticket system where AI **assists agents, never decides**: selective
triage (category/priority/summary/evidence score), suggested replies, and
similar resolved tickets. Ambiguous, out-of-domain, and instruction-like
classification input can abstain for human review; the agent always sends,
resolves, and closes tickets. See `docs/spec.md`.

- **Stack**: FastAPI + SQLAlchemy (SQLite local, Postgres via `DATABASE_URL`), JWT, pytest.
- **AI**: stub provider by default (`AI_PROVIDER=stub`, no key needed) + OpenAI-compatible provider with schema validation + fallback.
- **Tests**: 53 pytest passing offline — `cd backend && pytest` (the current
  run includes warnings from the existing short test JWT key and deprecated
  Starlette status constant).

## Engineering case: selective triage

The rule-based provider no longer forces a category when it has no matching
evidence or tied top categories. Phrase matching uses token boundaries, so
`app` does not match inside `happening`. Instruction-like text is rejected
before the analysis provider is called. An abstention is shown in the ticket
summary with confidence `0`; existing agent category/priority values are
preserved, while explicit high/urgent signals can still raise priority.

Run the local synthetic comparison with:

```bash
cd backend && python3 scripts/evaluate_selective_routing.py
```

This 20-case, hand-authored smoke fixture is not held-out data and does not
statistically calibrate confidence. Its measured coverage and selective
macro-F1 are documented in [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md); no
production accuracy claim is made.

## Run

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m app.seed   # demo agent@supportdesk.dev / agent1234
uvicorn app.main:app --reload  # docs: http://localhost:8000/docs
```

## Roadmap

- [x] Backend core: auth, tickets, state machine, dashboard
- [x] AI service: analyze + suggest + retrieval (stub testable)
- [ ] Frontend (React)
- [ ] `evaluation/tickets.json` + `evaluate.py`
- [ ] CI + deploy

## AI-Assisted Development

AI coding tools used for boilerplate/tests/docs; all code reviewed and tested
manually (`pytest` green, no key required).
