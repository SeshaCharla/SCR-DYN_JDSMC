# Review 3 Tasks and Status Table (Sesha Review 3)

This task list and status tracker are compiled from the 14 annotated
review page captures located in
`reviews/sesha_review_3/SCRdynamics_journal/`:

- Annotated pages: Pages 1, 2, 3, 4, 5, 6, 7, 8, 9
- Clean pages (no markings): Pages 10, 11, 12, 13, 14

---

## Status Table

| ID | Page and Section | Task Summary | Status |
| --- | --- | --- | --- |
| R3-1 | Page 1, Abstract | Replace "using spatial chains" with "using a sequence of" | Completed |
| R3-2 | Page 1, Abstract | Delete "induce causality reversal when reduced to low orders," | Completed |
| R3-3 | Page 1, Abstract | Replace "production" with "commercial" | Completed |
| R3-4 | Page 1, Abstract | Replace "reduction coordinates" with "states" | Completed |
| R3-5 | Page 1, Abstract | Replace "ceiling parameter is" with "model parameters are" | Completed |
| R3-6 | Page 1, Abstract | Replace "training fits" with "goodness-of-fit values" | Completed |
| R3-7 | Page 1, Abstract | Delete "and 39.4%--42.2% on cold-FTP" | Completed |
| R3-8 | Global (Page 1 note) | Remove all occurrences of "ceiling" across manuscript | Completed |
| R3-9 | Page 2, Sec. 1.1 | Insert "and control" after "diagnostics" | Completed |
| R3-10 | Page 2, Sec. 1 | Delete 3 aging sentences; add `[9, 10]` after "as aging progresses" | Completed |
| R3-11 | Page 3, Sec. 1.1 | Add `(Figure~\ref{fig::mdl_validity})`; change "is" to "has" | Completed |
| R3-12 | Page 3, Sec. 1.1 | Delete "Therefore," and capitalize "This paper proposes..." | Completed |
| R3-13 | Page 3, Sec. 1 | Replace "ceiling" with "model" in roadmap (2 places) | Completed |
| R3-14 | Page 4, Sec. 2.2 | Replace "sub-step" with "sub-time-step" (8 occurrences) | Completed |
| R3-15 | Page 5, Top note | Set `\interdisplaylinepenalty=10000` in `ltx_pkgs.tex` | Completed |
| R3-16 | Page 5, Sec. 2.4.1 | Use "non-monotone" wording + $\Gamma$ vs rate constants note | Completed |
| R3-17 | Page 6, Sec. 2.4.3 | Rename heading "Saturated Ceiling" to "Saturated Model" | Completed |
| R3-18 | Page 7, Sec. 3.4.1 | Replace all "Ceiling"/"ceiling" in `3b-results.tex` | Completed |
| R3-19 | Page 8, Sec. 3.4.3 | Add `\cite{charla2024reduced}` (`[28]`) after "CSTR baseline" | Completed |
| R3-20 | Page 8, Sec. 3.5 | Demote Cross-Validation to 3.4.4; update `0-sysID.tex:10` | Completed |
| R3-21 | Page 9, Sec. 4.1.2 | Use $\rho_0$ only at $250\,{}^\circ\text{C}$; drop $20\,{}^\circ\text{C}$ calc. | Completed |
| R3-22 | Page 9, Sec. 4.1.3 | Revise selectivity claim, align $A_3$, cite `shrestha2016selective` | Completed |
| R3-23 | All / Build | PDF compiled, NotesMD synced, 0 errors/refs/cites, verified | Completed |

---

## Global Terminology Notes

Two document-wide terminology rules were added as margin notes:

1. Avoid "ceiling" (Page 1, below Keywords):
   `Note: Do not use "ceiling". it is confusing.`
   A search across `secs/` finds 23 occurrences on 22 lines across 10
   files (0 in `SCRdynamics_journal.tex` and 0 in `figs/`). See `R3-8`
   for the complete line-by-line inventory.
2. Use "sub-time-step" instead of "sub-step" (Page 4, top margin):
   `Note: Use "sub-time-step" instead of "sub-step".`
   A search across `secs/` finds 8 occurrences (7 singular, 1 plural)
   on 7 lines in `secs/2-modeling/2-physical_models.tex`. See `R3-14`.

---

## Detailed To-Do Breakdown

### R3-1: Abstract -- Replace "using spatial chains"

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 3)
- Reviewer markup (black pen): "using spatial chains" circled with
  arrow pointing to `using a sequence of`
- Target file: `secs/0-front-back/0-abstract.tex` (line 22)
- Current text:
  `Conventional modeling approaches approximate plug-flow reaction kinetics using spatial chains of Continuously Stirred Tank Reactors (CSTRs).`
- Action item:
  - Replace `using spatial chains` with `using a sequence of`.

### R3-2: Abstract -- Remove Causality Reversal Clause

- Source: `SCRdynamics_journal - page 1.png` (Abstract, lines 4--5)
- Reviewer markup (black pen): horizontal strike-through across
  `induce causality reversal when reduced to low orders,`
- Target file: `secs/0-front-back/0-abstract.tex` (line 23)
- Current text:
  `However, CSTR models induce causality reversal when reduced to low orders, suffer from unobservable catalyst surface ammonia storage states, and require impractically fast sampling rates...`
- Action item:
  - Delete `induce causality reversal when reduced to low orders,`.
  - Verify smooth sentence flow: `However, CSTR models suffer from unobservable catalyst surface ammonia storage states, and require...`.

### R3-3: Abstract -- Replace "production" with "commercial"

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 6)
- Reviewer markup (black pen): `production` underlined with arrow
  pointing to `Commercial`
- Target file: `secs/0-front-back/0-abstract.tex` (line 24)
- Current text:
  `...because production sensor sampling intervals typically exceed exhaust gas residence times.`
- Action item:
  - Replace `production` with `commercial` (lowercase mid-sentence).

### R3-4: Abstract -- Replace "reduction coordinates" with "states"

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 11)
- Reviewer markup (black pen): `reduction` struck through,
  `coordinates` circled with arrow pointing to `states`
- Target file: `secs/0-front-back/0-abstract.tex` (line 29)
- Current text:
  `...yields an identifiable switched input-output model in flow-scaled reduction coordinates, governed by an observable guard condition.`
- Action item:
  - Replace `reduction coordinates` with `states`.

### R3-5: Abstract -- Replace "ceiling parameter is" with "model parameters are"

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 12)
- Reviewer markup:
  - Black pen: `ceiling` circled with arrow pointing to `model`;
    `s` appended after `parameter` (`parameters`)
  - Red pen: `is` circled with arrow pointing to `are`
- Target file: `secs/0-front-back/0-abstract.tex` (line 30)
- Current text:
  `The saturation ceiling parameter is identified via linear programming independent of operating mode, while the unsaturated dynamics are estimated via linear regression.`
- Action item:
  - Replace `ceiling parameter is` with `model parameters are`.

### R3-6: Abstract -- Replace "training fits" with "goodness of fits."

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 17)
- Reviewer markup (red pen): `training fits` circled with arrow
  pointing to `goodness of fits.`
- Target file: `secs/0-front-back/0-abstract.tex` (line 33)
- Current text:
  `...achieving training fits above $50\%$ ($52.9\%$--$71.9\%$) that outperform conventional linearized CSTR models...`
- Action item:
  - Replace `training fits` with `goodness of fits` (note: confirm
    whether to keep plural `goodness of fits` verbatim or use standard
    idiomatic phrasing `goodness-of-fit values` / `goodness of fit`).

### R3-7: Abstract -- Delete Cold-FTP Cross-Validation Clause

- Source: `SCRdynamics_journal - page 1.png` (Abstract, line 19)
- Reviewer markup (red pen): horizontal strike-through across
  `and 39.4%--42.2% on cold-FTP`
- Target file: `secs/0-front-back/0-abstract.tex` (line 35)
- Current text:
  `...with cross-validation fits of $50.2\%$--$67.1\%$ on RMC and hot-FTP and $39.4\%$--$42.2\%$ on cold-FTP.`
- Action item:
  - Delete `and $39.4\%$--$42.2\%$ on cold-FTP`, ending the sentence
    after `hot-FTP.`.

### R3-8: Global -- Remove All Occurrences of "ceiling"

- Source: `SCRdynamics_journal - page 1.png` (below Keywords)
- Reviewer markup (black pen):
  `Note: Do not use "ceiling". it is confusing.`
- Full inventory in `secs/` (23 occurrences across 22 lines in 10 files):

| File and Line | Current Phrase | Suggested Replacement / Ref |
| --- | --- | --- |
| `0-abstract.tex:30` | `saturation ceiling parameter` | Covered by R3-5 (`model`) |
| `0-symb_list.tex:50` | `reduction ceiling at catalyst saturation` | `reduction at catalyst saturation` or `upper bound` |
| `0-intro.tex:248` | `saturated ceiling parameters` | Covered by R3-13 (`model`) |
| `0-intro.tex:250` | `saturation ceiling parameters` | Covered by R3-13 (`model`) |
| `4-parametrization.tex:88` | `\subsubsection{Saturated Ceiling}` | Covered by R3-17 (`Model`) |
| `4-parametrization.tex:124` | `the saturation ceiling~(...)` | `the saturated model~(...)` |
| `0-sysID.tex:4` | `(saturation ceiling, ...)` | `(saturated model, ...)` |
| `0-sysID.tex:8` | `estimated saturation ceiling` | `estimated saturated response` |
| `1-sat_estimation.tex:7` | `the saturation ceiling bounds` | `the saturated model response bounds` |
| `3b-results.tex:17` | `Saturated Ceiling and Parameter Estimates` | Covered by R3-18 (`Response`) |
| `3b-results.tex:20` | `LP-estimated saturation ceiling` | Covered by R3-18 (`response`) |
| `3b-results.tex:21` | `the estimated ceiling forms` | Covered by R3-18 (`response`) |
| `3b-results.tex:24` | `saturation ceiling`, `RMC ceilings` (2x) | `saturated response`, `RMC responses` |
| `3b-results.tex:27` | `the two-zone ceiling bounds` | `the two-zone saturated response bounds` |
| `3b-results.tex:39` | `Saturated ceiling for RMC data` | `Saturated response for RMC data` |
| `3b-results.tex:52` | `Saturated ceiling for hot-FTP data` | `Saturated response for hot-FTP data` |
| `3b-results.tex:65` | `Saturated ceiling for cold-FTP data` | `Saturated response for cold-FTP data` |
| `1-model_validity_constraints.tex:51` | `hydrodynamic ceiling` | `hydrodynamic upper limit` |
| `2-cross_sensitivity.tex:68` | `estimated saturation ceiling` | `estimated saturated response` |
| `0-conclusion.tex:20` | `upper bounding ceiling` | `upper bound` or `saturated model bound` |
| `0-conclusion.tex:21` | `estimating the saturation ceiling` | `estimating the saturated model` |
| `0-conclusion.tex:34` | `saturated reduction ceiling` | `saturated reduction response` |

- Note on file paths above: `0-abstract.tex` and `0-symb_list.tex`
  are under `secs/0-front-back/`; `0-intro.tex` under `secs/1-intro/`;
  `4-parametrization.tex` under `secs/2-modeling/`; `0-sysID.tex`,
  `1-sat_estimation.tex`, and `3b-results.tex` under `secs/3-sysID/`;
  `1-model_validity_constraints.tex` and `2-cross_sensitivity.tex`
  under `secs/4-practical_considerations/`; `0-conclusion.tex` under
  `secs/5-conclusion/`.
- Action item:
  - Replace every remaining occurrence consistently (distinguishing
    `saturated model`, `saturated response`, and `upper bound`/`upper
    limit` per context), then re-run a case-insensitive search for
    `ceiling` across `secs/` and `SCRdynamics_journal.tex` to confirm
    zero matches remain.

### R3-9: Sec. 1.1 -- Insert "and control" After "diagnostics"

- Source: `SCRdynamics_journal - page 2.png` (Sec. 1.1, line 1)
- Reviewer markup (black pen): caret after `diagnostics` with arrow
  pointing to `and control`
- Target file: `secs/1-intro/0-intro.tex` (line 99)
- Current text:
  `A deductive approach to aging diagnostics models the dynamics of the signal-generating system...`
- Action item:
  - Update to `A deductive approach to aging diagnostics and control models the dynamics of the signal-generating system...`.

### R3-10: Sec. 1 -- Trim Catalyst Aging Paragraph and Add Citation

- Source: `SCRdynamics_journal - page 2.png` (Sec. 1, col. 1, lines
  ~36--45)
- Reviewer markup (black pen):
  - Horizontal strike-through across three sentences from
    `On-engine dynamometer accelerated aging...` through
    `...and physisorbed ammonia sites.`
  - Caret and handwritten `[9, 10]` inserted after
    `as aging progresses.`
- Target file: `secs/1-intro/0-intro.tex` (lines 78--84)
- Keep intact:
  `Furthermore, catalyst aging is spatially heterogeneous \cite{cheng2007laboratory}.`
- Text to delete:
  - `On-engine dynamometer-accelerated aging results in greater degradation at the front of the catalyst compared to the aft \cite{kim2007modeling}.`
  - `This variation is attributed not only to elevated temperatures \cite{toops2010deactivation} but also to the accumulation of metal and chemical deposits \cite{kim2007modeling}.`
  - `Recent research on high-fidelity aging models \cite{daya2018development,daya2020kinetic} identifies several types of active sites for ammonia storage, including Br{\o}nsted acid sites, copper sites, and physisorbed ammonia sites.`
- Action item:
  - Remove the three struck-through sentences.
  - Add `\cite{daya2018development,daya2020kinetic}` (refs `[9, 10]` in
    `SCRdynamics_journal.bbl`) at the end of `...and their behavior evolves as aging progresses`.

### R3-11: Sec. 1.1 -- Add Figure Callout and Change "is" to "has"

- Source: `SCRdynamics_journal - page 3.png` (Sec. 1.1, col. 1, lower
  paragraph)
- Reviewer markup (red pen):
  - Caret after `plane` inserting `(fig. 3)`
  - Slash through `is` with `has` written above
- Target file: `secs/1-intro/0-intro.tex` (line 216)
- Current text:
  `The $\tau-t_s$ plane is the plot of the mode (central tendency measure) of the residence time versus sampling time for a given test-cell or truck data.`
- Action item:
  - Update to:
    `The $\tau-t_s$ plane (Figure~\ref{fig::mdl_validity}) has the plot of the mode (central tendency measure) of the residence time versus sampling time for a given test-cell or truck data.`

### R3-12: Sec. 1.1 -- Delete "Therefore," and Capitalize "This"

- Source: `SCRdynamics_journal - page 3.png` (Sec. 1.1, col. 1, near
  bottom of paragraph above Fig. 3)
- Reviewer markup (red pen): `Therefore,` struck through and `t` in
  `this` overwritten with capital `T`
- Target file: `secs/1-intro/0-intro.tex` (line 218)
- Current text:
  `Therefore, this paper proposes a discrete nonlinear state-space model for the SCR-ASC dynamics...`
- Action item:
  - Replace `Therefore, this` with `This`.

### R3-13: Sec. 1 Roadmap -- Replace "ceiling" with "model"

- Source: `SCRdynamics_journal - page 3.png` (Sec. 1, col. 1, bottom
  paragraph)
- Reviewer markup (red pen): `ceiling` struck through and replaced with
  `model` at two places
- Target file: `secs/1-intro/0-intro.tex` (lines 248 and 250)
- Current text:
  - Line 248: `estimate the saturated ceiling parameters`
  - Line 250: `preservation of the saturation ceiling parameters`
- Action item:
  - Replace `ceiling` with `model` in both lines (`saturated model
    parameters` and `saturation model parameters`).

### R3-14: Sec. 2.2 -- Replace "sub-step" with "sub-time-step"

- Source: `SCRdynamics_journal - page 4.png` (top margin note and two
  circled instances in col. 2)
- Reviewer markup (red pen):
  - Top margin note: `Note: Use "sub-time-step" instead of "sub-step".`
  - Explicitly circled: `sub-step` in `unknown sub-step values` (line
    28) and `the sub-step sum` (line 38)
- Target file: `secs/2-modeling/2-physical_models.tex` (8 occurrences
  across 7 lines):
  - Line 5: `sub-steps` -> `sub-time-steps`
  - Line 11: `sub-step` -> `sub-time-step`
  - Line 18: `sub-step to sub-step` -> `sub-time-step to sub-time-step` (2x)
  - Line 28: `sub-step` -> `sub-time-step` (circled on Page 4)
  - Line 34: `sub-step` -> `sub-time-step`
  - Line 38: `sub-step` -> `sub-time-step` (circled on Page 4)
  - Line 64: `sub-step` -> `sub-time-step`
- Action item:
  - Replace all 8 occurrences (including plural `sub-steps`) and verify
    zero matches for `sub-?step` remain in `secs/`.

### R3-15: Formatting -- Prevent Multi-Line Equations Breaking Across Pages/Columns

- Source: `SCRdynamics_journal - page 5.png` (top margin note above
  orphaned second line of Eq. (23))
- Reviewer markup (red pen):
  `Note: Don't break the multi-line equations accross pages or columns.`
- Observed defect: Eq. (23) (`\label{eqn::gamma_proc}` in
  `secs/2-modeling/3-NOx_IO_model.tex`, lines 28--31) splits across the
  column/page boundary, leaving `+ k_{scr}(k) u_1(k) + k_{od}(k)] (23)`
  orphaned at the top of Page 5, col. 2.
- Target files:
  - `secs/2-modeling/3-NOx_IO_model.tex` (lines 28--31, `eqn::gamma_proc`)
  - `SCRdynamics_journal.tex` or `ltx_core/ltx_pkgs.tex` (check
    `\interdisplaylinepenalty` / `\allowdisplaybreaks` behavior; no
    override currently appears in `ltx_core/`)
- Action item:
  - Keep `eqn::gamma_proc` together (e.g., `equation` + `aligned` or
    `split` environment, and/or set `\interdisplaylinepenalty=10000`
    globally if appropriate so `align` environments never break across
    pages/columns).
  - Audit the entire compiled PDF to confirm no other multi-line
    equation splits across a page or column boundary.

### R3-16: Sec. 2.4.1 -- Add Inflection-Point Explanation

- Source: `SCRdynamics_journal - page 5.png` (col. 2, bottom line)
- Reviewer markup (red pen): caret/comma after `inflection point` with
  handwritten continuation:
  `as \Gamma decreases with temperature while the rate constants increase with temperature.`
- Target file: `secs/2-modeling/4-parametrization.tex` (line 23)
- Current text:
  `Second-order $\phi_2$ is used for products of rate constants and $\Gamma$, which exhibit an inflection point.`
- Action item:
  - Update to:
    `Second-order $\phi_2$ is used for products of rate constants and $\Gamma$, which exhibit an inflection point, as $\Gamma$ decreases with temperature while the rate constants increase with temperature.`

### R3-17: Sec. 2.4.3 -- Rename Heading "Saturated Ceiling" to "Saturated Model"

- Source: `SCRdynamics_journal - page 6.png` (col. 1, Sec. 2.4.3 heading)
- Reviewer markup (red pen): `Ceiling` struck through with `Model`
  written to the right
- Target file: `secs/2-modeling/4-parametrization.tex` (line 88)
- Current text:
  `\subsubsection{Saturated Ceiling}`
- Action item:
  - Update to `\subsubsection{Saturated Model}`.

### R3-18: Sec. 3.4.1 -- Replace "Ceiling"/"ceiling" with "Response"/"response"

- Source: `SCRdynamics_journal - page 7.png` (col. 2, Sec. 3.4.1 heading
  and opening paragraph)
- Reviewer markup (black pen):
  - Heading: `Ceiling` struck through, `Response` written above
  - Line 20: `ceiling` struck through, `response.` written above (keep
    no period mid-sentence before `$\hat\eta_{\sat}$`)
  - Line 21: `ceiling` struck through with arrow pointing to `response`
- Target file: `secs/3-sysID/3b-results.tex` (lines 17, 20, 21)
- Current text:
  - Line 17: `\subsubsection{Saturated Ceiling and Parameter Estimates}`
  - Line 20: `...LP-estimated saturation ceiling $\hat\eta_{\sat}$...`
  - Line 21: `...the estimated ceiling forms a tight upper envelope...`
- Action item:
  - Update those three instances to `Response`, `response`, and
    `response`, respectively.
  - Handle remaining `ceiling` matches in `3b-results.tex` (lines 24,
    27, 39, 52, 65) as part of `R3-8`.

### R3-19: Sec. 3.4.3 -- Cite CSTR Baseline Paper `[28]`

- Source: `SCRdynamics_journal - page 8.png` (col. 2, above Table 3)
- Reviewer markup (black pen): caret after `baseline` inserting `[28]`
  (`charla2024reduced` in `SCRdynamics_journal.bbl`)
- Target file: `secs/3-sysID/3b-results.tex` (line 159)
- Current text:
  `Table~\ref{tab::results} compares the switched model training $\%\text{fit}$ against a conventional linearized single-cell CSTR baseline across all six degreened and aged test cases.`
- Action item:
  - Update to `...single-cell CSTR baseline~\cite{charla2024reduced} across all six degreened and aged test cases.`.

### R3-20: Sec. 3.5 -- Demote Cross-Validation into Section 3.4

- Source: `SCRdynamics_journal - page 8.png` (col. 2, Sec. 3.5 heading)
- Reviewer markup (black pen): `3.5` struck through, `3.4.3` written to
  the left, and note `(Let's make it a sub-sub-section in 3.4)` to the
  right
- Note on numbering: `3.4.3` is already occupied by `Switched Model
  Simulation Results` (Page 8, col. 2), so demoting Cross-Validation
  inside Section 3.4 yields `3.4.4`.
- Target files:
  - `secs/3-sysID/4-cross_validation.tex` (line 1): change
    `\subsection{Cross-Validation \label{sec::cross_valid}}` to
    `\subsubsection{Cross-Validation \label{sec::cross_valid}}`
  - `secs/3-sysID/0-sysID.tex` (line 10): review/update
    `\S\ref{sec::sysid_results}--\S\ref{sec::cross_valid}` to
    `\S\ref{sec::sysid_results}` (since `cross_valid` will sit inside
    `sysid_results`).

### R3-21: Sec. 4.1.2 -- Use $\rho_0$ Only at $250\,{}^\circ\text{C}$

- Source: `SCRdynamics_journal - page 9.png` (col. 2, Sec. 4.1.2)
- Reviewer markup (black pen): bracket enclosing the entire example
  paragraph (lines 41--46) with vertical margin note:
  `Let's consider \rho_0 only at 250°C, in this example. Remove 20°C calculations.`
- Target file:
  `secs/4-practical_considerations/1-model_validity_constraints.tex`
  (lines 41--46)
- Current text:
  `For an SCR-ASC chamber volume $V_{scr} \approx 2.5 \times 10^{-2}\,\text{m}^3$ and an ambient reference exhaust density $\rho_0 \approx 1.2\,\text{kg/m}^3$ (near $20\,{}^\circ\text{C}$, $1\,\text{atm}$) \cite{charla2026board}, the characteristic mass constant is $\tau_0 = V_{scr} \rho_0 \approx 30\,\text{g}$~(\ref{eqn::res_time}). At a sampling interval of $t_s = 1\,\text{s}$, this condition requires $F > 30\,\text{g/s}$ ($1.8\,\text{kg/min}$). At $250\,{}^\circ\text{C}$, ideal-gas exhaust density drops to $\approx 0.67\,\text{kg/m}^3$ ($\tau_0 \approx 17\,\text{g}$, requiring $F > 17\,\text{g/s}$), so using $\tau_0 = 30\,\text{g}$ yields a conservative lower flow bound that safely satisfies the hot-exhaust condition.`
- Action item:
  - Remove the $20\,{}^\circ\text{C}$ / $\rho_0 \approx 1.2\,\text{kg/m}^3$ / $\tau_0 \approx 30\,\text{g}$ / $F > 30\,\text{g/s}$ calculation.
  - Rewrite the example using $\rho_0 \approx 0.67\,\text{kg/m}^3$ at
    $250\,{}^\circ\text{C}$ ($1\,\text{atm}$), giving
    $\tau_0 = V_{scr}\rho_0 \approx 17\,\text{g}$ and
    $F > 17\,\text{g/s}$ ($\approx 1.0\,\text{kg/min}$) at
    $t_s = 1\,\text{s}$.
  - Verify whether any other manuscript text or `ref_notes/NotesMD/`
    references the $30\,\text{g/s}$ bound (search in `secs/` found only
    lines 42, 43, and 45 of this file).

### R3-22: Sec. 4.1.3 -- Add Citation for $100\%$ $\text{N}_2$ Selectivity

- Source: `SCRdynamics_journal - page 9.png` (col. 2, bottom of Sec.
  4.1.3)
- Reviewer markup (black pen):
  `[cite Jain's paper that talks about this. Or the paper he refers to]`
  immediately after `oxidation reaction approaches 100%.`
- Target file:
  `secs/4-practical_considerations/1-model_validity_constraints.tex`
  (line 63)
- Current text:
  `This condition holds for temperatures above $225\,{}^\circ\text{C}$, where nitrogen selectivity of the oxidation reaction approaches $100\%$.`
- Action item:
  - Check `\cite{jain2023diagnostics}` (already cited for the same
    $T > 225\,{}^\circ\text{C}$ / $100\%$ $\text{N}_2$ selectivity
    assumption in $A_3$, `secs/2-modeling/1-reactions.tex` line 14) and
    verify whether Jain cites an earlier primary source worth citing
    directly instead (or in addition).
  - Add the chosen citation at line 63.

### R3-23: Build, Consistency Checks, and Visual Verification

- Action items:
  - Check whether `ref_notes/NotesMD/` should be synced with the
    terminology and flow-bound updates (matching Review 2 practice).
  - Run `latexmk -pdf SCRdynamics_journal.tex` and verify 0 undefined
    references, 0 undefined citations, and clean pagination.
  - Check abstract word count remains under 250 words (ASME limit).
  - Grep `secs/` and `SCRdynamics_journal.tex` to confirm 0 remaining
    matches for `ceiling` and `sub-step`.
  - Visually inspect rendered pages (especially Pages 1--9) to verify
    no multi-line equations break across pages/columns and all edits
    render cleanly.
