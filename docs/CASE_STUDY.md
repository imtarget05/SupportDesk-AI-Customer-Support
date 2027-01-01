# Evidence-Gated Ticket Triage with Human Abstention

## Problem

The initial rule classifier always selected a category, even when no keyword
matched or multiple categories had equal evidence. Substring matching also
allowed a short keyword such as `app` to match inside unrelated text such as
`happening`. For rare or noisy tickets, a confident-looking automatic label
can be worse than asking an agent to classify manually.

## Design decision

Keep the existing deterministic, dependency-free provider, but make category
selection selective:

```text
ticket text
    |
    +-- instruction-like marker? --> unknown + human review (do not call provider)
    |
    v
word-boundary keyword scores
    |
    +-- no evidence or tied top score --> abstain, preserve existing agent triage
    |
    +-- unique top score -------------> persist suggestion and evidence score
```

Exact phrase boundaries avoid incidental substring matches. A category abstain
sets confidence to `0` and prefixes the summary with `Human review required:`.
It does not replace an existing agent-set category or downgrade priority.
Explicit high/urgent signals can still raise priority independently of category
coverage. Instruction-like patterns are screened before `analyze_ticket`
dispatches to the provider.

The simple baseline was “always choose the first highest-scoring category.”
The new policy abstains on no-evidence, tied, and recognized instruction-like
cases. This case does **not** implement statistical confidence calibration:
positive stub scores remain a keyword-count heuristic, and an LLM's
self-reported confidence is not a calibrated probability.

## Verification

Baseline: `pytest` in `backend/` — **46 passed**.

Final: `pytest` in `backend/` — **53 passed**. The run reports existing PyJWT
warnings because test fixtures use an 11-byte JWT signing key, and a
Starlette deprecation warning for the 422 status constant.

The reproducible script `backend/scripts/evaluate_selective_routing.py` runs
20 hand-authored synthetic examples, including imbalanced common categories,
ambiguous cases, out-of-domain text, prompt-injection-like text, and urgent
cases. Observed output:

```text
synthetic_cases=20
baseline_macro_f1_all=0.683
baseline_macro_f1_on_selective_coverage=1.000
selective_coverage=0.750
selective_macro_f1_on_covered=1.000
abstention_counts={'abstain': 5, 'authentication': 4, 'payment': 6, 'refund': 2, 'technical': 3}
baseline_high_severity_misses=2
baseline_high_severity_miss_cases=['Card charge', 'Broken screen']
selective_high_severity_misses=0
selective_high_severity_miss_cases=[]
scope=hand-authored synthetic smoke fixture; not held-out or calibrated
```

The covered macro-F1 uses the 15 tickets the candidate accepted; it is not
directly comparable to the baseline's all-case score. The perfect selective
score is not evidence of real-world accuracy: labels are hand-authored, the
fixture is small, and there is no held-out corpus or independent reviewer.
The result demonstrates behavior and trade-offs, not production quality.

## Trade-offs and limits

- At the observed synthetic operating point, coverage is 75%; five of twenty
  examples request human review instead of receiving an automatic category.
- Instruction screening is a narrow pattern denylist, not a general prompt
  injection defense. The suggestion endpoint is not changed by this slice.
- Positive confidence values are heuristic; no calibration curve, Brier score,
  or held-out accuracy has been measured.
- The application has no new database field or migration; abstention uses the
  existing `unknown`, summary, and confidence response fields.
- The real OpenAI-compatible provider was not called; no API key or customer
  ticket data was used.

No upstream code or dependencies were added. The changes and tests were
AI-assisted and require owner review.
