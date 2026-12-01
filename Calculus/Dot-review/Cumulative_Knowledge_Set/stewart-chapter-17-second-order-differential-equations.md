# Chapter 17 — Second-Order Differential Equations

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 1193–1222 / PDF pp. 1225–1254. Add 32 to a chapter page number for its PDF location. **A** records what is available after the section text. **B** records exercise-specific work and the methods or conclusions established there. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §17.1 Second-Order Linear Equations | 1194 / 1226 | 1–35, 1200 / 1232 |
| §17.2 Nonhomogeneous Linear Equations | 1200 / 1232 | 1–28, 1207–1208 / 1239–1240 |
| §17.3 Applications of Second-Order Differential Equations | 1208 / 1240 | 1–18, 1215–1216 / 1247–1248 |
| §17.4 Series Solutions | 1216 / 1248 | 1–12, 1220 / 1252 |

## §17.1 Second-Order Linear Equations

**A.** A second-order linear equation is linear in $y,y',y''$, with coefficients depending on the independent variable. The homogeneous superposition principle allows linear combinations of solutions, and two independent solutions give the general solution under the stated hypotheses (pp. 1194–1196). For constant coefficients with nonzero leading coefficient, solve $ar^2+br+c=0$. Distinct real roots give two exponentials, a repeated root $r$ gives $e^{rx}$ and $xe^{rx}$, and a complex pair $\alpha\pm i\beta$ gives $e^{\alpha x}\cos\beta x$ and $e^{\alpha x}\sin\beta x$ (pp. 1195–1198). Appendix G supplies complex-number background if consulted. Two initial conditions use values at a common input; boundary conditions can be at different inputs and may yield different existence or uniqueness behavior (pp. 1198–1200).

**B.** Exs. 1–13 solve homogeneous equations and 14–16 graph the two basic solutions and combinations. Exs. 17–24 impose initial data. Exs. 25–32 impose boundary data, followed by proof and existence questions. Check the resulting system for the constants.

## §17.2 Nonhomogeneous Linear Equations

**A.** The general solution is a particular solution plus the general solution of the corresponding homogeneous equation (pp. 1200–1202). Undetermined coefficients combines trial functions adapted to polynomial, exponential, sine or cosine forcing, including appropriate products and sums (pp. 1201–1205). If a trial overlaps the complementary solution, multiply by the necessary power of the independent variable to remove overlap. Variation of parameters uses two independent homogeneous solutions after normalizing the leading coefficient and solves for variable coefficients from a two-equation system (pp. 1205–1207). The interval must support the homogeneous basis and the integrals used.

**B.** Exs. 1–10 solve and sometimes impose initial values. Exs. 11–12 ask for graphs, and 13–18 explicitly ask for trials for undetermined coefficients. Later tasks use the required particular-solution method or compare cases. Verify the particular solution by substitution and impose any initial data on the full solution.

## §17.3 Applications of Second-Order Differential Equations

**A.** In the spring model choose a displacement relative to equilibrium and use consistent signs in $my''+cy'+ky=F(t)$ (pp. 1208–1213). Zero damping gives natural oscillation; for positive damping the characteristic discriminant separates overdamped, critically damped and underdamped behavior. A periodic input gives forced motion, and the undamped resonant case requires an adjusted trial. The electric-circuit analogy models charge by $LQ''+RQ'+Q/C=E(t)$ with current $Q'$ (pp. 1213–1215). Use measured units and apply the stated model rather than treating damping or driving as universal across problems.

**B.** Exs. 1–18 use the supplied mechanical or circuit parameters, initial data and sign conventions. Determine equilibrium and forcing before using the characteristic equation. An applied problem can ask for displacement, period, amplitude, current or a qualitative graph. Ex. 18 gives a nonlinear pendulum equation and calls for a small-angle approximation before the linear analysis.

## §17.4 Series Solutions

**A.** Assume a power series about the specified center, differentiate term by term inside its convergence interval, substitute, reindex to like exponents and equate coefficients (pp. 1216–1219). The recurrence determines later coefficients from the free initial ones. Initial values at the center determine those coefficients directly. The examples examine convergence or recognize a known function for particular recurrences. Formal coefficient matching must be accompanied by convergence reasoning where required (pp. 1219–1220).

**B.** Exs. 1–11 specifically use power series, including some first-order cases and initial data. Ex. 12 constructs the power series for the order-zero Bessel function and compares Taylor-polynomial graphs. Check the lowest powers before shifting a sum so that no exceptional coefficient is dropped.

## Review and the end of the main text

- **Concept Check 1–5 and True-False Quiz 1–4, p. 1221 / PDF 1253.** Recall root cases, the distinction between initial and boundary data, particular solutions, applications and coefficient recurrence. Provide reasons or counterexamples.
- **Review Exercises 1–21, pp. 1221–1222 / PDF 1253–1254.** Exs. 1–10 solve equations, 11–14 impose initial conditions, 15–16 ask whether boundary-value solutions exist, and 17–18 require power series. Exs. 19–21 use given circuit, spring and gravitational models. Ex. 21 is split across the two columns of p. 1222 and ends at part (d).

The rendered final page contains the end of Review, and the next page is the Appendixes divider, printed A1 / PDF 1255. The chapter’s last item is Review Exercise 21(d), p. 1222 / PDF 1254.
