# Chapter 3 — Applications of Differentiation

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 203–292 / PDF pp. 235–324. Throughout the chapter, add 32 to the printed page number to obtain the one-based PDF page number.

**A — After the section text** is the baseline for attempting its exercises. Chapter 1 limits and continuity and Chapter 2 differentiation methods remain available where their hypotheses hold. **B — After the relevant work** records new conclusions, prompt-specific methods, and dependencies. A result requested by a proof problem is the target during that problem. Technical instructions and given models apply to their marked exercise, part, or group. Personal exercise and Project completion is unverified.

## Location index

| Section | Text and examples, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §3.1 Maximum and Minimum Values | 204–210 / 236–242, Examples 1–10 | Exercises 1–72, 211–213 / 243–245. *The Calculus of Rainbows*, 213–214 / 245–246 |
| §3.2 The Mean Value Theorem | 215–219 / 247–251, Examples 1–5 | Exercises 1–36, 219–220 / 251–252 |
| §3.3 How Derivatives Affect the Shape of a Graph | 221–227 / 253–259, Examples 1–7 | Exercises 1–77, 227–231 / 259–263 |
| §3.4 Limits at Infinity; Horizontal Asymptotes | 231–241 / 263–273, Examples 1–13 | Exercises 1–74, 241–244 / 273–276 |
| §3.5 Summary of Curve Sketching | 244–249 / 276–281, Examples 1–4 | Exercises 1–60, 250–251 / 282–283 |
| §3.6 Graphing with Calculus and Calculators | 251–256 / 283–288, Examples 1–5 | Exercises 1–28, 257–258 / 289–290 |
| §3.7 Optimization Problems | 258–264 / 290–296, Examples 1–6 | Exercises 1–80, 264–270 / 296–302. *The Shape of a Can*, 270–271 / 302–303. *Planes and Birds: Minimizing Energy*, 271–272 / 303–304 |
| §3.8 Newton’s Method | 272–275 / 304–307, Examples 1–3 | Exercises 1–40, 276–278 / 308–310 |
| §3.9 Antiderivatives | 278–282 / 310–314, Examples 1–7 | Exercises 1–73, 282–284 / 314–316 |
| Chapter 3 Review and Problems Plus | Concept Check 1–11 and True-False Quiz 1–19, 285 / 317 | Review Exercises 1–68, 286–288 / 318–320. Problems Plus example and Problems 1–24, 289–292 / 321–324 |

## §3.1 Maximum and Minimum Values

### A — After the section text

- **Definitions 1–2, pp. 204–205.** Absolute extrema compare the function value with every value in its domain. Local extrema compare it with nearby values in the domain. Examples 1–4 distinguish an extreme value from the input at which it occurs and show how domain restrictions affect attainment.
- **Extreme Value Theorem, p. 206.** Continuity on a closed, bounded interval guarantees both absolute extrema. The pictures illustrate failures when hypotheses are dropped. The guarantee concerns existence.
- **Fermat’s Theorem, pp. 207–208.** If a local extremum occurs at a point with a derivative, the derivative is zero. The text proves the local maximum case with opposite signs of the one-sided difference quotients. Examples 5–6 show a zero derivative at a non-extremum and an extremum where the derivative fails to exist. A critical number lies in the domain and has zero or nonexistent derivative. Example 7 locates both kinds.
- **Closed Interval Method, pp. 209–210, Examples 8–10.** For a continuous function on the specified closed interval, compare actual function values at interior critical numbers and both endpoints. If a physical model is specified only during a time window, use that window for the comparison.

### B — After the relevant work

- **Exs. 1–28, p. 211.** Interpret or construct graphs and find extrema under the given domains. **Exs. 29–42, pp. 211–212** specifically ask for critical numbers. **Exs. 43–62, p. 212** vary between counting critical numbers, comparing absolute extrema, and graph-based checks. When the interval excludes an endpoint, assess approach and attainment separately.
- **Exs. 63–72, pp. 212–213.** Apply extrema to supplied models and prove special claims. Ex. 70 relates a local minimum of a function to a local maximum after sign reversal. Ex. 71 supplies the remaining minimum-case proof task for Fermat’s Theorem. Ex. 72 explores critical numbers and extrema for cubics.
- **Applied Project — *The Calculus of Rainbows*, pp. 213–214.** The prompt gives Snell’s Law, the ray path, and the deviation for the primary bow. It then uses a minimum-deviation calculation, wavelength-dependent refractive indices, and a second reflected path for the secondary bow. The secondary deviation and reversal of colors are Project conclusions. The ray diagrams and their angle labels belong to the Project.

## §3.2 The Mean Value Theorem

### A — After the section text

- **Rolle’s Theorem, pp. 215–216.** A function continuous on $[a,b]$, differentiable on $(a,b)$, with $f(a)=f(b)$ has $f'(c)=0$ for some interior $c$. The proof uses the Extreme Value Theorem and Fermat’s Theorem. Example 2 uses the Intermediate Value Theorem to establish a root and Rolle’s Theorem to rule out additional roots.
- **Mean Value Theorem, pp. 216–218.** Under the same continuity and differentiability hypotheses, some interior derivative equals $[f(b)-f(a)]/(b-a)$. The proof subtracts the secant line to get equal endpoints and applies Rolle’s Theorem. Examples 3–5 illustrate a particular $c$, the average-to-instantaneous velocity interpretation, and a bound on change from a derivative bound.
- **Theorem 5 and Corollary 7, pp. 218–219.** A zero derivative on an interval implies constancy there. Equal derivatives on an interval imply a constant difference. The printed main-text Note on p. 219 explains the need for an interval using a domain with separated components.

### B — After the relevant work

- **Exs. 1–18, pp. 219–220.** Verify or challenge each theorem hypothesis, find qualifying $c$ values, and build graphical counterexamples. Exs. 9–10 isolate failures of differentiability or continuity for Rolle’s Theorem.
- **Exs. 19–36, p. 220.** Separate root existence from uniqueness, transfer derivative bounds to function bounds, and apply the theorems to comparisons and motion. Ex. 28 asks for the two-function extension now associated with the Cauchy Mean Value Theorem. Ex. 36 defines a fixed point for its prompt. General l’Hospital’s Rule appears in §6.8, p. 491 / PDF 523. Problem 20 from Chapter 2 Problems Plus provides only its particular quotient-limit result.

## §3.3 How Derivatives Affect the Shape of a Graph

### A — After the section text

- **Increasing/Decreasing Test, pp. 221–222.** A positive or negative derivative throughout an interval gives increasing or decreasing behavior there by the Mean Value Theorem. Split the domain into intervals that respect critical numbers and excluded points. Examples 1–2 use sign charts.
- **First Derivative Test, pp. 222–224, Examples 2–3.** At a critical number of a continuous function, a sign change from positive to negative gives a local maximum, and negative to positive gives a local minimum. The ordinary same-sign case yields neither. The sign facts concern intervals on each side.
- **Concavity and inflection, pp. 223–226, Examples 4–6.** Concavity concerns the trend of tangent slopes. A positive second derivative throughout an interval implies concave up, and a negative one implies concave down. At an inflection point the function is continuous and changes concavity. A zero or undefined second derivative identifies possible candidates and calls for a check of both sides.
- **Second Derivative Test, pp. 225–227, Examples 6–7.** Under the stated continuity hypothesis for $f''$ near $c$, if $f'(c)=0$, then $f''(c)>0$ gives a local minimum and $f''(c)<0$ gives a local maximum. The Note on p. 226 addresses zero or nonexistent second derivatives. Use first-derivative signs when the second-derivative test gives no classification. The worked sketch applies these checks around points with vertical tangents.

### B — After the relevant work

- **Exs. 1–19, pp. 227–228.** Distinguish graphs of $f$ and $f'$ and extract sign or concavity data. Compare the different roles of $f'(c)$ and $f''(c)$. **Exs. 20–32, pp. 228–229** construct graphs from the stated conditions or reason from given graphs.
- **Exs. 33–52, p. 229.** Combine sign tables, extrema, and inflection checks. Follow each group’s graphing or test instruction. **Exs. 53–63, p. 230** interpret rates and curvature or fit parameters from geometric conditions.
- **Exs. 64–77, pp. 230–231.** Exs. 64–66 supply twice-differentiable hypotheses for operations on concave functions. Exs. 71–74 distinguish sufficient sign evidence from conditions on $f''$ at a point. Ex. 77 explores critical points with arbitrarily frequent derivative sign changes. Its conditions extend beyond the three standard patterns of the First Derivative Test.

## §3.4 Limits at Infinity; Horizontal Asymptotes

### A — After the section text

- **Definitions 1–3, pp. 231–233.** $x\to+\infty$ and $x\to-\infty$ are distinct input directions. If either end has a finite limit $L$, $y=L$ is a horizontal asymptote. Example 1 distinguishes these limits from infinite outputs near a finite input and compares both ends.
- **Power decay and algebra, pp. 234–238, Examples 2–11.** Normalize rational expressions by a dominant power, use limit laws where hypotheses hold, and use conjugates for radical cancellation. In particular, $\sqrt{x^2}=|x|$, so the direction matters. Use boundedness and squeezing for oscillatory factors. Infinite limits describe unbounded behavior. Polynomial leading terms give end behavior.
- **Precise definitions, pp. 239–241, Definitions 5–7 and Examples 12–13.** For a finite limit at $+\infty$, seek a threshold after which every output is within $\varepsilon$ of the target. At $-\infty$ use a left-tail threshold. For an infinite output, use a requested output bound instead of an error tolerance. Use the appropriate sign and tail direction.

### B — After the relevant work

- **Exs. 1–34, pp. 241–242.** Interpret end behavior and compute limits. Exs. 7–8 ask readers to cite the limit laws or results used on each step. **Exs. 35–60, pp. 242–243** extend that work to vertical and horizontal asymptotes and reconstruct possible graphs.
- **Exs. 61–74, pp. 243–244.** Ex. 61 uses the Squeeze Theorem. The late exercises practice explicit thresholds and proofs. Ex. 73 asks readers to connect tails at infinity to one-sided limits at zero by reciprocal substitution and then cites Ex. 61. Ex. 74 asks for the precise definition appropriate to its specified input and output signs.

## §3.5 Summary of Curve Sketching

### A — After the section text

- **Guidelines, pp. 244–245.** Determine domain, intercepts, useful symmetry, asymptotes, intervals of increase or decrease, extrema, concavity, and inflection points. Assemble these into a coherent sketch. Applicable checks depend on the curve and its domain.
- **Examples 1–4, pp. 246–249.** Combine the checklist with limit and derivative calculations. For a slant asymptote $y=mx+b$, check that $f(x)-(mx+b)$ tends to zero at the relevant end. Polynomial division can identify the candidate when the resulting remainder term tends to zero. Figures 1–2 on p. 244 illustrate how a tighter viewing window reveals extrema of a cubic.

### B — After the relevant work

- **Exs. 1–40, p. 250** ask for sketches by the guidelines, and **Exs. 41–44** apply graphing questions to given models. **Exs. 45–48, pp. 250–251** ask for a slant asymptote equation and explicitly omit sketching. **Exs. 49–54, p. 251** use the guidelines and explicitly find the slant asymptote in guideline D. **Exs. 55–60** examine later synthesis cases, including asymptotic behavior and dependencies between neighboring exercises.

## §3.6 Graphing with Calculus and Calculators

### A — After the section text

- **Examples 1–3, pp. 251–254.** Use derivative graphs to estimate critical points and changes in concavity, then check these against algebra, limits, domain, and actual function values. A coarse window or sampling grid can hide extrema or display features near a discontinuity misleadingly.
- **Examples 4–5, pp. 254–256.** Use multiple viewing windows to resolve closely spaced behavior and compare related curves. In parameter families, use a graph to propose transition values and the formula or derivative to justify them. A graph gives evidence at its chosen resolution.

### B — After the relevant work

- **Exs. 1–28, pp. 257–258.** The exercise heading carries the graphing-device mark. Exs. 1–10 request graph and derivative work to reveal important behavior, with exact intervals requested in 9–10. Exs. 11–12 start with a hand sketch using intercepts and asymptotes and specify omitting derivative use at that stage. Exs. 13–18 are CAS-marked. Ex. 19 revisits Example 4. Exs. 20–28 explore parameter families, including both graphical discovery and requested verification.

## §3.7 Optimization Problems

### A — After the section text

- **Strategy, p. 258.** Identify the objective and constraint, choose variables, reduce to one variable, and determine the feasible domain before finding and comparing candidates. Include feasible endpoints and consider limiting behavior when endpoints are excluded or the domain is unbounded.
- **Examples 1–5, pp. 258–263.** Fencing and cylinder problems reduce a length or surface objective by a constraint. For the closest point, minimize squared distance because the square root is increasing on nonnegative inputs. In the crossing-time example, different travel speeds produce separate terms. Justify global optimality with the domain and signs or comparisons.
- **Business and economics, pp. 263–264, Example 6.** Profit is revenue minus cost, with marginal quantities as derivatives of the corresponding functions. A critical point of profit can give equality of marginal revenue and marginal cost where differentiable. The model and extrema tests decide whether that candidate maximizes profit.

### B — After the relevant work

- **Exs. 1–34, pp. 264–265.** Build and solve objective functions for number and geometry constraints. **Exs. 35–58, pp. 266–267** add more varied constraints and formulas. **Exs. 59–63, p. 267** use marginal cost, revenue, or profit as directed. **Exs. 64–80, pp. 267–270** extend to model design and parameters. Ex. 80 uses a graphing device and compares the midpoint behavior as a parameter changes.
- **Applied Project — *The Shape of a Can*, pp. 270–271.** Begin with the area-only cylinder in Example 2, then incorporate metal discarded by square or hexagonal packing and a separate joining cost. The shape conclusions depend on which cost model is used. Problem 4 is graphing-marked, and Problem 5 compares the model to observed cans.
- **Applied Project — *Planes and Birds: Minimizing Energy*, pp. 271–272.** Compare minimizing power with minimizing energy per unit distance, then use the supplied flapping and gliding models to compute cycle averages and optimize the flapping fraction. Keep speed positive and honor the feasible interval for the fraction. The separate objective functions and empirical assumptions belong to the Project.

## §3.8 Newton’s Method

### A — After the section text

- **Construction and Formula 2, pp. 272–274.** Starting with $x_1$, use the tangent line at $x_n$ and take its intersection with the horizontal axis. The resulting iteration is $x_{n+1}=x_n-f(x_n)/f'(x_n)$, provided the derivative is defined and nonzero. Rewrite a root problem as $f(x)=0$ first.
- **Examples 1–3, pp. 274–275.** Use a specified start or a graph-informed start and report the requested precision. The geometric examples illustrate possible trouble when choosing the start. An iteration can hit a zero derivative, cycle, diverge, or approach a different root. An output displayed to six digits is a numerical approximation.

### B — After the relevant work

- **Exs. 1–16, p. 276.** Predict tangent iterates, compute with prescribed starts, and combine a root existence argument with iteration when requested. **Exs. 17–26** seek all solutions under the prompts’ accuracy and graphing instructions. Examine the relevant domain for roots before using the iteration.
- **Exs. 27–32, p. 277.** Derive special algorithms for square roots and reciprocals and investigate failure and convergence behavior. **Exs. 33–40, pp. 277–278** use numerical roots for extrema, inflections, tangent problems, or supplied models. Ex. 39 returns to the car-loan setup that opens the section.

## §3.9 Antiderivatives

### A — After the section text

- **Definition and Theorem 1, p. 278.** $F$ is an antiderivative of $f$ on an interval $I$ when $F'=f$ there. Every antiderivative on $I$ is $F+C$, by §3.2. If the domain has distinct intervals, constants can be chosen independently on those intervals, as illustrated with a negative power.
- **Table 2 and Examples 1–4, pp. 279–280.** Reverse known derivative rules and use linearity. For $n\ne-1$, $x^{n+1}/(n+1)$ works on applicable real intervals. A $1/x$ antiderivative is developed later with logarithms. Use the initial or boundary values to solve for constants after each needed reversal.
- **Examples 5–7, pp. 281–282.** Construct rough antiderivative graphs using slopes, or recover velocity and position from acceleration under supplied data. Each successive antiderivative introduces a constant.

### B — After the relevant work

- **Exs. 1–44, pp. 282–283.** Compute general antiderivatives and recover one function from specified derivative and value conditions. For a tangent-line condition, extract the relevant value or slope at the tangency point.
- **Exs. 45–52, p. 283.** Read or construct antiderivative graphs. The known base value anchors the vertical placement when specified. **Exs. 53–73, pp. 283–284** apply recovery of position or other quantities, including constant-acceleration relations and piecewise motion. The notation and definite accumulation method arrive in Chapter 4.

## Chapter 3 Review and Problems Plus

| Component | Pages | What is available and what is asked |
|---|---|---|
| Concept Check 1–11 and True-False Quiz 1–19 | 285 / 317 | Recall definitions, hypotheses, graph tests, limits, Newton iteration, and interval-specific antiderivative families. The quiz calls for explanations or counterexamples. Concept Check answers are indexed to the back endpapers. |
| Review Exercises 1–37 | 286–287 / 318–319 | Extrema, end behavior, curve sketches, theorem applications, and derivative synthesis. Exs. 17–28 invoke §3.5 guidelines. Exs. 29–32 call for graphs revealing the important features. |
| Review Exercises 38–68 | 287–288 / 319–320 | Optimization, Newton approximation, antiderivatives, motion, and mixed model applications. Ex. 44 varies Ex. 43. Ex. 66 supplies a projectile model within its multi-part task. |
| Problems Plus worked example | 289 / 321 | Reduce a multivariable inequality to minimizing a single-variable factor on positive inputs. Compare it with a square-based proof. The **Look Back** margin note explicitly calls out analogy and formulating an inequality as an extrema problem. |
| Problems Plus 1–13 | 290 / 322 | Synthesize inequalities, implicit extrema and inflections, derivative-sign sketches, tangent geometry, and parameter conditions. |
| Problems Plus 14–20 | 291 / 323 | Combine geometric constraints, related rates and optimization. Problem 19 supplies a layered travel-time model. Problem 20 combines curve intersections with slope conditions. |
| Problems Plus 21–24 | 292 / 324 | A historical pulley equilibrium model, a minimum-volume pyramid, snowball melting, and an induction problem. Problem 24 explicitly asks for mathematical induction, with Appendix B available as background. |

## Page checks

Page 213 switches from §3.1 Exercises to the Rainbows Project, and p. 214 continues that Project through Problem 4. The text layer of p. 214 includes fragments from an unrelated laboratory page. The visible page contains the Rainbows continuation. Pages 231, 244, 251, 258, 272, and 278 have separate regions for prior work and a new section. Pages 270–272 also carry both optimization Projects across two different joins. Graphing and CAS scopes were checked on the rendered §3.6 exercise heading and p. 257 problem groups. Problems Plus 24 on p. 292 / PDF 324 is the last item. Chapter 4 opens on p. 293 / PDF 325.
