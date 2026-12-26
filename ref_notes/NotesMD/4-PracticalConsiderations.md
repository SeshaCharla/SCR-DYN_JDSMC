# Practical Considerations

> Practical constraints, sensor effects, and preprocessing requirements for implementing the NOx dynamic model.  
> Builds on [2-NOx_Dynamic_Model_Derivation.md](2-NOx_Dynamic_Model_Derivation.md) and [3-System_Identification.md](3-System_Identification.md).  
> Source: Thesis Chapters 2, 3, 4, 5.

---

Two categories of practical considerations affect model validity and estimation performance when the identification and diagnostic algorithms are applied to real-world data:

1. State and input constraints arising from the physical modeling assumptions.
2. Sensor uncertainties, primarily commercial NOx sensor cross-sensitivity to tailpipe ammonia, sensor bias, and sampling rate limitations.

This document formalizes the consequences of these considerations on model validity, establishes the feasibility bounds required for identification, and discusses numerical implementation.

---

## 1. State and Input Constraints for Model Validity

Several assumptions ($A_1$ to $A_{10}$) underpin the discrete SETNARX model to reduce mathematical complexity while preserving identifiability. These assumptions restrict model validity to specific operating regions.

### 1a. Operating temperature range

The polynomial approximations of the exponential Arrhenius rate constants and the surface void concentration $\Gamma(T)$ are valid only within bounded temperature intervals $[T_{min}, T_{max}]$:

- RMC cycles: $250\text{ to } 350^\circ\text{C}$
- Hot-FTP cycles and truck operation: $200\text{ to } 300^\circ\text{C}$
- Cold-FTP cycles (lower zone): temperatures below $200^\circ\text{C}$

Extrapolation beyond the fitted interval leads to severe model mismatch because the true rate constants follow exponential Arrhenius behavior $k(T) = A \exp(-E_a / (R T))$. Furthermore, parameter estimates are specific to the thermal regime and do not generalize across distinct operating profiles.

The temperature basis is partitioned into two zones for saturated parameter estimation. This partitioning is necessary because the saturated reduction rate depends on the product $k_{scr}(T) \Gamma(T)$. As temperature increases, the reaction rate constant $k_{scr}(T)$ increases monotonically, whereas the total ammonia storage capacity $\Gamma(T)$ decreases monotonically. Their product exhibits a non-monotone dependence on temperature that a single quadratic Chebyshev polynomial cannot accommodate across the full operating range.

### 1b. Residence time and flow rate bounds

The discrete model formulation requires the sensor sampling interval $t_s$ to span at least one complete residence time ($n_\tau = t_s / \tau > 1$). If this condition is violated, intra-sample integration of the plug-flow transport equations fails because the state is sampled before a full volume exchange occurs.

Since the residence time is inversely proportional to exhaust mass flow:

$$
\tau = \frac{\tau_0}{F}, \qquad \tau_0 = V_{scr} \rho_0
$$

the condition $n_\tau > 1$ imposes a strict lower bound on the mass flow rate:

$$
n_\tau = \frac{t_s}{\tau} = \frac{t_s F}{\tau_0} > 1 \implies \boxed{F > \frac{\tau_0}{t_s}}
$$

For an SCR-ASC chamber volume $V_{scr} \approx 2.5 \times 10^{-2}\ \text{m}^3$ and an ideal-gas reference exhaust density $\rho_0 \approx 0.67\ \text{kg/m}^3$ at $250^\circ\text{C}$ and $1\ \text{atm}$, the characteristic mass constant is $\tau_0 = V_{scr}\rho_0 \approx 17\ \text{g}$. At a sampling interval of $t_s = 1\ \text{s}$, this condition requires $F > 17\ \text{g/s}$ ($\approx 1.0\ \text{kg/min}$). Samples below this threshold, as well as near-zero flow ($F \le F_{\min}$) or near-zero inlet NOx ($u_1 \le u_{1,\min}$) conditions where $u_{1F} = u_1 / F$, $u_{2F} = u_2 / F$, and $\bar\eta_F$ encounter numerical singularities, must be removed.

At the opposite extreme, exceptionally high flow rates create a hydrodynamic upper limit on NOx conversion efficiency. When exhaust velocity is very high, the shortened residence time limits the contact duration between gaseous NOx and the catalyst surface, capping conversion regardless of available ammonia storage. This operational regime can mimic catalyst saturation and is handled by the switching model structure.

### 1c. Non-negative reduction and reaction selectivity

The formulation assumes non-negative NOx reduction across each sampling step:

$$
\eta(k) = u_1(k-1) - x_1(k) \ge 0
$$

This requires that net NOx production from ammonia oxidation (AMOX) side reactions remains negligible compared to NOx consumption by selective catalytic reduction. On dual-layer Cu-SSZ-13/Pt/$\text{Al}_2\text{O}_3$ catalysts, $\text{N}_2$ selectivity approaches $100\%$ near $225^\circ\text{C}$, dips between $250$ and $300^\circ\text{C}$ primarily due to $\text{N}_2\text{O}$ formation, and recovers above $275^\circ\text{C}$, while NOx selectivity remains low at moderate temperatures (below roughly $5\%$ up to $350^\circ\text{C}$ for higher Cu-SSZ-13 loadings) [shrestha2016selective].

---

## 2. NOx sensor cross-sensitivity to tailpipe ammonia

Commercial NOx sensors are sensitive to ammonia in the gas mixture along with NOx. On the aged hot-FTP test-cell dataset ($t = 560$--$1200\text{ s}$), comparing the true reference tailpipe NOx ($[\text{NO}_x]^{out}$ FTIR, blue), commercial tailpipe NOx sensor reading (orange), and tailpipe ammonia slip ($[\text{NH}_3]^{out}$ FTIR, green) shows that whenever ammonia slip rises appreciably ($t \approx 660$--$950\text{ s}$), the sensor reading exceeds true FTIR NOx (peaking near $0.93\times 10^{-3}\text{ mol/m}^3$ vs. $0.40\times 10^{-3}\text{ mol/m}^3$ at $t \approx 750\text{ s}$ for $[\text{NH}_3]^{out}\approx 0.24\times 10^{-3}\text{ mol/m}^3$). This induces a non-negative directional error in the measured tailpipe NOx concentration $y_1(k)$:

$$
y_1(k) = x_1(k) + \varepsilon_\chi(k)
$$

where the cross-sensitivity disturbance $\varepsilon_\chi(k)$ is modeled as:

$$
\varepsilon_\chi(k) = \chi(T(k)) [\text{NH}_3]^{out}(k) \ge 0
$$

Here $\chi(T) \ge 0$ is a temperature-dependent cross-sensitivity coefficient. The corresponding apparent NOx reduction calculated from sensor measurements is:

$$
\eta_\chi(k) = u_1(k-1) - y_1(k) = \eta(k) - \varepsilon_\chi(k) \le \eta(k)
$$

Because the inlet sensor is placed upstream of the urea dosing unit, the inlet concentration measurement $u_1$ is unaffected by ammonia cross-sensitivity. Consequently, sensor-derived reduction $\eta_\chi(k)$ always underestimates the true physical reduction $\eta(k)$.

In flow-scaled coordinates $\bar{\eta}_F(k) = \frac{F(k-1)}{u_1(k-1)} \eta(k)$, the apparent reduction becomes:

$$
\bar{\eta}_{F,\chi}(k) = \frac{F(k-1)}{u_1(k-1)} \eta_\chi(k) = \bar{\eta}_F(k) - \underbrace{\frac{F(k-1)}{u_1(k-1)} \varepsilon_\chi(k)}_{\varepsilon_{\bar{\eta}_F}(k)} \le \bar{\eta}_F(k)
$$

where $\varepsilon_{\bar{\eta}_F}(k) \ge 0$ is the non-negative directional disturbance in flow-scaled space.

### 2a. Preservation of the saturated bounding condition for segment detection

The directional nature of the cross-sensitivity error preserves the physical upper bound provided by the saturated model response $\eta_{sat}(k)$:

$$
\eta_{sat}(k) \ge \eta(k+1) = \eta_\chi(k+1) + \varepsilon_\chi(k+1) \ge \eta_\chi(k+1)
$$

Because $\eta_{sat}(k) \ge \eta_\chi(k+1)$ holds unconditionally, the linear programming (LP) problem for saturated parameter estimation remains feasible under cross-sensitivity. The constraint envelope continues to enclose all measured data points.

For catalyst mode detection, the near-saturation classification criterion is:

$$
|\hat{\eta}_{sat}(k) - \eta_\chi(k+1)| \le \epsilon_{sat}
$$

The threshold $\epsilon_{sat}$ can be adjusted upward to absorb cross-sensitivity variations along with nominal prediction error variance.

### 2b. Effect on Parameter estimation

Although feasibility is preserved, cross-sensitivity introduces a systematic bias into parameter estimates of the saturated model. Decomposing the disturbance at step $k+1$ into a component spanned by the saturated regressor basis $\phi_{sat}(k) = \frac{u_1(k)}{F(k)}\phi_2(T(k))$ and a residual $\Delta\varepsilon_\chi(k+1)$ (equivalently decomposing $\varepsilon_{\bar{\eta}_F}(k+1)$ onto $\phi_2(T(k))$) yields:

$$
\varepsilon_\chi(k+1) = \phi_{sat}^T(k)\theta_{\varepsilon_\chi} + \Delta\varepsilon_\chi(k+1)
$$

Substituting $\eta_\chi(k+1) = \eta(k+1) - \varepsilon_\chi(k+1)$ into the sensor-data LP objective $J_\chi(\theta) = \sum_{k=1}^{N-1}(\phi_{sat}^T(k)\theta - \eta_\chi(k+1))$ and constraint $\phi_{sat}^T(k)\theta \ge \eta_\chi(k+1)$ gives:

$$
\begin{aligned}
J_\chi(\theta) &= \sum_{k=1}^{N-1} \left(\phi_{sat}^T(k)(\theta + \theta_{\varepsilon_\chi}) - \eta(k+1) + \Delta\varepsilon_\chi(k+1)\right) \\
\text{s.t.} \quad &\phi_{sat}^T(k)(\theta + \theta_{\varepsilon_\chi}) \ge \eta(k+1) - \Delta\varepsilon_\chi(k+1)
\end{aligned}
$$

for $k = 1, \ldots, N-1$. Letting $\tilde{\theta} = \theta + \theta_{\varepsilon_\chi}$ and dropping the constant $\sum_{k=1}^{N-1}\Delta\varepsilon_\chi(k+1)$, the problem reduces to the nominal FTIR LP in $\tilde{\theta}$ when the residual $\Delta\varepsilon_\chi$ is negligible. Thus $\tilde{\theta} \approx \hat{\theta}_{sat}$, and the sensor-based parameter estimate becomes:

$$
\hat{\theta}_{sat,\chi} \approx \hat{\theta}_{sat} - \theta_{\varepsilon_\chi}
$$

Thus, positive ammonia cross-sensitivity ($\varepsilon_\chi \ge 0$) introduces a systematic directional bias that shifts the estimated saturated response downward along the component aligned with $\phi_{sat}(k)$.

For the unsaturated model, the regression output $y_{NO_x}(k)$ contains a first difference of the measured state (matching Eq. (38)):

$$
y_{NO_x}(k) = \bar{\eta}_F(k+1) - \bar{\eta}_F(k)
$$

Under sensor cross-sensitivity, the measured regression output becomes:

$$
y_{NO_x, \chi}(k) = \bar{\eta}_{F,\chi}(k+1) - \bar{\eta}_{F,\chi}(k) = y_{NO_x}(k) - \Delta\varepsilon_{\bar{\eta}_F}(k)
$$

where $\Delta\varepsilon_{\bar{\eta}_F}(k) = \varepsilon_{\bar{\eta}_F}(k+1) - \varepsilon_{\bar{\eta}_F}(k)$. This differencing operation amplifies both high-frequency sensor noise and rapid cross-sensitivity transients, losing the directionality of the error. While repeatable drive cycles in a test cell permit consistent identification, parameter estimates for the unsaturated model exhibit bidirectional uncertainty under transient conditions. Because production vehicles lack tailpipe ammonia sensors, $\varepsilon_\chi$ cannot be measured directly, so this is treated as an unknown bounded disturbance.

---
