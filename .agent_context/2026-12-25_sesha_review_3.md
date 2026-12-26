# Session Context Delta: Sesha Review 3

Date: 2026-12-25
Workspace: `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
Branch: `main` (`HEAD` at `46b641b`)
Base context: `.agent_context/2026-12-23_consolidated_context.md` (not modified)

---

## Executive Summary

Processed all 14 annotated page captures in `reviews/sesha_review_3/`
(Pages 1--9 annotated, Pages 10--14 clean), created
`reviews/sesha_review_3/tasks.md` with 23 tracked items (`R3-1`--`R3-23`),
applied all manuscript and `ref_notes/NotesMD/` updates interactively,
aligned Assumption $A_3$ with Shrestha et al. (2016), verified a clean
14-page PDF build, and committed the parent repository in three atomic
commits (`86a8a66`, `2e36b43`, `46b641b`).

Recent commits:

```text
46b641b docs(review): add sesha review 3 annotations and task list
2e36b43 docs(notes): sync NotesMD with sesha review 3 updates
86a8a66 fix(manuscript): apply sesha review 3 edits
83e094d Reference Repos.
48f4d07 docs(review): reorder tracking table by completeness ...
```

---

## Decisions and Deltas Over Consolidated Context

| Area | Current State (HEAD `46b641b`) | Previous State |
| --- | --- | --- |
| Review 3 tracker | `reviews/sesha_review_3/tasks.md`, all 23 completed | Did not exist |
| "ceiling" term | 0 matches in `secs/` and `ref_notes/NotesMD/` | 23 matches across 10 files |
| "sub-step" term | Replaced by `sub-time-step` (8x in `2-physical_models.tex`) | `sub-step` / `sub-steps` |
| Cross-Validation | `\subsubsection` (`3.4.4`) under Sec. `3.4` | `\subsection` (`3.5`) |
| `0-sysID.tex:10` | References `\S\ref{sec::sysid_results}` (`§3.4`) | `\S3.4--\S3.5` range |
| Eq. break rule | `\interdisplaylinepenalty=10000` in `ltx_core/ltx_pkgs.tex` | `asmejour.cls` default `0` |
| Flow-bound ex. | $250\,{}^\circ\text{C}$ only: $\rho_0 \approx 0.67\,\text{kg/m}^3$, $\tau_0 \approx 17\,\text{g}$, $F > 17\,\text{g/s}$ | $20\,{}^\circ\text{C}$ ($1.2\,\text{kg/m}^3$, $30\,\text{g}$) |
| Assumption $A_3$ | Single $\text{N}_2$ AMOX, neg. $\text{N}_2\text{O}$/$\nox$, $225$--$350\,{}^\circ\text{C}$ `[29]` | `100% N2, T > 225°C [26]` |
| Sec. 4.1.3 | Cites `shrestha2016selective` (`[29]`) with curve nuance | Uncited `T > 225°C, 100% N2` |
| Sec. 3.4.3 | Cites `charla2024reduced` (`[28]`) on CSTR baseline | Uncited |
| Sec. 2.4.1 | `non-monotone dependence`, $\Gamma$ decr. vs. $k$ incr. | `exhibit an inflection point` |
| Abstract | 217 words; `goodness-of-fit values`, `commercial`, `states` | `training fits`, `production` |

Notes on Abstract scope decisions:
- `R3-2` (delete `induce causality reversal when reduced to low orders,`)
  was applied to the Abstract only; Sec. 1.1 and Sec. 5 retain it.
- `R3-7` (delete `and $39.4\%$--$42.2\%$ on cold-FTP`) was applied to
  the Abstract only; Table 4 and Sec. 5 retain cold-FTP CV results.
- Stray comma after `storage states` in `0-abstract.tex:23` was removed.
- `R3-10` deleted 3 aging sentences in `secs/1-intro/0-intro.tex` while
  keeping `Furthermore, catalyst aging is spatially heterogeneous` `[12]`,
  and added `\cite{daya2018development,daya2020kinetic}` (`[9, 10]`)
  after `as aging progresses`.
- `R3-11` kept both `(Figure~\ref{fig::mdl_validity})` callouts on
  adjacent sentences per Page 3 markup and changed `is` to `has`.

---

## Technical Nuances and Verified Facts

### Shrestha et al. (2016) AMOX Selectivity
Source: `reviews/sesha_review_3/1-s2.0-S0920586115007762-main.pdf`
(`shrestha2016selective`, Catalysis Today 267, pp. 130--144, `[29]`,
pp. 136--137, Figs. 3--4):

- Does NOT support "100% $\text{N}_2$ selectivity for $T > 225\,{}^\circ\text{C}$".
- At GHSV $66\text{ k h}^{-1}$ (Fig. 3(c)), catalysts exhibit close to
  $100\%$ $\text{N}_2$ selectivity AT $225\,{}^\circ\text{C}$. Above
  $225\,{}^\circ\text{C}$, $\text{N}_2$ selectivity dips to a local
  minimum around $250$--$300\,{}^\circ\text{C}$ ($\sim 60$--$65\%$)
  because $\text{N}_2\text{O}$ selectivity peaks near $35$--$40\%$
  (Fig. 3(d)), then recovers above $275\,{}^\circ\text{C}$ for
  higher-loading dual-layer Cu--SSZ-13/Pt/$\text{Al}_2\text{O}_3$.
- For $\nox$ selectivity (Fig. 3(b)), Pt-only starts producing $\nox$
  near $250\,{}^\circ\text{C}$ (reaching $90\%$ at $525\,{}^\circ\text{C}$),
  while higher-loading dual-layer catalysts (`CuZ(1.5)Pt(3)` and
  `CuZ(3)Pt(3)`) stay below roughly $5\%$ $\nox$ selectivity up to
  $350\,{}^\circ\text{C}$.
- Light-off begins around $225\,{}^\circ\text{C}$, so $\nox$ formation
  is also negligible below $225\,{}^\circ\text{C}$ (note: Table 5 Hot-FTP
  starts at $200\,{}^\circ\text{C}$, while user chose
  `(valid between $225$--$350\,{}^\circ\text{C}$)` for $A_3$).

### Multi-Line Equation Breaking (`asmejour.cls` vs. `amsmath`)
- `amsmath.sty:1137` defaults to `\interdisplaylinepenalty\@M` (`10000`).
- `asmejour.cls:527` calls `\allowdisplaybreaks` (defaults to `[4]`,
  setting `\interdisplaylinepenalty` to `0`), allowing Eq. (23)
  `eqn::gamma_proc` to split across Pages 4--5.
- Adding `\interdisplaylinepenalty=10000` in `ltx_core/ltx_pkgs.tex:2`
  restores no-break behavior globally without editing `asmejour.cls`.
  (Verified: Eq. (23) and Eq. (24) stay intact in Page 5, col. 1.)

### Flow-Bound Example (Sec. 4.1.2)
- $V_{scr} \approx 2.5 \times 10^{-2}\,\text{m}^3$,
  $\rho_0 \approx 0.67\,\text{kg/m}^3$ at $250\,{}^\circ\text{C}$,
  $1\,\text{atm}$ (`charla2026board`).
- $\tau_0 = V_{scr} \rho_0 \approx 17\,\text{g}$; at $t_s = 1\,\text{s}$,
  $F > 17\,\text{g/s}$ ($\approx 1.0\,\text{kg/min}$).

---

## Conventions and User Preferences Observed

- When working through review lists, apply edits step-by-step: present
  proposed diffs, ask clarifying questions for any ambiguity, and explain
  options (`A/B/C`) with trade-offs before editing.
- Never use `ceiling` anywhere in manuscript prose, captions, headings,
  or nomenclature (use `saturated model`, `saturated response`, or
  `upper bound` / `upper limit` by context).
- Always use `sub-time-step` / `sub-time-steps` instead of `sub-step`.
- Replace `inflection point` with `non-monotone dependence on
  temperature` when describing $k(T)\Gamma(T)$.
- Sync `ref_notes/NotesMD/` alongside LaTeX edits when requested.
- Parent commits follow Conventional Commits with no `Co-Authored-By:`
  trailer and no unrequested pushes.

---

## Build Verification Baseline (`HEAD` `46b641b`)

Note: this build used the uncommitted `ltx_core/ltx_pkgs.tex` edit
(`\interdisplaylinepenalty=10000`) described in Open Items.

```bash
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
bibtex SCRdynamics_journal
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
pdflatex -interaction=nonstopmode SCRdynamics_journal.tex
```

Verified outcome (also visually inspected Pages 1--14, and re-checked
Pages 3 and 9 after the final $A_3$ edit):
- `SCRdynamics_journal.pdf`: 14 pages
- Abstract word count: 217 words (< 250 ASME limit)
- LaTeX errors / undefined refs / undefined cites / undefined control
  sequences / rerun warnings / overfull hbox / overfull vbox: all `0`
- BibTeX warnings: 6 pre-existing empty-field warnings (`nova2014urea`,
  `byers2014half`, `charla2026modelling`, `hiremath2015development`)
- `ceiling` and `sub-step` search in `secs/` and `ref_notes/NotesMD/`:
  `0` matches
- Note: initial `latexmk -pdf` failed because stale
  `SCRdynamics_journal.aux` lacked `\bibdata`/`\bibstyle`; running
  `pdflatex` first regenerated `.aux` cleanly.

---

## Open Items and Gotchas

1. `ltx_core` submodule commit blocked (staged on `jdsmc_compatible`):
   `ltx_core/ltx_pkgs.tex` holds `+\interdisplaylinepenalty=10000`
   (`R3-15`). Committing failed with:
   `mv: cannot stat '.../.git/modules/ltx_core/hooks': No such file or directory`.
   Cause: `~/.gitconfig` sets `core.hookspath=/opt/isi/git/hooks` (the
   parent repo overrides `core.hookspath=/dev/null` in `.git/config`,
   whereas `ltx_core` does not), and `.git/modules/ltx_core/hooks` is
   already renamed to `hooks.bak`. Resolution options: commit inside
   `ltx_core` with `-c core.hooksPath=/dev/null` and update the parent
   submodule pointer, OR move `\interdisplaylinepenalty=10000` into
   `SCRdynamics_journal.tex` and revert `ltx_core/ltx_pkgs.tex`.
2. Push status: commits `86a8a66`, `2e36b43`, and `46b641b` on `main`
   are local only (awaiting explicit push instruction).
3. Pre-existing `tmp/review_pdf` exists from Dec 22; do not delete
   unless requested.
4. `SCRdynamics_journal.pdf` is untracked; `reviews/sesha_review_3/`
   (including Shrestha PDF and 14 PNGs) is tracked in `46b641b`.
