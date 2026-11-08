# Model Applications

> Applications of the SETNARX model developed in sections 2-3.  
> Builds on [2-NOx_Dynamic_Model_Derivation.md](2-NOx_Dynamic_Model_Derivation.md) and [3-System_Identification.md](3-System_Identification.md).  
> Source: Thesis Chapters 4, 5.

---

## 1. Catalyst Mode Detection

The saturated model response $\hat{\eta}_{sat}(k) = \phi_{sat}^T(k)\,\hat{\theta}_{sat}$ depends only on the current operating point ($u_1, F, T$), not on the previous state or urea dosing. This makes it possible to classify the catalyst mode at each time step without simulation.

**Detection rule:** A data point is classified as near-saturated if:

$$
|\hat{\eta}_{sat}(k) - \eta(k)| \le \epsilon_{sat} \implies \text{saturated operation}
$$

with $\epsilon_{sat} = 2.5 \times 10^{-3}$ mol/m$^3$ (chosen from prediction error variance).

**Equivalently,** the parametric guard condition $G(k) = \phi_g^T(k)\,\theta_{NO_x} \le 0$ (Section 4c of the derivation) provides a model-based switching criterion. When $G(k) > 0$, the adsorption dynamics saturate.

**Practical note:** High flow rate creates a virtual ceiling on $\eta$ (reduced residence time limits NOx reduction) that is indistinguishable from catalyst saturation. This is a potential false positive.

---

## 2. Catalyst Aging Detection

### 2a. Physical basis

Catalyst aging reduces the concentration of adsorption sites $\Gamma$. Under saturation ($\sigma = \Gamma$), the NOx reduction is:

$$
\eta_{sat}(k{+}1) = \frac{u_1(k)}{F(k)}\,\tau_0\,k_{scr}(T(k))\,\Gamma(T(k))
$$

Normalizing out the operating-point dependence gives the **aging factor**:

$$
\alpha_{sat}(k) = \frac{F(k)}{u_1(k)}\,\eta_{sat}(k) = \tau_0\,k_{scr}(T)\,\Gamma(T) = \phi_2^T(T)\,\theta_{sat}
$$

$\alpha_{sat}$ is purely a function of temperature and aging. It is consistently and statistically lower for an aged catalyst compared to a degreened catalyst across all test conditions.

![alpha_sat vs temperature](../Thesis/figs/5-sat_detect/1_intro/alpha_sat.png)

### 2b. Wald test

**Hypotheses:**
- $H_0$: $\hat{\theta}_{sat} = \theta_{sat}^{dg}$ (no aging)
- $H_1$: $\hat{\theta}_{sat} \ne \theta_{sat}^{dg}$ (aging present)

**Test statistic:**

$$
T_w = (\hat{\theta}_{sat} - \theta_{sat}^{dg})^T\,I(\hat{\theta}_{sat})\,(\hat{\theta}_{sat} - \theta_{sat}^{dg}) > \beta
$$

where $I(\theta_{sat}) = \frac{1}{\sigma^2}\,\Phi_{sat}^T\,\Phi_{sat}$ is the Fisher information. Under $H_0$, $T_w \sim \chi^2_k$; under $H_1$, $T_w \sim \chi^2_k(\lambda)$ (non-central) with $\lambda = (\theta^{ag} - \theta^{dg})^T\,I(\theta^{ag})\,(\theta^{ag} - \theta^{dg})$.

### 2c. Thresholds

| Context | $\beta$ |
|---------|---------|
| hot-FTP (test cell) | 4.00 |
| RMC (test cell) | 10.00 |
| Truck | 250 |

Thresholds are empirical. Require $N_{sat} \ge 150$ (120 for Truck C) for asymptotic validity.

### 2d. Test-cell results

| Test | $T_w$ (FTIR) | $T_w$ (NOx sensor) | Detection |
|------|-------------|--------------------|-----------| 
| DG RMC (reference) | $\le 6.71$ | $\le 6.71$ | $H_0$ |
| Aged RMC | 47.16 | 17.68 | $H_1$ |
| DG Hot-FTP (reference) | $\le 4.00$ | $\le 4.00$ | $H_0$ |
| Aged Hot-FTP | 4.84 | 11.44 | $H_1$ |

Cross-sensitivity reduces the Wald statistic but the aging trend is preserved.

### 2e. Truck results

| Truck | Detections | False alarms | Missed |
|-------|-----------|-------------|--------|
| B | 9 | 1 | 1 |
| C | 7 | 1 | 1 |
| D | 6 | 2 | 0 |
| A | 4 | 0 | 4 |

Truck A has the smallest mileage gap between aged/degreened (2.8$\times 10^5$ mi), explaining the poor detection rate.

### 2f. Saturated vs. unsaturated detector

The saturated-model detector is preferred because:
- No backward-difference noise amplification (unlike the unsaturated regressor)
- Fewer parameters (3 vs 9), weaker persistence-of-excitation requirement
- Robust to NOx sensor cross-sensitivity (uses only near-saturation data)
- Independent of initial conditions

---

## 3. State Estimation

The thesis **does not** develop a state estimator. Instead, the unobservable surface concentration $\sigma$ is eliminated algebraically via (E), avoiding the need for an observer. Prior work on SCR state estimation (EKF, UKF, NH$_3$ storage observers) is cited in the literature review but not implemented.

**Future direction:** Joint state-parameter estimation, potentially combining the current model with an observer for $\sigma$, is noted as future work.

---

## 4. Control Design

The thesis **does not** develop a urea-dosing controller. Urea dosing ($u_2$) is treated as a measured input throughout.

**Future direction (from thesis conclusion):** Investigate the impact of the model on urea-dosing control, specifically "deliberately maximizing the duration of safely-maintained catalyst saturation while respecting ammonia slip and hardware constraints." An ECU prototype running real-time parameter estimation alongside the existing controller is proposed.

---

*Compiled for the SCR-dynamics JDSMC publication.*
