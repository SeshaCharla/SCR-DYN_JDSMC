# Consolidated Context: SCR-dynamics JDSMC Publication

Single source of truth for this repository. Update this file in place when recording new durable facts; dated delta notes remain superseded sources listed in Section 8.

- Date range: 2026-11-08 to 2026-12-23
- Workspace: `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
- Target journal: ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- Branch and remote: `main`, `origin` -> `git@github.com:SeshaCharla/SCR-DYN_JDSMC.git` *(verified 2026-12-23)*
- Latest manuscript commit: `eee9ac9` *(was `904825e`, preceded by `db60cad`, `06eecd9`, `d12563f`, `7839e1a`, `febc16d`, `ebc2a7c`, `2d05436`, `21a510e`, `3603b94`, `ea7d74a`)*

---

## 1. Decision Log

| ID | Topic | Final Decision |
| --- | --- | --- |
| D1 | Abstract structure | What -> Why -> How flow, 214 words (<250 ASME limit) |
| D2 | Sec. 1 CSTR material | Commented out `1.1.1`, Fig. 3 CSTR schematic, CSTR ODEs; retained as comments |
| D3 | Paper title | Appended `and Control` (`...for Diagnostics and Control`) |
| D4 | Sec. 1 wording | Replaced `Regulation` with `Control`; fixed thesis/chapter leftovers |
| D5 | `n` disambiguation | Adopted $n_f$ (Sec. 1.1 Eq. 1) and $n_\tau$ (Secs. 2, 4.1.2, 5, Nom.) *(was bare `n` / Review 2 `N`)* |
| D6 | Sample counts | Retained $N$ and $N_{\text{sat}}$ in Secs. 3 and 4.2.2; added to Nomenclature |
| D7 | Unbounded notation | Renamed $f_\sigma(k)$ to $\eta^{ub}(k+1)$ in Eqs. (24), (26), Nomenclature |
| D8 | Column regressors | Standardized $\phi_1(k)\in\mathbb{R}^2$, $\phi_2(k)\in\mathbb{R}^3$ with $\phi_1^T, \phi_2^T$ |
| D9 | Sec. 3 structure | Separated `3.1-3.3` methodology from `3.4` results (`3b-results.tex`) and `3.5` CV |
| D10 | `AR-1` (Eq. 36 MLE) | Option A: half-normal QP MLE, Eq. (36) as $\ell_1$ LP relaxation; dropped `942636`, cited `charla2026modelling` |
| D11 | `AR-2` (Eqs. 49-51) | Restored true $\eta(k+1)$ in LP cost, added constraint, fixed sign to $-\theta_{\varepsilon_\chi}$ |
| D12 | `AR-4` (Eqs. 52-53) | Aligned $y_{\text{NO}_x}(k)$ to forward first difference $\bar\eta_F(k+1) - \bar\eta_F(k)$ matching Eq. (38) |
| D13 | Sec. 2.4.2 (`R2-8`) | Removed inline Eq. (24) $u_1$-cancellation prose, merged para, `(18);` (proof kept in `derivation.md`) |
| D14 | Eq. (57) horizon | Shifted horizon to $k+2$ and bounded inner max by $G(k+2) \le 0$ (`ea7d74a`) |
| D15 | Tier 3 polish (`904825e`) | `nocopyright` + `\PaperYear{2026}`, US spelling, Table 4 1-decimal (`2.4-17.2`), `multline` Eqs. (8,22), Nomenclature cleanup, verified `refs.bib` fixes |
| D16 | `AR-15` and `AR-14` | Updated `A_1-A_9` to `A_1-A_{10}` (`ebc2a7c`); kept `and Control` title per `R2-1` and qualified training vs. CV fits in Abstract/Conclusion (`7839e1a`) |
| D17 | `AR-3` and `AR-5` | Added $\bar\eta_F^{ub}(k+1)$ clamping and guard lag note (`febc16d`); framed $\rho_0 = 1.2\,\text{kg/m}^3$ as ambient conservative bound (`d12563f`) |
| D18 | `AR-8` and `AR-11` | Qualified Wald regularity citing `[27,35]`, added $\tilde u_2(k)$ and $T(k+1)$ in Eq. (57); commented out $\phi_{\text{NO}_x}(k)$ below Eq. (31) while noting cancellations (`06eecd9`) |
| D19 | `AR-7` and `AR-12` | Effective-integer $n_\tau$, 32.5% AdBlue/slug/unit notes, Eq. (15) $(k)$ args, $u_1/F$ guards (`db60cad`); LP outlier caveat, Fig. 9 $\sigma_{\eta_{\text{sat}}}$, Table 2 $\epsilon_{\text{sat}}$ (`eee9ac9`) |

Rejected or dropped:
- Bare `N` for residence times per sampling period (collides with dataset sample count $N$ and $N_{\text{sat}}$ in Sec. 4).
- Trump 2001 (`\cite{942636}`) alongside the half-normal LP relaxation (paper derives exponential-noise MLE, not half-normal relaxation).
- Option B (switching Eq. 36 to exponential noise), dropped to stay aligned with accepted SatSys paper `charla2026modelling` (`DS-26-1173`).

---

## 2. Repository Architecture and Reference Repos

- Root LaTeX: `SCRdynamics_journal.tex` (ASME `asmejour` class, `ltx_core/ltx_pkgs.tex`, `ltx_core/new_cmds.tex`, `refs.bib`)
- Manuscript sections (`secs/`):
  - `0-front-back/`: `0-abstract.tex`, `0-symb_list.tex`
  - `1-intro/`: `0-intro.tex`
  - `2-modeling/`: `0-modeling.tex` (`\label{sec::modeling}`), `1-reactions.tex`, `2-physical_models.tex`, `3-NOx_IO_model.tex`, `4-parametrization.tex`
  - `3-sysID/`: `0-sysID.tex`, `1-sat_estimation.tex`, `2-segment_id.tex`, `3-unsat_estimation.tex`, `3b-results.tex`, `4-cross_validation.tex`
  - `4-practical_considerations/`: `0-practical_considerations.tex`, `1-model_validity_constraints.tex`, `2-cross_sensitivity.tex`
  - `5-conclusion/`: `0-conclusion.tex`
- Reference notes (`ref_notes/NotesMD/`): `derivation.md`, `2-NOx_Dynamic_Model_Derivation.md`, `3-System_Identification.md`, `4-PracticalConsiderations.md`, `5-Conclusions_and_Model_Applications.md`, `6-Conclusions_and_Aging_Diagnostics.md`
- Review trackers (`reviews/`):
  - `intro_review_1/tasks.md` (7/7 completed)
  - `prof_meckl_review_1/SCRdynamics_journal_phm_edits_annotations.md` (20/20 completed)
  - `review_2/tasks.md` (`R2-1` to `R2-6` and `R2-8` completed; `R2-7` partial, Fig. 3 PNG legend optional)
  - `agent_review/review_findings.md` (13/21 completed: `AR-1` to `AR-5`, `AR-7`, `AR-8`, `AR-12`, `AR-14` to `AR-16`, `AR-19`, `AR-20`; `AR-11`/`AR-21` partial; `AR-6`/`AR-9`/`AR-10`/`AR-13` deferred; `AR-17`/`AR-18` blocked; 0 pending)
- External reference repositories (`.agents/ref_repos.md`, do not modify silently):
  - Thesis: `/home/scharla/GoogleDrive/scharla/ResearchWork/Thesis`
  - SatSys paper (`DS-26-1173`): `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR_SatSysID_JDSMC`

---

## 3. Core Model and Mathematical Formulations

1. Sampling and residence time:
   - CSTR oversampling requirement (Sec. 1.1 Eq. 1): $f_s \ge n_f/\tau \implies t_s \le \tau/n_f$, $n_f \ge 2$.
   - Discrete model assumption $A_5$ (Sec. 2.1 Eq. 2): $t_s = n_\tau \tau$, $n_\tau \in \mathbb{Z}^+$, $n_\tau > 1$.
   - Surface $\text{NH}_3$ dynamics (Sec. 2.2.1): Eqs. (6), (9) (`eqn::telescopic_ads`), and (10) (`eqn::sigma_avg`) collapse under $A_7$ ($\sigma(k) \approx [\text{NH}_3]^{ads}(k)$) and $k_{od} = k_{des} + k_{oxi}$ with $u_1(k) = [\text{NO}_x]^{in}(k)$ to Eq. (11).
   - Urea dosing (Sec. 2.2.3): 1:2 urea-to-$\text{NH}_3$ stoichiometry gives $2r_u$ volumetric $\text{NH}_3$ rate; units for $r_u$ ($\text{mol}/(\text{m}^3\cdot\text{s})$) and $u_2(k)$ ($\text{m}^3/\text{s}$) are in Nomenclature; $\nu_u = 2 r_u t_s \rho_0$.

2. Elimination, flow scaling, and SETNARX model (Secs. 2.3 to 2.4):
   - Unbounded reduction $\eta^{ub}(k+1)$ *(was `f_\sigma(k)`)* eliminates $\sigma$ (Eqs. 22, 24, 26).
   - Switching inputs in Sec. 2.3.2 explicitly list $(u_1, u_2, F, T)$.
   - Multiplying Eq. (24) by $F(k)/u_1(k)$ cancels $u_1(k)$ in the adsorption source term and uses $F(k)\tau(k) = \tau_0$, explaining why no $u_1$ factor appears in $u_{2F}(k-1)\phi_2^T(k-1)\theta_\Gamma$ in Eq. (30) (full Term 1 to Term 3 proof retained in `ref_notes/NotesMD/derivation.md`).
   - Guard condition (Eq. 33) and switched model (Eq. 34, `AR-3` resolved): $G(k) = t_s\nu_u k_{ads}(k-1)(\bar\eta_F(k) - \bar\eta_{F,\text{sat}}(k-1)) \le 0$ (one-step lag relative to Eq. 26, omitting desorption/SCR losses; $u_{2F}$ cancels unconditionally). Defining $\bar\eta_F^{ub}(k+1) = \bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x}$, Eq. (34) clamps Branch 3 on $\bar\eta_F^{ub}(k+1) \le 0$ *(was `\bar\eta_F = 0, G(k) \le 0`)*.

3. System identification and LP interpretation (Sec. 3):
   - Eq. (35) aligns to $\eta_{\text{sat}}(k) = \phi_{\text{sat}}^T(k)\theta_{\text{sat}} \ge \eta(k+1)$ for $k \in \{1, \ldots, N-1\}$; stacking row-wise yields $\Phi_{\text{sat}}\theta_{\text{sat}} \succeq H$ (Eq. 36). Downstream comparisons in Eqs. (37), (47), (48), and (50) match $\eta(k+1)$ / $\eta_\chi(k+1)$.
   - Statistical interpretation (`AR-1`, Option A): under half-normal $\varepsilon_\eta(k) \ge 0$ (`byers2014half`), the exact MLE is the constrained QP ($\min \|\Phi_{\text{sat}}\theta_{\text{sat}} - H\|_2^2$ s.t. $\Phi_{\text{sat}}\theta_{\text{sat}} \succeq H$, unnumbered `align*` preserving Eq. 36 to 57 numbering). Using $\|\varepsilon_\eta\|_2 \le \|\varepsilon_\eta\|_1$ gives Eq. (36) as an $\ell_1$ upper-bound LP relaxation (distinct minimizer in general; norm equivalence does not preserve minimizers), citing `charla2026modelling` (`[35]`). Hard-LP outlier caveat added (`AR-12`).
   - Fig. 9 and Table 2 thresholds (`AR-12` resolved): zoomed inspection of `SatDetect_dg_rmc_1_FTIR.png` confirmed the shaded band reads $\eta_{sat} \pm 3\sigma_{\eta_{sat}}$ (propagated prediction std. dev. $\sqrt{\phi_{\text{sat}}^T(k)I^{-1}(\hat\theta_{\text{sat}})\phi_{\text{sat}}(k)}$), distinct from the fixed $\epsilon_{\text{sat}} = 2.5\times 10^{-3}\,\text{mol/m}^3$ used for orange markers and for both FTIR and $\text{NO}_x$ sensor counts in Table 2 (verified in `Thesis/secs/5-sat_detect/3_subs/1_cat_mode.tex:9`). Sec. 4.2.1 softened to `"can be adjusted upward"`.
   - Drive cycles in `3.4` (`3b-results.tex`): RMC ($250$ to $350\,{}^\circ\text{C}$, $N = 2402$), hot-FTP ($200$ to $300\,{}^\circ\text{C}$, $N = 634$ to $638$ retained over $1200\,\text{s}$), and cold-FTP (starting $< 200\,{}^\circ\text{C}$). All 11 Section 3 floats are ordered sequentially (`Figs. 6-8`, `Table 1`, `Fig. 9`, `Tables 2-3`, `Figs. 10-12`, `Table 4`).

4. Practical constraints and cross-sensitivity (Sec. 4):
   - Temperature bounds (Table 5), residence-time flow bound $F > \tau_0/t_s$ with $\tau_0 = V_{scr}\rho_0 \approx 30\,\text{g}$ (Eq. 40 labeled `\label{eqn::res_time}`; `AR-5` resolved: $\rho_0 \approx 1.2\,\text{kg/m}^3$ is ambient near $20\,{}^\circ\text{C}$, vs. $\approx 0.67\,\text{kg/m}^3$ ideal gas at $250\,{}^\circ\text{C}$ giving $\tau_0 \approx 17\,\text{g}$, so $30\,\text{g}$ is a conservative bound).
   - Fig. 13 (`aged_hftp`, $t = 560$ to $1200\,\text{s}$): $[\text{NO}_x]^{out}$ FTIR (blue), commercial sensor (orange), $[\text{NH}_3]^{out}$ FTIR (green); positive bias across $t \approx 660$ to $950\,\text{s}$ (e.g., $\approx 0.93$ vs. $\approx 0.40 \times 10^{-3}\,\text{mol/m}^3$ at $t \approx 750\,\text{s}$ with $[\text{NH}_3]^{out} \approx 0.24 \times 10^{-3}\,\text{mol/m}^3$).
   - Cross-sensitivity bias (`AR-2`): decomposing $\varepsilon_\chi(k+1) = \phi_{\text{sat}}^T(k)\theta_{\varepsilon_\chi} + \Delta\varepsilon_\chi(k+1)$ (Eq. 49) and substituting $\eta_\chi(k+1) = \eta(k+1) - \varepsilon_\chi(k+1)$ yields the shifted LP objective (with true $\eta(k+1)$) and constraint (Eq. 50), giving $\hat\theta_{\text{sat},\chi} \approx \hat\theta_{\text{sat}} - \theta_{\varepsilon_\chi}$ *(was `+\theta_{\varepsilon_\chi}` with double-counted `\eta_\chi`)* for negligible $\Delta\varepsilon_\chi$. Verified against Thesis/SatSys Table 5.1 vs. Table 5.2 $\hat\theta_3$ shifts (Hot-FTP: `-2.45`, `-1.83`, `-3.07`, `-2.27`; RMC: `-0.26`, `-0.18`, `+0.21`, `+0.86`).
   - Unsaturated difference (`AR-4`): Eqs. (52) and (53) aligned to forward first difference $y_{\text{NO}_x}(k) = \bar\eta_F(k+1) - \bar\eta_F(k)$ matching Eq. (38) *(was backward difference `k` minus `k-1`)*.

5. Conclusion and applications (Sec. 5):
   - Eq. (55) Wald test (`AR-8` resolved): qualifies one-sided LP boundary asymptotic regularity and cites `[27,35]` (`charla2026board`, `charla2026modelling`; authors of `charla2026modelling`: Sesha Charla, Peter Meckl, Bin Yao) for detailed derivations, threshold calibration, and empirical $T_w$/$P_D$/$P_{FA}$ results; $I(\hat\theta_{\text{sat}})$ evaluated from half-normal (QP) log-likelihood.
   - Eq. (57) bilevel urea dosing control (`AR-8` resolved): wrapped with `equation` + `aligned` on Page 11; horizon aligned to $k+2$, inner max uses $\tilde u_2(k) \ge 0$ with $G(k+2) \le 0$ *(was `k+1`, unbounded inner max, ambiguous `u_2`)*, and notes $G(k+2)$ uses held/predicted $T(k+1)$.

---

## 4. Bibliography State

- Compiled bibliography: 41 unique entries (`\bibitem` count in `SCRdynamics_journal.bbl`, verified 2026-12-23; *(was 42 before removing `942636`)*).
- Key author citations: `charla2024reduced` (`[28]`), `charla2026board` (`[27]`), `charla2026modelling` (`[35]`, *was `[40]` / `[39]` before dropping `942636` and citing on Page 6*).
- `refs.bib` (`AR-21`, partial at `904825e`): `nova2014urea` (`[17]`) converted to `@incollection` (editors Nova & Tronconi, Vol. 5, Chap. 14); `press2003numerical` (`[32]`) replaced with Cambridge University Press 2nd ed. (2002, `Vetterling`); capitalization/formulas fixed across 11 entries. Remaining author lookups: `hiremath2015development` (`[41]`) thesis type/school, and SAE paper numbers for `matsumoto2016model`, `gieshoff2000improved`, `stadlbauer2015adaptive`, `schar2004control`, `devarakonda2008adequacy`, `joo2008study`, `willems2007closed`.

---

## 5. Conventions and User Preferences

- Saturation threshold: always `\epsilon_{\sat}` (never `\varepsilon_{\sat}`, reserved for error terms like `\varepsilon_\chi`, `\varepsilon_\eta`).
- Cross-sensitivity subscripts: always subscript $\chi$ ($\eta_\chi$, $\bar\eta_{F,\chi}$, $y_{\nox,\chi}$).
- Prose style (`agents/AGENTS.md`): no em dashes (`---`) or en dashes (`--`) as prose punctuation; parallel verb forms; surgical edits.
- Equation page-split fixes: prefer built-in environments (`equation` + `aligned`, `multline`) over adding packages like `needspace`.
- Nomenclature (`0-symb_list.tex`): generalized notations at top, avoid listing redundant combinations, strict alphabetical order within each category, consistent capitalization.
- Markdown notes (`ref_notes/NotesMD/`, `reviews/`): avoid custom LaTeX macros (`\sat`, `\nox`, `\ammonia`) so KaTeX renders cleanly; no `\,` in variable products; no bold/italic emphasis in prose; fenced blocks `<= 72` chars; tables `<= 4` columns with `| --- |` spacing.
- Git: Conventional Commits, no `Co-Authored-By:` trailer, never push without explicit request, use `$projectDir/tmp` (never `/tmp`).

---

## 6. Build and Verification Baseline

- Verified at commit `eee9ac9` *(was `904825e` / `2d05436`)*:

```bash
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
bibtex SCRdynamics_journal
latexmk -pdf -interaction=nonstopmode SCRdynamics_journal.tex
```

- Outcome: 14-page `SCRdynamics_journal.pdf` *(was 13 pages before `AR-7`/`AR-8`/`AR-12` prose additions; refs `[30]`-`[41]` spilled onto Page 13, Lists on Page 14)*, 0 errors, 0 overfull `\hbox`, 0 undefined citations or references; only pre-existing `hyperref` math-in-PDF-string warnings. Equation numbers `(36)` to `(57)` preserved; Page 1 footer overlap resolved (`nocopyright`).

---

## 7. Agent Review Status (Ordered by Completeness, 0 Pending)

| Status | Count | Item IDs and Remaining Action |
| --- | --- | --- |
| Partial | 2 | `AR-11` ($\hat\theta_{\text{NO}_x}$ table/conditioning needs author outputs); `AR-21` (`hiremath2015development` degree/school and 7 SAE numbers) |
| Deferred | 4 | `AR-6` (Table 1 `cold-FTP low` reversal); `AR-9` (novelty vs. `[35,28]`); `AR-10` (engine/catalyst/aging/filter specs; Thesis has 5 Hz->1 Hz and Chebyshev smoothing); `AR-13` (CSTR baseline spec, Cold-FTP Table 2, aged CV) |
| Blocked | 2 | `AR-17` (needs plot scripts for Figs. 6-14); `AR-18` (needs source exports for Figs. 3-4; `Thesis/figs/4-NOx_mdl/hybrid_model.drawio` exists for Fig. 5) |
| Completed | 13 | `AR-1`, `AR-2`, `AR-3`, `AR-4`, `AR-5`, `AR-7`, `AR-8`, `AR-12`, `AR-14`, `AR-15`, `AR-16`, `AR-19`, `AR-20` |

Additional minor note: clarify `V` vs. `V_{scr}` equivalence in prose if both denote the same chamber; compact prose/spacing by ~12 lines if returning to 13 pages is desired.

---

## 8. Source Notes Replaced

- `2026-11-08_intro_review_and_layout_refinement.md`
- `2026-11-08_practical_considerations_and_conclusion.md`
- `2026-12-19_prof_meckl_review_1_progress.md`
- `2026-12-19_tier1_math_and_notesmd_sync.md`
- `2026-12-22_review_2_complete_and_notation.md`
- `2026-12-22_agent_peer_review_findings.md`
- `2026-12-23_ar1_ar2_ar4_fixes.md`
