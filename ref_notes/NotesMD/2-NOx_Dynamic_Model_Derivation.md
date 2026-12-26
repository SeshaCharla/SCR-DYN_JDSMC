# NOx Dynamic Model -- Compact Derivation

> From reactions to the switched nonlinear NOx model (SETNARX).  
> Source: Thesis Chapters 3 & 4. Consistent with `secs/2-modeling/` LaTeX files.

---

## Notation

| Symbol | Meaning |
|--------|---------|
| $[\cdot]$, $[\cdot]^{ads}$ | Volumetric (mol/m³) and surface (mol/m²) concentrations |
| $\{\cdot\}$ | Moles |
| $\Gamma$ | Total surface site concentration (mol/m²) |
| $k_{s2v} = A_{scr}/V$ | Surface-to-volume factor (m⁻¹) |
| $\tau = \tau_0/F$ | Residence time; $\tau_0 = V\rho_0$ |
| $t_s = n_\tau\tau$ | Sampling period ($n_\tau$ residence times per sample) |
| $u_1 = [\text{NO}_x]^{in}$, $x_1 = [\text{NO}_x]^{out}$ | Inlet / outlet NOx |
| $u_2$ | Urea volumetric injection rate ($\text{m}^3/\text{s}$ or $\text{ml/s}$); $F$ = exhaust mass flow; $T$ = temperature |
| $k_{od} = k_{des} + k_{oxi}$ | Combined desorption and oxidation rate constant |

---

## 1. Reactions and rate equations

*(LaTeX: `1-reactions.tex`)*

The SCR-ASC system involves urea decomposition, ammonia adsorption/desorption, selective catalytic reduction of NOx, and ammonia oxidation (AMOX) on both SCR and ASC surfaces. For a tractable model, we retain only three dominant reactions: the standard SCR reaction (fast and slow SCR reactions are omitted, as the exhaust flow rate ensures they do not significantly affect tailpipe concentrations), the AMOX reactions on both SCR and ASC, lumped into a single N$_2$-producing oxidation reaction, neglecting N$_2$O side products and assuming negligible NOx formation (valid between $225$--$350\,{}^\circ\text{C}$) [shrestha2016selective], and NH$_3$ adsorption and desorption on the catalyst surface. The Eley-Rideal mechanism is assumed for the reaction of gaseous NOx with surface-adsorbed NH$_3$.

$$
4\,\text{NH}_3^{ads} + 4\,\text{NO} + \text{O}_2 \xrightarrow{k_{scr}} 4\,\text{N}_2 + 6\,\text{H}_2\text{O}, \qquad
4\,\text{NH}_3^{ads} + 3\,\text{O}_2 \xrightarrow{k_{oxi}} 2\,\text{N}_2 + 6\,\text{H}_2\text{O}, \qquad
\text{NH}_3 + \Theta_{free} \xrightleftharpoons[k_{des}]{k_{ads}} \text{NH}_3^{ads}
$$

The surface NH$_3$ rate follows directly from these three reactions. Adsorption fills sites proportional to free-site concentration $(\Gamma - [\text{NH}_3]^{ads})$, while desorption, SCR, and oxidation each consume adsorbed NH$_3$:

$$
\dot{[\text{NH}_3]}^{ads} = \underbrace{k_{ads}\,[\text{NH}_3]^{in}\,(\Gamma - [\text{NH}_3]^{ads})}_{\text{adsorption}} - \underbrace{(k_{des} + k_{scr}\,[\text{NO}_x]^{in} + k_{oxi})\,[\text{NH}_3]^{ads}}_{\text{desorption + SCR + oxidation}}
$$

The volumetric NOx consumption rate involves only SCR, converted from surface to volumetric via $k_{s2v}$:

$$
\dot{[\text{NO}_x]}^{scr} = -k_{s2v}\,k_{scr}\,[\text{NH}_3]^{ads}\,[\text{NO}_x]^{in}
$$

These two rate equations are coupled through $[\text{NH}_3]^{ads}$. The surface concentration drives NOx reduction but is itself unobservable from tailpipe measurements. Eliminating this hidden state and expressing the NOx dynamics purely in terms of measurable signals is the central objective of the derivation that follows.

---

## 2. Discretization

*(LaTeX: `2-physical_models.tex`)*

The system is modelled as a discrete plug-flow system. Within each sampling period $t_s$, there are $n_\tau$ residence times. At each residence time, a fresh parcel of exhaust gas enters and reacts with the catalyst surface. We now discretize each governing equation by tracking what happens across these $n_\tau$ sub-time-steps.

### 2a. Surface NH$_3$ dynamics

We first derive the unbounded surface dynamics assuming no saturation constraints, then introduce the switching function that enforces the physical bounds $0 \le \sigma \le \Gamma$.

At each sub-time-step (residence time) $i$, molar conservation on the catalyst surface gives:

$$
[\text{NH}_3]^{ads}(k{+}(i{+}1)\tau) = [\text{NH}_3]^{ads}(k{+}i\tau) + \tau\,\dot{[\text{NH}_3]}^{ads}(k{+}i\tau)
$$

where the rate is treated as constant within each residence time. The gaseous inputs ($[\text{NH}_3]^{in}$, $[\text{NO}_x]^{in}$) are held constant (ZOH) across the entire sample, so only the surface concentration changes sub-time-step to sub-time-step. Summing telescopically from $i = 0$ to $n_\tau{-}1$ (all intermediate terms cancel):

$$
[\text{NH}_3]^{ads}(k{+}1) - [\text{NH}_3]^{ads}(k) = \tau \sum_{i=0}^{n_\tau-1} \bigl(\Gamma\,\gamma_{ads}(k) - [\text{NH}_3]^{ads}(k{+}i\tau)\,\gamma_{des}(k)\bigr)
$$

where $\gamma_{ads} = k_{ads}\,[\text{NH}_3]^{in}$ and $\gamma_{des} = k_{ads}\,[\text{NH}_3]^{in} + k_{des} + k_{scr}\,[\text{NO}_x]^{in} + k_{oxi}$.

The sum over the unknown sub-time-step values $[\text{NH}_3]^{ads}(k{+}i\tau)$ defines the **average surface concentration** within the sample:

$$
\sigma(k) \;=\; \frac{1}{n_\tau}\sum_{i=0}^{n_\tau-1}[\text{NH}_3]^{ads}(k + i\tau)
$$

This $\sigma(k)$ is unobservable. We cannot measure the surface concentration at each sub-time-step.

**A7 (ZOH):** $\sigma(k) \approx [\text{NH}_3]^{ads}(k)$, i.e., the surface concentration at the start of the sample dominates the average. Substituting $\sigma(k)$ into the telescopic sum collapses it to $n_\tau\tau(\Gamma\gamma_{ads}(k) - \sigma(k)\gamma_{des}(k))$, which equals the surface rate equation evaluated at $\sigma(k)$ and integrated over $t_s = n_\tau\tau$. Grouping $k_{od} = k_{des} + k_{oxi}$ and letting $u_1(k) = [\text{NO}_x]^{in}(k)$ yields:

$$
\sigma^{ub}(k{+}1) = \sigma(k) + t_s\,k_{ads}\,[\text{NH}_3]^{in}(k)\bigl(\Gamma - \sigma(k)\bigr) - t_s\,k_{od}\,\sigma(k) - t_s\,k_{scr}\,u_1(k)\,\sigma(k) \tag{S}
$$

Equation (S) assumes the catalyst remains unsaturated. In practice, the surface can saturate ($\sigma = \Gamma$) or deplete ($\sigma = 0$). This is enforced by a switching function applied to the unbounded update $\sigma^{ub}$:

$$
g_{sat}(\sigma) = \begin{cases} \sigma & \text{if } 0 \le \sigma \le \Gamma \\ \Gamma & \text{if } \sigma > \Gamma \\ 0 & \text{if } \sigma < 0 \end{cases}, \qquad \sigma(k) = g_{sat}\bigl(\sigma^{ub}(k)\bigr)
$$

### 2b. NOx output

Unlike adsorbed NH$_3$, NOx has no storage on the surface. The outlet concentration at each residence time depends only on the inlet concentration and the surface state during that sub-time-step:

$$
[\text{NO}_x]^{out}(k{+}(i{+}1)\tau) = [\text{NO}_x]^{in}(k{+}i\tau) - \tau\,k_{s2v}\,k_{scr}\,[\text{NH}_3]^{ads}(k{+}i\tau)\,[\text{NO}_x]^{in}(k{+}i\tau)
$$

There is no telescopic accumulation. The measured outlet NOx corresponds to the last residence time ($i = n_\tau{-}1$). Applying ZOH for inlet NOx ($u_1(k)$) and the same surface approximation ($\sigma(k)$):

$$
x_1(k{+}1) = u_1(k)\bigl(1 - \tau(k) k_{s2v} k_{scr}(k) \sigma(k)\bigr) \tag{N}
$$

### 2c. Urea dosing

The injected urea solution (AdBlue, 32.5% aqueous urea) undergoes evaporation, thermal decomposition, and isocyanic acid hydrolysis. These three steps aggregate to:

$$
\text{NH}_2\text{-CO-NH}_2 \;\longrightarrow\; 2\,\text{NH}_3 + \text{CO}_2 + x\,\text{H}_2\text{O}
$$

Since the urea concentration in AdBlue is fixed, the urea decomposition rate $r_u = k_u\,[\text{urea}]$ is constant and independent of exhaust temperature (the injector preheats the solution). From the stoichiometry above, each mole of urea yields two moles of NH$_3$, so the volumetric NH$_3$ production rate is $2\,r_u$. Thus, the total moles of NH$_3$ produced in one sampling period depend only on the injected volume $t_s\,u_2(k)$ over duration $t_s$:

$$
\{\text{NH}_3\}^{in}(k) = \underbrace{2\,r_u}_{\text{NH}_3\text{ rate}} \times \underbrace{t_s\,u_2(k)}_{\text{volume injected}} \times \underbrace{t_s}_{\text{duration}}
$$

This slug approximation neglects injection ramp and delay dynamics; any constant geometric or unit-conversion factor (e.g., logging $u_2$ in mL/s rather than $\text{m}^3/\text{s}$) is absorbed into $\nu_u$ and the identified parameters $\theta_\Gamma, \theta_{\eta_{ads}}$.

These moles are distributed evenly over the $n_\tau$ residence times. Dividing by the chamber volume $V$ and substituting $n_\tau = t_s/\tau$:

$$
[\text{NH}_3]^{in}(k) = \frac{\{\text{NH}_3\}^{in}(k)}{n_\tau V} = \frac{2\,r_u\,t_s\,\tau}{V}\;u_2(k)
$$

Substituting $\tau = V\rho_0/F(k)$ and defining $\nu_u = 2\,r_u\,t_s\,\rho_0$:

$$
[\text{NH}_3]^{in}(k) = \nu_u\,\frac{u_2(k)}{F(k)} \tag{U}
$$

The inlet NH$_3$ concentration is inversely proportional to flow. At lower flow, the same injection rate produces a higher concentration in the chamber. This reciprocal relationship breaks down at zero flow, which is physically meaningful (no exhaust to carry the reactant).

---

## 3. Eliminating the unobservable $\sigma$

*(LaTeX: `3-NOx_IO_model.tex`)*

Equations (S) and (N) form a coupled system, but $\sigma$ cannot be measured. The key idea is to express $\sigma$ in terms of an observable quantity derived from (N).

Define the **NOx reduction per sample**:

$$
\eta(k) = u_1(k{-}1) - x_1(k)
$$

From (N), $x_1(k{+}1) = u_1(k)(1 - \tau(k) k_{s2v} k_{scr}(k) \sigma(k))$, so $\eta(k{+}1) = \tau(k) k_{s2v} k_{scr}(k) u_1(k) \sigma(k)$. Hence, assuming $u_1(k) > 0$, $\tau(k) > 0$, and $k_{scr}(k) > 0$:

$$
\sigma(k) = \frac{\eta(k{+}1)}{\tau(k)\,k_{s2v}\,k_{scr}(k)\,u_1(k)} \tag{E}
$$

Rewrite (S) one step back as:

$$
\sigma^{ub}(k) = \sigma(k{-}1)\,\gamma_{proc}(k{-}1) + \Gamma\,t_s\,k_{ads}(k{-}1)\,[\text{NH}_3]^{in}(k{-}1)
$$

where $\gamma_{proc}(k) = 1 - t_s\bigl(k_{ads}(k)\,[\text{NH}_3]^{in}(k) + k_{scr}(k)\,u_1(k) + k_{od}(k)\bigr)$ collects all terms that act on the current surface state. Substituting (E) for $\sigma(k{-}1)$ and the corresponding unbounded update $\sigma^{ub}(k) = \eta^{ub}(k{+}1)/[\tau(k)\,k_{s2v}\,k_{scr}(k)\,u_1(k)]$ eliminates $\sigma$ entirely:

$$
\eta^{ub}(k{+}1) = \eta(k)\;\frac{\tau(k)}{\tau(k{-}1)}\;\frac{u_1(k)}{u_1(k{-}1)}\;\frac{k_{scr}(k)}{k_{scr}(k{-}1)}\;\gamma_{proc}(k{-}1) \;+\; t_s\,k_{s2v}\,\Gamma\,\tau(k)\,u_1(k)\,[\text{NH}_3]^{in}(k{-}1)\,k_{scr}(k)\,k_{ads}(k{-}1)
$$

**Switching condition without $\sigma$.** From (E), the denominator $\tau\,k_{s2v}\,k_{scr}\,u_1$ is always positive, so $0 \le \sigma \le \Gamma$ maps directly to:

$$
0 \;\le\; \eta(k{+}1) \;\le\; \underbrace{\tau(k)\,k_{s2v}\,k_{scr}(k)\,u_1(k)\,\Gamma}_{\eta_{sat}(k)}
$$

The switched dynamics are:

$$
\eta(k{+}1) = \begin{cases}
\eta^{ub}(k{+}1) & \text{if } 0 \le \eta^{ub}(k{+}1) \le \eta_{sat}(k) \\[4pt]
\eta_{sat}(k) & \text{if } \eta^{ub}(k{+}1) > \eta_{sat}(k) \\[4pt]
0 & \text{if } \eta^{ub}(k{+}1) < 0
\end{cases}
\tag{SW}
$$

The switching is entirely in terms of $\eta$ and the measurable inputs ($u_1, u_2, F, T$), with no dependence on the unobservable $\sigma$.

---

## 4. Parametrization and switched model

*(LaTeX: `4-parametrization.tex`)*

The switched recursion (SW) is exact but contains ratio prefactors and individual rate constants. We now parametrize all three cases ($\eta^{ub}$, $\eta_{sat}$, and $0$) to obtain an identifiable model that is linear in parameters.

**A8:** Rate constants vary polynomially with $T$ over the operating range (Taylor expansion of Arrhenius for sufficiently small perturbations about a reference temperature).

**Chebyshev temperature basis.** For numerical stability, $[T_{min}, T_{max}]$ is mapped to $[-1,1]$ ($T_0 = (T_{max}+T_{min})/2$, $T_r = (T_{max}-T_{min})/2$):

$$
\phi_1(k) = \begin{bmatrix} \tfrac{T-T_0}{T_r} & 1 \end{bmatrix}^T, \qquad
\phi_2(k) = \begin{bmatrix} 2\bigl(\tfrac{T-T_0}{T_r}\bigr)^2-1 & \tfrac{T-T_0}{T_r} & 1 \end{bmatrix}^T
$$

$\phi_1$ for individual rate constants (nearly linear in $T$); $\phi_2$ for products like $k_{scr/ads}\,\Gamma$ (exhibits a non-monotone dependence on temperature, as $\Gamma$ decreases with temperature while the rate constants increase with temperature).

### 4a. Parametrizing $\eta^{ub}$ (unsaturated case)

**A9:** $T(k) \approx T(k{-}1)$ (temperature changes slowly relative to sampling). Implies $k_{scr}(k)/k_{scr}(k{-}1) \approx 1$ and $k_{scr}(k)\,k_{ads}(k{-}1) \approx k_{scr/ads}(k{-}1)$.

**A10:** Density changes are negligible: $\tau(k) = \tau_0/F(k)$, so $\tau(k)/\tau(k{-}1) = F(k{-}1)/F(k)$.

After A9-A10, the ratio prefactor becomes $u_1(k)\,F(k{-}1)/[u_1(k{-}1)\,F(k)]$. Define the **flow-scaled NOx reduction** to absorb it:

$$
\bar{\eta}_F(k) = \frac{F(k{-}1)}{u_1(k{-}1)}\;\eta(k)
$$

Multiplying $\eta^{ub}(k{+}1)$ by $F(k)/u_1(k)$ converts $\eta \to \bar{\eta}_F$ on both sides.

**A11:** Urea model (U) applies: $[\text{NH}_3]^{in}(k) = \nu_u\,u_2(k)/F(k)$.

**A12:** $\Gamma$ is constant over the operating range (changes only with aging).

Expanding $\gamma_{proc}$, substituting A11-A12, and replacing each rate constant with its Chebyshev basis:

$$
\boxed{
\bar{\eta}_F(k{+}1) = \bar{\eta}_F(k)
+ u_{2F}(k{-}1)\,\phi_2^T(k{-}1)\,\theta_\Gamma
- u_{2F}(k{-}1)\,\bar{\eta}_F(k)\,\phi_1^T(k{-}1)\,\theta_{\eta_{ads}}
- \bar{\eta}_F(k)\,\phi_1^T(k{-}1)\,\theta_{\eta_{od}}
- u_1(k{-}1)\,\bar{\eta}_F(k)\,\phi_1^T(k{-}1)\,\theta_{\eta_{scr}}
}
\tag{D}
$$

where $u_{2F}(k) = u_2(k)/F(k)$, and the parameter vectors are:

| Parameter | Definition | Physical content |
|-----------|-----------|-----------------|
| $\theta_{\eta_{ads}}$ | $t_s\,\nu_u\,\theta_{ads}$ | site-blocking by adsorbed NH$_3$ |
| $\theta_{\eta_{od}}$ | $t_s\,\theta_{od}$ | oxidation + desorption loss |
| $\theta_{\eta_{scr}}$ | $t_s\,\theta_{scr}$ | SCR consumption of adsorbed NH$_3$ |
| $\theta_\Gamma$ | $t_s\,k_{s2v}\,\nu_u\,\Gamma\,\tau_0\,\theta_{scr/ads}$ | adsorption onto free sites ($\propto k_{scr/ads}\,\Gamma$) |

Compactly: $\bar{\eta}_F(k{+}1) = \bar{\eta}_F(k) + \phi_{NO_x}^T(k)\theta_{NO_x}$, where $\theta_{NO_x} = [\theta_{\eta_{ads}}^T \; \theta_{\eta_{od}}^T \; \theta_{\eta_{scr}}^T \; \theta_\Gamma^T]^T \in \mathbb{R}^9$ and, substituting $\bar{\eta}_F(k) = (F(k{-}1)/u_1(k{-}1))\eta(k)$ and $u_{2F}(k{-}1) = u_2(k{-}1)/F(k{-}1)$ to cancel repeated factors of $F(k{-}1)$ and $u_1(k{-}1)$:

$$
\phi_{NO_x}(k) = \begin{bmatrix}
-\dfrac{u_2(k{-}1)\eta(k)}{u_1(k{-}1)}\phi_1(k{-}1) \\[8pt]
-\dfrac{F(k{-}1)\eta(k)}{u_1(k{-}1)}\phi_1(k{-}1) \\[8pt]
-F(k{-}1)\eta(k)\phi_1(k{-}1) \\[6pt]
\dfrac{u_2(k{-}1)}{F(k{-}1)}\phi_2(k{-}1)
\end{bmatrix} \in \mathbb{R}^9
$$

### 4b. Parametrizing $\eta_{sat}$ (saturated model)

When $\sigma = \Gamma$, $\eta_{sat}(k) = \tau(k)\,k_{s2v}\,k_{scr}(k)\,u_1(k)\,\Gamma$. Converting to $\bar{\eta}_F$ space and parametrizing $k_{scr}\,\Gamma$ with $\phi_2$:

$$
\bar{\eta}_{F,sat}(k) = \phi_2^T(k)\,\theta_{sat}, \qquad \theta_{sat} = \Gamma\,\tau_0\,k_{s2v}\,\theta_{scr}
$$

$\theta_{sat}$ is a separate parameter vector (not shared with the unsaturated dynamics).

### 4c. Guard condition

The adsorption-related terms in (D) are $u_{2F}\phi_2^T\theta_\Gamma - u_{2F}\bar{\eta}_F\phi_1^T\theta_{\eta_{ads}}$. Setting the adsorption rate onto free sites non-negative and canceling $u_{2F}(k{-}1)$ rearranges to:

$$
\phi_g^T(k)\theta_{NO_x} \le 0, \qquad
\phi_g(k) = \begin{bmatrix} \bar{\eta}_F(k)\phi_1(k{-}1) \\ \mathbf{0} \\ \mathbf{0} \\ -\phi_2(k{-}1) \end{bmatrix}, \quad
\theta_{NO_x} = \begin{bmatrix} \theta_{\eta_{ads}} \\ \theta_{\eta_{od}} \\ \theta_{\eta_{scr}} \\ \theta_\Gamma \end{bmatrix}
$$

This guard condition is linear in the model parameters and can be evaluated without knowing $\sigma$. Under A9, $\phi_g^T(k)\theta_{NO_x} = t_s\nu_u k_{ads}(k{-}1)(\bar{\eta}_F(k) - \bar{\eta}_{F,sat}(k{-}1))$, so it tests $\bar{\eta}_F(k) \le \bar{\eta}_{F,sat}(k{-}1)$ even at $u_{2F}(k{-}1) = 0$ (a one-step lag relative to (SW), omitting desorption and SCR loss terms from the switching test). The threshold depends on $\bar{\eta}_F(k)$ itself, making the model a Self-Excited Threshold Nonlinear ARX (SETNARX) system.

### 4d. The switched model

Let $G(k) = \phi_g^T(k)\theta_{NO_x}$ and define the unbounded update $\bar{\eta}_F^{ub}(k{+}1) = \bar{\eta}_F(k) + \phi_{NO_x}^T(k)\theta_{NO_x}$. The switched dynamics in $\bar{\eta}_F$ space are:

$$
\boxed{
\bar{\eta}_F(k{+}1) = \begin{cases}
\bar{\eta}_F^{ub}(k{+}1) & G(k) \le 0,\; \bar{\eta}_F^{ub}(k{+}1) > 0 \\[4pt]
\phi_2^T(k)\theta_{sat} & G(k) > 0 \\[4pt]
0 & G(k) \le 0,\; \bar{\eta}_F^{ub}(k{+}1) \le 0
\end{cases}
}
$$

**Tailpipe NOx** (converting back from $\bar{\eta}_F$):

$$
\eta(k{+}1) = \bar{\eta}_F(k{+}1)\;\frac{u_1(k)}{F(k)}, \qquad x_1(k{+}1) = u_1(k) - \eta(k{+}1)
$$

---

*Compiled for the SCR-dynamics JDSMC publication.*
