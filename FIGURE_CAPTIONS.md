# Figure Captions

All visual assets strictly distinguish **conceptual illustrations** (Hero Banner, Figure 1, Figure 5) from **quantitative figures derived from accepted frozen S0/S1 evidence** (Figure 2, Figure 3, Figure 4). Zero invented trajectory samples are used. Where numerical bounds are displayed in mg ($1\text{ kg} = 10^6\text{ mg}$), intervals use **conservative outward rounding to $0.1\text{ mg}$** derived directly from the frozen exact rational enclosures.

---

### Hero Illustration — `assets/hero/hero_banner.{png,svg}`
**Conceptual Illustration (Not a Scientific Result or Simulation):** Dark scientific-industrial comparison of two visually identical three-compartment cylindrical process systems sharing identical external fluid levels and matched external sensor readouts, while concealing starkly different internal recycle flows (calm cyan exchange in System A vs. intense amber internal recycle loop in System B). Illustrates the central message: *Identical Observations. Different Internal Realities.*

### Figure 1 — `assets/figures/fig1_observable_equivalence.{png,svg}`
**Analytical Equivalence Schematic (Not a Numerical ODE Simulation):** Schematic comparison of World A ($w_0$, low internal recycle) and World B ($w_1$, high internal recycle) in the fixed synthetic three-compartment conserved system. Because symmetric bidirectional exchange between Tanks 1 and 2 cancels identically from external state derivatives, both worlds share identical external state trajectories $m(t; w_0) \equiv m(t; w_1)$ and exact closed-sink mass conservation while diverging in hidden cumulative internal recycle throughput $Q$.

### Figure 2 — `assets/figures/fig2_opposite_claim_outcomes.{png,svg}`
**Quantitative Result (Accepted Exact Rational Enclosures, Outward-Rounded to $0.1\text{ mg}$):** Independently verified rational enclosures on hidden cumulative internal recycle throughput $Q$ relative to the declared constructive threshold $Q_{\max} = 130\text{ mg}$ ($13/100{,}000\text{ kg}$). Witness A ($[98.0, 106.6]\text{ mg}$) lies strictly below $Q_{\max}$ (`TRUE`), while Witness B ($[157.5, 172.0]\text{ mg}$) lies strictly above $Q_{\max}$ (`FALSE`), certifying `Underdetermined(w_0, w_1)` with an exact rational separation bound $\ge 51.0\text{ mg}$ (conservative displayed-interval gap $50.9\text{ mg}$ from outward-rounded endpoints).

### Figure 3 — `assets/figures/fig3_insufficiency_vs_underdetermination.{png,svg}`
**Quantitative & Semantic Comparison (Accepted P10 Receipt Semantics):** Contrasts three distinct assurance verdicts on the same observable evidence: (A) certified `Underdetermined(w_0, w_1)` from a strictly separated witness pair across $Q_{\max} = 130\text{ mg}$; (B) receipt-local `NotDemonstrated` from a single witness whose conservative outward-rounded bound $[127.8, 139.3]\text{ mg}$ straddles $130\text{ mg}$ (the checker refuses to fabricate absent witnesses); and (C) `ClaimVerified` on the closed-sink total inventory invariant, which holds across all compatible worlds despite internal parameter non-identifiability.

### Figure 4 — `assets/figures/fig4_verification_outcomes.{png,svg}`
**Quantitative Verification Summary (Independent S1 Gate R3 Execution):** Independently reproduced results across all six requested verification groups plus 36 fresh bounded adversarial probes executed by ASTRA (`PASS_WITH_LIMITATIONS`), keeping all seven denominators strictly separate (`24/24` active registered controls with `18` deferred excluded, `10/10` original unit tests, `42/42` R1 probes, `7/7` R2 regressions, `26/26` R2 probes, `4/4` R3 regressions, `36/36` fresh R3 probes).

### Figure 5 — `assets/figures/fig5_industrial_relevance.{png,svg}`
**Conceptual Application Framework (Not Validated on Live Systems):** High-level engineering pipeline connecting external observations, mechanistic process models, the assurance layer (observability, identifiability, claim determinacy, evidence sufficiency), and operational decision boundaries across potential industrial applications (process monitoring, soft sensors, model-based estimation, digital twins, and information design).
