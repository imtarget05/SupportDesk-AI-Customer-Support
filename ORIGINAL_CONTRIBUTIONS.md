# Original contribution record

This feature branch adds deterministic selective routing to the existing
suggestion-only support triage flow: whole-phrase keyword matching, abstention
on no evidence or tied top scores, narrow pre-provider instruction screening,
high-severity priority cues, and preservation of existing agent triage.
Regression coverage and a small synthetic comparison script accompany the
change.

The implementation adds no external dependency or upstream code. All changes
were AI-assisted during this session and require owner review. The synthetic
results are not held-out evaluation or statistical calibration. Verify
repository license/provenance before redistributing source or publishing a
portfolio claim.
