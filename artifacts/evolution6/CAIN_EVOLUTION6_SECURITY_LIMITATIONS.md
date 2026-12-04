# CAIN-42 EVOLUTION 6: SECURITY LIMITATIONS & HONESTY REGISTER
## Sovereign Isolation, Hardware Attestation, and Byzantine Settlement Boundaries

**Classification:** PUBLIC SECURITY TRANSPARENCY & AUDIT AUDIENCE  
**Evolution:** 6 of 42 (Project Sovereign Isolation)  
**Date:** October 9, 2026  

---

### 1. Hardware Virtualization Limitations on Container / VPS Hosts

Under CAIN Doctrine #7 (`HARDWARE ISOLATION MUST BE DEMONSTRATED, NOT INFERRED FROM A SOFTWARE WRAPPER`) and Doctrine #8 (`SIMULATED EVIDENCE MUST NEVER BE MISREPRESENTED AS LIVE HARDWARE EVIDENCE`), the system enforces honest reporting regarding host hardware capabilities:

1. **Host `/dev/kvm` Absence:**  
   The current environment runs on an unprivileged host container where the `/dev/kvm` device node is absent. Consequently, microVM isolation (such as hardware-assisted Firecracker microVMs) cannot be booted on this host.
2. **Honest Gate Status:**  
   The system reports hardware microVM execution as `NOT VERIFIED` on this host. It does not attempt to fake hypervisor execution or misrepresent software containment as hardware virtualization.
3. **Subprocess/Namespace Containment:**  
   Isolated execution on this host is performed via strict POSIX subprocess boundaries with cgroup/PID resource ceilings, dedicated root directories, sanitized environments, and default-deny egress.

---

### 2. Attestation Appraisal Boundaries

1. **Simulated vs. Silicon Roots of Trust:**  
   While `cain/isolation/attestation.py` implements complete parsers and appraisal logic for AMD SEV-SNP, AWS Nitro Enclaves, and Intel TDX, test quotes executing in non-enclave cloud environments are explicitly tagged as `SOFTWARE_SIMULATED`.
2. **Zero Authority Conferral:**  
   In accordance with Doctrine #5, attestation appraisal only establishes platform identity and measurement claims; it never confers execution authorization. Authority remains strictly governed by PolicyIR and signed capability tokens.

---

### 3. Byzantine Settlement Boundaries

1. **Failure Tolerance ($f = 1, N \ge 4$):**  
   The PBFT settlement cluster guarantees safety and liveness provided at most $f$ validators are Byzantine or offline. A Byzantine collusion of $> f$ nodes can cause liveness failure.
2. **Non-Authority Invariant:**  
   Consensus cannot make an unauthorized action authorized. Quorum certificates strictly notarize post-execution evidence; they cannot override policy denials.
