# Session Context: Prof. Meckl Review 1 Complete (20/20) and NotesMD Sync

- Date: Saturday, December 19, 2026
- Workspace: `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
- Target Journal: ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- Branch: `main`
- HEAD at Export: `109c64a` (manuscript baseline verified at `f4934b3`, NotesMD verified at `109c64a`)

## 1. Executive Summary

Completed all 20 of 20 review items (`#1` through `#20`) from Prof. Peter H. Meckl's PDF review across Tiers 1 to 4 (`reviews/prof_meckl_review_1/SCRdynamics_journal_phm_edits_annotations.md`). Separated Section 3 identification methodology (`3.1` to `3.3`) from a new sequential `3.4 Experimental Results and Discussion` subsection (`secs/3-sysID/3b-results.tex`) and `3.5 Cross-Validation`, added the cold-FTP saturated ceiling figure, aligned simulation figure ordering (`RMC`, `hot-FTP`, `cold-FTP`) with `Table 3` and `Table 4`, expanded the `aged_hftp` cross-sensitivity trace discussion (`#17`), fixed the page-split on Eq. (57) in Section 5.1, and synchronized all six Markdown notes under `ref_notes/NotesMD/`.

## 2. Review Status Overview

| Tier | Scope | Status | Item IDs |
| --- | --- | --- | --- |
| Tier 4 | Bibliography & thesis citation | Completed (2/2) | `#19`, `#20` |
| Tier 1 | Sec. 2/3 math & notation chain | Completed (6/6) | `#6` to `#9`, `#12`, `#13` |
| Tier 3 | Physical & figure clarity | Completed (3/3) | `#2`, `#16`, `#17` |
| Tier 2 | Sec. 3 structure & float narrative | Completed (2/2) | `#14`, `#15` |
| Quick fixes | Intro, SysID, cross-sens prose | Completed (7/7) | `#1`, `#3` to `#5`, `#10`, `#11`, `#18` |

## 3. Technical Nuances & Formulations Established

1. Surface NH3 Motivation and $k_{od}$ (`#6`, `#7`, `secs/2-modeling/2-physical_models.tex`):
   - Added `\label{eqn::telescopic_ads}` (Eq. 9) and `\label{eqn::sigma_avg}` (Eq. 10), bridging Eq. (6) to Eq. (11) under Assumption $A_7$ via $t_s = n\tau$.
   - Explicitly defined $k_{od} = k_{des} + k_{oxi}$ and $u_1(k) = [\text{NO}_x]^{in}(k)$ before Eq. (11), and updated `0-symb_list.tex` line 13 (`($k_{oxi} + k_{des}$)`).
2. Urea Dosing Stoichiometry and Units (`#8`, `secs/2-modeling/2-physical_models.tex`):
   - Clarified 1:2 urea-to-$\text{NH}_3$ stoichiometry ($2 r_u$ volumetric $\text{NH}_3$ production rate), relabeled Eq. (16)'s first underbrace to `\ammonia\text{ rate}`, removed ambiguous pronoun `"It"`, and added units in `0-symb_list.tex` for $r_u$ (`$(mol/(m^3\cdot s))$`) and $u_2(k)$ (`Urea volumetric injection rate $(m^3/s)$`).
3. Unbounded Reduction Notation $\eta^{ub}(k+1)$ (`#9`, `secs/2-modeling/3-NOx_IO_model.tex`, `4-parametrization.tex`, `0-symb_list.tex`):
   - Replaced $f_\sigma(k)$ *(was `f_\sigma(k)`)* with $\eta^{ub}(k+1)$ across Eqs. (24) and (26), relabeled `\label{eqn::f_sigma}` to `\label{eqn::eta_ub}`, aligned Eq. (22) LHS to $\sigma^{ub}(k)$, formatted Eq. (24) as a 3-line `align` block (0 overfull `\hbox`), and replaced `$f_\sigma(k)$` in `0-symb_list.tex` with `$\eta^{ub}(k+1)$`.
4. LP Constraint Stacking and Time-Index Alignment (`#13`, `secs/3-sysID/`, `secs/4-practical_considerations/`):
   - Updated Eq. (35) from $\ge \eta(k)$ *(was `\eta(k)`)* to $\eta_{sat}(k) = \phi_{sat}^T(k)\theta_{sat} \ge \eta(k+1)$ for $k \in \{1, \ldots, N-1\}$ via Eqs. (25), (29), and (32), explained row-wise stacking for $\Phi_{sat}\theta_{sat} \succeq H$ in Eq. (36), and aligned downstream comparisons in Eqs. (37), (47), (48), and (50) to $\eta(k+1)$ / $\eta_\chi(k+1)$.
5. Section 3 Results Separation and Sequential Float Walkthrough (`#14`, `#15`, `secs/3-sysID/`):
   - Pure methodology in `3.1` to `3.3` (`1-sat_estimation.tex`, `2-segment_id.tex`, `3-unsat_estimation.tex`), new `3.4 Experimental Results and Discussion` (`3b-results.tex`), and `3.5 Cross-Validation` (`4-cross_validation.tex`).
   - Defined RMC ($250$ to $350\,{}^\circ\text{C}$, $N=2402$), hot-FTP ($200$ to $300\,{}^\circ\text{C}$, $N=634$ to $638$), and cold-FTP (starting $<200\,{}^\circ\text{C}$), added cold-FTP bounds (`Fig. 8`), reordered `Figs. 10 to 12` to `RMC`, `hot-FTP`, `cold-FTP` matching `Table 3` and `Table 4`, and discussed all 11 Section 3 floats sequentially.
   - Note on float numbering shift: adding cold-FTP bounds (`Fig. 8`) shifted cross-sensitivity to `Fig. 13` and aging factor to `Fig. 14` (all `\ref{...}` tags updated automatically).
6. Cross-Sensitivity Trace Narrative & Conclusion Eq. (57) Fix (`#17`, `2-cross_sensitivity.tex`, `0-conclusion.tex`):
   - Identified all three `aged_hftp` traces in `Fig. 13` ($t = 560$ to $1200\text{ s}$): `[\text{NO}_x]^{out}` FTIR (blue), commercial sensor (orange), and `[\text{NH}_3]^{out}` FTIR (green), highlighting positive bias across $t \approx 660$ to $950\text{ s}$ (e.g., $\approx 0.93$ vs. $\approx 0.40\times 10^{-3}\,\text{mol/m}^3$ at $t \approx 750\text{ s}$ when $[\text{NH}_3]^{out} \approx 0.24\times 10^{-3}\,\text{mol/m}^3$).
   - Converted Eq. (57) in `secs/5-conclusion/0-conclusion.tex` from `align` to `equation` + `aligned` so it remains unbroken on Page 11 instead of splitting across Pages 10 and 11.
7. NotesMD Synchronization (`ref_notes/NotesMD/`, commit `109c64a`):
   - Synced all six files (`derivation.md`, `2-NOx_Dynamic_Model_Derivation.md`, `3-System_Identification.md`, `4-PracticalConsiderations.md`, `5-Conclusions_and_Model_Applications.md`, `6-Conclusions_and_Aging_Diagnostics.md`) and fixed `MD029`/`MD047` lint warnings.

## 4. Build and Verification Procedures

- Manuscript verification (at `f4934b3`): multi-pass `pdflatex` (`SCRdynamics_journal.pdf`, 13 pages *(was 12 pages before adding `3b-results.tex` and `Fig. 8`)*, 0 undefined references/citations, 0 overfull `\hbox` warnings; Pages 6 to 13 visually inspected).
```bash
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
```
- NotesMD KaTeX verification (at `109c64a`): `0` errors across all six `ref_notes/NotesMD/*.md` files (`strict: 'error'` on `derivation.md`).

## 5. Remaining Work / Open Decisions

- All 20 review items (`#1` to `#20`) are completed and committed locally on `main` (not yet pushed to `origin`).
- Open audit items retained in `ref_notes/NotesMD/derivation.md` for optional author follow-up: `Eq. (34)` Branch 3 empty-catalyst dosing condition (`\bar\eta_F(k) = 0, G(k) \le 0`), `0-symb_list.tex` line 52 `\tau_0` label (`Reference residence time constant` vs. `Characteristic chamber exhaust gas mass`), and the physical $\rho_0 \approx 1.2\,\text{kg/m}^3$ vs. ideal-gas $\sim 0.67\,\text{kg/m}^3$ at $250\,{}^\circ\text{C}$ note.
