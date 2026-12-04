# CAIN-42 Limitations (v4)

**HEAD:** `f1e88429` · **Date:** 2026-10-06
These are the limitations that matter to this valuation. They are drawn from the repository, the live sites, and this audit's own re-verification.

## 1. Evidence limitations

1. **No independent verification.** 0 of 67 signed claims are `INDEPENDENTLY_VERIFIED`. The status model requires "a distinct external process — none exists."
2. **This audit is not independent.** It was produced inside the same repository under the same operator. It is a self-attested adversarial review.
3. **"Clean-room" means no CAIN imports**, not third-party. Same-project clean-room.
4. **Full test suite not reproducible here.** A targeted 23-test slice gave 20 pass / 3 fail.

## 2. Operational limitations

1. **Single provider (Vultr), single operator, root on production.**
2. **Both 72-hour soak claims FAILED** (`C42-SOAK-72H`, `C42-SOAK-72H-MULTIREGION`).
3. **Recent 42-hour outage** (Oct 2026) with a period of stale `LIVE VERIFIED` labels; root cause fixed, but the reliability history is short and impaired.
4. **No SLA with financial penalties; no 24/7 on-call.**
5. **Enforcement off by default** (advisory until enabled).

## 3. Technical limitations

1. **Live fail-open** in `cain_proof_carrying_action.py` (`verify_signature()` returns `True` when crypto/fields are missing); the zero-stub guard does not detect it.
2. **Duplicate mirror drift** (`cain/substrate` vs `platform-gateway`); parity test would fail.
3. **Capability-token enforcement is partial**: always-on path is HMAC JIT, not Ed25519; "microsecond TTL" unsupported (30 s).
4. **CATCP unsigned controls, no external implementer, not on the hosted path.**
5. **Runtime eBPF / hypervisor off by default.**
6. **Hardware, DPU, CXL, robotics, zkAgent are software simulations/reference code.**
7. **Test drift** from moved artifacts.

## 4. Commercial limitations

1. **No customers, no revenue, no logos, no testimonials.**
2. **No certification, no third-party pen test.**
3. **Not on PyPI/npm; empty GitHub org; no public source distribution.**
4. **Developer-tier pricing** ($19.75/$49.75) incompatible with enterprise ACV.
5. **No enterprise SKU** (SSO/SCIM page exists; not verified).

## 5. Entity limitations

1. **No registered legal entity found** for FIRME AI (OpenCorporates: 0).
2. **Address is a virtual mailbox.**
3. **Founder**, no team.
4. **Self-published valuation** on served pages.

## 6. Claim limitations

1. "Now Live in Production" heading over `SIMULATED`/`REFERENCE`/`NO HARDWARE` products.
2. "22 patent candidates" with no filing.
3. Withdrawn claims still present in `llms.txt` / `/insurance`.

## 7. Valuation limitations

Every figure in this audit is an **internal analytical estimate** derived from the cited evidence. It is not an appraisal, not a financing valuation, and not a guarantee. It changes as the evidence changes.
