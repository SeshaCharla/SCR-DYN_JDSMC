# Complete Mathematical Derivation: Discrete Switched NOx Reduction Model

Source manuscript: `SCRdynamics_journal.tex` (`secs/2-modeling/` and `secs/3-sysID/1-sat_estimation.tex`). This document expands every algebraic step between the published equations (Eqs. (2) to (36)), verifies dimensional consistency, and records all notational or indexing discrepancies found against the manuscript.

## 1. Problem Setup

### Variables and Units

Note on volume symbols: the Nomenclature (`0-symb_list.tex`) defines $V$ as the SCR-ASC system chamber volume (used in Eqs. (17) and (18)) and $V_{scr}$ as the SCR catalyst chamber volume (used in Eq. (40)).

| Symbol | Meaning | Units |
| --- | --- | --- |
| $t_s$ | Sensor sampling period | $\text{s}$ |
| $\tau$ | Exhaust residence time | $\text{s}$ |
| $n_\tau$ | Residence times per sample | dimensionless |
| $V, V_{scr}$ | System / SCR chamber volume | $\text{m}^3$ |
| $A_{scr}$ | Catalytic surface area | $\text{m}^2$ |
| $k_{s2v}$ | Surface-to-volume ratio | $\text{m}^{-1}$ |
| $\rho_0$ | Reference exhaust density | $\text{kg/m}^3$ |
| $\tau_0$ | Chamber gas mass $V\rho_0$ | $\text{kg}$ |
| $F(k)$ | Exhaust mass flow rate | $\text{kg/s}$ |
| $T(k)$ | Exhaust / catalyst temperature | $\text{K}$ or ${}^\circ\text{C}$ |
| $u_1(k)$ | Inlet NOx $[\text{NO}_x]^{in}(k)$ | $\text{mol/m}^3$ |
| $x_1(k)$ | Outlet NOx $[\text{NO}_x]^{out}(k)$ | $\text{mol/m}^3$ |
| $u_2(k)$ | Urea volumetric injection rate | $\text{m}^3/\text{s}$ |
| $u_{2F}(k)$ | Flow-scaled urea rate $u_2/F$ | $\text{m}^3/\text{kg}$ |
| $[\text{NH}_3]^{in}$ | Inlet NH3 concentration | $\text{mol/m}^3$ |
| $[\text{NH}_3]^{ads}$ | Adsorbed NH3 coverage | $\text{mol/m}^2$ |
| $\sigma(k)$ | Sample-average NH3 coverage | $\text{mol/m}^2$ |
| $\Gamma$ | Total surface site density | $\text{mol/m}^2$ |
| $k_{ads}, k_{scr}$ | Adsorption / SCR rate constants | $\text{m}^3/(\text{mol}\cdot\text{s})$ |
| $k_{des}, k_{oxi}$ | Desorption / AMOX constants | $\text{s}^{-1}$ |
| $k_{od}$ | Combined $k_{des} + k_{oxi}$ | $\text{s}^{-1}$ |
| $r_u$ | Urea decomposition rate | $\text{mol}/(\text{m}^3\cdot\text{s})$ |
| $\nu_u$ | Urea constant $2 r_u t_s \rho_0$ | $\text{mol}\cdot\text{kg}/\text{m}^6$ |
| $\eta(k)$ | Inter-sample NOx reduction | $\text{mol/m}^3$ |
| $\bar\eta_F(k)$ | Flow-scaled NOx reduction | $\text{kg/s}$ |

### Modeling Assumptions

- $A_1$: All exhaust NOx is NO, since commercial NOx sensors cannot distinguish NO from $\text{NO}_2$.
- $A_2$: Three dominant reactions are retained: standard SCR, ammonia oxidation (AMOX), and ammonia adsorption/desorption. Fast and slow SCR reactions are omitted because exhaust flow rates keep their contribution to tailpipe concentrations negligible.
- $A_3$: AMOX on SCR and ASC surfaces is lumped into a single reaction with 100% $\text{N}_2$ selectivity (valid for $T > 225\,{}^\circ\text{C}$).
- $A_4$: Standard SCR follows the Eley-Rideal mechanism (gaseous NOx reacts with surface-adsorbed $\text{NH}_3$).
- $A_5$: The sensor sampling period is an integer multiple of the residence time:

$$t_s = n_\tau\tau, \qquad n_\tau \in \mathbb{Z}^+, \; n_\tau > 1$$

- $A_6$: The SCR-ASC chamber is modeled as a discrete plug-flow reactor; reaction rates over each residence time are governed by inlet gas-phase concentrations.
- $A_7$: Zero-order hold (ZOH) for the sample-averaged surface concentration: $\sigma(k) \approx [\text{NH}_3]^{ads}(k)$.
- $A_8$: Rate constants vary polynomially with temperature over a bounded interval $[T_{min}, T_{max}]$, justified by Taylor expansion of Arrhenius kinetics $k = A\exp(-E/RT)$ for sufficiently small perturbations about a reference temperature.
- $A_9$: Temperature varies slowly relative to the sampling period, so $T(k) \approx T(k-1)$, $k_{scr}(k)/k_{scr}(k-1) \approx 1$, and $k_{scr}(k) k_{ads}(k-1) \approx k_{scr/ads}(k-1)$.
- $A_{10}$: Exhaust density variations with temperature are negligible ($\rho \approx \rho_0$), so $\tau(k) = \tau_0/F(k)$ with $\tau_0 = V\rho_0$ and $\tau(k)/\tau(k-1) = F(k-1)/F(k)$.
- Unnumbered assumption in Sec. 2.4.2 (note: manuscript labels $A_1$ to $A_{10}$ in Sec. 2, while Sec. 4.1 mentions $A_1$ to $A_9$): total surface site concentration $\Gamma$ is constant over a drive cycle's operating window and changes only slowly with catalyst aging.

## 2. Governing Equations

Retaining the three dominant reactions under $A_1$ to $A_4$ (manuscript Eqs. (3) to (5)):

$$
\begin{aligned}
4\text{NH}_3^{ads} + 4\text{NO} + \text{O}_2 &\xrightarrow{k_{scr}} 4\text{N}_2 + 6\text{H}_2\text{O} \\
4\text{NH}_3^{ads} + 3\text{O}_2 &\xrightarrow{k_{oxi}} 2\text{N}_2 + 6\text{H}_2\text{O} \\
\text{NH}_3 + \Theta_{free} &\xrightleftharpoons[k_{des}]{k_{ads}} \text{NH}_3^{ads}
\end{aligned}
$$

Applying mass-action kinetics and Eley-Rideal adsorption site balance with free-site concentration $\Gamma - [\text{NH}_3]^{ads}$ yields the surface NH3 rate equation (manuscript Eq. (6)):

$$
\dot{[\text{NH}_3]}^{ads} = k_{ads} [\text{NH}_3]^{in} (\Gamma - [\text{NH}_3]^{ads}) - (k_{des} + k_{scr} [\text{NO}_x]^{in} + k_{oxi}) [\text{NH}_3]^{ads}
$$

Converting surface SCR consumption rate $r_{scr} = k_{scr}[\text{NH}_3]^{ads}[\text{NO}_x]^{in}$ ($\text{mol}/(\text{m}^2\cdot\text{s})$) to volumetric concentration change via $k_{s2v} = A_{scr}/V$ ($\text{m}^{-1}$) yields the volumetric NOx consumption rate (manuscript Eq. (7)):

$$
\dot{[\text{NO}_x]}^{scr} = -k_{s2v} k_{scr} [\text{NH}_3]^{ads} [\text{NO}_x]^{in}
$$

## 3. Step-by-Step Derivation

### 3.1 Discrete Surface NH3 Dynamics (Manuscript Eqs. (8) to (13))

Under $A_5$ and $A_6$, each sampling period $t_s$ comprises $n_\tau$ sequential residence-time sub-steps indexed by $i = 0, 1, \ldots, n_\tau-1$. Throughout this derivation, the shorthand argument $k+i\tau$ denotes physical time $k t_s + i\tau$, so $k+n_\tau\tau = (k+1)t_s \equiv k+1$. Over sub-step $i$, integrating Eq. (6) with the surface rate treated as constant gives manuscript Eq. (8):

$$
[\text{NH}_3]^{ads}(k+(i+1)\tau) - [\text{NH}_3]^{ads}(k+i\tau) = \tau \dot{[\text{NH}_3]}^{ads}(k+i\tau)
$$

Holding gaseous inputs $[\text{NH}_3]^{in}(k)$ and $[\text{NO}_x]^{in}(k)$ constant across all $n_\tau$ sub-steps of sample $k$ (ZOH) and defining $\gamma_{ads}(k) = k_{ads} [\text{NH}_3]^{in}(k)$ and $\gamma_{des}(k) = k_{ads} [\text{NH}_3]^{in}(k) + k_{des} + k_{scr} [\text{NO}_x]^{in}(k) + k_{oxi}$, Eq. (6) at sub-step $k+i\tau$ becomes:

$$
\dot{[\text{NH}_3]}^{ads}(k+i\tau) = \Gamma \gamma_{ads}(k) - [\text{NH}_3]^{ads}(k+i\tau) \gamma_{des}(k)
$$

Summing Eq. (8) telescopically from $i = 0$ to $n_\tau-1$ cancels all intermediate sub-step terms and yields manuscript Eq. (9):

$$
\begin{aligned}
[\text{NH}_3]^{ads}(k+1) - [\text{NH}_3]^{ads}(k) &= \sum_{i=0}^{n_\tau-1} \left([\text{NH}_3]^{ads}(k+(i+1)\tau) - [\text{NH}_3]^{ads}(k+i\tau)\right) \\
&= \tau \sum_{i=0}^{n_\tau-1} \left(\Gamma \gamma_{ads}(k) - [\text{NH}_3]^{ads}(k+i\tau) \gamma_{des}(k)\right)
\end{aligned}
$$

Factoring out terms independent of $i$ and substituting the sample-averaged surface concentration $\sigma(k)$ (manuscript Eq. (10)):

$$
\sigma(k) = \frac{1}{n_\tau}\sum_{i=0}^{n_\tau-1} [\text{NH}_3]^{ads}(k+i\tau)
$$

gives:

$$
\begin{aligned}
[\text{NH}_3]^{ads}(k+1) - [\text{NH}_3]^{ads}(k) &= n_\tau\tau \Gamma \gamma_{ads}(k) - n_\tau\tau \sigma(k) \gamma_{des}(k) \\
&= t_s \Gamma k_{ads} [\text{NH}_3]^{in}(k) - t_s \sigma(k) \left(k_{ads} [\text{NH}_3]^{in}(k) + k_{des} + k_{oxi} + k_{scr} u_1(k)\right)
\end{aligned}
$$

where $n_\tau\tau = t_s$ ($A_5$) and $u_1(k) = [\text{NO}_x]^{in}(k)$. Defining the combined oxidation and desorption rate constant $k_{od} = k_{des} + k_{oxi}$ and applying $A_7$ ($\sigma(k) \approx [\text{NH}_3]^{ads}(k)$ and unbounded update $\sigma^{ub}(k+1) \approx [\text{NH}_3]^{ads}(k+1)$) yields manuscript Eq. (11):

$$
\sigma^{ub}(k+1) = \sigma(k) + t_s k_{ads} [\text{NH}_3]^{in}(k) (\Gamma - \sigma(k)) - t_s k_{od} \sigma(k) - t_s k_{scr} u_1(k) \sigma(k)
$$

Physical surface coverage must satisfy $0 \le \sigma \le \Gamma$, enforced via the saturation switching function $g_{sat}(\sigma)$ (manuscript Eqs. (12) and (13)):

$$
g_{sat}(\sigma) = \begin{cases} \sigma & \text{if } 0 \le \sigma \le \Gamma \\ \Gamma & \text{if } \sigma > \Gamma \\ 0 & \text{if } \sigma < 0 \end{cases}, \qquad \sigma(k) = g_{sat}\left(\sigma^{ub}(k)\right)
$$

### 3.2 Discrete NOx Output and Urea Dosing (Manuscript Eqs. (14) to (18))

Gaseous NOx has no storage on the catalyst surface. Over a single residence time $\tau$, molar conservation for the gas parcel of chamber volume $V$ integrates Eq. (7) with constant rate over $\tau$:

$$
\{\text{NO}_x\}^{out}(k+(i+1)\tau) = \{\text{NO}_x\}^{in}(k+i\tau) + V \int_0^\tau \dot{[\text{NO}_x]}^{scr}(k+i\tau) dt
$$

Dividing through by $V$ (using $\{\text{NO}_x\} = V [\text{NO}_x]$) yields manuscript Eq. (14):

$$
[\text{NO}_x]^{out}(k+(i+1)\tau) = [\text{NO}_x]^{in}(k+i\tau) - \tau(k) k_{s2v} k_{scr}(k) [\text{NH}_3]^{ads}(k+i\tau) [\text{NO}_x]^{in}(k+i\tau)
$$

At the last residence time of sample $k$ ($i = n_\tau-1$, so $k+n_\tau\tau = k+1$), applying ZOH for inlet NOx ($[\text{NO}_x]^{in}(k+(n_\tau-1)\tau) = u_1(k)$) and $A_7$ for surface coverage ($[\text{NH}_3]^{ads}(k+(n_\tau-1)\tau) \approx \sigma(k)$) gives manuscript Eq. (15) (writing time arguments on $\tau(k)$ and $k_{scr}(k)$ explicitly for consistency with Eq. (20)):

$$
x_1(k+1) = u_1(k) \left(1 - \tau(k) k_{s2v} k_{scr}(k) \sigma(k)\right)
$$

For urea dosing, evaporation, thermal decomposition, and isocyanic acid hydrolysis aggregate to $\text{NH}_2\text{-CO-NH}_2 \longrightarrow 2\text{NH}_3 + \text{CO}_2 + x\text{H}_2\text{O}$. Each mole of urea produces 2 moles of $\text{NH}_3$. Because urea concentration in AdBlue is fixed, $r_u = k_u[\text{urea}]$ ($\text{mol}/(\text{m}^3\cdot\text{s})$) is constant. Modeling the total injected slug volume $t_s u_2(k)$ ($\text{m}^3$) as decomposing at constant rate $2 r_u$ over sampling duration $t_s$ ($\text{s}$) yields manuscript Eq. (16):

$$
\{\text{NH}_3\}^{in}(k) = 2 r_u (t_s u_2(k)) t_s = 2 r_u t_s^2 u_2(k)
$$

(Note: if continuous ramp injection over $[0, t_s]$ were integrated directly, a $1/2$ factor would appear; any constant geometric or unit-conversion factor, such as $u_2$ logged in $\text{mL/s}$ rather than $\text{m}^3/\text{s}$, is absorbed into $\nu_u$ and the identified parameters $\theta_\Gamma, \theta_{\eta_{ads}}$.) Distributing these moles evenly across $n_\tau = t_s/\tau$ residence times of volume $V$ cancels one factor of $t_s$ (manuscript Eq. (17)):

$$
[\text{NH}_3]^{in}(k) = \frac{\{\text{NH}_3\}^{in}(k)}{n_\tau V} = \frac{2 r_u t_s^2 u_2(k)}{(t_s/\tau) V} = \frac{2 r_u t_s \tau(k)}{V} u_2(k)
$$

Substituting $\tau(k) = V\rho_0/F(k)$ ($A_{10}$, requiring $F(k) > 0$) cancels $V$ and defines $\nu_u = 2 r_u t_s \rho_0$ (manuscript Eq. (18)):

$$
[\text{NH}_3]^{in}(k) = 2 r_u t_s \frac{V\rho_0}{V F(k)} u_2(k) = \nu_u \frac{u_2(k)}{F(k)}
$$

### 3.3 Eliminating the Unobservable State $\sigma$ (Manuscript Eqs. (19) to (26))

Define the inter-sample NOx reduction $\eta(k) = u_1(k-1) - x_1(k)$ (manuscript Eq. (19)). Shifting Eq. (15) gives manuscript Eq. (20):

$$
\eta(k+1) = u_1(k) - x_1(k+1) = \tau(k) k_{s2v} k_{scr}(k) u_1(k) \sigma(k)
$$

Under strict positivity $u_1(k) > 0$, $\tau(k) > 0$ (i.e., $F(k) > 0$), and $k_{scr}(k) > 0$, solving for $\sigma(k)$ gives manuscript Eq. (21):

$$
\sigma(k) = \frac{\eta(k+1)}{\tau(k) k_{s2v} k_{scr}(k) u_1(k)}
$$

Similarly, the unbounded surface update $\sigma^{ub}(k)$ maps to the unbounded reduction update $\eta^{ub}(k+1)$ via the same positive proportionality factor:

$$
\sigma^{ub}(k) = \frac{\eta^{ub}(k+1)}{\tau(k) k_{s2v} k_{scr}(k) u_1(k)}
$$

Evaluating Eq. (11) at index $k-1$ and grouping terms multiplying $\sigma(k-1)$ gives the unbounded surface recursion (manuscript Eqs. (22) and (23)):

$$
\sigma^{ub}(k) = \sigma(k-1) \gamma_{proc}(k-1) + \Gamma t_s k_{ads}(k-1) [\text{NH}_3]^{in}(k-1)
$$

$$
\gamma_{proc}(k) = 1 - t_s \left(k_{ads}(k) [\text{NH}_3]^{in}(k) + k_{scr}(k) u_1(k) + k_{od}(k)\right)
$$

Substituting $\sigma^{ub}(k)$ and $\sigma(k-1)$ from Eq. (21) at times $k$ and $k-1$:

$$
\frac{\eta^{ub}(k+1)}{\tau(k) k_{s2v} k_{scr}(k) u_1(k)} = \frac{\eta(k)}{\tau(k-1) k_{s2v} k_{scr}(k-1) u_1(k-1)} \gamma_{proc}(k-1) + \Gamma t_s k_{ads}(k-1) [\text{NH}_3]^{in}(k-1)
$$

Multiplying both sides by $\tau(k) k_{s2v} k_{scr}(k) u_1(k)$ cancels $k_{s2v}$ in the first term and yields manuscript Eq. (24):

$$
\begin{aligned}
\eta^{ub}(k+1) &= \eta(k) \left[\frac{\tau(k)}{\tau(k-1)}\right] \left[\frac{u_1(k)}{u_1(k-1)}\right] \left[\frac{k_{scr}(k)}{k_{scr}(k-1)}\right] \gamma_{proc}(k-1) \\
&\quad + t_s k_{s2v} \Gamma \tau(k) u_1(k) [\text{NH}_3]^{in}(k-1) k_{scr}(k) k_{ads}(k-1)
\end{aligned}
$$

Because $\tau(k) k_{s2v} k_{scr}(k) u_1(k) > 0$, the physical bound $0 \le \sigma(k) \le \Gamma$ maps directly via Eq. (20) to manuscript Eq. (25):

$$
0 \le \eta(k+1) \le \underbrace{\tau(k) k_{s2v} k_{scr}(k) u_1(k) \Gamma}_{\eta_{sat}(k)}
$$

Applying $g_{sat}$ from Eqs. (12) and (13) gives the switched $\eta$-dynamics (manuscript Eq. (26)):

$$
\eta(k+1) = \begin{cases} \eta^{ub}(k+1) & \text{if } 0 \le \eta^{ub}(k+1) \le \eta_{sat}(k) \\ \eta_{sat}(k) & \text{if } \eta^{ub}(k+1) > \eta_{sat}(k) \\ 0 & \text{if } \eta^{ub}(k+1) < 0 \end{cases}
$$

### 3.4 Temperature Basis and Flow-Scaled Parametrization (Manuscript Eqs. (27) to (34))

Under $A_8$, rate constants are expanded on $[T_{min}, T_{max}]$ mapped to $[-1, 1]$ via $T_0 = (T_{max}+T_{min})/2$ and $T_r = (T_{max}-T_{min})/2$. To maintain dimensional consistency across Eqs. (27) to (36), $\phi_1(k) \in \mathbb{R}^2$ and $\phi_2(k) \in \mathbb{R}^3$ are defined as column vectors:

$$
\phi_1(k) = \begin{bmatrix} \dfrac{T(k)-T_0}{T_r} & 1 \end{bmatrix}^T, \qquad
\phi_2(k) = \begin{bmatrix} 2\left(\dfrac{T(k)-T_0}{T_r}\right)^2 - 1 & \dfrac{T(k)-T_0}{T_r} & 1 \end{bmatrix}^T
$$

(Manuscript Eqs. (27), (28), and (30) use column-vector transposes $\phi_1^T$ and $\phi_2^T$ consistently.)

Now apply $A_9$ ($k_{scr}(k)/k_{scr}(k-1) \approx 1$) and $A_{10}$ ($\tau(k) = \tau_0/F(k)$, so $\tau(k)/\tau(k-1) = F(k-1)/F(k)$) to the unsaturated recursion $\eta(k+1) = \eta^{ub}(k+1)$ in Eq. (24):

$$
\begin{aligned}
\eta(k+1) &= \eta(k) \left[\frac{F(k-1)}{F(k)}\right] \left[\frac{u_1(k)}{u_1(k-1)}\right] \gamma_{proc}(k-1) \\
&\quad + t_s k_{s2v} \Gamma \left[\frac{\tau_0}{F(k)}\right] u_1(k) [\text{NH}_3]^{in}(k-1) k_{scr}(k) k_{ads}(k-1)
\end{aligned}
$$

Define the flow-scaled NOx reduction (manuscript Eq. (29)):

$$
\bar\eta_F(k) = \frac{F(k-1)}{u_1(k-1)}\eta(k) \implies \bar\eta_F(k+1) = \frac{F(k)}{u_1(k)}\eta(k+1)
$$

Multiplying both sides of the simplified Eq. (24) by $F(k)/u_1(k)$ transforms every term explicitly:

Term 1 (left-hand side):

$$
\frac{F(k)}{u_1(k)}\eta(k+1) = \bar\eta_F(k+1)
$$

Term 2 (first right-hand homogeneous process term):

$$
\frac{F(k)}{u_1(k)} \cdot \eta(k) \left[\frac{F(k-1)}{F(k)}\right] \left[\frac{u_1(k)}{u_1(k-1)}\right] \gamma_{proc}(k-1) = \left[\frac{F(k-1)}{u_1(k-1)}\eta(k)\right] \gamma_{proc}(k-1) = \bar\eta_F(k) \gamma_{proc}(k-1)
$$

Term 3 (second right-hand adsorption source term, resolving annotation `#12`):

$$
\frac{F(k)}{u_1(k)} \cdot t_s k_{s2v} \Gamma \left[\frac{\tau_0}{F(k)}\right] u_1(k) [\text{NH}_3]^{in}(k-1) k_{scr}(k) k_{ads}(k-1) = t_s k_{s2v} \Gamma \tau_0 [\text{NH}_3]^{in}(k-1) k_{scr}(k) k_{ads}(k-1)
$$

Here $u_1(k)$ cancels $1/u_1(k)$ and $F(k)$ cancels $\tau(k) = \tau_0/F(k)$ to leave $\tau_0$. That is why no $u_1$ factor appears in the $\theta_\Gamma$ term of Eq. (30).

Physical cross-check via surface potential $Q(k)$: from Eqs. (20) and (29) with $\tau(k) = \tau_0/F(k)$,

$$
\bar\eta_F(k+1) = \frac{F(k)}{u_1(k)}\eta(k+1) = \underbrace{k_{s2v} \tau_0 k_{scr}(k)}_{Q(k)} \sigma(k)
$$

So $\bar\eta_F(k+1)$ is proportional directly to $\sigma(k)$ without $u_1(k)$. In the surface balance Eq. (11), only SCR consumption depends on $u_1$; adsorption onto free sites depends solely on $[\text{NH}_3]^{in}$ ($\propto u_{2F}$) and temperature.

Expanding $\gamma_{proc}(k-1)$ from Eq. (23), substituting $[\text{NH}_3]^{in}(k-1) = \nu_u u_2(k-1)/F(k-1) = \nu_u u_{2F}(k-1)$ (Eq. (18)), using $A_9$ ($k_{scr}(k)k_{ads}(k-1) \approx k_{scr/ads}(k-1)$) and constant $\Gamma$ over temperature, and substituting the Chebyshev bases:

$$
k_{ads} = \phi_1^T \theta_{ads}, \quad k_{od} = \phi_1^T \theta_{od}, \quad k_{scr} = \phi_1^T \theta_{scr}, \quad k_{scr/ads}\Gamma = \phi_2^T \theta_{scr/ads}
$$

yields manuscript Eq. (30) term by term:

$$
\begin{aligned}
\bar\eta_F(k+1) &= \bar\eta_F(k) \left[1 - t_s \left(\nu_u u_{2F}(k-1) \phi_1^T(k-1) \theta_{ads} + \phi_1^T(k-1) \theta_{od} + u_1(k-1) \phi_1^T(k-1) \theta_{scr}\right)\right] \\
&\quad + t_s k_{s2v} \tau_0 \nu_u u_{2F}(k-1) \phi_2^T(k-1) \theta_{scr/ads} \Gamma \\
&= \bar\eta_F(k) + u_{2F}(k-1) \phi_2^T(k-1) \theta_\Gamma - u_{2F}(k-1) \bar\eta_F(k) \phi_1^T(k-1) \theta_{\eta_{ads}} \\
&\quad - \bar\eta_F(k) \phi_1^T(k-1) \theta_{\eta_{od}} - u_1(k-1) \bar\eta_F(k) \phi_1^T(k-1) \theta_{\eta_{scr}}
\end{aligned}
$$

where the four identifiable parameter groups are:

$$
\theta_\Gamma = t_s k_{s2v} \nu_u \Gamma \tau_0 \theta_{scr/ads} \in \mathbb{R}^3, \quad
\theta_{\eta_{ads}} = t_s \nu_u \theta_{ads} \in \mathbb{R}^2, \quad
\theta_{\eta_{od}} = t_s \theta_{od} \in \mathbb{R}^2, \quad
\theta_{\eta_{scr}} = t_s \theta_{scr} \in \mathbb{R}^2
$$

Dimensional check on Eq. (30): every term has units of $\text{kg/s}$, matching $\bar\eta_F(k) = (F(k-1)/u_1(k-1))\eta(k)$ since $t_s k_{ads}[\text{NH}_3]^{in}$, $t_s k_{od}$, and $t_s k_{scr}u_1$ are dimensionless, and $t_s k_{s2v} \tau_0 k_{scr} k_{ads} \Gamma [\text{NH}_3]^{in}$ has units $\text{s}\cdot\text{m}^{-1}\cdot\text{kg}\cdot(\text{m}^3/(\text{mol}\cdot\text{s}))^2\cdot(\text{mol}/\text{m}^2)\cdot(\text{mol}/\text{m}^3) = \text{kg/s}$.

Collecting the four terms into $\phi_{\text{NO}_x}(k) \in \mathbb{R}^9$ and $\theta_{\text{NO}_x} = [\theta_{\eta_{ads}}^T \; \theta_{\eta_{od}}^T \; \theta_{\eta_{scr}}^T \; \theta_\Gamma^T]^T \in \mathbb{R}^9$, and noting $u_1(k-1)\bar\eta_F(k) = F(k-1)\eta(k)$ cancels $u_1(k-1)$ in the third block to avoid noise-amplifying multiplication/division (as noted in Sec. 3.3.1), gives the explicit regressor and compact unsaturated model (manuscript Eq. (31)):

$$
\phi_{\text{NO}_x}(k) = \begin{bmatrix}
-u_{2F}(k-1) \bar\eta_F(k) \phi_1(k-1) \\
-\bar\eta_F(k) \phi_1(k-1) \\
-F(k-1) \eta(k) \phi_1(k-1) \\
u_{2F}(k-1) \phi_2(k-1)
\end{bmatrix} \in \mathbb{R}^9, \qquad
\bar\eta_F(k+1) = \bar\eta_F(k) + \phi_{\text{NO}_x}^T(k) \theta_{\text{NO}_x}
$$

For the saturated ceiling ($\sigma = \Gamma$), multiplying $\eta_{sat}(k)$ in Eq. (25) by $F(k)/u_1(k)$ with $\tau(k) = \tau_0/F(k)$ cancels $u_1(k)$ and $F(k)$:

$$
\bar\eta_{F,sat}(k) = \frac{F(k)}{u_1(k)}\left(\frac{\tau_0}{F(k)} k_{s2v} k_{scr}(k) u_1(k) \Gamma\right) = \tau_0 k_{s2v} k_{scr}(k) \Gamma
$$

Parametrizing the non-monotone product $k_{scr}(k)\Gamma$ with $\phi_2(k)$ gives manuscript Eq. (32):

$$
\bar\eta_{F,sat}(k) = \phi_2^T(k) \theta_{sat}, \qquad \theta_{sat} = \Gamma \tau_0 k_{s2v} \theta_{scr} \in \mathbb{R}^3
$$

For the guard condition, in Eq. (11) the adsorption term onto free sites ($\Gamma - \sigma \ge 0$) corresponds in Eq. (30) to $u_{2F}(k-1)\left(\phi_2^T(k-1)\theta_\Gamma - \bar\eta_F(k)\phi_1^T(k-1)\theta_{\eta_{ads}}\right)$ (note: this is the adsorption rate onto free sites, not net adsorption minus desorption). Evaluating the bracketed difference directly in physical parameters shows why $u_{2F}(k-1)$ drops out cleanly even when $u_{2F}(k-1) = 0$:

$$
\begin{aligned}
G(k) &= \bar\eta_F(k) \phi_1^T(k-1) \theta_{\eta_{ads}} - \phi_2^T(k-1) \theta_\Gamma \\
&= t_s \nu_u k_{ads}(k-1) \left(\bar\eta_F(k) - \tau_0 k_{s2v} k_{scr}(k-1) \Gamma\right) \\
&= t_s \nu_u k_{ads}(k-1) \left(\bar\eta_F(k) - \bar\eta_{F,sat}(k-1)\right)
\end{aligned}
$$

Because $t_s \nu_u k_{ads}(k-1) > 0$, $G(k) \le 0$ holds if and only if $\bar\eta_F(k) \le \bar\eta_{F,sat}(k-1)$ (equivalently $\sigma(k-1) \le \Gamma$). In inner-product form (manuscript Eq. (33)):

$$
G(k) = \underbrace{\begin{bmatrix} \bar\eta_F(k) \phi_1^T(k-1) & \mathbf{0}_{1\times 2} & \mathbf{0}_{1\times 2} & -\phi_2^T(k-1) \end{bmatrix}}_{\phi_g(k)^T \in \mathbb{R}^{1\times 9}} \theta_{\text{NO}_x} \le 0
$$

Note on switching timing and depletion branch: $G(k) > 0$ tests whether $\bar\eta_F(k)$ has reached $\bar\eta_{F,sat}(k-1)$ (a 1-step lag relative to Eq. (26)'s next-step condition $\eta^{ub}(k+1) > \eta_{sat}(k)$). Furthermore, manuscript Eq. (34) writes the third branch as $0$ when $\bar\eta_F(k) = 0$ and $G(k) \le 0$; physically, if $\bar\eta_F(k) = 0$ while urea is dosed ($u_{2F}(k-1) > 0$), Eq. (30) gives $\bar\eta_F(k+1) = u_{2F}(k-1)\phi_2^T(k-1)\theta_\Gamma > 0$ rather than remaining at $0$. Clamping to $0$ only applies when the unbounded update goes negative ($\bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} \le 0$), consistent with Eq. (26).

## 4. Key Result

Physically consistent SETNARX switched model (aligned with Eq. (26)'s non-negative clamping):

$$
\boxed{
\bar\eta_F(k+1) = \begin{cases}
\bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} & \text{if } G(k) \le 0, \; \bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} > 0 \\
\phi_2^T(k)\theta_{sat} & \text{if } G(k) > 0 \\
0 & \text{if } G(k) \le 0, \; \bar\eta_F(k) + \phi_{\text{NO}_x}^T(k)\theta_{\text{NO}_x} \le 0
\end{cases}
}
$$

(Manuscript Eq. (34) replaces the third condition with $\bar\eta_F(k) = 0, \; G(k) \le 0$, which assumes $u_{2F}(k-1) = 0$ when $\bar\eta_F(k) = 0$.) Physical tailpipe NOx is recovered via $\eta(k+1) = (u_1(k)/F(k))\bar\eta_F(k+1)$ and $x_1(k+1) = u_1(k) - \eta(k+1)$.

## 5. Constraint Analysis

Constraint 1 (sampling vs. residence time, $A_5$, Eq. (41)):

$$
n_\tau = \frac{t_s}{\tau} = \frac{t_s F}{\tau_0} > 1 \implies \boxed{F > \frac{\tau_0}{t_s}}
$$

When $F \le \tau_0/t_s$, the sample captures less than one full chamber volume exchange, violating intra-sample plug-flow integration. Near-zero $F$ also creates singularities in $u_{2F} = u_2/F$ and $\bar\eta_F$.

Constraint 2 (non-negative reduction, $A_3$, Eq. (42)):

$$
\eta(k) = u_1(k-1) - x_1(k) \ge 0
$$

Requires negligible NOx generation from AMOX side reactions (100% $\text{N}_2$ selectivity, $T > 225\,{}^\circ\text{C}$).

Constraint 3 (bounded temperature intervals, $A_8$, Table 5): polynomial approximations of Arrhenius kinetics are valid only within the calibrated interval $[T_{min}, T_{max}]$.

Constraint 4 (saturated LP bounding envelope, manuscript Eqs. (35) and (36)): converting Eq. (32) back to $\eta$-space gives $\eta_{sat}(k) = \frac{u_1(k)}{F(k)}\phi_2^T(k)\theta_{sat} = \phi_{sat}^T(k)\theta_{sat}$. From Eq. (25), $\eta_{sat}(k) \ge \eta(k+1)$ for every step $k = 1, \ldots, N-1$. Stacking row-wise into $\Phi_{sat} = [\phi_{sat}(1), \ldots, \phi_{sat}(N-1)]^T \in \mathbb{R}^{(N-1)\times 3}$ and $H = [\eta(2), \ldots, \eta(N)]^T \in \mathbb{R}^{N-1}$ yields the elementwise LP constraint in Eq. (36):

$$
\Phi_{sat}\theta_{sat} \succeq H
$$

(Time-index alignment: manuscript Eq. (35) and downstream comparisons in Eqs. (37), (47), (48), and (50) now match $\eta(k+1)$ / $\eta_\chi(k+1)$.)

Statistical interpretation of Eq. (36) (`AR-1`, Option A): for $\varepsilon_\eta(k) = \phi_{sat}^T(k)\theta_{sat} - \eta(k+1) \ge 0$ with half-normal density $p(\varepsilon_\eta;\sigma) = \frac{\sqrt{2}}{\sigma\sqrt{\pi}}\exp(-\varepsilon_\eta^2/(2\sigma^2))$, maximizing the log-likelihood yields the constrained QP:

$$
\hat\theta_{sat,\text{QP}} = \arg\min_{\theta_{sat}} \|\Phi_{sat}\theta_{sat} - H\|_2^2 \qquad \text{s.t.} \quad \Phi_{sat}\theta_{sat} \succeq H
$$

On $\mathbb{R}^{N-1}$, norm equivalence states $\frac{1}{\sqrt{N-1}}\|\varepsilon_\eta\|_1 \le \|\varepsilon_\eta\|_2 \le \|\varepsilon_\eta\|_1$. Note that norm equivalence preserves topology and convergence, not minimizers (for example, minimizing $\varepsilon_1 + \varepsilon_2$ vs. $\varepsilon_1^2 + \varepsilon_2^2$ over $\varepsilon_1, \varepsilon_2 \ge 0$, $\varepsilon_1 + 2\varepsilon_2 \ge 4$ yields $(0, 2)$ vs. $(0.8, 1.6)$). Replacing $\|\varepsilon_\eta\|_2$ with its upper bound $\|\varepsilon_\eta\|_1 = \mathbf{1}^T(\Phi_{sat}\theta_{sat} - H)$ and dropping the constant $-\mathbf{1}^T H$ yields Eq. (36) as a tractable $\ell_1$ LP relaxation of the half-normal QP MLE [charla2026modelling].

## 6. Numerical Evaluation

| Parameter / Limit | Definition | Manuscript Value |
| --- | --- | --- |
| $V_{scr}$ | SCR chamber volume | $2.5\times 10^{-2}\,\text{m}^3$ |
| $\rho_0$ | Reference exhaust density | $1.2\,\text{kg/m}^3$ |
| $\tau_0 = V_{scr}\rho_0$ | Characteristic gas mass | $30\,\text{g}$ ($0.030\,\text{kg}$) |
| $t_s$ | Sensor sampling period | $1\,\text{s}$ |
| $T$ (RMC) | RMC temperature window | $250$ to $350\,{}^\circ\text{C}$ |
| $T$ (Hot-FTP) | Hot-FTP / Truck window | $200$ to $300\,{}^\circ\text{C}$ |
| $T$ (Cold-FTP) | Lower zone window | $< 200\,{}^\circ\text{C}$ |
| $T_{\text{AMOX}}$ | High N2 selectivity bound | $> 225\,{}^\circ\text{C}$ |

Constraint checks at $t_s = 1\,\text{s}$:

- Flow bound: $F > \tau_0/t_s = 30\,\text{g} \div 1\,\text{s} = 30\,\text{g/s} = 1.8\,\text{kg/min}$. Samples with $F > 30\,\text{g/s}$ pass (✓) and satisfy $n_\tau > 1$; samples with $F \le 30\,\text{g/s}$ fail (✗) and are removed.
- Density note: $1.2\,\text{kg/m}^3$ matches ambient air/exhaust at $\sim 20\,{}^\circ\text{C}$ ($1\text{ atm}$), whereas ideal-gas exhaust density at $250\,{}^\circ\text{C}$ ($523.15\,\text{K}$) and $1\text{ atm}$ is $\rho \approx 0.67\,\text{kg/m}^3$ (which would yield $\tau_0 \approx 17\,\text{g}$ and $F > 17\,\text{g/s}$). Because $\tau_0 = 30\,\text{g}$ is more conservative, any sample passing $F > 30\,\text{g/s}$ also passes the hot-gas bound $F > 17\,\text{g/s}$.
- Selectivity bound: RMC ($250$ to $350\,{}^\circ\text{C}$) passes $T > 225\,{}^\circ\text{C}$ (✓); Hot-FTP ($200$ to $300\,{}^\circ\text{C}$) passes above $225\,{}^\circ\text{C}$ (✓) and approaches the boundary between $200$ and $225\,{}^\circ\text{C}$; Cold-FTP lower zone ($< 200\,{}^\circ\text{C}$) fails $T > 225\,{}^\circ\text{C}$ (✗) and relies on low-temperature kinetics where AMOX is inactive.
