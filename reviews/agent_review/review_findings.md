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
| AR-2 | Tier 1, Sec. 4.2.2 (p. 10) | Sign error and missing scaling in Eqs. (49) to (51) | Pending |
| AR-3 | Tier 1, Sec. 2.4.5 (p. 6) | Depletion trap and guard lag in Eq. (34) | Pending |
| AR-4 | Tier 1, Sec. 4.2.2 (p. 10) | Index shift for $y_{\text{NO}_x}(k)$ in Eqs. (52) to (53) | Pending |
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
| AR-15 | Tier 2, Sec. 4.1 (p. 9) | $A_1$ to $A_9$ text vs. $A_1$ to $A_{10}$ in Sec. 2 | Pending |
| AR-16 | Tier 3, Page 1 | Footer overlap and 2025 vs. 2026 date mismatch | Pending |
| AR-17 | Tier 3, Figs. 6 to 14 | Tiny plots, raw titles, overlapping Fig. 14 bands | Pending |
| AR-18 | Tier 3, Figs. 3 to 5 | Stale labels ($n$, $u_{inj}$, $x_2/x_3$, $\eta$) | Pending |
| AR-19 | Tier 3, Layout and prose | Sec. 2.3 orphan $\sigma$, Eq. (8), spelling, decimals | Pending |
| AR-20 | Tier 3, Nomenclature | Unused CSTR entries, $\tau_0$ label, missing symbols | Pending |
| AR-21 | Tier 3, `refs.bib` | Broken `[17]`, `[32]`, `[42]`; missing SAE numbers | Pending |

---

## Detailed Findings: Tier 1 (Technical and Mathematical Correctness)

### AR-1: Incorrect Noise Distribution for LP-as-MLE (Eq. 36) [Completed, Option A]

- Location: `secs/3-sysID/1-sat_estimation.tex` (lines 29 to 31), PDF p. 6; companion Fisher-information clause in `secs/5-conclusion/0-conclusion.tex` (lines 44 to 46), PDF p. 10
- Provenance checked: Both the Thesis (`Thesis/secs/5-sat_detect/2_subs/2-1_MLE_derivation.tex` lines 7 to 53) and the SatSys paper (`SCR_SatSysID_JDSMC/secs/3-subs/3-0-Apx-MLE_derivation.tex` lines 7 to 40) derive the half-normal constrained QP MLE and then replace the $\ell_2$ norm with the $\ell_1$ norm citing "norm equivalence," while citing Trump `[35]` (`942636`, exponential noise). Norm equivalence ($\frac{1}{\sqrt{N-1}}\|\varepsilon\|_1 \le \|\varepsilon\|_2 \le \|\varepsilon\|_1$) bounds the objective rather than preserving minimizers.
- Applied fix (Option A):
  - Kept the half-normal model (`[34]`), stated the constrained QP as the exact half-normal MLE using an unnumbered `align*` (preserving equation numbers `(36)` to `(57)`), reframed Eq. (36) as its tractable $\ell_1$ upper-bound LP relaxation (noting the minimizer differs in general from the QP), removed the `\cite{942636}` (Trump 2001) citation, and cited `\cite{charla2026modelling}` (renumbered to `[35]` by BibTeX) at the end of that relaxation sentence.
  - Added a clarifying clause in Section 5.1 stating that $I(\hat\theta_{\text{sat}})$ is evaluated from the half-normal (QP) log-likelihood as an asymptotic covariance approximation.
  - Synced `ref_notes/NotesMD/3-System_Identification.md`, `6-Conclusions_and_Aging_Diagnostics.md`, and `derivation.md`. External Thesis and `SCR_SatSysID_JDSMC` repositories were left untouched.

### AR-2: Cross-Sensitivity Bias Sign Error and Missing Scaling (Eqs. 49 to 51)

- Location: `secs/4-practical_considerations/2-cross_sensitivity.tex` (lines 52 to 64), PDF p. 10
- Issue:
  - Eq. (49) writes $\varepsilon_\chi(T) = \phi_{\text{sat}}^T(T)\theta_{\varepsilon_\chi} + \Delta\varepsilon_\chi$, dropping both the $u_1(k)/F(k)$ factor contained inside $\phi_{\text{sat}}(k) = (u_1(k)/F(k))\phi_2(T(k))$ and the time-varying concentration $[\text{NH}_3]^{out}(k)$.
  - Eq. (50) drops $\Delta\varepsilon_\chi$ without justification (if $\Delta\varepsilon_\chi$ can be negative, feasibility requires $\theta_{\varepsilon_\chi}$ to envelope it or slack).
  - Eq. (50) and Eq. (51) carry the wrong sign.
- Mathematical check: From Eq. (45), $\eta_\chi(k+1) = \eta(k+1) - \varepsilon_\chi(k+1)$ with $\varepsilon_\chi \ge 0$. Substituting $\varepsilon_\chi = \phi_{\text{sat}}^T\theta_{\varepsilon_\chi} + \Delta\varepsilon_\chi$ into the true bound $\phi_{\text{sat}}^T\theta_{\text{sat}} \ge \eta$ gives:

$$\eta_\chi = \eta - \phi_{\text{sat}}^T\theta_{\varepsilon_\chi} - \Delta\varepsilon_\chi \le \phi_{\text{sat}}^T(\theta_{\text{sat}} - \theta_{\varepsilon_\chi}) - \Delta\varepsilon_\chi$$

  Hence the cross-sensitive upper envelope shifts downward toward $\hat\theta_{\text{sat}} \approx \theta_{\text{sat}} - \theta_{\varepsilon_\chi}$ (assuming negligible $\Delta\varepsilon_\chi$). Writing $\theta_{\text{sat}} + \theta_{\varepsilon_\chi}$ in Eq. (50) yields:

$$\phi_{\text{sat}}^T(\theta_{\text{sat}} + \theta_{\varepsilon_\chi}) - \eta_\chi = (\phi_{\text{sat}}^T\theta_{\text{sat}} - \eta) + 2\varepsilon_\chi$$

  which doubles the residual error rather than canceling it.
- Recommended fix: Re-derive Eqs. (49) to (51) with explicit time index $k$, clarify whether $\varepsilon_\chi(k)$ is decomposed in $\phi_{\text{sat}}(k)$ or $\phi_2(T(k))$ space, correct the sign to $-\theta_{\varepsilon_\chi}$ (matching the physical direction that positive $\text{NH}_3$ slip lowers apparent reduction $\eta_\chi$), and state the condition on $\Delta\varepsilon_\chi$.

### AR-3: Depletion Trap and Guard Lag in Switched Model (Eq. 34)

- Location: `secs/2-modeling/4-parametrization.tex` (lines 93 to 122), PDF p. 6
- Issue:
  - Branch 3 of Eq. (34) outputs $0$ whenever $\bar\eta_F(k) = 0$ and $G(k) \le 0$. If the catalyst starts empty ($\bar\eta_F(k) = 0$) and urea is dosed ($u_{2F}(k-1) > 0$), Eq. (30) predicts positive adsorption $\bar\eta_F(k+1) = u_{2F}(k-1)\phi_2^T(k-1)\theta_\Gamma > 0$, yet Eq. (34) locks $\bar\eta_F(k+1) = 0$ permanently as long as $G(k) \le 0$.
  - Evaluating $G(k) = t_s \nu_u k_{ads}(k-1)(\bar\eta_F(k) - \bar\eta_{F,\text{sat}}(k-1))$ tests step $k$ against the ceiling at $k-1$ (a one-step lag relative to Eq. 26's $\eta^{ub}(k+1) > \eta_{\text{sat}}(k)$) and omits the desorption/oxidation/SCR consumption terms when testing whether free sites refill.
- Recommended fix: Replace Branch 3's condition with $\bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} \le 0$ (and Branch 1 with $> 0$), matching Eq. (26) and the audited derivation in `ref_notes/NotesMD/derivation.md`. Explicitly state the one-step approximation inherent in $G(k)$.

### AR-4: Time-Index Mismatch for $y_{\text{NO}_x}(k)$ (Eqs. 52 to 53 vs. Eq. 38)

- Locations:
  - `secs/3-sysID/3-unsat_estimation.tex` (line 10), PDF p. 7: defines $y_{\text{NO}_x}(k) = \bar\eta_F(k+1) - \bar\eta_F(k)$.
  - `secs/4-practical_considerations/2-cross_sensitivity.tex` (lines 68 to 72), PDF p. 10: defines $y_{\text{NO}_x}(k) = \bar\eta_F(k) - \bar\eta_F(k-1)$ and $y_{\text{NO}_x,\chi}(k) = \bar\eta_{F,\chi}(k) - \bar\eta_{F,\chi}(k-1)$.
- Recommended fix: Align Eqs. (52) and (53) to the forward index $\bar\eta_F(k+1) - \bar\eta_F(k)$ (and $\Delta\varepsilon_{\bar\eta_F}(k+1) = \varepsilon_{\bar\eta_F}(k+1) - \varepsilon_{\bar\eta_F}(k)$), or explicitly note the index shift if writing a backward-difference form.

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

### AR-15: Assumption Count Mismatch in Section 4.1

- Location: `secs/4-practical_considerations/1-model_validity_constraints.tex` (line 3), PDF p. 9
- Issue: States "Several assumptions ($A_1$ to $A_9$)", whereas Section 2 defines $A_1$ through $A_{10}$ (plus an unnumbered constant-$\Gamma$ assumption in Section 2.4.2).

---

## Detailed Findings: Tier 3 (Figures, Typesetting, and Bibliography)

### AR-16: Page 1 Footer Overlap and Year Mismatch

- Location: `SCRdynamics_journal.tex` (lines 15 and 46), PDF p. 1
- Issue: At the bottom of Page 1, `Journal of Dynamic Systems, Measurement, and Control` collides directly with `Copyright (c) 2025 by ASME`. Also `\PaperYear{2025}` conflicts with the version date `December 22, 2026`. Fix via `asmejour` footer/year options or shorter `\JourName`.

### AR-17: Figure Legibility and Raw Plot Labels (Figs. 6 to 14)

- Locations: `secs/3-sysID/3b-results.tex`, `4-practical_considerations/2-cross_sensitivity.tex`, `5-conclusion/0-conclusion.tex`
- Issues:
  - Figs. 6 to 8, 10 to 12, and 14 are placed at `0.24\textwidth` (half a column wide), making axis ticks, units, and legends unreadable at print scale.
  - Plot titles/legends contain raw script identifiers (`dg_rmc`, `aged_hftp Test-cell Data`, `eta_saturated`, `%fit = 71.86` while Table 3 shows `71.9%`, `u_2 [x10^-1 ml/sec]`).
  - Fig. 14's right ($\text{NO}_x$ sensor) panel shows substantially overlapping uncertainty bands across parts of the temperature range without quantitative separation statistics.

### AR-18: Stale Notation Inside Figures 3, 4, and 5

- Fig. 3 (`figs/1-intro/mdl_valid.png`, p. 3): Legend still displays `Model Sector [n\tau = t_s]` and `CSTR Sector [\tau = n t_s]` instead of $n_\tau$ and $n_f$.
- Fig. 4 (`figs/2-model/SCR-ASC_ModelReduced.png`, p. 3): Labels urea input `u_{inj}` and states `x_1, x_2, x_3` (`[NH_3]^{ads}` as `x_3`), mismatching Section 2's $u_2$ and $\sigma$.
- Fig. 5 (`figs/2-model/hybrid_model.png`, p. 6): Mode invariant labels write `0 < \eta(k+1) < u_1(k)` instead of $\bar\eta_F$ coordinates, and guard arrow labels use $\ge 0$ vs. $< 0$ instead of Eq. (34)'s $> 0$ vs. $\le 0$.

### AR-19: Typography, Spelling, Rounding, and Cross-References

- Page 5 Col. 1: Heading `2.3 NOx Reduction Model: Eliminating the Unobservable \sigma` orphans $\sigma$ on a second line.
- Page 4 Col. 1: Eq. (8) wraps its equation number `(8)` onto a line below the equation.
- Spelling: Mixed British (`Modelling`, `modelled`, `parametrize`) and American (`modeling`, `modeled`). Standardize to ASME house style (American English).
- Decimal consistency: Table 3 reports `%fit` to 1 decimal place (`71.9%`), whereas Table 4 reports 2 decimal places (`71.86%`).
- Cross-reference: `secs/3-sysID/3b-results.tex` line 15 writes `(Section 4)` instead of referencing `Section~\ref{sec::practical_considerations}` (or `4.1`).
- Table 1 caption: State explicitly that columns `[2]`, `[1]`, `[0]` correspond to descending Chebyshev orders in $\phi_2$ (Eq. 28).

### AR-20: Nomenclature Cleanup (`secs/0-front-back/0-symb_list.tex`)

- Unused CSTR leftovers (present only in commented-out lines 170 and 187 of `secs/1-intro/0-intro.tex`): remove `b_{urea}` (line 7), `u_{inj}` (line 23), `F_{vol}` (line 29), and `\tau_{urea}` (line 56).
- `\tau_0` (line 55): Still labeled `Reference residence time constant (V\rho_0)` even though its units are mass ($\text{kg}$); rename to `Characteristic chamber exhaust gas mass (V_{scr}\rho_0) (kg)`.
- Volume symbols: Clarify whether $V$ and $V_{scr}$ denote the same volume or distinct volumes.
- Missing active symbols: `\phi_{\text{NO}_x}(k)`, `k_{scr/ads}`, `\gamma_{ads}`, `\gamma_{des}`, `\theta_\Gamma`, `\theta_{\eta_{ads}}`, `\theta_{\eta_{od}}`, `\theta_{\eta_{scr}}`, `H`, `\Phi_{\text{sat}}`, `\varepsilon_\eta`, `Y`, `\hat Y`.
- Unit formatting: Set units upright (`\text{mol/m}^3`, `\text{kg/s}`, `\text{s}`) rather than math-italic `$(mol/m^3)$`.

### AR-21: Bibliography Errors (`refs.bib`, PDF pp. 11 to 12)

- `[17]` (`nova2014urea`, lines 47 to 53): Incorrectly credits Hsieh and Wang as authors of the entire Springer book "Urea-SCR Technology for deNOx After Treatment of Diesel Exhaust" (edited by Nova and Tronconi; Hsieh and Wang authored Chapter 14). Convert to `@incollection` with proper `editor`, `booktitle`, and `chapter`/`pages`.
- `[32]` (`press2003numerical`, lines 247 to 255): Cites a 2-page European Journal of Physics book review with garbled CD-ROM title text instead of the actual Cambridge University Press book "Numerical Recipes in C++".
- `[42]` (`hiremath2015development`, lines 515 to 519): Stored as `@article` with no journal, thesis type, or university (Purdue MS thesis / report).
- Missing SAE paper numbers: `[1]` (`matsumoto2016model`), `[11]` (`gieshoff2000improved`), `[20]` (`stadlbauer2015adaptive`), `[21]` (`schar2004control`), `[24]` (`devarakonda2008adequacy`), `[31]` (`joo2008study`), `[41]` (`willems2007closed`).
- Formatting/capitalization glitches: lowercase `obd`, `nh 3` (`[1]`), `scr-asc` (`[5]`), `v2o5/wo3--tio2`, `scr`, `gs--pso--svm` (`[14]`), `Asme international mechanical engineering congress...` (`[23]`), `NH 3` (`[25]`).
