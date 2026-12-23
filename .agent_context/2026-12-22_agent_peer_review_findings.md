# Session Context: Agent Peer Review of SCRdynamics_journal.pdf

- Date: Tuesday, December 22, 2026
- Workspace: `/home/scharla/GoogleDrive/scharla/ResearchWork/SCR-OBD/Publications/SCR-dynamics_JDSMC`
- Target Journal: ASME Journal of Dynamic Systems, Measurement, and Control (JDSMC)
- Branch: `main`
- Baseline Commit: `83a8027` (review report committed; manuscript PDF verified at `3603b94`)

## 1. Executive Summary

Completed a full 13-page JDSMC-style peer review of `SCRdynamics_journal.pdf` (built at `3603b94`), rendered and inspected the remaining Pages 7, 8, 12, and 13 alongside `refs.bib` and active `secs/` files, and saved a structured 21-item report and tracking table (`AR-1` through `AR-21`, all Pending) in `reviews/agent_review/review_findings.md` (commit `83a8027`). Overall verdict: Major Revision (strong core modeling and directional cross-sensitivity results, with fixable math, validation, figure, and bibliography issues).

## 2. Scorecard and Tier Overview

| Tier | Item IDs | Focus | Status |
| --- | --- | --- | --- |
| Tier 1 | `AR-1` to `AR-8` | Math, stats, density, Table 1, Sec. 5.1 | Pending (0/8) |
| Tier 2 | `AR-9` to `AR-15` | Novelty vs. `[40]`, specs, $\hat\theta_{\text{NO}_x}$, CV | Pending (0/7) |
| Tier 3 | `AR-16` to `AR-21` | Footer overlap, Figs. 3-14, Nom., `refs.bib` | Pending (0/6) |

## 3. High-Priority Verified Findings

1. `AR-1` (Eq. 36 MLE claim, `secs/3-sysID/1-sat_estimation.tex:29-31`): Claims half-normal noise yields the LP MLE, citing Trump `[35]`. Half-normal gives a quadratic objective ($\sum \varepsilon^2$, QP/CLS); exponential noise gives the $L_1$ LP objective (matching Trump `[35]`).
2. `AR-2` (Eqs. 49 to 51 sign error, `secs/4-practical_considerations/2-cross_sensitivity.tex:52-64`): Since $\eta_\chi = \eta - \varepsilon_\chi$, positive $\varepsilon_\chi$ shifts the bound downward to $\theta_{\text{sat}} - \theta_{\varepsilon_\chi}$; Eqs. (50) and (51) use $+\theta_{\varepsilon_\chi}$ (doubling error instead of canceling). Eq. (49) also drops $u_1/F$ inside $\phi_{\text{sat}}$ and time index $k$.
3. `AR-3` (Eq. 34 depletion trap, `secs/2-modeling/4-parametrization.tex:113-122`): Branch 3 sets $\bar\eta_F(k+1) = 0$ on $\bar\eta_F = 0, G(k) \le 0$, trapping empty-catalyst dosing; should clamp on $\bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} \le 0$.
4. `AR-4` (Eq. 52 index mismatch, `secs/4-practical_considerations/2-cross_sensitivity.tex:68`): Defines $y_{\text{NO}_x}(k) = \bar\eta_F(k) - \bar\eta_F(k-1)$, contradicting `secs/3-sysID/3-unsat_estimation.tex:10` ($\bar\eta_F(k+1) - \bar\eta_F(k)$).
5. `AR-5` (Density claim, `secs/4-practical_considerations/1-model_validity_constraints.tex:41-43`): States $\rho_0 \approx 1.2\,\text{kg/m}^3$ at $250\,{}^\circ\text{C}$ (ambient air value; ideal gas at $250\,{}^\circ\text{C}$ is $\approx 0.67\,\text{kg/m}^3$, so $\tau_0 = 30\,\text{g}$ is conservative).
6. `AR-6` (Table 1 anomaly, `secs/3-sysID/3b-results.tex:90,97`): `cold-FTP low` constant Chebyshev coefficient `[0]` rises from $45.00$ (DG) to $50.63$ (Aged) without explanation.
7. `AR-20` (Nomenclature leftovers, `secs/0-front-back/0-symb_list.tex`): Verified via grep that `b_{urea}` (line 7), `u_{inj}` (line 23), `F_{vol}` (line 29), and `\tau_{urea}` (line 56) appear only in commented-out lines 170 and 187 of `secs/1-intro/0-intro.tex`.
8. `AR-21` (`refs.bib`): `[17]` (`nova2014urea`) misattributes Nova & Tronconi's book to Hsieh & Wang; `[32]` (`press2003numerical`) cites a book review with garbled title text; `[42]` (`hiremath2015development`) is typed `@article` with no journal/school; SAE papers `[1,11,20,21,24,31,41]` lack paper numbers.

## 4. Open Items and Environment Note

- Next execution target: resolve `AR-1` through `AR-21` tracked in `reviews/agent_review/review_findings.md` (starting with Tier 1 `AR-1` to `AR-8`).
- Note: `.agent_context/` now has 6 dated delta files (`2026-11-08` through `2026-12-22`); consolidating context is recommended if starting a fresh phase.
- An empty directory `tmp/review_pdf` hit a transient Google Drive `Input/output error` on `rm` (all PNGs inside were deleted).
