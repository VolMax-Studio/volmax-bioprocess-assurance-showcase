# Limitations & Operating Boundaries

The independent `PASS_WITH_LIMITATIONS` disposition certifies **only** the fixed synthetic E1 scope summarized in this showcase. Every limitation below is binding and must be read alongside any reference to these results.

---

## 1. Scientific & Mathematical Scope Limitations

1. **Single Fixed Synthetic Profile Only:** All demonstrated exact bounds apply exclusively to one fixed, non-biological three-compartment conserved synthetic profile (fixed nuisance parameters, fixed initial state, zero external inflow, closed outlet, zero hybrid impulses, fixed finite horizon, and exact noiseless initial full-state observation).
2. **No Biological or Live-Plant Validation:** Zero wet-lab fermentation experiments, zero *E. coli* kinetic validations, and zero live bioreactor trials were performed. Potential relevance to industrial monitoring, soft sensors, and digital twins is conceptual only.
3. **Constructive Existence Threshold:** The threshold $Q_{\max} = 130\text{ mg}$ ($13/100{,}000\text{ kg}$) is a constructive existence threshold demonstrating strict rational separation—not a blind operational forecast.
4. **No Numerical ODE Solver Campaign, Estimator Superiority, or Novelty Claims:** No numerical ODE solver convergence study and no empirical comparison between Offline Optimization (OOA/FIE) and Moving Horizon Estimation (MHE) was executed (`18` post-S1 controls remain formally deferred). No claim of mathematical novelty over classical identifiability or set-membership theory is made.
5. **Not a General Theorem Prover:** The verified checker validates exact rational consequences of a pinned analytical foundation; it does not machine-prove general ODE theorems or support arbitrary symbolic proof languages.

---

## 2. Implementation, Trust-Boundary & Verification Limitations

1. **Separate AI Reviewer (Not Human Peer Review):** Independent verification across all seven Gates was performed by a separate AI review agent (`ASTRA`) in isolated local environments. While rigorous and adversarial, this is **not** human academic peer review or third-party regulatory certification.
2. **External Trust-Anchor Custody:** The checker enforces exact digest syntax and matching, but syntax alone does not confer authority. Operators must maintain independent custody of trusted configuration outside mutable receipts.
3. **Finite Wire & Derived-Arithmetic Budgets:** Receipts are subject to explicit finite wire, structural, exact-arithmetic, and diagnostic resource limits. Exceeding a resource budget triggers a fail-closed resource `HALT`, which indicates resource exhaustion—not mathematical disproof.
4. **Local POSIX Filesystem Threat Model:** Output-path protections against overwriting frozen reference evidence operate under declared local POSIX, stable-parent, single-operator assumptions; they do not claim protection against adversarial concurrent directory swaps or kernel-level mount aliasing.
5. **No Third-Party Restricted Code Execution:** Upstream unlicensed third-party bioprocess code repositories were strictly quarantined under Level 0 Halt and were never cloned, executed, or redistributed.
