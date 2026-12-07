<p align="center">
  <img src="assets/hero/hero_banner.png" alt="VolMax Bioprocess Model Assurance — Identical Observations. Different Internal Realities." width="100%" />
</p>

# VolMax Bioprocess Model Assurance — The Limits of Observable Evidence

**Identical observable states do not necessarily determine internal process outcomes.**

Modern process models and digital twins are routinely judged by how closely their predicted trajectories match external sensor measurements and whether they satisfy conservation laws. This study demonstrates—rigorously, on a fixed synthetic three-compartment conserved process model—that **even an exact, noise-free, complete external state trajectory and exact mass conservation can still admit two physically valid internal realities that give opposite answers to an operational threshold claim**.

> **Governance & Scope Status:** `INDEPENDENTLY VERIFIED WITH LIMITATIONS — FIXED SYNTHETIC E1 SCOPE ONLY`  
> Independently audited across **7 sequential Gates** (`S0 Gates R1–R4`, `S1 Gates R1–R3`) by a separate AI reviewer (`ASTRA`, not human peer review). **No biological validation, live fermenter performance, estimator superiority, or general bioprocess applicability has been demonstrated.** Proprietary verification source code, mathematical proof templates, and adversarial fixtures remain private.

---

## 1. The Central Result

In a conserved three-compartment mass-exchange system with a hidden internal recycle pathway, two distinct internal configurations (**Witness A** and **Witness B**) generate **pointwise identical external state trajectories** across every state-only sensor while producing strictly separated values for cumulative internal recycle throughput $Q$ relative to the declared threshold $Q_{\max} = 130\text{ mg}$ ($13/100{,}000\text{ kg}$):

<p align="center">
  <img src="assets/figures/fig2_opposite_claim_outcomes.png" alt="Figure 2 — Identical Observable States, Opposite Claim Outcomes" width="100%" />
</p>

- **Witness A ($w_0$, low internal recycle):** conservative outward-rounded bound $[98.0,\; 106.6]\text{ mg} \le Q_{\max} = 130\text{ mg}$ → **Claim Satisfied (`TRUE`)**.
- **Witness B ($w_1$, high internal recycle):** conservative outward-rounded bound $[157.5,\; 172.0]\text{ mg} > Q_{\max} = 130\text{ mg}$ → **Claim Violated (`FALSE`)**.
- **Certified Verdict:** **`Underdetermined(w_0, w_1)`** (exact rational separation bound $\ge 51.0\text{ mg}$; conservative displayed-interval gap $50.9\text{ mg}$) — a positive proof that external state observations alone cannot decide the claim, even with zero measurement noise and exact mass closure.

---

## 2. Underdetermination vs. Evidence Insufficiency

A trustworthy assurance layer must distinguish **three fundamentally different outcomes** on the exact same observable data:

<p align="center">
  <img src="assets/figures/fig3_insufficiency_vs_underdetermination.png" alt="Figure 3 — Evidence Insufficiency vs. Certified Underdetermination" width="100%" />
</p>

| Concept | What It Means | Why Conflating It Causes Engineering Errors |
|---|---|---|
| **State Observability** | External sensors determine the state trajectory $m(t)$. | Full state observability does **not** guarantee that hidden internal fluxes are uniquely determined. |
| **Parameter Identifiability** | Observations uniquely pin down internal model parameters. | Non-identifiability of one parameter does **not** invalidate invariant physical claims (such as conserved total inventory). |
| **Claim Determinacy** | Every model world compatible with the evidence yields the same verdict on a target operational claim. | A model can be non-identifiable yet still yield `ClaimVerified` on invariant claims—or `Underdetermined` on flux-sensitive claims. |
| **Evidence Sufficiency** | Whether the *submitted* proof/witness receipt is strong enough to decide the claim without fabricating missing evidence. | A single straddling witness ($[127.8, 139.3]\text{ mg}$ across $130\text{ mg}$) must return **`NotDemonstrated`**, never a forced pass/fail or fabricated counterexample. |

---

## 3. Observable Equivalence (Analytical Schematic)

<p align="center">
  <img src="assets/figures/fig1_observable_equivalence.png" alt="Figure 1 — Observable Equivalence With Divergent Internal Reality" width="100%" />
</p>

Because the internal recycle exchange is symmetric between Compartments 1 and 2, it cancels algebraically from the net rate of change of every external state. Both worlds satisfy exact dimensional homogeneity and exact closed-sink mass conservation; resolving such ambiguity requires **additional independent information**—such as a direct internal-flow measurement, an additional informative observable, or independently validated structural constraints.

---

## 4. Independent Verification Summary

The standalone fixed-profile exact-rational receipt checker was independently executed and challenged by a separate AI reviewer (`ASTRA`) in an isolated Python 3.12.3 standard-library environment. All seven result groups are reported with **strictly separate denominators** (never merged):

<p align="center">
  <img src="assets/figures/fig4_verification_outcomes.png" alt="Figure 4 — Independent Verification Outcomes Across Separate Denominators" width="100%" />
</p>

Full breakdown: [`INDEPENDENT_VERIFICATION_SUMMARY.md`](INDEPENDENT_VERIFICATION_SUMMARY.md).

---

## 5. Potential Industrial Relevance (Conceptual)

<p align="center">
  <img src="assets/figures/fig5_industrial_relevance.png" alt="Figure 5 — From External Observations to Evidence-Based Engineering Decisions" width="100%" />
</p>

While this study is strictly bounded to a fixed synthetic model, the underlying assurance pattern is conceptually relevant to:
- **Industrial Process Monitoring & Soft Sensors:** Detecting when external telemetry cannot support claims about unmeasured internal recirculation, load, or byproduct turnover.
- **Model-Based Estimation & Digital Twins:** Preventing overconfident point estimates when physically valid competing mechanisms fit external data identically.
- **Targeted Information & Instrumentation Design:** Identifying what additional sensors or independent constraints are needed to convert an underdetermined operational claim into a determinate one.

*These industrial applications are conceptual motivation only and have **not** been validated on live bioprocesses, bioreactors, or industrial plants.*

---

## 6. Technical Brief & Showcase Contents

- **Technical Research Brief (PDF):** [`brief/VolMax_Bioprocess_Model_Assurance_Technical_Brief.pdf`](brief/VolMax_Bioprocess_Model_Assurance_Technical_Brief.pdf)
- **Scientific Narrative:** [`RESEARCH_FINDINGS.md`](RESEARCH_FINDINGS.md)
- **Independent Verification Summary:** [`INDEPENDENT_VERIFICATION_SUMMARY.md`](INDEPENDENT_VERIFICATION_SUMMARY.md)
- **Binding Limitations & Scope Boundaries:** [`LIMITATIONS.md`](LIMITATIONS.md)
- **Figure Captions:** [`FIGURE_CAPTIONS.md`](FIGURE_CAPTIONS.md)
- **Asset Inventory & Integrity:** [`ASSET_INVENTORY.md`](ASSET_INVENTORY.md) · [`MANIFEST_SHA256.txt`](MANIFEST_SHA256.txt)

---

**Copyright © 2026 VolMax Studio Lab d.o.o. All Rights Reserved.** See [`LICENSE`](LICENSE).
