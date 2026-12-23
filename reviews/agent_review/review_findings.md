# Agent Peer Review: SCR-dynamics JDSMC Manuscript

- Reviewed artifact: `SCRdynamics_journal.pdf` (13 pages, commit `3603b94`)
- Target journal: ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- Review date: 2026-12-22
- Overall recommendation: Major Revision

---

## Executive Summary

The manuscript presents a physically grounded discrete-time switched nonlinear model for diesel engine SCR-ASC $\text{NO}_x$ reduction, paired with a two-stage convex identification framework (mode-independent linear programming for the saturation ceiling followed by least squares for unsaturated dynamics). The core modeling idea and directional cross-sensitivity bound preservation result are publication-worthy for ASME JDSMC.

Before submission, the manuscript requires fixes for several concrete mathematical and statistical errors (notably the half-normal vs. exponential MLE statement, the cross-sensitivity bias sign error, the Eq. (34) depletion trap, the Eq. (52) index shift, the exhaust density claim, and the unaddressed cold-FTP low-zone aging reversal in Table 1), deeper experimental and reproducibility reporting, legible figures, and bibliography repairs.

---

## Evaluation Scorecard

| Criterion | Score | Assessment |
| --- | --- | --- |
| Significance and novelty | 7.5 / 10 | Strong practical framing; delta vs. `[40]` unclear |
| Mathematical rigor | 5.5 / 10 | Errors in Eqs. (34), (36), (49) to (52), $\rho_0$ |
| Experimental validation | 5.5 / 10 | Missing specs, $\hat\theta_{\text{NO}_x}$, Cold-FTP, aged CV |
| Structure and prose | 7.0 / 10 | Clear flow; missing explicit $\phi_{\text{NO}_x}$ vector |
| Figures and citations | 4.5 / 10 | Footer overlap, tiny plots, broken refs `[17,32,42]` |

---

## Core Strengths

1. Physically motivated discretization: Formulating molar conservation directly over intra-sample residence times ($t_s > \tau$, Eq. 1, Fig. 3) resolves both the sampling-rate mismatch and single-cell CSTR causality reversal.
2. Clean state elimination and SETNARX structure: Eliminating unobservable surface coverage $\sigma$ via inter-sample $\text{NO}_x$ reduction $\eta(k)$ (Eqs. 19 to 24) and flow scaling (Eq. 29) produces a linear-in-parameters model (Eq. 31) with an observable guard condition (Eq. 33).
3. Decoupled convex ceiling identification: Using the saturation upper bound (Eq. 35) in a linear program (Eq. 36) estimates $\theta_{\text{sat}}$ without requiring mode labels.
4. Directional cross-sensitivity invariance: Showing that non-negative tailpipe ammonia cross-sensitivity ($\varepsilon_\chi \ge 0$) preserves the LP bounding inequality unconditionally (Eq. 47) is a clear, practically valuable contribution.

---

## Master Tracking Table

Items are grouped into Tier 1 (technical correctness), Tier 2 (reviewer-proofing and validation), and Tier 3 (production polish).

| ID | Tier and Location | Finding Summary | Status |
| --- | --- | --- | --- |
| AR-1 | Tier 1, Sec. 3.1.2 (p. 6) | Half-normal vs. exponential MLE in Eq. (36) | Completed |
| AR-2 | Tier 1, Sec. 4.2.2 (p. 10) | Sign error and missing scaling in Eqs. (49) to (51) | Completed |
| AR-3 | Tier 1, Sec. 2.4.5 (p. 6) | Depletion trap and guard lag in Eq. (34) | Pending |
| AR-4 | Tier 1, Sec. 4.2.2 (p. 10) | Index shift for $y_{\text{NO}_x}(k)$ in Eqs. (52) to (53) | Completed |
| AR-5 | Tier 1, Sec. 4.1.2 (p. 9) | Wrong $\rho_0 = 1.2\,\text{kg/m}^3$ at $250\,{}^\circ\text{C}$ | Pending |
| AR-6 | Tier 1, Sec. 3.4.1 (p. 7) | Unexplained cold-FTP low-zone reversal in Table 1 | Pending |
| AR-7 | Tier 1, Secs. 2.1, 2.2.3 | Non-integer $n_\tau$ and urea slug assumptions | Pending |
| AR-8 | Tier 1, Sec. 5.1 (pp. 10-11) | Boundary LP Wald regularity and Eq. (57) gaps | Pending |
| AR-9 | Tier 2, Sec. 1 | Novelty delta vs. `[40]` (`DS-26-1173`) and `[28]` | Pending |
| AR-10 | Tier 2, Sec. 3.4 | Missing engine, catalyst, aging, filtering specs | Pending |
| AR-11 | Tier 2, Secs. 2.4.2, 3.3 | Undefined $\phi_{\text{NO}_x}(k)$; no $\hat\theta_{\text{NO}_x}$ table | Pending |
| AR-12 | Tier 2, Secs. 3.1.2, 3.2 | Hard-LP outlier risk; $\epsilon_{\text{sat}}$ vs. Fig. 9 | Pending |
| AR-13 | Tier 2, Secs. 3.4, 3.5 | CSTR baseline spec, Cold-FTP Table 2, aged CV | Pending |
| AR-14 | Tier 2, Title and Abstract | "and Control" scope gap; >50% CV qualification | Pending |
| AR-15 | Tier 2, Sec. 4.1 (p. 9) | $A_1$ to $A_9$ text vs. $A_1$ to $A_{10}$ in Sec. 2 | Completed |
| AR-16 | Tier 3, Page 1 | Footer overlap and 2025 vs. 2026 date mismatch | Completed |
| AR-17 | Tier 3, Figs. 6 to 14 | Tiny plots, raw titles, overlapping Fig. 14 bands | Blocked |
| AR-18 | Tier 3, Figs. 3 to 5 | Stale labels ($n$, $u_{inj}$, $x_2/x_3$, $\eta$) | Blocked |
| AR-19 | Tier 3, Layout and prose | Sec. 2.3 orphan $\sigma$, Eq. (8), spelling, decimals | Completed |
| AR-20 | Tier 3, Nomenclature | Unused CSTR entries, $\tau_0$ label, missing symbols | Completed |
| AR-21 | Tier 3, `refs.bib` | Broken `[17]`, `[32]`, `[41]`; missing SAE numbers | Partial |

---

## Detailed Findings: Tier 1 (Technical and Mathematical Correctness)

### AR-1: Incorrect Noise Distribution for LP-as-MLE (Eq. 36) [Completed, Option A]

- Location: `secs/3-sysID/1-sat_estimation.tex` (lines 29 to 31), PDF p. 6; companion Fisher-information clause in `secs/5-conclusion/0-conclusion.tex` (lines 44 to 46), PDF p. 10
- Provenance checked: Both the Thesis (`Thesis/secs/5-sat_detect/2_subs/2-1_MLE_derivation.tex` lines 7 to 53) and the SatSys paper (`SCR_SatSysID_JDSMC/secs/3-subs/3-0-Apx-MLE_derivation.tex` lines 7 to 40) derive the half-normal constrained QP MLE and then replace the $\ell_2$ norm with the $\ell_1$ norm citing "norm equivalence," while citing Trump `[35]` (`942636`, exponential noise). Norm equivalence ($\frac{1}{\sqrt{N-1}}\|\varepsilon\|_1 \le \|\varepsilon\|_2 \le \|\varepsilon\|_1$) bounds the objective rather than preserving minimizers.
- Applied fix (Option A):
  - Kept the half-normal model (`[34]`), stated the constrained QP as the exact half-normal MLE using an unnumbered `align*` (preserving equation numbers `(36)` to `(57)`), reframed Eq. (36) as its tractable $\ell_1$ upper-bound LP relaxation (noting the minimizer differs in general from the QP), removed the `\cite{942636}` (Trump 2001) citation, and cited `\cite{charla2026modelling}` (renumbered to `[35]` by BibTeX) at the end of that relaxation sentence.
  - Added a clarifying clause in Section 5.1 stating that $I(\hat\theta_{\text{sat}})$ is evaluated from the half-normal (QP) log-likelihood as an asymptotic covariance approximation.
  - Synced `ref_notes/NotesMD/3-System_Identification.md`, `6-Conclusions_and_Aging_Diagnostics.md`, and `derivation.md`. External Thesis and `SCR_SatSysID_JDSMC` repositories were left untouched.

### AR-2: Cross-Sensitivity Bias Sign Error and Missing Scaling (Eqs. 49 to 51) [Completed]

- Location: `secs/4-practical_considerations/2-cross_sensitivity.tex` (lines 51 to 68), PDF p. 10
- Provenance checked: Thesis (`Thesis/secs/5-sat_detect/3-testcell_aging.tex`, lines 35 to 39) and SatSys (`SCR_SatSysID_JDSMC/secs/3-subs/3-4-NOx_sensor_results.tex`, lines 8 to 12) had true $\eta(k)$ in the substituted cost; adapting to `SCR-dynamics_JDSMC` replaced $\eta$ with $\eta_\chi(k+1)$ (double-counting $\varepsilon_\chi$) and wrote $+\theta_{\varepsilon_\chi}$. Comparing FTIR (`Table 5.1`) vs. $\text{NO}_x$ sensor (`Table 5.2`) $\hat\theta_3$ confirms downward shifts on all four Hot-FTP runs ($-1.83$ to $-3.07$).
- Applied fix:
  - Restated Eq. (49) at step $k+1$ with $\phi_{\text{sat}}(k) = (u_1(k)/F(k))\phi_2(T(k))$ (noting equivalence to decomposing $\varepsilon_{\bar\eta_F}(k+1)$ onto $\phi_2(T(k))$).
  - Rewrote Eq. (50) as the substituted sensor-data LP objective (using true $\eta(k+1)$, not $\eta_\chi(k+1)$) together with the shifted inequality constraint $\phi_{\text{sat}}^T(k)(\theta + \theta_{\varepsilon_\chi}) \ge \eta(k+1) - \Delta\varepsilon_\chi(k+1)$.
  - Distinguished $\hat\theta_{\text{sat},\chi}$ from $\hat\theta_{\text{sat}}$ and corrected Eq. (51) to $\hat\theta_{\text{sat},\chi} \approx \hat\theta_{\text{sat}} - \theta_{\varepsilon_\chi}$ under negligible residual $\Delta\varepsilon_\chi$.
  - Synced `ref_notes/NotesMD/4-PracticalConsiderations.md`.

### AR-3: Depletion Trap and Guard Lag in Switched Model (Eq. 34)

- Location: `secs/2-modeling/4-parametrization.tex` (lines 93 to 122), PDF p. 6
- Issue:
  - Branch 3 of Eq. (34) outputs $0$ whenever $\bar\eta_F(k) = 0$ and $G(k) \le 0$. If the catalyst starts empty ($\bar\eta_F(k) = 0$) and urea is dosed ($u_{2F}(k-1) > 0$), Eq. (30) predicts positive adsorption $\bar\eta_F(k+1) = u_{2F}(k-1)\phi_2^T(k-1)\theta_\Gamma > 0$, yet Eq. (34) locks $\bar\eta_F(k+1) = 0$ permanently as long as $G(k) \le 0$.
  - Evaluating $G(k) = t_s \nu_u k_{ads}(k-1)(\bar\eta_F(k) - \bar\eta_{F,\text{sat}}(k-1))$ tests step $k$ against the ceiling at $k-1$ (a one-step lag relative to Eq. 26's $\eta^{ub}(k+1) > \eta_{\text{sat}}(k)$) and omits the desorption/oxidation/SCR consumption terms when testing whether free sites refill.
- Recommended fix: Replace Branch 3's condition with $\bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} \le 0$ (and Branch 1 with $> 0$), matching Eq. (26) and the audited derivation in `ref_notes/NotesMD/derivation.md`. Explicitly state the one-step approximation inherent in $G(k)$.

### AR-4: Time-Index Mismatch for $y_{\text{NO}_x}(k)$ (Eqs. 52 to 53 vs. Eq. 38) [Completed]

- Locations: `secs/4-practical_considerations/2-cross_sensitivity.tex` (Eqs. 52 to 53), synced with `secs/3-sysID/3-unsat_estimation.tex` (line 10, Eq. 38) and `ref_notes/NotesMD/4-PracticalConsiderations.md`.
- Applied fix: Updated Eqs. (52) and (53) to the forward first-difference index $y_{\text{NO}_x}(k) = \bar\eta_F(k+1) - \bar\eta_F(k)$, $y_{\text{NO}_x,\chi}(k) = \bar\eta_{F,\chi}(k+1) - \bar\eta_{F,\chi}(k) = y_{\text{NO}_x}(k) - \Delta\varepsilon_{\bar\eta_F}(k)$, and $\Delta\varepsilon_{\bar\eta_F}(k) = \varepsilon_{\bar\eta_F}(k+1) - \varepsilon_{\bar\eta_F}(k)$, changing "backward difference" to "first difference".

### AR-5: Physically Incorrect Exhaust Density Value ($\rho_0$)

- Location: `secs/4-practical_considerations/1-model_validity_constraints.tex` (lines 41 to 43), PDF p. 9
- Issue: Text states $\rho_0 \approx 1.2\,\text{kg/m}^3$ at $250\,{}^\circ\text{C}$. Ambient air/exhaust at $20\,{}^\circ\text{C}$ and $1\,\text{atm}$ has density $\approx 1.2\,\text{kg/m}^3$; ideal-gas exhaust at $250\,{}^\circ\text{C}$ ($523.15\,\text{K}$) has density $\approx 0.67\,\text{kg/m}^3$, yielding $\tau_0 \approx 17\,\text{g}$ and $F > 17\,\text{g/s}$.
- Recommended fix: Clarify that $\rho_0 = 1.2\,\text{kg/m}^3$ is the cold/ambient reference density yielding a conservative flow threshold ($F > 30\,\text{g/s}$ safely enforces the hot-exhaust bound $F > 17\,\text{g/s}$).

### AR-6: Unexplained Cold-FTP Low-Zone Reversal in Table 1

- Location: `secs/3-sysID/3b-results.tex` (lines 70 to 75, 90, 97), PDF p. 7
- Issue: In Table 1, the dominant constant Chebyshev coefficient $[0]$ drops for all three high-temperature zones under aging, but for `cold-FTP low` ($< 200\,{}^\circ\text{C}$) it increases from $45.00$ (degreened) to $50.63$ (aged), a $+12.5\%$ shift in the opposite direction. The text silently restricts its claim to "every high temperature zone" without explaining the low-zone anomaly.
- Recommended fix: Explain the physical or numerical cause (e.g., sub-$200\,{}^\circ\text{C}$ kinetics, unmodeled AMOX/selectivity violations, transient spikes, or LP sensitivity to few extreme samples in the cold-start window).

### AR-7: Non-Integer $n_\tau$ and Urea Dosing Idealization

- Locations:
  - `secs/2-modeling/1-reactions.tex` (line 21), PDF p. 3: Assumption $A_5$ requires $n_\tau \in \mathbb{Z}^+$, yet $\tau = \tau_0/F(k)$ varies continuously over transient drive cycles. Discuss the approximation error from fractional $n_\tau = t_s/\tau(k)$.
  - `secs/2-modeling/2-physical_models.tex` (lines 87 to 91), PDF p. 4: Eq. (16) treats the entire injected slug volume $t_s u_2(k)$ as decomposing at constant rate $2 r_u$ over $t_s$, omits explicit AdBlue concentration (32.5 wt%) and injection ramp/delay effects, and assumes `u_2` in $\text{m}^3/\text{s}$ while Fig. 9 legend labels `u_2` in `ml/sec`.
  - `secs/2-modeling/2-physical_models.tex` (line 72) vs. `3-NOx_IO_model.tex` (line 11): Eq. (15) omits time argument $(k)$ on $\tau$ and $k_{scr}$, whereas Eq. (20) includes them.
  - Singularities: Eqs. (21) and (29) divide by $u_1(k)$ and $F(k)$, requiring an explicit $u_1(k) > u_{1,\min}$ and $F(k) > F_{\min}$ guard (shown only in Fig. 5, omitted from Section 4.1).

### AR-8: Boundary LP Regularity for Wald Test and Conceptual Control Eq. (57)

- Location: `secs/5-conclusion/0-conclusion.tex` (lines 32 to 66), PDF pp. 10 to 11
- Issues:
  - Eq. (55) applies standard asymptotic Wald testing ($I(\hat\theta_{\text{sat}})$, $\beta$, $\chi^2$) to $\hat\theta_{\text{sat}}$ from Eq. (36). An LP upper-envelope MLE sits on the boundary of the parameter support (non-regular estimation where standard Fisher-information asymptotic normality does not hold without careful justification). No $T_w$, $\beta$, $P_D$, or $P_{FA}$ numbers are shown in the paper.
  - Eq. (57) presents a bilevel dosing optimization with no feasibility proof, no closed-loop simulation, no preview/estimation discussion for future $T(k+1)$, $F(k+1)$, $u_1(k+1)$, and an ambiguous dummy variable $u_2$ in the inner maximization ($\max_{u_2 \ge 0, G(k+2) \le 0} \bar\eta_F(k+2)$).
- Recommended fix: Qualify the regularity/asymptotic approximation (or reference the companion diagnostics paper `[40]` / thesis `[27]` clearly for empirical Wald results), disambiguate the inner variable in Eq. (57), and state future-input handling (e.g., ZOH or MPC preview).

---

## Detailed Findings: Tier 2 (Reviewer-Proofing and Validation)

### AR-9: Missing Novelty Statement Relative to `[40]` (`DS-26-1173`) and `[28]`

- Location: `secs/1-intro/0-intro.tex`
- Issue: Ref. `[40]` is an accepted ASME JDSMC paper by the same authors on SCR-ASC modeling and parameter estimation under catalyst saturation for aging diagnostics. Ref. `[28]` is their 2024 IFAC paper. Section 1 does not state the specific contributions of this manuscript beyond `[28]` and `[40]`.
- Recommended fix: Add a concise contribution paragraph or bullet list at the end of Section 1 clearly delineating what is new here (e.g., full unsaturated switched dynamics, guard condition, cross-validation across drive cycles, and Section 4 practical validity analysis).

### AR-10: Missing Experimental Setup and Filtering Statistics

- Location: `secs/3-sysID/3b-results.tex` (lines 3 to 15), PDF p. 7
- Issue: Omits engine displacement/rating, catalyst formulation (Cu-zeolite vs. Fe-zeolite vs. vanadia), hydrothermal aging protocol (hours and temperature), instrumentation models, original logging rate before decimation to $t_s = 1\,\text{s}$, and exact sample retention counts after filtering.
- Notable omission: Hot-FTP retains only $634\text{--}638$ samples out of $1200\,\text{s}$ (roughly $53\%$), meaning nearly half of the transient cycle is discarded without discussing impact on coverage or diagnostic availability.

### AR-11: Missing Explicit $\phi_{\text{NO}_x}(k)$ and $\hat\theta_{\text{NO}_x}$ Identification Results

- Locations: `secs/2-modeling/4-parametrization.tex` (lines 69 to 75) and `secs/3-sysID/3-unsat_estimation.tex`
- Issue: Eq. (31) never writes out the 9-element regressor vector $\phi_{\text{NO}_x}(k)$ explicitly (even though Section 3.3 claims it avoids noise-amplifying multiplication/division of the same signals, namely using $-F(k-1)\eta(k)\phi_1(k-1)$ instead of $-u_1(k-1)\bar\eta_F(k)\phi_1(k-1)$). No $\hat\theta_{\text{NO}_x}$ estimates, parameter uncertainties, condition numbers, or physical sign checks are reported anywhere in Section 3.

### AR-12: Hard-LP Outlier Sensitivity and Threshold Consistency

- Locations: `secs/3-sysID/1-sat_estimation.tex` (Eq. 36), `2-segment_id.tex` (line 11), `3b-results.tex` (Fig. 9, Table 2)
- Issue: Eq. (36) enforces hard inequality constraints with zero slack variables, so a single positive noise outlier lifts the entire envelope. Fig. 9 legend plots `eta_sat \pm 3\sigma_{flux}` (undefined in the text), whereas Eq. (37) uses a fixed $\epsilon_{\text{sat}} = 2.5 \times 10^{-3}\,\text{mol/m}^3$. Section 4.2.1 says $\epsilon_{\text{sat}}$ is "adjusted upward" under $\text{NO}_x$ sensor cross-sensitivity, yet Table 2 never states the sensor-side threshold used.

### AR-13: Benchmark Fairness, Cold-FTP Counts, and Aged Cross-Validation

- Locations: `secs/3-sysID/3b-results.tex` (Tables 2 and 3) and `4-cross_validation.tex` (Table 4)
- Issues:
  - Table 3 gives no equations, parameter count, or fitting protocol for the "linearized single-cell CSTR baseline" ($7.1\%$ to $27.7\%$), making fairness impossible to judge. Add at least parameter count and reference/formulation, plus an ablation if feasible.
  - Table 2 omits Cold-FTP entirely despite reporting Cold-FTP in Tables 1, 3, and 4.
  - Table 4 cross-validates only degreened runs (`DG_1` to `DG_3`); aged cross-validation and cross-cycle validation (e.g., RMC-trained parameters evaluated on hot-FTP) are absent.
  - Note the practical tension with Section 4.1.1 ("parameter estimates are specific to the thermal regime and do not generalize across distinct operating profiles"): clarify how an on-board system selects parameter sets across arbitrary real-world driving.

### AR-14: Title-Scope Mismatch and Abstract Fit Qualification

- Locations: `SCRdynamics_journal.tex` (line 37) and `secs/0-front-back/0-abstract.tex` (lines 33 to 34)
- Issues:
  - Appending "and Control" to the title implies controller synthesis and closed-loop validation, yet control is limited to one conceptual paragraph and Eq. (57) in Section 5.1. Either add a closed-loop simulation demonstration or remove "and Control" from the title (or reframe clearly as "Implications for Diagnostics and Control").
  - The abstract states "achieving fits above $50\%$," which holds for training data (Table 3: $52.9\%$ to $71.9\%$) but not for cold-FTP cross-validation (Table 4: $39.41\%$ to $42.17\%$). Qualify "above $50\%$ on training data" and report the cross-validation range honestly.

### AR-15: Assumption Count Mismatch in Section 4.1 [Completed]

- Location: `secs/4-practical_considerations/1-model_validity_constraints.tex` (line 3), PDF p. 9
- Applied fix: Updated `($A_1$ to $A_9$)` to `($A_1$ to $A_{10}$)` matching Section 2, and synced `ref_notes/NotesMD/4-PracticalConsiderations.md` and `ref_notes/NotesMD/derivation.md`.

---

## Detailed Findings: Tier 3 (Figures, Typesetting, and Bibliography)

### AR-16: Page 1 Footer Overlap and Year Mismatch [Completed]

- Location: `SCRdynamics_journal.tex` (lines 1, 8, 15, and 46), PDF p. 1
- Applied fix: Added `asmejour`'s built-in `nocopyright` option (eliminates `[LO]`/`[CO]` footer collision on Page 1), updated `\PaperYear{2025}` to `\PaperYear{2026}`, and fixed `Diesel Engnine` typo in `pdfkeywords`.

### AR-17: Figure Legibility and Raw Plot Labels (Figs. 6 to 14) [Blocked: needs plot scripts]

- Locations: `secs/3-sysID/3b-results.tex`, `4-practical_considerations/2-cross_sensitivity.tex`, `5-conclusion/0-conclusion.tex`
- Issues:
  - Figs. 6 to 8, 10 to 12, and 14 are placed at `0.24\textwidth` (half a column wide), making axis ticks, units, and legends unreadable at print scale.
  - Plot titles/legends contain raw script identifiers (`dg_rmc`, `aged_hftp Test-cell Data`, `eta_saturated`, `%fit = 71.86` while Table 3 shows `71.9%`, `u_2 [x10^-1 ml/sec]`).
  - Fig. 14's right ($\text{NO}_x$ sensor) panel shows substantially overlapping uncertainty bands across parts of the temperature range without quantitative separation statistics.
  - No `.py`/`.m` source plotting scripts exist in this repo or `Thesis/figs/`; internal labels and font sizes require regenerating those plots from source.

### AR-18: Stale Notation Inside Figures 3, 4, and 5 [Blocked: needs source exports]

- Fig. 3 (`figs/1-intro/mdl_valid.png`, p. 3): Legend still displays `Model Sector [n\tau = t_s]` and `CSTR Sector [\tau = n t_s]` instead of $n_\tau$ and $n_f$ (no source script in repo).
- Fig. 4 (`figs/2-model/SCR-ASC_ModelReduced.png`, p. 3): Labels urea input `u_{inj}` and states `x_1, x_2, x_3` (`[NH_3]^{ads}` as `x_3`), mismatching Section 2's $u_2$ and $\sigma$ (no source file in repo).
- Fig. 5 (`figs/2-model/hybrid_model.png`, p. 6): Mode invariant labels write `0 < \eta(k+1) < u_1(k)` instead of $\bar\eta_F$ coordinates, and guard arrow labels use $\ge 0$ vs. $< 0$ instead of Eq. (34)'s $> 0$ vs. $\le 0$ (`Thesis/figs/4-NOx_mdl/hybrid_model.drawio` exists for re-export).

### AR-19: Typography, Spelling, Rounding, and Cross-References [Completed]

- Applied fixes:
  - Shortened Sec. 2.3 heading (`secs/2-modeling/3-NOx_IO_model.tex:1`) to `Eliminating the Unobservable $\sigma$` so $\sigma$ no longer orphans onto a second line.
  - Converted Eq. (8) (`secs/2-modeling/2-physical_models.tex:12-15`) and Eq. (22) (`secs/2-modeling/3-NOx_IO_model.tex:22-26`) to `multline` so `(8)` and `(22)` stay aligned instead of wrapping below their equations.
  - Standardized active prose/titles to American English (`Modeling`, `modeled`, `Parameterization`, `parameterizes`, `parameterizing`, `parameterized`) across `SCRdynamics_journal.tex`, `0-intro.tex`, `0-modeling.tex`, `1-reactions.tex`, `2-physical_models.tex`, `4-parametrization.tex`, and `1-sat_estimation.tex`.
  - Rounded Table 4 (`secs/3-sysID/4-cross_validation.tex`) to 1 decimal place matching Table 3 and fixed the prose spread from `4--14` to `2.4--17.2` percentage points (matching `71.9 - 54.7 = 17.2` and `61.9 - 59.4 = 2.5` from unrounded `61.86 - 59.44 = 2.42`).
  - Updated `secs/3-sysID/3b-results.tex:15` cross-reference to `Section~\ref{sec::model_validity_constraints}` (`Section 4.1`) and clarified Table 1 caption (`descending Chebyshev orders of \phi_2 in (28)`).

### AR-20: Nomenclature Cleanup (`secs/0-front-back/0-symb_list.tex`) [Completed]

- Applied fixes:
  - Removed unused CSTR entries `b_{urea}`, `u_{inj}`, `F_{vol}`, and `\tau_{urea}`.
  - Updated `\tau_0` label to `Characteristic chamber exhaust gas mass $V_{scr}\rho_0$ $(\text{kg})$`.
  - Converted units to upright text (`\text{mol/m}^3`, `\text{kg/s}`, `\text{s}`, `\text{kg}`, etc.).
  - Added missing active symbols (`k_{scr/ads}`, `H`, `Y, \hat Y`, `\gamma_{ads}`, `\gamma_{des}`, `\varepsilon_\eta`, `\Phi_{\text{sat}}`) in alphabetical order. Note: `V` vs. `V_{scr}` equivalence remains to be clarified in manuscript prose if both denote the same chamber.

### AR-21: Bibliography Errors (`refs.bib`, PDF pp. 11 to 12) [Partial]

- Applied fixes:
  - Converted `nova2014urea` (`[17]`) to `@incollection` with `editor = {Nova, Isabella and Tronconi, Enrico}`, `chapter = {14}`, `volume = {5}`, Springer, 2014 (exact chapter page range still optional to add).
  - Replaced `press2003numerical` (`[32]`) book review entry with `@book` *Numerical Recipes in C++*, 2nd ed., Cambridge University Press, 2002 (fixed `Vetterling` spelling).
  - Fixed capitalization/formulas in `jain2020term`, `matsumoto2016model`, `herman2010diagnostic`, `perrin2017diagnostic`, `kim2017fault`, `hu2017improving` (also `an` -> `a`), `upadhyay2002modeling`, `zhao2015urea`, `shrestha2016selective`, `hiremath2015development`, `jain2017modeling` (`Diesel-Electric`), and `jain2023model`.
- Remaining author lookups (not guessed):
  - `hiremath2015development` (`[41]`): confirm thesis type (`@mastersthesis` vs. `@phdthesis`) and school (Purdue University).
  - Missing SAE paper numbers for `matsumoto2016model`, `gieshoff2000improved`, `stadlbauer2015adaptive`, `schar2004control`, `devarakonda2008adequacy`, `joo2008study`, and `willems2007closed`.
