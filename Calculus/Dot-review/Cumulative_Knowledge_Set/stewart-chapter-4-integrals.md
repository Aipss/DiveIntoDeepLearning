# Chapter 4 — Integrals

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 293–354 / PDF pp. 325–386. Add 32 to the printed page number for the one-based PDF page number.

**A — After the section text** is what a reader can use at the start of the exercises. **B — After the relevant work** records exercise-specific premises, dependencies, and conclusions that become available after they are established. Use a method requested by a prompt even when another method is already available. Personal completion of exercises and Projects is unverified.

## Location index

| Section | Text and examples, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §4.1 Areas and Distances | 294–303 / 326–335, Examples 1–4 | Exercises 1–32, 303–306 / 335–338 |
| §4.2 The Definite Integral | 306–316 / 338–348, Examples 1–8 | Exercises 1–75, 316–319 / 348–351. *Area Functions*, 319–320 / 351–352 |
| §4.3 The Fundamental Theorem of Calculus | 320–326 / 352–358, Examples 1–8 | Exercises 1–84, 327–330 / 359–362 |
| §4.4 Indefinite Integrals and the Net Change Theorem | 330–336 / 362–368, Examples 1–7 | Exercises 1–74, 336–339 / 368–371. *Newton, Leibniz, and the Invention of Calculus*, 339–340 / 371–372 |
| §4.5 The Substitution Rule | 340–346 / 372–378, Examples 1–9 | Exercises 1–85, 346–347 / 378–379 |
| Chapter 4 Review and Problems Plus | Concept Check 1–9 and True-False Quiz 1–18, 348 / 380 | Review Exercises 1–58, 349–351 / 381–383. Problems Plus example and Problems 1–18, 352–354 / 384–386 |

## §4.1 Areas and Distances

### A — After the section text

- **Rectangle approximations, pp. 294–298, Examples 1–2.** Divide the interval into $n$ equal pieces of width $(b-a)/n$, select a sample point, and add rectangle areas. Left and right endpoints produce lower and upper sums in the increasing example, and their roles reverse for a decreasing function. For nonmonotone data, examine the function on each subinterval before calling a rule a bound.
- **Area definition, pp. 298–300, Definition 2 and Example 3.** For a continuous nonnegative function on $[a,b]$, the limit of the rectangle sums gives the area under the graph. The main definition uses right endpoints and the text explains the more general sample-point interpretation. Sigma notation and finite-sum identities from Appendix E can help evaluate the limit. The section models setting up a limit as a distinct task from evaluating it.
- **Distance, pp. 301–303, Example 4.** If the supplied velocities are nonnegative, multiply each sample velocity by its time width to estimate distance. Signs, unit conversions, and the given sample times matter. The signed-displacement formulation and treatment of negative velocities come in §§4.2 and 4.4.
- **Margin material.** The area discussion points back to *A Preview of Calculus* on p. 294. The comments beside the area-limit exposition connect the method to the book’s earlier limit discussion. Numbered rectangle diagrams and their captions are part of the examples.

### B — After the relevant work

- **Exs. 1–17, pp. 303–304.** Build and sketch rectangle estimates using left, right, or midpoint samples as directed. Exs. 9–10 describe programmable calculation for finite sums. Midpoint sampling is available here as an approximation choice. Its named definite-integral rule appears in §4.2.
- **Exs. 18–20, p. 305.** Estimate totals or distances using graphs and tabulated rates. The times, width conversions, and sampling instructions come from the individual prompt. **Exs. 21–25** explicitly stop at a limit expression or an identifying region. **Ex. 26** separately asks for setup and evaluation with the Appendix E sum-of-cubes formula.
- **Exs. 27–32, pp. 305–306.** Ex. 27 derives the gap between left and right sums for an increasing continuous function and bounds the right-sum area error. Ex. 28 explicitly reuses that bound to choose a subdivision count. Finish Ex. 32 above the §4.2 heading on p. 306.

## §4.2 The Definite Integral

### A — After the section text

- **Definition 2 and Notes, pp. 306–308.** For $a<b$, an integrable function has a common finite limit for its Riemann sums as equal subdivisions refine, independent of sample-point choices. Each term is $f(x_i^*)\Delta x$. Note 4 discusses general partitions as the largest width tends to zero. Treat the integration variable as a dummy variable. A definite integral with fixed bounds is a number.
- **Integrability and right-endpoint computation, pp. 308–311, Theorems 3–4 and Examples 1–3.** A continuous function on a closed bounded interval is integrable. Theorem 3 also covers functions with finitely many jump discontinuities under its stated assumptions. Once integrability is given, the right-endpoint sum suffices to compute the limit. The text refers the proof of the integrability theorem to more advanced courses.
- **Signed area and Midpoint Rule, pp. 310–313, Examples 3–5.** Where the function changes sign, use area above the axis minus area below it. Existing geometric area formulas provide exact integrals in suitable cases. The Midpoint Rule uses $\Delta x\sum f(\bar x_i)$ with each $\bar x_i$ the midpoint of its subinterval. A finite sum is an estimate unless exactness is established for that case.
- **Properties 1–8, pp. 313–316, Examples 6–8.** Reversing integration limits changes the sign, equal limits give zero, and the integral is linear and additive at interval splits. For ordered bounds, comparison and integrand bounds imply corresponding integral bounds. In particular, if $m\le f(x)\le M$ on $[a,b]$, then $m(b-a)\le\int_a^b f(x)\,dx\le M(b-a)$.

### B — After the relevant work

- **Exs. 1–16, pp. 316–317.** Evaluate and estimate sums from formulas, graphs or tables. Exs. 9–12 specify the Midpoint Rule. Exs. 13–16 add computational exploration, including the CAS condition in Ex. 13.
- **Exs. 17–34, p. 317.** Identify a definite integral from a sum and go in the reverse direction. Exs. 21–25 specify the Theorem 4 form of the definition. Exs. 29–30 stop at a limit of sums, whereas Exs. 31–32 proceed to evaluation. Retain the prescribed work even when an antiderivative happens to be recognizable.
- **Exs. 35–66, p. 318.** Evaluate by geometry, additivity and linearity, or compare integrals. Exs. 55–58 ask for inequality proofs without evaluation. Exs. 59–64 explicitly use Property 8. Exs. 65–66 reuse the results in Exs. 27–28 of this section.
- **Exs. 67–75, p. 319.** Ex. 69 proves the constant-multiple property, and Ex. 70 derives an absolute-value integral bound. Exs. 71–72 show failure of integrability. Ex. 75 gives geometric-mean sample points and a telescoping identity as a problem-specific hint.
- **Discovery Project — *Area Functions*, pp. 319–320.** Geometry and §4.2 Ex. 28 build concrete accumulation functions. Problem 2 compares a thin increment to a rectangle and asks what this says about the derivative. Problem 3 compares function, accumulation, and derivative graphs, with graphing marked at 3(a) and an integration-command estimate at 3(c). Problem 4 generalizes the observation to a continuous integrand. The Project supplies the discovery before §4.3 formally states and proves FTC1.

## §4.3 The Fundamental Theorem of Calculus

### A — After the section text

- **FTC1, pp. 320–323, Examples 1–3.** If $f$ is continuous on $[a,b]$, the accumulation function $G(x)=\int_a^x f(t)\,dt$ is continuous on $[a,b]$ and has $G'(x)=f(x)$ on $(a,b)$. In the proof, the increment is the integral over the short interval and its average is squeezed between nearby function values. The exercises return to the negative-increment case.
- **Variable endpoints, pp. 323–324, Examples 3–4.** An integrand can define an accumulation function even when a familiar elementary antiderivative is unavailable. For a differentiable interior endpoint $u(x)$, combine FTC1 and §2.5 to get $f(u(x))u'(x)$. Reversal handles a variable lower endpoint. Both variable endpoints can be handled by splitting at a fixed base point and applying the chain factors with opposite signs.
- **FTC2, pp. 324–326, Examples 5–8.** For continuous $f$ on $[a,b]$ and an antiderivative $F$, $\int_a^b f(x)\,dx=F(b)-F(a)$. Any additive antiderivative constant cancels. Example 8 diagnoses an evaluation that crosses a singularity. Check the integrand's domain on the full interval before using the formula.
- **Page-side cues.** The abbreviations FTC1 and FTC2 appear near their corresponding statements, and the proof discussion cites the Extreme Value Theorem. The worked figures and captions explain the short area increment and stay with their respective examples.

### B — After the relevant work

- **Exs. 1–18, p. 327.** Read accumulation graphs and differentiate integral-defined functions. Exs. 5–6 ask for two routes, and Exs. 7–18 specify FTC1. **Exs. 19–48, pp. 327–328** evaluate integrals and connect exact values with area interpretations and rough graphical estimates where requested.
- **Exs. 49–68, pp. 328–329.** Diagnose invalid equations, differentiate variable-bound expressions, study accumulation functions, and turn sums into integrals. Discontinuities and reversed bounds affect the steps. **Ex. 69, p. 329** justifies the proof for a negative increment, and **Ex. 70** explicitly develops a two-variable-bound formula. **Exs. 71–78** include comparison inequalities, differentiability of accumulated piecewise data, and modeled costs.
- **Exs. 79–84, p. 330.** The printed instruction limits the group to readers who have already covered Chapter 6. This gate applies to 79–84 at the top of p. 330 before §4.4 opens.

## §4.4 Indefinite Integrals and the Net Change Theorem

### A — After the section text

- **Notation and formulas, pp. 330–333, Examples 1–5.** $\int f(x)\,dx=F(x)+C$ represents the antiderivative family on an interval. Use the power and trigonometric formulas available from §3.9 and verify by differentiation. A definite integral is evaluated at its two bounds. The table also includes formulas flagged for later study in Chapter 6.
- **Net Change Theorem, pp. 333–335.** Integrating the rate $F'$ gives the net change $F(b)-F(a)$ under the section's FTC setting. The net change and the final quantity are different numerical targets when the initial quantity is nonzero. For rates sampled in time, keep the time units consistent and preserve signs.
- **Examples 6–7, pp. 335–336.** Displacement is $\int v(t)\,dt$ and distance is $\int |v(t)|\,dt$. Split at sign changes when evaluating distance. An integral of power over time gives energy, with compatible power and time units. The worked power example uses the Midpoint Rule for graphical data.

### B — After the relevant work

- **Exs. 1–18, p. 336.** Check by differentiation, compute indefinite integrals, and graph antiderivative families in the marked group. **Exs. 19–42, pp. 336–337** evaluate definite integrals.
- **Exs. 43–68, pp. 337–339.** Interpret accumulation and rate units, distinguish displacement from distance, recover motion or total change, and use numerical sampling when directed. Exs. 55–58 give velocity or acceleration groups with their own data. Ex. 64 returns a tank amount from a net rate and an initial amount. Ex. 68 asks for a model before estimating shuttle height.
- **Exs. 69–73, p. 339.** The Chapter 6 notice governs this set. Ex. 74 is a separate area-ratio problem after the group boundary.
- **Writing Project — *Newton, Leibniz, and the Invention of Calculus*, pp. 339–340.** Choose one of the three subjects supplied by the prompt, consult at least one of the listed references, and write a historical account emphasizing methods and notation. The report’s historical evidence comes from those sources. On p. 340 the reference lists finish before §4.5.

## §4.5 The Substitution Rule

### A — After the section text

- **Indefinite substitution, pp. 340–343, Examples 1–5.** For $u=g(x)$ with differentiable $g$ and a continuous outer integrand, the Chain Rule yields $\int f(g(x))g'(x)\,dx=\int f(u)\,du$. Rewrite the full integrand and differential in $u$, integrate on an applicable interval, and return to $x$ for an indefinite answer. A missing constant factor can be adjusted. The chosen substitution needs to express all remaining factors.
- **Definite substitution, pp. 343–345, Examples 6–7.** Use new bounds $g(a),g(b)$ in the transformed integral or evaluate an antiderivative back in $x$ at $a,b$. The new bounds carry their orientation when $g(a)>g(b)$. Use the same variable in the integrand, differential, and bounds.
- **Symmetry, pp. 345–346, Theorem 6 and Examples 8–9.** For a continuous integrand on $[-a,a]$, the symmetric integral is twice the positive-half integral if the function is even, and zero if it is odd. Establish parity and the symmetric domain first. The proof substitutes $u=-x$ on one half.

### B — After the relevant work

- **Exs. 1–34, p. 346.** Exs. 1–6 specify the substitution. The next group chooses it, and Exs. 31–34 add a graph-based check. **Exs. 35–51, pp. 346–347** practice definite substitution, including changing bounds.
- **Exs. 52–66, p. 347.** Use symmetry, geometric interpretation, model totals, and general transformations. Exs. 53–54 ask for a rough graphical estimate and an exact area. Exs. 64–65 develop integral identities under substitution, and Ex. 66 calls on Ex. 65.
- **Exs. 67–84, p. 347.** The Chapter 6 notice applies to this group. Ex. 85 follows the end of the group and explicitly calls on Ex. 64.

## Chapter 4 Review and Problems Plus

| Component | Pages | What is available and what is asked |
|---|---|---|
| Concept Check 1–9 and True-False Quiz 1–18 | 348 / 380 | Review sums, signed area, estimates, both FTC parts, net change and substitution. The quiz asks for justification or counterexample and tests domain, variable bounds, integrability and conditions. |
| Review Exercises 1–30 | 349–350 / 381–382 | Set up sums and limits, reconcile definition-based and FTC methods where both are requested, and check whether each assigned integral exists before evaluation. |
| Review Exercises 31–58 | 350–351 / 382–383 | Indefinite and definite calculations, accumulation derivatives, Property 8 bounds, numerical estimation, rate data and synthesis. Ex. 56 combines a short-interval limit with accumulation. Exs. 57–58 use symmetry substitution or sum recognition. |
| Problems Plus worked example | 352 / 384 | Identify an integral-defined function vanishing at the base point, recognize its difference quotient, and apply FTC1. The problem-solving sidebar points back to p. 98. |
| Problems Plus 1–14 | 353 / 385 | Optimize variable regions or bounds, use accumulation derivatives, compare integrals and sums, develop identities and use geometry. A problem’s derivative, continuity or sign conditions govern each argument. |
| Problems Plus 15–18 | 354 / 386 | Optimize area, integrate a region defined by distance, take a Riemann-sum limit, and optimize the integral of a pointwise minimum. Problem 18 requires locating where the active integrand changes and honoring the parameter interval. |

## Page checks

On p. 319 the two-column exercises end before the boxed *Area Functions* project. It continues at the top of p. 320, above §4.3. The different Chapter 6 gates on pp. 330, 339 and 347 each govern a numbered group, and the next item or heading begins outside that group. When text extraction loses an integral sign, upper bound, negative sign, or exponent, use the rendered original. The variable upper bounds on p. 352 and the nested radicals in Problems Plus 17 on p. 354 are examples. The last item is Problems Plus 18 on p. 354 / PDF 386. Chapter 5 opens on p. 355 / PDF 387.
