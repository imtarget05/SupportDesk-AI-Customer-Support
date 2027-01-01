# SupportDesk AI evidence

## Revision and branch

- Repository: `imtarget05/SupportDesk-AI-Customer-Support`
- Base branch: `main`
- Base SHA: `efe57c8b6625e695039909913f0d5faea2c5230f`
- Feature branch: `feat/confidence-calibrated-routing`
- PR: [#1](https://github.com/imtarget05/SupportDesk-AI-Customer-Support/pull/1)
  (open; not merged)

## Commands and observed results

| Command | Result |
|---|---|
| `cd backend && pytest` (before changes) | **46 passed** |
| `cd backend && pytest` (after changes) | **53 passed**, 84 warnings |
| `cd backend && python3 scripts/evaluate_selective_routing.py` | 20 synthetic cases; baseline macro-F1 all cases 0.683; selective coverage 0.750; selective macro-F1 on covered cases 1.000; baseline high-severity misses 2; selective misses 0 |

The full test run includes existing PyJWT `InsecureKeyLengthWarning` messages
for an 11-byte test signing key and one Starlette 422-constant deprecation
warning. No real API key, external model, or customer data was used.

## Source-to-proof

- `backend/app/services/ai_service.py`: word-boundary phrase scoring, tie/no-
  evidence abstention, narrow instruction-pattern screening, and independent
  priority signals.
- `backend/app/api/ai.py`: preserves existing agent triage on abstention and
  stores `unknown`, confidence `0`, and a human-review summary when there is no
  prior category.
- `backend/tests/test_ai_service.py`: OOD, ambiguity, urgency, preserved agent
  triage, and provider-not-called regressions.
- `backend/scripts/evaluate_selective_routing.py`: repeatable synthetic
  baseline/candidate comparison.

## Limits

The evaluation data is small, hand-authored, and not held out. The
selective macro-F1 uses only accepted examples; it should not be described as
production accuracy. Confidence is a heuristic rather than statistically
calibrated. The instruction detector is narrow and does not cover the
suggestion endpoint. License/provenance should be verified before
redistribution; no new upstream code or dependency was added.
