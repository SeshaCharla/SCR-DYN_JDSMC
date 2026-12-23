# Conclusion and Model Applications

> Summary of contributions, model validity findings, and applications to diagnostics and control.  
> Builds on [2-NOx_Dynamic_Model_Derivation.md](2-NOx_Dynamic_Model_Derivation.md), [3-System_Identification.md](3-System_Identification.md), and [4-PracticalConsiderations.md](4-PracticalConsiderations.md).  
> Source: Thesis Chapters 4, 5, 6.

---

This paper developed a discrete-time switched nonlinear model for catalytic NOx reduction in diesel engine SCR-ASC aftertreatment systems. The primary focus centered on formulating a physically consistent modeling approach, establishing the nuances of model validity under real-world constraints, and demonstrating validity through experimental validation.

Conventional aftertreatment models rely on continuous-time CSTR chains that suffer from causality reversal upon single-cell reduction, non-unique parameter estimates from multiexponential forms, and severe time-scale mismatch with slow production sensors. The proposed framework resolves these issues by modeling the discrete measurement process directly over intra-sample residence times ($t_s = n_\tau \tau$). Tracking the inter-sample NOx reduction eliminates the unmeasured surface ammonia state, yielding an identifiable linear-in-parameters switched model in flow-scaled reduction space governed by an observable guard condition.

Practical implementation requires respecting the operating boundaries of the model. Arrhenius reaction kinetics are approximated using Chebyshev polynomials within bounded temperature windows. A lower mass flow rate bound $F > \tau_0 / t_s$ guarantees that each sample spans at least one residence time ($n_\tau > 1$) while avoiding low-flow division singularities. Furthermore, although tailpipe ammonia slip introduces a non-negative directional error into commercial NOx sensor measurements, the saturated upper bounding ceiling remains unconditionally valid. This preserves linear programming feasibility for estimating the saturation ceiling and enables mode detection without requiring ammonia feedback.

Experimental validation across diverse test-cell drive cycles (RMC, Hot-FTP, and Cold-FTP) demonstrated that the switched model accurately tracks transient and saturated NOx reduction for both degreened and hydrothermally aged catalysts. Training goodness-of-fit metrics consistently exceeded $50\%$ ($52.9\%$--$71.9\%$), substantially outperforming conventional linearized single-cell CSTR models whose fits remained below $30\%$, while cross-validation achieved $50.2\%$--$67.1\%$ on RMC and hot-FTP and $39.4\%$--$42.2\%$ on cold-FTP.

---

## Model Applications

The resulting discrete model structure directly enables two core practical applications:

1. Catalyst aging diagnostics:
   Hydrothermal aging reduces active surface site capacity $\Gamma(T)$, which directly depresses the saturated reduction ceiling and the normalized aging factor $\alpha_{sat}(T)$:

$$
\alpha_{sat}(k) = \frac{F(k)}{u_1(k)} \eta_{sat}(k) = \tau_0 k_{scr}(T(k))\Gamma(T(k)) = \phi_2^T(T(k)) \theta_{sat}
$$

   Because $\alpha_{sat}$ is consistently lower for aged catalysts across all operating temperatures, posing detection as a statistical hypothesis test (Wald test) on the estimated parameter vector $\theta_{sat}$:

$$
T_w = (\hat{\theta}_{sat} - \theta_{sat}^{dg})^T I(\hat{\theta}_{sat}) (\hat{\theta}_{sat} - \theta_{sat}^{dg}) > \beta
$$

   Because the LP envelope lies on a one-sided support boundary, standard asymptotic regularity holds only approximately; detailed Wald-test derivations, empirical threshold calibration, and test-cell/truck validation results ($T_w$, $P_D$, $P_{FA}$) without tailpipe ammonia instrumentation are reported in [charla2026board, charla2026modelling]. The aging factor profiles evaluated with reference FTIR measurements (`fig8_aging_factor_ssd.eps`) and commercial NOx sensors (`fig9_aging_factor_iod.eps`) confirm consistent separation between degreened and aged catalysts across temperature.

2. Closed-loop urea dosing control:
   The discrete switched model structure and its observable guard condition:

$$
G(k) = \phi_g^T(k) \theta_{NO_x} \le 0
$$

   provide an instantaneous measure of distance to catalyst saturation. A closed-loop dosing policy can exploit this boundary to formulate a bilevel optimization problem that minimizes urea consumption while maximizing NOx reduction:

$$
u_2^*(k) = \arg\min_{u_2(k) \ge 0} \left\{ u_2(k) \;\Big|\; -\delta \le G(k+2) \le 0, \quad \bar{\eta}_F(k+2) = \max_{\tilde{u}_2(k) \ge 0,\, G(k+2) \le 0} \bar{\eta}_F(k+2) \right\}
$$

   where $\delta > 0$ defines a narrow near-saturation operating band, $\tilde{u}_2(k)$ is the inner decision variable, and the two-step horizon reflects the input delay from $u_2(k)$ to $\bar{\eta}_F(k+2)$ in Eq. (30) (evaluating $G(k+2)$ with a held or predicted $T(k+1)$). Maintaining catalyst storage within this boundary ($-\delta \le G \le 0$) maximizes NOx reduction efficiency during aggressive transients while strictly preventing tailpipe ammonia slip. This allows for more aggressive dosing strategies while maintaining safety margins, and simultaneously generates richer near-saturation operating data for aging diagnostics by keeping the catalyst closer to capacity for extended durations.
