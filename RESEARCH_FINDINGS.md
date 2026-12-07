# Research Findings — The Limits of Observable Evidence

**Study:** VolMax Bioprocess Model Assurance (Fixed Synthetic E1 Profile)  
**Accepted Reference Baselines:** S0 `de87028ebb8f3d162ff25fd7cdbe8cf0a2664235` · S1 `e49d2958e2667e1f90681e8a5578faf228dddfc7`  
**Independent Disposition:** `PASS_WITH_LIMITATIONS` (Fixed Synthetic E1 Scope Only)

---

## 1. Why Accurate Fits and Mass Conservation Are Not Enough

In computational modeling for bioprocesses, chemical reactors, and digital twins, engineering validation typically centers on checking external trajectory fit and enforcing dimensional consistency and mass conservation.

Our investigation asks a sharper question: **can a dynamic process model satisfy exact external state agreement, dimensional homogeneity, and exact mass conservation—even under noise-free, complete external state observation—while still leaving an operational claim about an internal process quantity formally underdetermined?**

On our fixed synthetic three-compartment conserved mass-exchange benchmark, the answer is **yes**, proved constructively in exact rational arithmetic without executing any numerical ODE solver or floating-point quadrature.

---

## 2. Four Distinct Concepts That Must Never Be Conflated

A core contribution of this research is keeping four engineering properties strictly separated:

1. **State Observability:** Whether external sensors determine the time evolution of system states $m(t)$. In the fixed synthetic E1 profile, all three compartment masses $(m_1, m_2, m_3)$ are uniquely determined by the fixed initial state and governing dynamics.
2. **Parameter Identifiability:** Whether external observations uniquely determine every internal model parameter. Because an internal bidirectional recycle exchange cancels identically from the external state derivatives, its rate parameter cannot be uniquely identified from state-only measurements.
3. **Claim Determinacy:** Whether **every** physically admissible world compatible with the evidence yields the **same** answer to a specific operational claim:
   - For **invariant claims** (such as closed-sink total inventory conservation $M_{\text{tot}}(T) = M_{\text{tot}}(0)$), the claim is **determinate (`ClaimVerified`)** even though the internal recycle parameter is non-identifiable.
   - For **internal-flux threshold claims** ($Q \le Q_{\max}$ with $Q_{\max} = 130\text{ mg}$, i.e., $13/100{,}000\text{ kg}$), two compatible worlds share the exact same observable state trajectory yet yield opposite definite answers: Witness A satisfies $Q(w_0) \in [98.0, 106.6]\text{ mg} \le 130\text{ mg}$ (`TRUE`), while Witness B violates the threshold with $Q(w_1) \in [157.5, 172.0]\text{ mg} > 130\text{ mg}$ (`FALSE`) (conservative outward-rounded display bounds at $0.1\text{ mg}$; exact rational separation bound $\ge 51.0\text{ mg}$; conservative displayed-interval gap $50.9\text{ mg}$). The claim is certified **`Underdetermined(w_0, w_1)`**.
4. **Evidence Sufficiency:** Whether a *specific submitted evidence receipt* establishes a verdict on its own. When a receipt submits only an inconclusive witness whose outward-rounded bound straddles the threshold ($[127.8, 139.3]\text{ mg}$ across $130\text{ mg}$), the assurance checker reports **`NotDemonstrated`**—never silently fabricating missing counterexamples and never forcing an unsupported pass/fail verdict.

---

## 3. Exact Arithmetic Without Numerical Solver Execution

Rather than executing floating-point Runge-Kutta or BDF integration—where discretization and rounding errors can blur boundary claims—the accepted S1 demonstrator evaluates the fixed E1 profile strictly in **exact rational arithmetic** grounded in independently reviewed analytical bounds. No numerical ODE solver convergence study was executed in S0 or S1, and the proprietary proof construction and verifier implementation remain private.

---

## 4. Conceptual Relevance vs. Demonstrated Scope

| Demonstrated in This Study | Potential Future Industrial Relevance (Not Validated Here) |
|---|---|
| Exact constructive underdetermination on one fixed synthetic three-compartment conserved profile | Auditing digital twins and soft sensors in bioprocess and chemical engineering |
| Clean separation of `ClaimVerified`, `Underdetermined(w_0, w_1)`, `NotDemonstrated`, and fail-closed `HALT` / `REJECT` dispositions | Preventing overconfident point estimates in model-based estimation (OOA / MHE) |
| Independently verified standalone exact-rational receipt checker under hostile-input and trust-boundary challenges | Identifying what additional independent sensors or constraints are needed to resolve internal flux ambiguity |

No claim of mathematical novelty over classical structural identifiability or set-membership literature is made, and no biological or live-plant validation has been performed.

---

*Copyright © 2026 VolMax Studio Lab d.o.o. All Rights Reserved.*
