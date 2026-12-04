# Limitations and Open Risks: Evolution 17

**Project:** CAIN-42 × TALOS × IHVRK  
**Evolution:** 17 of 42  
**Date:** 2026-10-12  

---

## 1. Technical Limitations

1. **POSIX Shell Expansion Expressiveness:** To eliminate injection vulnerabilities and homoglyph bypasses, `adapters.py` rejects all shell expansions (`$VAR`, backticks, arithmetic expansions, globs) by failing closed to `UNKNOWN`. While this guarantees security, complex legacy bash scripts must be refactored into modular parameters or discrete tool calls before they can be authorized.
2. **Observer Independence Scope:** The runtime observer probe currently executes read-after-write filesystem checks and HTTP destination inspections in-process or via local probes. If a hostile workload gains root privileges and manipulates kernel data structures before the observer probe runs, the observer may see sanitized state. Complete mitigation requires the TALOS eBPF/PID-namespace supervisor.
3. **Simulated Transaction Accounting:** The agent-to-agent commerce protocol (`cain/interop/commerce.py`) provides verifiable task contracts and non-repudiable delivery tokens, but uses simulated budget holds and double-entry ledgers. Integration with external clearinghouses or fiat banking rails remains a future commercial step.

---

## 2. External & Legal Validation Gaps

1. **Independent Third-Party Reproduction:** All 12 pytest functions and 20 adversarial benchmark scenarios were executed on the author's local workstation. No clean-room reproduction on an external, untrusted infrastructure has been conducted yet.
2. **Patent & Legal Review:** Prior art was analyzed against arXiv preprints and public GitHub repositories. Formal patent claim drafting, freedom-to-operate (FTO) opinions, and inventorship designations require qualified patent counsel.
3. **Production Deployment Boundary:** In compliance with explicit prompt constraints, no code has been pushed to live production domains (`cainstudio.online`, `mcpgate.online`, `clawx.click`). All release gates for live deployment remain intentionally gated.
