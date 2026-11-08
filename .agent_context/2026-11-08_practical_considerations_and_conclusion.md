# Session Context: Practical Considerations, Conclusion, and Manuscript Refinement

- **Date:** Sunday, November 8, 2026
- **Workspace:** `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
- **Target Journal:** ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- **Branch:** `main`
- **Commits Added:** `84a5d92`, `f961f07`, `2ef7745`, `18fa673`, `bf4e422`, `ea4454c`

---

## 1. Executive Summary

This session completed the restructuring, technical cleanup, and LaTeX porting of Section 4 (Practical Considerations) and Section 5 (Conclusion and Model Applications) for the ASME JDSMC journal article. All corresponding notes in `ref_notes/NotesMD/` were synchronized with the manuscript. Relevant citations across the author's PhD thesis and the preceding JDSMC SatSys paper were analyzed and integrated, bringing the compiled bibliography to 42 citations with zero undefined warnings.

---

## 2. Document Architecture & Section Flow

1. **Section 4: Practical Considerations (`secs/4-practical_considerations/`)**
   - Reduced from previous multi-topic outlines to two focused, mathematically rigorous subsections:
     - **Subsection 4.1 (`1-model_validity_constraints.tex`):** State and Input Constraints for Model Validity.
       - Compact table of operating temperature ranges (RMC: $250\text{ to } 350\,{}^\circ\text{C}$, Hot-FTP/truck: $200\text{ to } 300\,{}^\circ\text{C}$, Cold-FTP low zone: $<200\,{}^\circ\text{C}$).
       - Physical residence time lower bound on flow rate: $F > \tau_0 / t_s = 30\,\text{g/s}$ ($1.8\,\text{kg/min}$) to ensure $n = t_s / \tau > 1$ and avoid division-by-zero singularities.
       - Non-negative reduction condition $\eta(k) \ge 0$ justified by high AMOX nitrogen selectivity above $225\,{}^\circ\text{C}$.
     - **Subsection 4.2 (`2-cross_sensitivity.tex`):** $\nox$ Sensor Cross-Sensitivity.
       - Non-negative directional error: $\varepsilon_\chi = \chi(T) [\text{NH}_3]^{out} \ge 0$.
       - Apparent reduction in raw ($\eta_\chi$) and flow-scaled ($\bar\eta_{F,\chi}$) coordinates.
       - Preservation of saturated upper bounding condition: $\eta_{\sat}(k) \ge \eta(k) \ge \eta_\chi(k)$, retaining linear program feasibility.
       - Directional parameter bias $\hat\theta_{\sat} \approx \theta_{\sat} + \theta_{\varepsilon_\chi}$ in the saturated model versus bidirectional noise amplification in the backward-differenced unsaturated model ($y_{\nox, \chi}$).
       - Included Figure 4.1 (`fig3_cross_aged_hftp.eps`).

2. **Section 5: Conclusion and Model Applications (`secs/5-conclusion/0-conclusion.tex`)**
   - Combined model applications and conclusions into a single unified section without equation clutter.
   - High-level cohesive paragraphs summarizing:
     - Direct discrete measurement modeling from molar conservation over $t_s = n\tau$.
     - Algebraic elimination of the unobservable surface state $[\text{NH}_3]^{ads}$.
     - Nuances of model validity (thermal bounds, flow limits, cross-sensitivity).
     - Experimental validation across RMC, Hot-FTP, and Cold-FTP drive cycles ($>50\%$ fit, outperforming linearized CSTR models).
   - Core Applications:
     - **Catalyst aging diagnostics:** Active site reduction $\Gamma(T)$ depresses saturated ceiling $\eta_{\sat}$ and aging factor $\alpha_{\sat}(T) = \phi_2^T(T)\theta_{\sat}$. Wald test hypothesis testing on $\theta_{\sat}$. Included side-by-side comparison figure (`fig8_aging_factor_ssd.eps` and `fig9_aging_factor_iod.eps`).
     - **Closed-loop urea dosing control:** Formulated as a bilevel optimization problem:
       $$u_2^*(k) = \arg\min_{u_2(k) \ge 0} \left\{ u_2(k) \;\Big|\; -\delta \le G(k+1) \le 0, \quad \bar\eta_F(k+1) = \max_{u_2 \ge 0} \bar\eta_F(k+1) \right\}$$
       where $\delta > 0$ defines the near-saturation operating band, keeping coverage near capacity to maximize $\nox$ reduction while strictly preventing ammonia slip and generating rich data for aging diagnostics.

---

## 3. Notation & Rule Standards Established

- **Saturation Threshold:** Strictly `\epsilon_{\sat}` in LaTeX and `\epsilon_{sat}` in Markdown. Never use `\varepsilon_{sat}` (reserved for error disturbances like `\varepsilon_\chi`).
- **Cross-Sensitivity Subscripts:** Use subscript $\chi$ for sensor-corrupted signals: $\eta_\chi$, $\bar\eta_{F,\chi}$, and $y_{\nox,\chi}$ (replacing older $y$ subscripts).
- **Prose Style:** No em dashes (`---`) or en dashes (`--`) as punctuation in prose (per `agents/AGENTS.md`). Numerical and symbolic ranges (e.g. $250--350^\circ\text{C}$ or $A_1$--$A_9$) are formatted with double hyphens.
- **Math Formatting:** Standalone equations use `$$...$$` with blank lines before and after. No thin spaces `\,` between variables in products. Split wide multi-term equations across lines to respect ASME two-column margins.
- **Nomenclature Management:** All symbols in `secs/0-front-back/0-symb_list.tex` are sorted strictly alphabetically within categories (Brackets/Bullets, Small Latin, Capital Latin, Small Greek, Capital Greek).

---

## 4. Bibliography & Citation Additions

The manuscript now cites 42 unique references (all sourced from the Thesis or the SatSys paper):
- **Author's Works:**
  - `charla2024reduced` (IFAC 2024 reduced order linear modeling)
  - `charla2026board` (Ph.D. dissertation, Purdue University 2026)
  - `charla2026modelling` (ASME JDSMC 2026 SatSys paper, accepted for publication)
- **Kinetics & Mechanistic Background (Group B):** `ciardelli2004scr`, `joo2008study`, `prins2018eley`
- **Aging Mechanisms & OBD Background (Group A):** `kim2007modeling`, `toops2010deactivation`, `jen2009detection`, `daya2018development`, `cheng2007laboratory`, `gieshoff2000improved`, `matsumoto2016model`, `pezzini2009methodology`, `herman2010diagnostic`
- **Numerical & Statistical Foundations:** `press2003numerical`, `trefethen2019approximation`, `byers2014half`, `942636`, `wald1943tests`, `kay1993estimation`, `kay1998detection`
- **Control Applications:** `willems2007closed`, `hiremath2015development`

---

## 5. Build Verification

- **Compiler:** `latexmk -pdf SCRdynamics_journal.tex`
- **Output:** `SCRdynamics_journal.pdf` (13 pages)
- **Status:** Clean compilation, 0 undefined citations, 0 undefined references, 0 equation margin overflows.
