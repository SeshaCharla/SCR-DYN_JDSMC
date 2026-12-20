# Session Context: Prof. Meckl Review 1 Extraction and Initial Edits

- **Date:** Saturday, December 19, 2026
- **Workspace:** `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
- **Target Journal:** ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- **Branch:** `main`
- **Baseline Commit:** `6458910` (`645891066531d1272d7946150d7a53ddf539ce31`) *(was `914738e`)*

## 1. Executive Summary

Extracted all 20 PDF annotations by Prof. Peter H. Meckl from `reviews/prof_meckl_review_1/SCRdynamics_journal phm edits.pdf` (14 Highlight comments, 6 Sticky Notes across Pages 1 to 9 and 11) into `reviews/prof_meckl_review_1/SCRdynamics_journal_phm_edits_annotations.md` with a checkable `TODO` column and detailed LaTeX source mappings. Prioritized the open items into four tiers by sensitivity, difficulty, and inter-relatability while preserving each annotation's original `#` (`1` through `20`). Created and deeply audited a complete step-by-step Section 2/3 derivation in `ref_notes/NotesMD/derivation.md` (KaTeX `strict: error` verified: 45 display blocks, 331 inline spans, 0 errors). Executed 12 of 20 items (`#1`, `#2`, `#3`, `#4`, `#5`, `#10`, `#11`, `#12`, `#16`, `#18`, `#19`, `#20`), plus labeled/cited Eq. (40) for `#16` and standardized Chebyshev vector transposes across `secs/2-modeling/4-parametrization.tex`.

## 2. Architecture & Review Tracking

- **Review source PDF:** `reviews/prof_meckl_review_1/SCRdynamics_journal phm edits.pdf` (12 pages; Pages 10 and 12 contain no annotations).
- **Review tracker:** `reviews/prof_meckl_review_1/SCRdynamics_journal_phm_edits_annotations.md`
  - Summary table keeps original `#` (`1` to `20`) unchanged and orders open `[ ]` items by Tier 1 to Tier 4 above `[x]` completed items.
  - Detailed entries remain ordered by PDF page (`Page 1` to `Page 11`) for fast reference against the PDF.

| Tier | Scope | Status | Open IDs |
|:---|:---|:---|:---|
| Tier 4 | Bibliography & thesis citation | Completed (2/2) | None (`#19`, `#20` done) |
| Tier 3 | Physical & figure clarity | In progress (2/3) | `#17` (`#2`, `#16` done) |
| Tier 2 | Sec. 3 structure & float narrative | Open (0/2) | `#14`, `#15` |
| Tier 1 | Sec. 2/3 math & notation chain | In progress (1/6) | `#9`, `#7`, `#6`, `#8`, `#13` (`#12` done) |

## 3. Technical Nuances & Verified Facts

1. **Bibliography & Co-Citations (`refs.bib`, `secs/5-conclusion/0-conclusion.tex`):**
   - Confirmed from `ref_notes/SCR_SatSysID_JDSMC/` (`MECC2026_BestPaper_Nomination.md` and `SCR_SatSysDetect_paper_rebuttal.pdf`) and user confirmation that `charla2026modelling` (`DS-26-1173`, Ref. `[40]`) authors are `Charla, Sesha and Meckl, Peter and Yao, Bin`.
   - PhD thesis `charla2026board` (Ref. `[27]`) is cited in Sec. 1.1 (`secs/1-intro/0-intro.tex`), Sec. 4.1.2 (`secs/4-practical_considerations/1-model_validity_constraints.tex`), and now co-cited with `[40]` as `[27,40]` in Sec. 5.1 (`secs/5-conclusion/0-conclusion.tex` line 46).
2. **CSTR Causality Rewording (`#2`):**
   - Reworded `secs/1-intro/0-intro.tex` lines 149 to 151 to state that **reaction rates** (not rate constants, which depend on temperature) depend on outlet rather than inlet concentrations due to the **uniform mixing assumption**, reversing physical causality when the CSTR count is reduced to one.
3. **Cross-Sensitivity Figure 12 (`#17`):**
   - Visual inspection of `fig::cross_sensitivity` (`figs/4-PractApp/fig3_cross_aged_hftp.eps`, `aged_hftp` test-cell data) shows three traces: `[\text{NO}_\text{x}]^{out}` FTIR (blue), commercial `\text{NO}_\text{x}` sensor (orange/red), and `[\text{NH}_3]^{out}` FTIR (green). During significant tailpipe ammonia slip ($t \approx 650$ to $950\text{ s}$), the orange/red sensor trace rises substantially above the blue FTIR trace (peaking near $0.93$ vs. $0.40\times 10^{-3}\text{ mol/m}^3$ at $t \approx 750\text{ s}$), illustrating $\varepsilon_\chi(k) \ge 0$.
4. **Characteristic Mass Constant $\tau_0$ (`#16`):**
   - $\tau_0 = V_{scr}\rho_0 \approx 30\text{ g}$ is the reference exhaust gas mass inside the SCR chamber (`\tau = \tau_0/F`). Resolved `#16` surgically in `secs/4-practical_considerations/1-model_validity_constraints.tex` by labeling Eq. (40) (`\label{eqn::res_time}`) and citing it at line 43 (`$\tau_0 = V_{scr} \rho_0 \approx 30\,\text{g}$~(\ref{eqn::res_time})`), while leaving `secs/0-front-back/0-symb_list.tex` line 52 untouched for now. Note from `derivation.md` audit: $1.2\text{ kg/m}^3$ matches ambient air density ($\sim 20\,{}^\circ\text{C}$), whereas $250\,{}^\circ\text{C}$ ideal-gas exhaust is $\sim 0.67\text{ kg/m}^3$ ($\tau_0 \approx 17\text{ g}$), so $\tau_0 = 30\text{ g}$ gives a conservative flow bound.
5. **Section 3 Missing Float References (`#14`, `#15`):**
   - Verified via grep that `secs/3-sysID/` currently contains zero `\ref{...}` references to Tables 1 to 4 (`tab::sat_parm_est`, `tab::sat_data_perc`, `tab::results`, `tab::cross_valid`) or Figs. 6 to 11 (`fig::eta_bounds_rmc`, `fig::eta_bounds_hftp`, `fig::cat_mode_det`, `fig::eta_sim_cftp`, `fig::eta_sim_hftp`, `fig::eta_sim_rmc`).
6. **Section 2/3 Math Chain & Derivation Audit (`ref_notes/NotesMD/derivation.md`, `#6` to `#9`, `#12`, `#13`):**
   - `#12` (Done) & Transpose Consistency: Multiplying Eq. (24) by $F(k)/u_1(k)$ cancels $u_1(k)$ and uses $F(k)\tau(k) = \tau_0$, explaining why no $u_1$ factor appears in $u_{2F}(k-1)\phi_2^T(k-1)\theta_\Gamma$ in Eq. (30). Added this clarification and standardized $\phi_1(k)\in\mathbb{R}^2$, $\phi_2(k)\in\mathbb{R}^3$ as column vectors with $\phi_1^T, \phi_2^T$ across Eqs. (27) to (34) in `secs/2-modeling/4-parametrization.tex` (all 20+ downstream refs and Fig. 5 already used column convention).
   - Guard Condition & Branch 3 Finding (documented in `derivation.md`): $G(k) = t_s\nu_u k_{ads}(k-1)(\bar\eta_F(k) - \bar\eta_{F,\sat}(k-1))$ proves $u_{2F}$ drops out unconditionally even at $u_{2F}=0$ (testing adsorption rate onto free sites, with a 1-step lag vs. Eq. (26)). Manuscript Eq. (34) Branch 3 (`0 if \bar\eta_F=0, G(k)<=0`) traps empty-catalyst dosing unless replaced by non-negative clamping $\bar\eta_F(k)+\phi_{\nox}^T\theta_{\nox} \le 0$.
   - `#6` & `#7`: `k_{od} = k_{des} + k_{oxi}` (`0-symb_list.tex` line 13); Eq. (11) follows from Eq. (6) $\to$ Eq. (9) $\to$ Eq. (10) under $A_7$ ($\sigma(k) \approx [\text{NH}_3]^{ads}(k)$).
   - `#8`: Factor of `2` in Eq. (16) comes from urea stoichiometry ($1\text{ mol urea} \to 2\text{ mol NH}_3$); Eq. (16) treats injected slug $t_s u_2(k)$ as decomposing at constant rate $2r_u$ over $t_s$ (any ramp/unit scaling absorbed into $\nu_u$).
   - `#9`: $f_\sigma(k)$ in Eq. (24) is the unbounded $\eta(k+1)$ recursion from $\sigma^{ub}$ prior to saturation clamping in Eq. (26).
   - `#13`: Eq. (25) gives $\eta(k+1) \le \eta_{\sat}(k)$ and Eq. (36) stacks $H = [\eta(2),\ldots,\eta(N)]^T$, whereas Eq. (35) currently writes $\eta_{\sat}(k) \ge \eta(k)$; check $k$ vs. $k+1$ indexing when explaining $\Phi_{\sat}\theta_{\sat} \succeq H$.

## 4. Conventions & Workflow Decisions

- **Execution direction:** User chose to resolve remaining open TODOs **from Tier 4 upward** (next up: Tier 3 `#17`, then Tier 2, then Tier 1).
- **LaTeX & prose rules (`agents/AGENTS.md`):** No em dashes (`---`) or en dashes (`--`) as prose punctuation; use `\epsilon_{\sat}` (never `\varepsilon_{\sat}`) for saturation threshold and `\chi` subscripts for cross-sensitivity signals.

- **Markdown notes formatting:** In `ref_notes/NotesMD/derivation.md`, avoid LaTeX `\newcommand` macros from `new_cmds.tex` (e.g., use `\text{NO}_x` instead of `\nox`) so KaTeX/VS Code Markdown preview renders with 0 parse errors; follow `latex-formatting.md` (no `\,` in products, no prose emphasis) and `markdown-letter-width.md`.

## 5. Build Verification Baseline

- **Verified at commit:** `6458910` *(was `914738e`)*
- **Build command:**
```bash
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
bibtex SCRdynamics_journal
latexmk -pdf -interaction=nonstopmode SCRdynamics_journal.tex
```
- **Outcome:** Clean 12-page `SCRdynamics_journal.pdf`, 0 compilation errors, 0 undefined citations or references.

## 6. Open Items (Next Execution Queue, Bottom-Up)

1. **Tier 3 remaining (`#17`):** Expand Fig. 12 trace explanation in `secs/4-practical_considerations/2-cross_sensitivity.tex`.
2. **Tier 2 (`#14`, `#15`):** Choose layout (dedicated Results/Validation section vs. expanded Sec. 3), define RMC and FTP cycles, and sequentially reference and discuss Tables 1 to 4 and Figs. 6 to 11.
3. **Tier 1 remaining (`#9`, `#7`, `#6`, `#8`, `#13`):** Lock down $f_\sigma(k)$ notation vs. $\eta^{ub}(k+1)$, derive Eq. (11) from Eq. (6) with $k_{od} = k_{des}+k_{oxi}$, clarify Eq. (16) factor of `2` and units, align/explain Eqs. (35) and (36) LP stacking, and optionally fix Eq. (34) Branch 3 depletion condition.
