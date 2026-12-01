# Chapter 7 — Techniques of Integration

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 511–582 / PDF pp. 543–614. Add 32 to the printed page for the one-based PDF page. The entry inventory includes substitution (§4.5), the Fundamental Theorem of Calculus (§4.3), Chapter 5 geometric setups, and the common transcendental formulas available after either Chapter 6 route.

**A — After the section text** gives the exercise baseline. **B — After the relevant work** identifies methods required or supplied by the task and results established in it. Retain any requested method, bounds, or error tolerance. Personal exercise and Project completion is unverified.

| Section | Text, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §7.1 Integration by Parts | 512–516 / 544–548 | 1–74, 516–518 / 548–550 |
| §7.2 Trigonometric Integrals | 519–524 / 551–556 | 1–70, 524–525 / 556–557 |
| §7.3 Trigonometric Substitution | 526–531 / 558–563 | 1–44, 531–532 / 563–564 |
| §7.4 Integration of Rational Functions by Partial Fractions | 533–541 / 565–573 | 1–75, 541–543 / 573–575 |
| §7.5 Strategy for Integration | 543–547 / 575–579 | 1–84, 547–548 / 579–580 |
| §7.6 Integration Using Tables and Computer Algebra Systems | 548–552 / 580–584 | 1–46, 552–553 / 584–585. *Patterns in Integrals*, 553–554 / 585–586 |
| §7.7 Approximate Integration | 554–564 / 586–596 | 1–50, 564–567 / 596–599 |
| §7.8 Improper Integrals | 567–574 / 599–606 | 1–82, 574–576 / 606–608 |
| Chapter 7 Review and Problems Plus | Concept Check 1–8, True-False Quiz 1–14, 577 / 609 | Review Exercises 1–80, 577–579 / 609–611. Problems Plus example and Problems 1–16, 580–582 / 612–614 |

## §7.1 Integration by Parts

### A — After the section text

- **Product Rule reversal, pp. 512–513, Examples 1–2.** For appropriately differentiable functions, $\int u\,dv=uv-\int v\,du$. Choose $dv$ that can be integrated and $u$ whose derivative makes the new integral manageable. A logarithm can be paired with $dv=dx$.
- **Repeated parts, pp. 514–516, Examples 3–6.** A polynomial factor can decrease in degree on successive iterations. If the original integral reappears, collect it algebraically. In a definite calculation evaluate the boundary term and the remaining integral on the same interval. A reduction formula requires the stated index and a base case for evaluation.

### B — After the relevant work

- **Exs. 1–36, pp. 516–517.** Exs. 1–2 prescribe the choices for parts; subsequent exercises require selecting a workable split. **Exs. 37–42, p. 517** prescribe substitution followed by parts. **Exs. 43–46** ask for graphical checking.
- **Exs. 47–74, pp. 517–518.** Apply or derive reductions, areas, volumes and general identities. Exs. 51–54 specify proof by parts. Ex. 47 applies the cosine-power reduction used as a reference in §7.2. Ex. 74 uses sine-power integrals and a squeeze argument to obtain the Wallis product.

## §7.2 Trigonometric Integrals

### A — After the section text

- **Powers of sine and cosine, pp. 519–521, Examples 1–4.** With an odd sine or cosine exponent, reserve one factor and use $\sin^2 x+\cos^2 x=1$ to express the rest in the substitution variable. With both exponents even, use half-angle identities. Retain the factor introduced by the inner angle.
- **Powers of tangent and secant, pp. 521–523, Examples 5–8.** Reserve $\sec^2 x\,dx$ for a tangent substitution when a positive even secant power permits it, or $\sec x\tan x\,dx$ when a suitable odd tangent power and secant factor occur. Use $\sec^2 x=1+\tan^2 x$ or rearrange it. Other patterns can require parts or a known antiderivative, as in the secant-cubed example.
- **Products at different angles, pp. 523–524, Example 9.** Product-to-sum identities turn products of sinusoids with distinct frequencies into simpler integrals. Constant terms and sign depend on the identities and frequencies.

### B — After the relevant work

- **Exs. 1–49, pp. 524–525.** Choose a substitution, identity or earlier technique based on the powers. **Exs. 50–70, p. 525** add graphical checks, area and volume contexts, and reductions or closed-interval identities. Exs. 67–69 require proofs for positive integer indices.

## §7.3 Trigonometric Substitution

### A — After the section text

- **Inverse substitution, pp. 526–531, Examples 1–7.** For $a>0$ use $x=a\sin\theta$ for $\sqrt{a^2-x^2}$, $x=a\tan\theta$ for $\sqrt{a^2+x^2}$, or $x=a\sec\theta$ for $\sqrt{x^2-a^2}$ on a suitable branch. Choose angle intervals so that the substitution is one-to-one on the part being used and the sign of the simplified radical is justified.
- **Back-substitution and limits.** Use an identity or a triangle with the proper quadrant to convert back. For a definite integral use transformed bounds or convert back before evaluating. Completing the square can expose a standard radical. For a negative branch, handle signs and the domain rather than assuming lengths that represent negative values.

### B — After the relevant work

- **Exs. 1–30, p. 531.** Exs. 1–3 specify the substitution. Later problems require selecting a method and deciding when an ordinary substitution or algebra suffices. **Exs. 31–44, pp. 531–532** extend to geometry, comparisons and applications. Ex. 35 derives a circular-sector area formula used in §§8.2 and 10.4.

## §7.4 Integration of Rational Functions by Partial Fractions

### A — After the section text

- **Preparation and real factors, pp. 533–539, Examples 1–7.** Divide if the numerator degree is at least that of the denominator. For each real linear factor of multiplicity $m$, allow constant numerators over every power through $m$. For each irreducible quadratic factor of multiplicity $m$, allow a linear numerator over every power through $m$. Solve the resulting polynomial identity.
- **Integration and rationalizing substitutions, pp. 537–541, Examples 5–9.** Linear factors yield logs or powers. For quadratics, use a numerator part proportional to the derivative and complete the square where appropriate. Some radicals can be removed via substitution. The formulas apply on intervals avoiding poles; Chapter 7 treats integrals across singularities in §7.8.

### B — After the relevant work

- **Exs. 1–38, p. 541.** Exs. 1–6 ask for the decomposition form. Subsequent items perform the computation and include repeated factors. **Exs. 39–54** cover rationalizing substitutions and methods mixed with parts.
- **Exs. 55–75, pp. 542–543.** Use competing techniques, the substitution introduced in Ex. 59, area and model applications. Ex. 67 is the application referenced in the chapter opener. Finish Ex. 75 above §7.5.

## §7.5 Strategy for Integration

### A — After the section text

- **Checklist, pp. 543–545.** Simplify first, look for a useful substitution, classify forms with standard methods, and try less obvious transformations or combinations. Factor, expand or complete the square according to which structure it reveals.
- **Examples 1–5 and discussion, pp. 545–547.** More than one valid route can exist. An integral-defined function can remain meaningful when no elementary antiderivative is available. A failed technique alone gives no proof that the antiderivative is non-elementary.

### B — After the relevant work

- **Exs. 1–82, pp. 547–548.** Choose a method using the accumulated techniques. Record the transformation when strategies combine. **Exs. 83–84, p. 548** supply information about non-elementary antiderivatives and ask for a cancellation or expression using an integral-defined function. The given assumptions belong to those problems.

## §7.6 Integration Using Tables and Computer Algebra Systems

### A — After the section text

- **Table matching, pp. 548–551, Examples 1–4.** The reference table provides patterns. Match parameters, rearrange or substitute as needed, and honor the table entry’s domain and constants. Use the table printed on Reference Pages 6–10.
- **CAS output, pp. 551–552, Examples 5–7.** Systems can return equivalent antiderivatives in different forms. On a common connected domain, derivatives establish equality up to a constant. Check output domain, possible branch assumptions and simplification. The sidebar next to Example 6 names a calculator output.

### B — After the relevant work

- **Exs. 1–36, pp. 552–553.** Exs. 1–4 specify the table entry; 5–32 choose a match, with model applications or verification afterwards. **Exs. 37–46, p. 553** use CAS or compare it with a table, including domain and substitution issues.
- **Discovery Project — *Patterns in Integrals*, pp. 553–554.** The Project has a CAS mark. Compute instances for rational denominators, products of trigonometric functions, and powers multiplied by logarithms or exponentials. Justify the proposed formulas by partial fractions, trig identities, parts or induction as directed. Exceptional parameter values can change the form of the answer and need their own cases.

## §7.7 Approximate Integration

### A — After the section text

- **Midpoint and Trapezoidal Rules, pp. 554–560, Examples 1–3.** For $h=(b-a)/n$, use midpoint samples or join the function’s values at adjacent nodes linearly. The trapezoidal weights are $1,2,\ldots,2,1$ times $h/2$. When $|f''|\le K$, the bounds for trapezoidal and midpoint errors are $K(b-a)^3/(12n^2)$ and $K(b-a)^3/(24n^2)$, respectively. For a fixed sign of concavity, use it to reason about which approximations over- or underestimate.
- **Simpson’s Rule, pp. 560–564, Examples 4–7.** With an even number of equal subintervals, integrate the quadratic interpolant over each pair. The weights are $1,4,2,4,\ldots,2,4,1$ times $h/3$. Under the stated fourth-derivative bound $|f^{(4)}|\le K$, the error bound is $K(b-a)^5/(180n^4)$. Round the required count upward to an even integer. A sample-based estimate and a proved bound serve different purposes.

### B — After the relevant work

- **Exs. 1–24, pp. 564–565.** Follow the stated rule and subdivision count, compare approximations and choose counts for specified accuracy. **Exs. 25–42, pp. 565–566** compare rules and apply estimates to graphical or sampled data. **Exs. 43–50, p. 567** extend to applications and method reasoning before §7.8.

## §7.8 Improper Integrals

### A — After the section text

- **Infinite intervals, pp. 567–571, Examples 1–5.** Replace an infinite endpoint with a finite bound and take the appropriate one-sided limit at infinity. For two infinite ends split at a finite point and require both integrals to converge. The tail benchmark $\int_1^\infty x^{-p}\,dx$ converges exactly for $p>1$.
- **Unbounded integrands, pp. 571–573, Examples 6–9.** Approach a singular endpoint from inside the interval and split at any interior singularity, with separate one-sided limits. The benchmark $\int_0^1 x^{-p}\,dx$ converges for $p<1$. Cancellation across an internal singularity can give a symmetric limit without convergence of the textbook’s ordinary improper integral.
- **Comparison Theorem, pp. 573–574, Examples 9–10.** For nonnegative integrands ordered on the relevant interval or eventually on a tail, convergence of the larger bounds the smaller, and divergence of the smaller forces divergence of the larger. An ordinary proper portion can be separated. Establish direction and conditions before comparing.

### B — After the relevant work

- **Exs. 1–40, pp. 574–575.** Identify the source of impropriety, write one or more limits and find a value only if the required limits exist. **Exs. 41–65, p. 575** include geometric area, direct comparison, parameter ranges and model applications. Exs. 49–54 specifically ask for comparison. **Exs. 66–82, p. 576** extend to proof and synthesis. Ex. 73 supplies the definition of the Laplace transform, and Exs. 74–75 establish results using the stated bounds. Ex. 63 gives a volume example reused in §8.2 to contrast finite volume with infinite surface area.

## Chapter 7 Review and Problems Plus

| Component | Pages | Method boundary |
|---|---|---|
| Concept Check and True-False Quiz | 577 / 609 | Recall exact formulas and conditions, including decomposition terms, rule weights, convergence definitions, and comparison direction. Give reasons or counterexamples for the quiz. |
| Review Exercises 1–80 | 577–579 / 609–611 | Mixed exact practice, improper cases (41–50), checks and table use, approximations (63–64 specify three rules), and later synthesis. |
| Problems Plus worked example and Problems 1–10 | 580–581 / 612–613 | The example substitutes $u=a-x$ to derive a reflection identity for a definite integral, then adds complementary integrands. The numbered problems combine transformations, estimates, inequalities and parameter reasoning. Problem 10 continues on the next page. |
| Problems Plus 11–16 | 582 / 614 | Limits of integrals, numerical conjecture and exact optimization, geometry and supplied motion modeling. Problem 12 is graphing-marked. Problem 16 supplies its motion equation and asks for its solution and subsequent integration. |

## Page checks

The §7.4 tail is above §7.5 on p. 543 and the §7.5 tail above §7.6 on p. 548. The table exercises start on p. 552, the CAS Project starts on p. 553 and continues before §7.7 on p. 554. Page 567 then switches from approximation exercises to improper integrals. Use the originals for table-entry labels, Simpson weights, radical signs and the directions of improper limits. The final item is Problems Plus 16 on p. 582 / PDF 614. Chapter 8 opens on p. 583 / PDF 615.
