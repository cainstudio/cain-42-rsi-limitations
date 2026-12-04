# FDY limitations (do not override)

- **Constructed environments.** Hidden-regime GF(2) worlds with an active probe and a mid-episode rule change.
  Not a physical world, not a customer workload, not an external benchmark.
- **Closed mechanism grammar.** A "mechanism" is a learning configuration over three genes (probe interval,
  switch rate, training episodes; 84 configurations). The organism proposes, tests and keeps configurations; it
  does not write new learning algorithms. Open-endedness (criterion O) was not attempted.
- **Operator-authored research processes.** LOCAL, RECOMB and BROAD were written by the operator; what evolves is
  which one the organism runs, chosen from its own verified history. Question text is a template filled from the
  measured gap.
- **Deterministic measurement.** A configuration's score on a world is a fixed function of the salt; repeated
  measurement adds no information, so development selection is a best-of-nine with a winner's curse.
- **Six generations, two salts, one host.** Enough to measure first- and second-order effects; not enough to
  establish longitudinal (third-order) recursion. H9 is exploratory.
- **Process separation, not host separation.** The organism is a separate OS process that never receives the seal
  salt or the controller key, but it runs under the same user on the same machine.
- **Engine withheld.** The auditor checks the record (signatures, chain, principals, every decision from its own
  numbers, every hypothesis); it does not re-execute training. Engine hashes are frozen in the preregistration.
- **No pilot was run;** thresholds were fixed before any sealed measurement.
- **External review NOT OBTAINED.** 0 model calls, $0 API. **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
## Record-level evaluator limitation (disclosed)

The standalone auditor accepts **9 of 11** semantic mutations. Two are not rejected:

1. a `sealed_gain` field on an **ABSTAIN** record (no hypothesis reads it);
2. the **final TEST score**, which the record-level auditor cannot recompute because the world-model engine is withheld.

Inflating (2) can flip the non-RSI part of the verdict from `NOT_SUPPORTED` to `FOUNDRY_LOOP_SUPPORTED_SECOND_ORDER_NOT_SUPPORTED`. It cannot make the second-order claim true: H4 (cumulative accepted gain vs FROZEN) and H5 (vs RANDOM) are recomputed from the signed per-generation rows and stay false on both salts. Re-execution of the engine is the only remedy; it is intentionally not shipped.
