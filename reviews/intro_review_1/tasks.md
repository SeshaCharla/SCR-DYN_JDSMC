# Introduction Review Tasks (Review 1)

This task list is compiled from the annotated review pages located in `reviews/intro_review_1/`:
- **Page 1:** `SCRdynamics_journal - page 1.png`
- **Page 2:** `SCRdynamics_journal - page 2.png`
- **Page 3:** `SCRdynamics_journal - page 3.png`

---

## Task Summary Table

| ID | Location / File | Review Page | Description | Status |
|:---|:---|:---:|:---|:---:|
| **T1** | `secs/0-front-back/0-abstract.tex` | Page 1 | Rewrite Abstract: Structure by **What**, **Why**, and **How** (<250 words; previous version retained commented out) | Completed |
| **T2** | `secs/1-intro/0-intro.tex` | Page 2 | Comment out Subsection `1.1.1` heading and introductory CSTR assumption paragraph | Completed |
| **T3** | `secs/1-intro/0-intro.tex` | Page 3 | Comment out Figure 3 (CSTR Schematic) and remove in-text figure callout | Completed |
| **T4** | `secs/1-intro/0-intro.tex` | Page 3 | Comment out CSTR state-space equations (Eqns. 1–4) and saturation discussion; cite Hsieh paper | Completed |
| **T5** | `secs/1-intro/0-intro.tex` | Page 3 | Fix thesis/chapter terminology leftovers (`in this thesis` $\rightarrow$ `in this paper`, `this chapter` $\rightarrow$ `this paper`) | Completed |
| **T6** | `secs/1-intro/0-intro.tex` | Page 3 | Rewrite paper outline/roadmap paragraph to match actual 5 manuscript sections (previous version retained commented out) | Completed |
| **T7** | Root / Build | All | Compile document (`latexmk -pdf`) and verify references, figures, and formatting (clean 12-page PDF, 0 broken refs) | Completed |

---

## Detailed Task Breakdown

### Task 1: Rewrite Abstract following "What", "Why", "How" Flow
- **Review Source:** `SCRdynamics_journal - page 1.png`
- **Reviewer Note:** *"Rewrite / Start with 'What' / then go to 'Why' / and the 'how.'"*
- **Target File:** `secs/0-front-back/0-abstract.tex`
- **Constraints:** Max 250 words (ASME guidelines), no em dashes (`---` or `--` as punctuation).
- **Structure Requirements:**
  1. **What:** State clearly what the manuscript presents (a discrete-time switched nonlinear model and parameter estimation framework for catalytic $\text{NO}_x$ reduction dynamics in diesel engine SCR-ASC systems).
  2. **Why:** Explain the drawbacks of existing CSTR chain models (spatial discretization of plug-flow PDEs induces causality reversal upon single-cell reduction, unobservable internal surface ammonia states, over-parameterization, and severe timescale mismatch with slow production sensors where $t_s > \tau$).
  3. **How & Results:** Detail the direct discrete modeling over residence time $t_s = n\tau$, algebraic elimination of surface coverage $[\text{NH}_3]^{ads}$, flow-scaled switched representation, linear programming for the saturation ceiling, linear regression for unsaturated dynamics, robustness to sensor cross-sensitivity, experimental validation (>50% fit on engine drive cycles), and practical applications (Wald test aging OBD and bilevel optimal dosing control).

---

### Task 2: Remove Subsection 1.1.1 Heading & Paragraph
- **Review Source:** `SCRdynamics_journal - page 2.png`
- **Reviewer Note:** Red cross-out with annotation *"Remove the heading & Paragraph."*
- **Target File:** `secs/1-intro/0-intro.tex` (lines ~120–165)
- **Actions:**
  - Remove `\subsubsection{Continuous Stirred Tank Reactor Model}`.
  - Remove the paragraph: *"The model development is based on specific assumptions... available adsorption sites."* and the commented-out reaction rates table.
  - Bridge the preceding text (CSTR literature review and sampling limitations) directly into the discussion of CSTR causality reversal and uniform mixing.

---

### Task 3: Remove CSTR Schematic Figure
- **Review Source:** `SCRdynamics_journal - page 3.png`
- **Reviewer Note:** Red cross-out over Figure 3 with annotation *"No need of this figure."*
- **Target File:** `secs/1-intro/0-intro.tex`
- **Actions:**
  - Remove `\begin{figure}[!ht] ... \includegraphics[width=0.35\textwidth]{./figs/1-intro/CSTR_original.png} ... \label{fig::cstr_schematic} \end{figure}`.
  - Remove in-text citation `(Figure~\ref{fig::cstr_schematic})` from the uniform mixing discussion.
  - Verify that subsequent figure numbers update automatically (validity region becomes Figure 3).

---

### Task 4: Remove CSTR State-Space Equations and Saturation Derivation
- **Review Source:** `SCRdynamics_journal - page 3.png`
- **Reviewer Note:** Red strike-through across equations with annotation *"No need for these to make the point"*.
- **Target File:** `secs/1-intro/0-intro.tex` (lines ~183–220)
- **Actions:**
  - Remove adsorption site saturation description and switching function mention in Section 1.
  - Remove CSTR concentration mass balances:
    - $\dot{[\text{NO}_x]}^{out}$ equation (`eqn::cstr_nox`)
    - $\dot{[\text{NH}_3]}^{out}$ equation (`eqn::cstr_nh3`)
    - $\dot{[\text{NH}_3]}^{ads}$ equation (`eqn::cstr_ads`)
  - Remove urea injection differential equation:
    - $\dot{[\text{NH}_3]}^{in}$ equation (`eqn::cstr_urea_inj`)
  - Remove the post-equation discussion on linearization and lumped parameters.
  - Smoothly connect the causality reversal argument to the continuous-time residence time sampling requirement:
    $$f_s \ge \frac{n}{\tau} \implies t_s \le \frac{\tau}{n}, \qquad n \ge 2$$
    ensuring no dangling references or broken transitions.

---

### Task 5: Eliminate Thesis & Chapter Terminology Leftovers
- **Review Source:** `SCRdynamics_journal - page 3.png` (contextual audit)
- **Target File:** `secs/1-intro/0-intro.tex`
- **Actions:**
  - Replace *"developed in this thesis"* with *"developed in this paper"* (line ~174).
  - Replace *"Therefore, this chapter proposes..."* with *"Therefore, this paper proposes..."* (line ~243).

---

### Task 6: Rewrite Manuscript Organization / Roadmap Paragraph
- **Review Source:** `SCRdynamics_journal - page 3.png`
- **Reviewer Note:** Red diagonal line across the final paragraph of Section 1 with annotation *"Rewrite this based on the content of the paper."*
- **Target File:** `secs/1-intro/0-intro.tex` (lines ~258–263)
- **Actions:** Replace the outdated paragraph with a clean, accurate section-by-section roadmap matching the 5-section manuscript structure:
  - **Section 2:** Mathematical modelling from discrete molar conservation over residence times, algebraic elimination of $[\text{NH}_3]^{ads}$, and Chebyshev polynomial parametrization.
  - **Section 3:** Switched system identification (linear programming for saturation ceiling $\theta_{\sat}$, linear regression for unsaturated dynamics $\theta_{\nox}$, and test-cell cross-validation).
  - **Section 4:** Practical considerations (operating temperature windows, mass flow lower bound $F > 30\text{ g/s}$, and $\text{NO}_x$ sensor ammonia cross-sensitivity $\varepsilon_\chi \ge 0$).
  - **Section 5:** Conclusion and model applications (catalyst aging diagnostics via Wald hypothesis testing, and closed-loop urea dosing optimization).

---

### Task 7: Build Verification & Sanity Checks
- **Actions:**
  - Compile manuscript via `latexmk -pdf SCRdynamics_journal.tex`.
  - Check for zero undefined references, zero undefined citations, and no equation margin overflows.
  - Confirm word count of abstract is under 250 words.
  - Verify formatting adheres strictly to `agents/AGENTS.md` (no em/en dashes as prose punctuation, parallel verb forms).
