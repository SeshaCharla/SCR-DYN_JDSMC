# Review 2 Tasks and Status Table

This task list and status tracker are compiled from the 13 annotated
review page captures located in `reviews/review_2/SCRdynamics_journal/`:

- Annotated pages: Page 1, Page 3, Page 5, Page 9
- Clean pages (no markings): Pages 2, 4, 6, 7, 8, 10, 11, 12, 13

---

## Status Table

| ID | Page and Section | Task Summary | Status |
| --- | --- | --- | --- |
| R2-1 | Page 1, Title | Append "and Control" to manuscript title | Completed |
| R2-2 | Page 1, Sec. 1 | Replace "Regulation" with "Control" in intro | Completed |
| R2-3 | Page 3, Sec. 2.1 | Change $n$ to $n_\tau$ in $A_5$ and Eq. (2) | Completed |
| R2-4 | Page 9, Sec. 4.1.2 | Change $n$ to $n_\tau$ in bounds text and Eq. (41) | Completed |
| R2-5 | Secs. 1, 2.2, 5, Nom. | Propagate $n_f$ (Eq. 1) and $n_\tau$ (text, Nom.) | Completed |
| R2-6 | Secs. 3 and 4.2.2 | Keep $N$, $N_{\text{sat}}$; adopt $n_\tau$ and $n_f$ | Completed |
| R2-7 | Sec. 1 Fig. 3, Notes | NotesMD synced, PDF verified; Fig. 3 optional | Partial |
| R2-8 | Page 5, Sec. 2.4.2 | Trim Eq. (24) flow-scaling clause and adjust punct. | Completed |

---

## Symbol Definitions and Decided Convention

To fulfill the Review 2 margin note (differentiating the Introduction
CSTR factor from the discrete model residence-time count) without
colliding with dataset sample counts $N$ and $N_{\text{sat}}$ in
Sections 3 and 4, the following notation convention is applied:

| Symbol | Definition | Scope | Status |
| --- | --- | --- | --- |
| $n_f$ | CSTR sampling multiplier ($\ge 2$) | Sec. 1.1 Eq. (1), Nom. | Applied |
| $n_\tau$ | Residence times per sample ($> 1$) | Secs. 2, 4.1.2, 5, Nom. | Applied |
| $N$ | Total dataset sample count | Secs. 3, 4.2.2, Table 2, Nom. | Retained |
| $N_{\text{sat}}$ | Near-saturation sample count | Sec. 3.4.2, Table 2, Nom. | Retained |

---

## Detailed To-Do Breakdown

### R2-1: Append "and Control" to Manuscript Title

- Source: `SCRdynamics_journal - page 1.png` (top-right title block)
- Reviewer markup: Red handwritten text "And Control." appended after
  "Diagnostics"
- Target file: `SCRdynamics_journal.tex` (line 37; also check
  `pdftitle` on line 7)
- Current text:
  `Discrete Nonlinear Modelling and Parameter Estimation for $\nox$ Reduction in Diesel Engine Aftertreatment Systems for Diagnostics`
- Action items:
  - Update title to "...for Diagnostics and Control" (using lowercase
    "and" without a trailing period to match title capitalization).
  - Optionally align `pdftitle` in `\hypersetup` (`line 7`) to match.
  - Note: Abstract and Section 5.1 already cover optimal urea dosing
    control, so no prose scope mismatch is introduced.

### R2-2: Replace "Regulation" with "Control" in Introduction

- Source: `SCRdynamics_journal - page 1.png` (Section 1, Column 2, below
  Figure 1)
- Reviewer markup: Black horizontal strike-through on "Regulation" with
  handwritten "Control" directly above it
- Target file: `secs/1-intro/0-intro.tex` (line 25)
- Current text:
  "Regulation of this catalytic reduction process aims to minimize
  ammonia slip in tailpipe exhaust by two approaches."
- Action items:
  - Replace "Regulation" with "Control".

### R2-3: Change Residence-Time Count $n$ to $n_\tau$ in Assumption $A_5$

- Source: `SCRdynamics_journal - page 3.png` (Section 2.1, Column 2,
  Assumption $A_5$, Eq. (2), and right margin)
- Reviewer markup:
  - Black strike-throughs on all four occurrences of $n$ in $A_5$ and
    Eq. (2), overwritten with $N$.
  - Vertical red margin note with arrow pointing to Eq. (2):
    `to differentiate "n" from introduction ad N` (intent: distinguish
    the residence-time count in Section 2 onward from the CSTR
    sampling-frequency multiplier in Section 1.1 Eq. (1)).
- Target file: `secs/2-modeling/1-reactions.tex` (lines 19 to 23)
- Current text:
  `t_s = n \tau, \qquad n \in \mathbb{Z}^+,\; n > 1`
  and `where $t_s$ is the sensor sampling period, $\tau$ is the residence time, and $n$ is a positive integer.`
- Action items:
  - Replace $n$ with $n_\tau$ across lines 21 and 23 per the decided
    convention (`R2-6`), avoiding collision with dataset sample count
    $N$.

### R2-4: Update $n$ to $n_\tau$ in Section 4.1.2 Flow Rate Bounds

- Source: `SCRdynamics_journal - page 9.png` (Section 4.1.2, Column 1)
- Reviewer markup: Black overwrite of $n \to N$ at two inline locations:
  - `($n = t_s / \tau > 1$)` (`line 30`)
  - `the condition $n > 1$ imposes` (`line 37`)
- Target file:
  `secs/4-practical_considerations/1-model_validity_constraints.tex`
  (lines 30, 37, and 39)
- Action items:
  - Update lines 30 and 37 from $n$ to $n_\tau$.
  - Also update unmarked Eq. (41) on line 39
    (`n = \frac{t_s}{\tau} = \frac{t_s F}{\tau_0} > 1`) to $n_\tau$ for
    consistency with line 37 directly above it.

### R2-5: Propagate $n_f$ and $n_\tau$ Across Unmarked Locations

Propagate the decided notation consistently across all remaining
occurrences in the manuscript and nomenclature:

- `secs/1-intro/0-intro.tex` (3 occurrences, CSTR oversampling factor
  $n \to n_f$):
  - Line 198: `should be $n$ times (at least twice)`
  - Lines 202 to 203 (Eq. 1):
    `f_s \geq \frac{n}{\tau} \implies t_s \leq \frac{\tau}{n}, \qquad n \geq 2`
- `secs/2-modeling/2-physical_models.tex` (10 occurrences,
  residence-time count $n \to n_\tau$):
  - Line 3: `there are $n$ residence times`
  - Line 5: `across these $n$ sub-steps`
  - Line 18: `from $i = 0$ to $n{-}1$`
  - Line 22 (Eq. 9): `\sum_{i=0}^{n-1}`
  - Line 31 (Eq. 10): `\frac{1}{n}\sum_{i=0}^{n-1}`
  - Lines 38 to 39 ($A_7$): `$n\tau(...)` and `$t_s = n\tau$`
  - Line 69 (Sec. 2.2.2): `($i = n{-}1$)`
  - Lines 92 to 93 (Sec. 2.2.3): `over the $n$ residence times` and
    `$n = t_s/\tau$`
  - Line 95 (Eq. 17): `\frac{\mol{\ammonia}^{in}(k)}{nV}`
- `secs/5-conclusion/0-conclusion.tex` (2 occurrences, $n \to n_\tau$):
  - Line 11: `($t_s = n \tau$)`
  - Line 18: `($n > 1$)`
- `secs/0-front-back/0-symb_list.tex` (line 16 + optional sample-count
  entries):
  - Replace line 16 `\entry{$n$}{Number of residence times per sampling period}`
    with entries for $n_f$ (CSTR sampling-frequency multiplier) and
    $n_\tau$ (number of residence times per sampling period) in the
    Small Alphabets section.
  - Optionally add $N$ and $N_{\sat}$ under Capital Alphabets in
    alphabetical order per `agents/AGENTS.md`.

### R2-6: Symbol Collision Resolution (Decided)

- Decision: Adopt $n_\tau$ for residence times per sampling period
  (Sections 2, 4.1.2, 5, Nomenclature) and $n_f$ for the CSTR sampling
  frequency multiplier (Section 1.1 Eq. 1, Nomenclature).
- Conflict resolved: Keeps $N$ (dataset sample count in Sections 3 and
  4.2.2 Eqs. 35, 36, 53, and Table 2) and $N_{\text{sat}}$
  (near-saturation sample count in Table 2) unchanged with zero
  overloading in Section 4 or elsewhere.

### R2-7: Figure 3 Check, NotesMD Sync, and Build Verification

- Figure 3 (`figs/1-intro/mdl_valid.png`, Page 3): Static raster PNG
  legend still reads `Model Sector [n\tau = t_s]` and
  `CSTR Sector [\tau = n t_s]`. Optional follow-up if source plot script
  is regenerated to display `[n_\tau \tau = t_s]` and `[\tau = n_f t_s]`.
- NotesMD synchronization (Completed): Updated
  `ref_notes/NotesMD/derivation.md`, `2-NOx_Dynamic_Model_Derivation.md`,
  `4-PracticalConsiderations.md`, and
  `5-Conclusions_and_Model_Applications.md` to match $n_\tau$.
- Build and visual verification (Completed): Compiled with `pdflatex`,
  `bibtex`, and `latexmk -pdf` into a clean 13-page
  `SCRdynamics_journal.pdf` with 0 undefined citations/references and
  0 overfull hbox warnings; visually inspected rendered Pages 1 to 4 and
  9 to 11. Page 1 footer overlap (`Journal of Dynamic Systems...` /
  `Copyright (c) 2025`) is a pre-existing `asmejour` class artifact.

### R2-8: Trim Flow-Scaling Explanation in Section 2.4.2 (Completed)

- Source: `SCRdynamics_journal - page 5.png` (Section 2.4.2, Column 2,
  below Eq. (29))
- Reviewer markup (red pen):
  - Red strike-through over lines 41 to 43 after `both sides`:
    `"the ratio prefactor reduces to unity, while in the adsorption source term u_1(k) cancels and F(k)\tau(k) = \tau_0 (so no u_1 factor appears in the \theta_\Gamma term below)."`
  - Red dot after `sides:` (period `.` replacing `:`).
  - Short red horizontal dash before `The inlet NH3 concentration...`
    merging that sentence into the preceding paragraph.
  - Red slanted stroke after `(18):` changing `:` to `;`.
- Target file: `secs/2-modeling/4-parametrization.tex` (lines 41 to 49)
- Completed actions:
  - Removed the struck-through clause, replaced `sides:` with `sides.`,
    merged `The inlet...` into the same paragraph, and changed `(18):`
    to `(18);`.
  - Synced `ref_notes/NotesMD/2-NOx_Dynamic_Model_Derivation.md` (keeping
    the full step-by-step derivation in `derivation.md`).
  - Recompiled `SCRdynamics_journal.pdf` and verified Page 5 and Page 6.
