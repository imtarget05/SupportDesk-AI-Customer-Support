# Interview notes: selective ticket triage

1. **Why allow abstention?** A forced label hides uncertainty and can misroute
   rare or ambiguous tickets. The existing deterministic provider can abstain
   without adding a model or runtime dependency.
2. **How is a category chosen?** Keyword phrases are matched on token
   boundaries; a unique positive top score is accepted, while no signal or a
   top-score tie yields `unknown` and a human-review summary.
3. **What happens to agent work?** An abstention preserves existing category
   and priority values. Explicit high/urgent indicators can raise priority,
   but an uncertain category does not downgrade it.
4. **How are malicious-looking inputs handled?** A small set of instruction-
   like patterns returns an abstention before the classification provider is
   called. It is not a complete prompt-injection defense, and the suggestion
   endpoint was not changed.
5. **What do the metrics prove?** A 20-example synthetic smoke shows 75%
   coverage and no high-severity misses in that fixture. It is not held-out,
   statistically calibrated, or representative of customer traffic.
6. **What was contributed?** AI-assisted changes to keyword boundary matching,
   ambiguity/OOD abstention, priority preservation, regression tests, and the
   synthetic comparison script. The owner should review before publication.
