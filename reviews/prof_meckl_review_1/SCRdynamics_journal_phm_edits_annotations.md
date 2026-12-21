# PDF Annotations: Prof. Peter H. Meckl Review 1

- **Source PDF:** `SCRdynamics_journal phm edits.pdf`
- **Reviewer:** Peter Meckl
- **Review Dates:** November 25, 2026 to December 9, 2026 (PDF modified December 13, 2026)
- **Total Annotations:** 20 (14 Highlight comments, 6 Sticky Notes; Pages 10 and 12 contain no annotations)

## Summary Table (Prioritized by Sensitivity, Difficulty, and Inter-Relatability)

Open items are ranked into four execution tiers while preserving each annotation's original `#`:
- **Tier 1 (High Math/Notation Sensitivity & Derivation Chain: `#9`, `#7`, `#6`, `#8`, `#12`, `#13`):** `#7` and `#6` pair on Eq. (11) and $k_{od}$; `#8` feeds $\nu_u$ into `#12`; `#9` locks down unbounded recursion notation before `#12` ($u_1$ cancellation in Eq. (30)) and `#13` (Eq. (25) to Eqs. (35) and (36) indexing and stacking).
- **Tier 2 (High Structural Scope & Coupled Narrative: `#14`, `#15`):** `#14` sets the section structure (new Results/Validation section vs. expanded Sec. 3) and defines RMC/FTP for Figs. 6 and 7 before `#15` sequences and discusses Tables 1 to 4 and Figs. 8 to 11.
- **Tier 3 (Medium Sensitivity, Standalone Clarity: `#16`, `#17`, `#2`):** Physical units of $\tau_0$ (`#16`, touches Nomenclature), Fig. 12 trace explanation (`#17`), and CSTR causality phrasing (`#2`).
- **Tier 4 (Low Difficulty, Author Verification: `#19`, `#20`):** Co-authors for Ref. `[40]` and PhD thesis cross-citation choice.

| # | Page & Section | Type & Target | Reviewer Comment | TODO |
|:---|:---|:---|:---|:---|
| **1** | Page 1, Sec. 1 | Highlight: `[Evaporation]` | Urea Evaporation | `[x]` Rename `[Evaporation]` to `[Urea Evaporation]` in `secs/1-intro/0-intro.tex` |
| **2** | Page 2, Sec. 1.1 | Highlight: `causality of the reaction rates is reversed` | can we say this another way to be clearer? | `[x]` **[Tier 3]** Reworded to state that reaction rates depend on outlet rather than inlet concentrations under uniform mixing, reversing causality when CSTR count is reduced to one |
| **3** | Page 3, Sec. 1.1 | Highlight: $\tau - t_s$ | Insert "The" ahead of the highlighted text | `[x]` Insert `"The "` before `$\tau-t_s$ plane` in `secs/1-intro/0-intro.tex` |
| **4** | Page 3, Sec. 1.1 | Highlight: `ceiling` (Sec. 3 roadmap) | ceiling parameters | `[x]` Change `"saturated ceiling"` to `"saturated ceiling parameters"` in `secs/1-intro/0-intro.tex` |
| **5** | Page 3, Sec. 1.1 | Highlight: `ceiling` (Sec. 4 roadmap) | ceiling parameters | `[x]` Change `"saturation ceiling"` to `"saturation ceiling parameters"` in `secs/1-intro/0-intro.tex` |
| **6** | Page 4, Sec. 2.2.1 | Highlight: $k_{od}$ in Eq. (11) | we should define k_od (is it k_des + k_oxi?) | `[x]` **[Tier 1]** Defined $k_{od} = k_{des} + k_{oxi}$ (and $u_1$) in `2-physical_models.tex` and `0-symb_list.tex` |
| **7** | Page 4, Sec. 2.2.1 | Sticky Note: beside $A_7$ / Eq. (11) | we should try to motivate this equation by relating sigma to eq. (6) | `[x]` **[Tier 1]** Bridged Eqs. (6), (9), and (10) via $\sigma(k)$ and $t_s=n\tau$ to Eq. (11) under $A_7$ |
| **8** | Page 4, Sec. 2.2.3 | Highlight: `2` in Eq. (16) | why the 2 in this equation? | `[x]` **[Tier 1]** Explained 1:2 urea-to-NH3 stoichiometry ($2r_u$ NH3 rate), clarified Eq. (16) underbrace, and added $r_u$/$u_2$ units in `0-symb_list.tex` |
| **9** | Page 5, Sec. 2.3.1 | Highlight: $f_\sigma(k)$ in Eq. (24) | isn't this just eta (k+1)? why use the sigma subscript for f? | `[x]` **[Tier 1]** Renamed $f_\sigma(k) \to \eta^{ub}(k+1)$, aligned Eq. (22) to $\sigma^{ub}(k)$, and updated `4-parametrization.tex`, `0-symb_list.tex`, and `derivation.md` |
| **10** | Page 5, Sec. 2.3.2 | Highlight: $(u_1, F, T)$ | include u2 as well | `[x]` Update `(u_1, F, T)` to `(u_1, u_2, F, T)` in `secs/2-modeling/3-NOx_IO_model.tex` |
| **11** | Page 5, Sec. 2.4.1 | Highlight: `small` | sufficiently small | `[x]` Change `"small perturbations"` to `"sufficiently small perturbations"` in `secs/2-modeling/4-parametrization.tex` |
| **12** | Page 5, Sec. 2.4.2 | Highlight: $u_{2F}(k-1)\phi_2(k-1)\theta_\Gamma$ in Eq. (30) | isn't there a u1 term missing here? | `[x]` **[Tier 1]** Explained $u_1(k)$ cancellation & $F(k)\tau(k)=\tau_0$ in `4-parametrization.tex`, and fixed $\phi_1^T/\phi_2^T$ transposes in Eqs. (27) to (34) |
| **13** | Page 6, Sec. 3.1.2 | Highlight: $\Phi_{\text{sat}}\theta_{\text{sat}} \succeq H$ in Eq. (36) | why is this true?  (or how can I see this from the other equations?) | `[x]` **[Tier 1]** Linked Eqs. (25) & (32) to Eq. (35), explained stacking for Eq. (36), and aligned $\eta(k+1)$/`\eta_\chi(k+1)` in Eqs. (35), (37), (47), (48), (50) |
| **14** | Page 6, Sec. 3.1.2 | Sticky Note: beside Figs. 6 and 7 | these figures need to be discussed in the text; we also need to explain what RMC and FTP mean; I would suggest inserting a new section here to fully discuss the results | `[x]` **[Tier 2]** Created `3.4 Experimental Results and Discussion` (`3b-results.tex`), defined RMC/hot-FTP/cold-FTP, and added cold-FTP bounds figure |
| **15** | Page 7, Secs. 3.2 to 3.3.2 | Sticky Note: beside Tables 1 to 3 and Figs. 8 to 11 | all these tables and figures need to be discussed in order in the text | `[x]` **[Tier 2]** Ordered and discussed all 11 floats sequentially (`Figs. 6–8`, `Table 1`, `Fig. 9`, `Tables 2–3`, `Figs. 10–12`, and `Table 4` in `3.5`) |
| **16** | Page 8, Sec. 4.1.2 | Highlight: $\tau_0 \approx 30\text{ g}$ | it's confusing to me that the time constant has units of mass; please explain | `[x]` **[Tier 3]** Added explicit definition $\tau_0 = V_{scr} \rho_0 \approx 30\text{ g}$~(40) in `secs/4-practical_considerations/1-model_validity_constraints.tex` |
| **17** | Page 9, Sec. 4.2 | Sticky Note: top of Fig. 12 | this figure needs to be better explained; note that the red trace is higher than the blue whenever there is nonzero NH3 | `[x]` **[Tier 3]** Expanded `fig::cross_sensitivity` narrative in `2-cross_sensitivity.tex` explaining all three traces and positive sensor bias during ammonia slip |
| **18** | Page 9, Sec. 4.2.2 | Highlight: `directly, this` | directly so this | `[x]` Replace `"directly, this"` with `"directly, so this"` (or `"directly so this"`) in `secs/4-practical_considerations/2-cross_sensitivity.tex` |
| **19** | Page 11, References | Highlight: `Charla, S.,` in Ref. `[40]` | doesn't this have co-authors? | `[x]` **[Tier 4]** Added co-authors (Peter Meckl and Bin Yao) to `charla2026modelling` in `refs.bib` |
| **20** | Page 11, References | Sticky Note: beside Ref. `[40]` | should we also cite your PhD thesis? | `[x]` **[Tier 4]** Co-cited PhD thesis (`charla2026board`, Ref. `[27]`) alongside `[40]` in Sec. 5.1 |

## Detailed Annotations by Page

### Page 1

#### #1. Clarify evaporation reaction label
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 12:02:10 -05:00` (modified `12:02:23 -05:00`)
- **Section:** 1 Introduction (Column 2, chemical reactions block)
- **LaTeX Source:** `secs/1-intro/0-intro.tex` (line 35)
- **Highlighted Text:** `Evaporation` inside `[Evaporation]`
- **Context:** First line of the reaction network: $\text{NH}_2\text{-CO-NH}_2^{(liquid)} \longrightarrow \text{NH}_2\text{-CO-NH}_2^* + x\text{H}_2\text{O} \quad [\text{Evaporation}]$.
- **Comment:** `Urea Evaporation`
- **TODO:** `[x]` Update `[Evaporation]` to `[Urea Evaporation]` in `secs/1-intro/0-intro.tex` (line 35).

### Page 2

#### #2. Reword CSTR causality reversal statement
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 14:28:27 -05:00` (modified `14:28:41 -05:00`)
- **Section:** 1.1 SCR-ASC Modelling: State of the Art (Column 2)
- **LaTeX Source:** `secs/1-intro/0-intro.tex` (line 150)
- **Highlighted Text:** `causality of the reaction rates is reversed`
- **Context:** *"When a plug-flow reactor is modelled as a single CSTR, the causality of the reaction rates is reversed."*
- **Comment:** `can we say this another way to be clearer?`
- **TODO:** `[x]` Reworded in `secs/1-intro/0-intro.tex` (lines 149 to 151) to explain that reaction rates depend on outlet rather than inlet concentrations due to the uniform mixing assumption, reversing causality when the CSTR count is reduced to one.

### Page 3

#### #3. Add article "The" before $\tau - t_s$ plane
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 14:31:36 -05:00` (modified `14:32:00 -05:00`)
- **Section:** 1.1 SCR-ASC Modelling: State of the Art (Column 1)
- **LaTeX Source:** `secs/1-intro/0-intro.tex` (line 216)
- **Highlighted Text:** $\tau - t_s$
- **Context:** *"...residence times (Figure 3). $\tau - t_s$ plane is the plot of the mode (central tendency measure) of the residence time versus sampling time for a given test-cell or truck data."*
- **Comment:** `Insert "The" ahead of the highlighted text`
- **TODO:** `[x]` Insert `"The "` before `$\tau-t_s$ plane` in `secs/1-intro/0-intro.tex` (line 216).

#### #4. Clarify "saturated ceiling" in Section 3 roadmap
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 14:47:18 -05:00` (modified `14:47:31 -05:00`)
- **Section:** 1.1 SCR-ASC Modelling: State of the Art (Column 1, paper organization paragraph)
- **LaTeX Source:** `secs/1-intro/0-intro.tex` (line 248)
- **Highlighted Text:** `ceiling`
- **Context:** *"Section 3 presents the switched system identification methodology, utilizing linear programming to estimate the saturated ceiling and linear regression for the unsaturated dynamics, followed by validation on test-cell data."*
- **Comment:** `ceiling parameters`
- **TODO:** `[x]` Change `"saturated ceiling"` to `"saturated ceiling parameters"` in `secs/1-intro/0-intro.tex` (line 248).

#### #5. Clarify "saturation ceiling" in Section 4 roadmap
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 14:48:07 -05:00` (modified `14:48:26 -05:00`)
- **Section:** 1.1 SCR-ASC Modelling: State of the Art (Column 1, paper organization paragraph)
- **LaTeX Source:** `secs/1-intro/0-intro.tex` (line 250)
- **Highlighted Text:** `ceiling`
- **Context:** *"Section 4 examines practical operating constraints, including temperature windows, mass flow rate limits, and the preservation of the saturation ceiling under $\text{NO}_\text{x}$ sensor cross-sensitivity to ammonia."*
- **Comment:** `ceiling parameters`
- **TODO:** `[x]` Change `"saturation ceiling"` to `"saturation ceiling parameters"` in `secs/1-intro/0-intro.tex` (line 250).

### Page 4

#### #6. Define $k_{od}$ in Eq. (11)
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-11-25 15:50:37 -05:00` (modified `15:51:30 -05:00`)
- **Section:** 2.2.1 Surface $\text{NH}_3$ Dynamics (Column 2, Eq. (11))
- **LaTeX Source:** `secs/2-modeling/2-physical_models.tex` (line 38, `eqn::sigma_dynamics`)
- **Highlighted Text:** $k_{od}$
- **Context:** Equation (11):

$$\sigma^{ub}(k+1) = \sigma(k) + t_s k_{ads}[\text{NH}_3]^{in}(k)(\Gamma - \sigma(k)) - t_s k_{od}\sigma(k) - t_s k_{scr} u_1(k)\sigma(k)$$

- **Comment:** `we should define k_od (is it k_des + k_oxi?)`
- **TODO:** `[x]` Defined $k_{od} = k_{des} + k_{oxi}$ (and $u_1(k) = [\text{NO}_\text{x}]^{in}(k)$) in `secs/2-modeling/2-physical_models.tex` and added `($k_{oxi} + k_{des}$)` in `secs/0-front-back/0-symb_list.tex` line 13.

#### #7. Motivate Eq. (11) by relating $\sigma$ to Eq. (6)
- **Type:** Sticky Note (`Text`)
- **Timestamp:** `2026-11-25 15:55:31 -05:00` (modified `15:56:05 -05:00`)
- **Section:** 2.2.1 Surface $\text{NH}_3$ Dynamics (Column 2, right margin beside Assumption $A_7$ and Eq. (11))
- **LaTeX Source:** `secs/2-modeling/2-physical_models.tex` (lines 34 to 40, `eqn::sigma_dynamics`) and `secs/2-modeling/1-reactions.tex` (lines 47 to 51, `eqn::nh3_ads_rate`, Eq. (6))
- **Anchor Location:** Placed immediately to the right of Eq. (11) ($\sigma^{ub}(k+1)$) under Assumption $A_7$ ($\sigma(k) \approx [\text{NH}_3]^{ads}(k)$).
- **Comment:** `we should try to motivate this equation by relating sigma to eq. (6)`
- **TODO:** `[x]` Bridged Eqs. (6), (9), and (10) via $\sigma(k)$ and $t_s = n\tau$ directly to Eq. (11) under $A_7$ in `secs/2-modeling/2-physical_models.tex`.

#### #8. Explain the factor of 2 in Eq. (16)
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-05 16:55:53 -05:00` (modified `16:56:03 -05:00`)
- **Section:** 2.2.3 Urea Dosing (Column 2, Eq. (16))
- **LaTeX Source:** `secs/2-modeling/2-physical_models.tex` (line 81)
- **Highlighted Text:** `2`
- **Context:** Equation (16):

$$\{\text{NH}_3\}^{in}(k) = \underbrace{2 r_u}_{\text{rate}} \times \underbrace{t_s u_2(k)}_{\text{volume injected}} \times \underbrace{t_s}_{\text{duration}}$$

- **Comment:** `why the 2 in this equation?`
- **TODO:** `[x]` Explained 1:2 urea-to-$\text{NH}_3$ stoichiometry ($2r_u$ production rate) before Eq. (16), clarified `\ammonia\text{ rate}` underbrace in `secs/2-modeling/2-physical_models.tex` (lines 83 to 94), and added $r_u$ and $u_2(k)$ units in `secs/0-front-back/0-symb_list.tex` (lines 18 and 21).

### Page 5

#### #9. Clarify notation $f_\sigma(k)$ in Eq. (24)
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-05 17:17:38 -05:00` (modified `17:41:53 -05:00`)
- **Section:** 2.3.1 Unsaturated $\eta$-Dynamics (Column 1, Eq. (24))
- **LaTeX Source:** `secs/2-modeling/3-NOx_IO_model.tex` (line 34, `eqn::f_sigma`)
- **Highlighted Text:** $f_\sigma(k)$
- **Context:** Left-hand side of Eq. (24), introduced right after *"Substituting (21) at times $k$ and $k-1$ into (22) eliminates $\sigma$ entirely:"*
- **Comment:** `isn't this just eta (k+1)? why use the sigma subscript for f?`
- **TODO:** `[x]` Renamed $f_\sigma(k) \to \eta^{ub}(k+1)$ in Eqs. (24) and (26), aligned Eq. (22) to $\sigma^{ub}(k)$ in `secs/2-modeling/3-NOx_IO_model.tex`, updated `secs/2-modeling/4-parametrization.tex`, replaced `$f_\sigma(k)$` with `$\eta^{ub}(k+1)$` in `secs/0-front-back/0-symb_list.tex`, and synced `ref_notes/NotesMD/derivation.md`.

#### #10. Include $u_2$ in the list of measurable inputs for switching
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-05 17:45:18 -05:00` (modified `2026-12-06 15:55:32 -05:00`)
- **Section:** 2.3.2 Switched Dynamics in $\eta$ Space (Column 1)
- **LaTeX Source:** `secs/2-modeling/3-NOx_IO_model.tex` (lines 63 to 64)
- **Highlighted Text:** `(u_1, F, T)`
- **Context:** *"The switching is entirely in terms of $\eta$ and the measurable inputs $(u_1, F, T)$, with no dependence on the unobservable $\sigma$."*
- **Comment:** `include u2 as well`
- **TODO:** `[x]` Update `$(u_1, F, T)$` to `$(u_1, u_2, F, T)$` in `secs/2-modeling/3-NOx_IO_model.tex` (line 64).

#### #11. Qualify "small" perturbations in Assumption $A_8$
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-05 17:48:17 -05:00` (modified `17:48:48 -05:00`)
- **Section:** 2.4.1 Temperature Model for Rate Constants (Column 2)
- **LaTeX Source:** `secs/2-modeling/4-parametrization.tex` (line 11)
- **Highlighted Text:** `small`
- **Context:** *"This is justified by a Taylor expansion of the Arrhenius form $k = A\exp(-E/RT)$, which yields a polynomial in $T$ for small perturbations about a reference temperature."*
- **Comment:** `sufficiently small`
- **TODO:** `[x]` Replace `"small perturbations"` with `"sufficiently small perturbations"` in `secs/2-modeling/4-parametrization.tex` (line 11).

#### #12. Question missing $u_1$ factor in Eq. (30)
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-05 18:29:28 -05:00` (modified `18:29:44 -05:00`)
- **Section:** 2.4.2 Unsaturated Dynamics: Flow-Scaled Parametric Form (Column 2, Eq. (30))
- **LaTeX Source:** `secs/2-modeling/4-parametrization.tex` (line 51, `eqn::eta_bar_dynamics`)
- **Highlighted Text:** $u_{2F}(k-1)\,\phi_2(k-1)\,\theta_\Gamma$
- **Context:** Second term on the right-hand side of Eq. (30):

$$\bar\eta_F(k+1) = \bar\eta_F(k) + u_{2F}(k-1)\phi_2(k-1)\theta_\Gamma - u_{2F}(k-1)\bar\eta_F(k)\phi_1(k-1)\theta_{\eta_{ads}} - \bar\eta_F(k)\phi_1(k-1)\theta_{\eta_{od}} - u_1(k-1)\bar\eta_F(k)\phi_1(k-1)\theta_{\eta_{scr}}$$

- **Comment:** `isn't there a u1 term missing here?`
- **TODO:** `[x]` Explained $u_1(k)$ cancellation and $F(k)\tau(k)=\tau_0$ in `secs/2-modeling/4-parametrization.tex` (lines 41 to 43), and standardized $\phi_1^T/\phi_2^T$ column-vector transpose notation across Eqs. (27) to (34).

### Page 6

#### #13. Clarify LP constraint derivation in Eq. (36)
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-06 18:00:39 -05:00` (modified `18:01:07 -05:00`)
- **Section:** 3.1.2 Linear Programming Formulation (Column 2, Eq. (36))
- **LaTeX Source:** `secs/3-sysID/1-sat_estimation.tex` (line 21, `eqn::sat_lp`)
- **Highlighted Text:** $\Phi_{\text{sat}}\,\theta_{\text{sat}} \succeq H$
- **Context:** Constraint of the linear program in Eq. (36): $\hat\theta_{\text{sat}} = \arg\min_{\theta_{\text{sat}}} \mathbf{1}^T\Phi_{\text{sat}}\theta_{\text{sat}} \quad \text{s.t.} \quad \Phi_{\text{sat}}\theta_{\text{sat}} \succeq H$.
- **Comment:** `why is this true?  (or how can I see this from the other equations?)`
- **TODO:** `[x]` Linked Eqs. (25) and (32) to Eq. (35), explained row-wise stacking over $k=1,\ldots,N-1$ for Eq. (36), and aligned $\eta(k+1)$ / $\eta_\chi(k+1)$ time indices across Eqs. (35), (37), (47), (48), and (50).

#### #14. Discuss Figs. 6 and 7, define RMC/FTP, and add a results discussion section
- **Type:** Sticky Note (`Text`)
- **Timestamp:** `2026-12-06 18:04:00 -05:00` (modified `2026-12-09 16:44:04 -05:00`)
- **Section:** 3.1.2 Linear Programming Formulation (Column 2, right margin between Fig. 6 and Fig. 7)
- **LaTeX Source:** `secs/3-sysID/1-sat_estimation.tex` (lines 32 to 56, `fig::eta_bounds_rmc` and `fig::eta_bounds_hftp`)
- **Anchor Location:** Right margin beside Figure 6 (*Saturated ceiling for RMC data*) and Figure 7 (*Saturated ceiling for hot-FTP data*).
- **Comment:** `these figures need to be discussed in the text; we also need to explain what RMC and FTP mean; I would suggest inserting a new section here to fully discuss the results`
- **TODO:** `[x]` Created Subsection `3.4 Experimental Results and Discussion` (`secs/3-sysID/3b-results.tex`), defined RMC, hot-FTP, and cold-FTP drive cycles, added the cold-FTP bounds figure, and discussed all saturated ceiling figures (`Figs. 6 to 8`) in text.

### Page 7

#### #15. Discuss all tables and figures in order in the text
- **Type:** Sticky Note (`Text`)
- **Timestamp:** `2026-12-06 18:08:25 -05:00` (modified `18:08:43 -05:00`)
- **Section:** 3.2 Segment Identification Using $\theta_{\text{sat}}$ and 3.3.2 Estimation Results (center-left beside Fig. 8, Table 1, Table 2, Table 3, and Figs. 9 to 11)
- **LaTeX Source:** `secs/3-sysID/1-sat_estimation.tex` (lines 59 to 82, `tab::sat_parm_est`), `secs/3-sysID/2-segment_id.tex` (lines 14 to 39, `fig::cat_mode_det`, `tab::sat_data_perc`), and `secs/3-sysID/3-unsat_estimation.tex` (lines 31 to 86, `tab::results`, `fig::eta_sim_cftp`, `fig::eta_sim_hftp`, `fig::eta_sim_rmc`)
- **Anchor Location:** Between Column 1 and Column 2 on Page 7, beside Fig. 8 (*Catalyst mode detection: DG RMC*) and across the spread containing Table 1, Table 2, Table 3, Fig. 9, Fig. 10, and Fig. 11.
- **Comment:** `all these tables and figures need to be discussed in order in the text`
- **TODO:** `[x]` Referenced and discussed all 11 Section 3 floats sequentially in `secs/3-sysID/3b-results.tex` and `secs/3-sysID/4-cross_validation.tex` (`Figs. 6 to 8`, `Table 1`, `Fig. 9`, `Table 2`, `Table 3`, `Figs. 10 to 12`, and `Table 4`).

### Page 8

#### #16. Explain why $\tau_0$ ("characteristic mass constant" / time constant) has units of mass
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-09 16:29:12 -05:00` (modified `16:30:24 -05:00`)
- **Section:** 4.1.2 Residence Time and Flow Rate Bounds (Column 2)
- **LaTeX Source:** `secs/4-practical_considerations/1-model_validity_constraints.tex` (line 43; also listed in `secs/0-front-back/0-symb_list.tex` line 52 as "Reference residence time constant")
- **Highlighted Text:** $\tau_0 \approx 30\text{ g}$
- **Context:** *"For an SCR-ASC chamber volume $V_{scr} \approx 2.5 \times 10^{-2}\text{ m}^3$ and exhaust gas density $\rho_0 \approx 1.2\text{ kg/m}^3$ at $250\,{}^\circ\text{C}$ [27], the characteristic mass constant is $\tau_0 \approx 30\text{ g}$."*
- **Comment:** `it's confusing to me that the time constant has units of mass; please explain`
- **TODO:** `[x]` Updated lines 35 and 43 in `secs/4-practical_considerations/1-model_validity_constraints.tex` to label Eq. (40) (`eqn::res_time`) and state `$\tau_0 = V_{scr} \rho_0 \approx 30\,\text{g}$~(\ref{eqn::res_time})`. (`0-symb_list.tex` line 52 left untouched for now.)

### Page 9

#### #17. Better explain Fig. 12 and the red vs. blue trace divergence
- **Type:** Sticky Note (`Text`)
- **Timestamp:** `2026-12-09 16:34:04 -05:00` (modified `16:35:20 -05:00`)
- **Section:** 4.2 $\text{NO}_\text{x}$ Sensor Cross-Sensitivity (Column 1, top of Fig. 12)
- **LaTeX Source:** `secs/4-practical_considerations/2-cross_sensitivity.tex` (lines 23 to 28, `fig::cross_sensitivity`)
- **Anchor Location:** Placed directly above Figure 12 (*$\text{NO}_\text{x}$ sensor cross-sensitivity to tailpipe ammonia*), which plots `aged_hftp Test-cell Data` for $[\text{NO}_\text{x}]^{out}$ FTIR (blue), $[\text{NO}_\text{x}]^{out}$ $\text{NO}_\text{x}$ sensor (red/orange), and $[\text{NH}_3]^{out}$ FTIR (green).
- **Comment:** `this figure needs to be better explained; note that the red trace is higher than the blue whenever there is nonzero NH3`
- **TODO:** `[x]` Expanded the discussion of `fig::cross_sensitivity` (now Fig. 13) in `secs/4-practical_considerations/2-cross_sensitivity.tex` to describe all three traces (`[\text{NO}_\text{x}]^{out}` FTIR blue, commercial sensor orange, `[\text{NH}_3]^{out}` FTIR green) and quantify the positive cross-sensitivity bias during ammonia slip ($t \approx 660\text{--}950\text{ s}$, peaking near $750\text{ s}$).

#### #18. Grammar fix ("directly, this" to "directly so this")
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-09 16:43:04 -05:00` (modified `16:43:18 -05:00`)
- **Section:** 4.2.2 Effect on Parameter Estimation (Column 2)
- **LaTeX Source:** `secs/4-practical_considerations/2-cross_sensitivity.tex` (line 66)
- **Highlighted Text:** `directly, this`
- **Context:** *"Because production vehicles lack tailpipe ammonia sensors, $\varepsilon_\chi$ cannot be measured directly, this is treated as an unknown bounded disturbance."*
- **Comment:** `directly so this`
- **TODO:** `[x]` Replace `"directly, this"` with `"directly, so this"` (or `"directly so this"`) in `secs/4-practical_considerations/2-cross_sensitivity.tex` (line 66).

### Page 11

#### #19. Check missing co-authors on Reference `[40]`
- **Type:** Highlight (`Comment on Text`)
- **Timestamp:** `2026-12-09 16:50:11 -05:00` (modified `16:50:26 -05:00`)
- **Section:** References (Column 2, Reference `[40]`)
- **LaTeX Source:** `refs.bib` (lines 565 to 572, `charla2026modelling`; cited in `secs/5-conclusion/0-conclusion.tex` line 46)
- **Highlighted Text:** `Charla, S.,`
- **Context:** `[40] Charla, S., 2026, "Modelling and Parameter Estimation of Diesel Engine Aftertreatment System Under Catalyst Saturation for Aging Diagnostics," ASME Journal of Dynamic Systems, Measurement, and Control, (DS-26-1173), Accepted for publication.`
- **Comment:** `doesn't this have co-authors?`
- **TODO:** `[x]` Added co-authors (`Charla, Sesha and Meckl, Peter and Yao, Bin`) to `charla2026modelling` in `refs.bib` (lines 565 to 572).

#### #20. Ask whether PhD thesis should also be cited alongside Reference `[40]`
- **Type:** Sticky Note (`Text`)
- **Timestamp:** `2026-12-09 16:50:50 -05:00` (modified `16:51:05 -05:00`)
- **Section:** References (Column 2, right margin beside Reference `[40]`)
- **LaTeX Source:** `refs.bib` (lines 558 to 572, `charla2026board` `[27]` and `charla2026modelling` `[40]`; Section 5 citation at `secs/5-conclusion/0-conclusion.tex` line 46)
- **Anchor Location:** Right margin next to Reference `[40]`. (Note: the PhD thesis is already present in the bibliography as `[27] Charla, S. N. S. L. S., 2026`, cited in Sec. 1.1 and Sec. 4.1.2.)
- **Comment:** `should we also cite your PhD thesis?`
- **TODO:** `[x]` Co-cited `\cite{charla2026board, charla2026modelling}` (`[27,40]`) in Sec. 5.1 (`secs/5-conclusion/0-conclusion.tex` line 46).
