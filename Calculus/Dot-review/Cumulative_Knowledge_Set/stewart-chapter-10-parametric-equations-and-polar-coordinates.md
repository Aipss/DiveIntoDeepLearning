# Chapter 10 — Parametric Equations and Polar Coordinates

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 679–732 / PDF pp. 711–764. Add 32 to printed page numbers for one-based PDF pages. Entry methods include the Chain Rule and implicit differentiation, definite integrals, conic background from Appendix C, and length and surface area from Chapter 8.

**A — After the section text** gives the baseline for the exercises. **B — After the relevant work** identifies required methods, supplied premises and results established in specific tasks. Keep the parameter domain and the part of the curve being traced with each claim. Personal exercise and Project completion is unverified.

| Section | Text, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §10.1 Curves Defined by Parametric Equations | 680–685 / 712–717 | 1–52, 685–688 / 717–720. *Running Circles Around Circles*, 688–689 / 720–721 |
| §10.2 Calculus with Parametric Curves | 689–695 / 721–727 | 1–74, 695–697 / 727–729. *Bézier Curves*, 697–698 / 729–730 |
| §10.3 Polar Coordinates | 698–706 / 730–738 | 1–78, 706–708 / 738–740. *Families of Polar Curves*, 708–709 / 740–741 |
| §10.4 Areas and Lengths in Polar Coordinates | 709–712 / 741–744 | 1–56, 712–714 / 744–746 |
| §10.5 Conic Sections | 714–720 / 746–752 | 1–66, 720–722 / 752–754 |
| §10.6 Conic Sections in Polar Coordinates | 722–728 / 754–760 | 1–31, 728 / 760 |
| Chapter 10 Review and Problems Plus | Concept Check 1–9 and True-False Quiz 1–10, 729 / 761 | Review Exercises 1–58, 730–731 / 762–763. Problems Plus 1–6, 732 / 764 |

## §10.1 Curves Defined by Parametric Equations

### A — After the section text

- **Coordinates and tracing, pp. 680–683, Examples 1–6.** A point has $x=f(t)$ and $y=g(t)$ for the stated parameter values. Identify the range of the parameter, the starting point, the direction as it increases, and any repeated tracing. A Cartesian equation obtained by eliminating $t$ can include extra points and omit the traversal information. State the restrictions that recover the original locus.
- **Cycloid and families, pp. 683–685, Examples 7–8.** The no-slipping condition relates rotation angle to the rolling distance. Use the diagram to track translation of the circle and rotation of the marked point. In a family, a change of constants can change the shape or the manner of tracing. The examples use plotting to explore those changes.

### B — After the relevant work

- **Exs. 1–24, pp. 685–686.** Sketch and eliminate parameters, match formulas to curves or choose suitable parametrizations. Include stated intervals and orientation. **Exs. 25–43, pp. 686–687** draw on separate coordinate graphs, compare alternative parametrizations, or interpret position as a function of time.
- **Exs. 44–52, p. 688.** Explore special curves, intersections and parameter families. Ex. 45 distinguishes two paths meeting at a point from a collision at the same parameter time, and Ex. 46 supplies a motion model for its curve exercise.
- **Laboratory Project — *Running Circles Around Circles*, pp. 688–689.** The graphing-marked Project supplies a rolling-circle setup and asks for hypocycloid parametrizations and graphical investigation, then considers epicycloids. Use the stated no-slipping conditions and parameter conventions; closure or cusp patterns are conclusions to establish for the relevant ratios.

## §10.2 Calculus with Parametric Curves

### A — After the section text

- **First and second derivatives, pp. 689–691, Examples 1–2.** Where $x'(t)\ne0$, local inversion and the Chain Rule give $dy/dx=y'(t)/x'(t)$. Repeat with respect to $x$ using $(d/dt)(dy/dx)/x'(t)$. A zero numerator with nonzero denominator gives a horizontal tangent; the opposite case gives a vertical tangent under the regularity assumptions. If both vanish, analyze the limiting slopes or local branch separately. At a repeated point, check each parameter value.
- **Area, pp. 691–692, Example 3.** Substitute $dx=x'(t)\,dt$ in the appropriate Cartesian area integral. The sign follows the traversal, so set up the integral for the actual region, reversing bounds or partitioning when needed. The cycloid example uses the parameter interval for a single arch.
- **Length and surface area, pp. 692–695, Examples 4–6.** The speed element is $\sqrt{[x'(t)]^2+[y'(t)]^2}\,dt$ for increasing $t$. Integrate it over a smooth traversal that traces the intended arc once for geometric length. Surface area uses $2\pi r$ times that element under the rotation assumptions. Use the distance to the named axis and avoid integrating repeated coverage as additional area.

### B — After the relevant work

- **Exs. 1–24, p. 695.** Calculate derivatives, tangents and concavity and identify which parts of a graph the results describe. **Exs. 25–40, pp. 695–696** continue mixed tangent and area questions.
- **Exs. 41–66, pp. 696–697.** Determine or approximate lengths and set up or evaluate surface areas by their group instructions. Exs. 57–60 ask for setup rather than evaluation. Exs. 67–68 connect regular parametrizations to ordinary graph formulas.
- **Exs. 69–74, p. 697.** Ex. 69 defines curvature and derives parametric and Cartesian expressions under their regularity assumptions. Exs. 70–72 use that development. Ex. 73 derives an involute, followed by a model application in Ex. 74.
- **Laboratory Project — *Bézier Curves*, pp. 697–698.** The Project supplies cubic parametrizations by four control points. Use graphs and calculus to analyze endpoints and endpoint tangents, produce shapes by varying control points, and join curves as directed. The Project carries the graphing mark.

## §10.3 Polar Coordinates

### A — After the section text

- **Representations and conversion, pp. 698–701, Examples 1–6.** $x=r\cos\theta$ and $y=r\sin\theta$. Equivalent angle choices differ by multiples of $2\pi$, and $(-r,\theta+\pi)$ represents the same point as $(r,\theta)$. The pole can have any angle when $r=0$. Recover the angle using the quadrant, and avoid canceling a factor that would lose points at the pole.
- **Sketching and symmetry, pp. 702–705, Examples 7–8 and 10–11.** Sample $r$ as a function of $\theta$ and track its sign, zeros, and the portion traced. Symmetry tests give useful sufficient checks, and a failed algebraic test can leave a symmetry to be checked by another representation. Choose a long enough interval for a full trace.
- **Tangents, pp. 703–705, Example 9.** Differentiate the Cartesian parametrization with $\theta$ as parameter. At the pole, examine the parameter where the curve reaches it and whether the limiting direction or regular derivative identifies the tangent. Separate cases when both coordinate derivatives vanish.

### B — After the relevant work

- **Exs. 1–28, pp. 706–707.** Convert points, sets and equations between representations. Work with equivalent polar coordinates where directed. **Exs. 29–54, p. 707** sketch curves and reason about symmetry and shapes. Ex. 53 asks for a calculus justification of a feature suggested by a family graph.
- **Exs. 55–78, pp. 707–708.** Find slope or tangent directions, graph on appropriate intervals, and investigate polar families. Exs. 67–72 specify a graphing device and a full trace. Ex. 77 develops a tangent-to-radius angle formula, which Ex. 78 then uses for the logarithmic spiral and its characterization.
- **Laboratory Project — *Families of Polar Curves*, pp. 708–709.** Plot and compare families with varying parameters, record lobe counts or transitions, and use the supplied expressions to justify observations. The graphing mark belongs to the Project.

## §10.4 Areas and Lengths in Polar Coordinates

### A — After the section text

- **Sector sums, pp. 709–711, Examples 1–2.** On an interval that traces the intended region with nonnegative radius, sector sums give $A=\tfrac12\int_\alpha^\beta r^2\,d\theta$. Subtract inner from outer squared radius along the same rays when both enclose the relevant piece. Split when the bounding curve changes, and partition or use symmetry with the correct coverage.
- **Intersections and length, pp. 711–712, Examples 3–4.** Equating radial formulas at the same angle finds only intersections with that common representation. Compare other equivalent representations and the pole. Differentiate $x=r\cos\theta$, $y=r\sin\theta$ and use parametric length to obtain $L=\int_\alpha^\beta\sqrt{r^2+(dr/d\theta)^2}\,d\theta$ under the smoothness and tracing assumptions.

### B — After the relevant work

- **Exs. 1–36, pp. 712–713.** Find areas of indicated regions, individual loops, or regions common to multiple curves. Exs. 13–16 use a graph, and Exs. 17–21 ask for one loop. Determine which boundaries and angular pieces actually make up the region.
- **Exs. 37–56, pp. 713–714.** Find intersections and exact or numerical lengths. Exs. 51–54 specify calculator approximation at the printed accuracy. Finish the exercises in the top region of p. 714 before §10.5 opens.

## §10.5 Conic Sections

### A — After the section text

- **Parabola, pp. 714–715, Example 1.** A point is equidistant from focus and directrix. The vertex is midway between them. The equation $y^2=4px$ corresponds to focus $(p,0)$ and directrix $x=-p$. Switching coordinates or translating moves the axis or vertex. The sign of $p$ determines opening direction.
- **Ellipse and hyperbola, pp. 715–719, Examples 2–5.** An ellipse fixes the sum of focal distances. For semimajor axis $a$ and semiminor axis $b$, $c^2=a^2-b^2$. A hyperbola fixes the absolute difference, with $c^2=a^2+b^2$. For the horizontally oriented standard hyperbola, the asymptotes are $y=\pm(b/a)x$; adjust for orientation and translation.
- **Shifted equations, pp. 719–720, Examples 6–7.** Complete the square or use coordinates relative to the center or vertex. Identify the transverse or major axis from the equation before reporting foci and asymptotes.

### B — After the relevant work

- **Exs. 1–48, p. 720.** Recover focus, directrix, vertices and asymptotes or build an equation from geometric data. Exs. 25–30 classify from equations. **Exs. 49–66, pp. 721–722** apply conic geometry and calculus to supplied cases. Exercise claims involving tangency, reflection or surface area need their own arguments.

## §10.6 Conic Sections in Polar Coordinates

### A — After the section text

- **Focus–directrix ratio, pp. 722–724, Theorems 1 and 6.** A conic is the locus with fixed positive ratio $e$ of distance to focus over distance to directrix. The types are ellipse for $e<1$, parabola for $e=1$, and hyperbola for $e>1$. With the focus at the pole and directrix at perpendicular distance $d>0$, the section’s axis-aligned forms are $r=ed/(1\pm e\cos\theta)$ or $r=ed/(1\pm e\sin\theta)$, with the sign and coordinate chosen for the stated directrix.
- **Interpretation and rotation, pp. 724–726, Examples 1–4.** Normalize the constant denominator term before reading $e$, then recover $d$ and infer the type and orientation. A shift of angle rotates the polar curve. In a hyperbola, attend to vanishing denominator, equivalent signed-radius points and both relevant branches.
- **Orbital application, pp. 726–728, Example 5.** The ellipse relation links eccentricity and endpoint distances along the major axis from the focus. The book invokes Kepler’s First Law for the model; the orbital laws’ dynamical derivations are outside this worked calculation.

### B — After the relevant work

- **Exs. 1–16, p. 728.** Build a polar equation from focus and directrix data or read type and directrix from a normalized equation. **Exs. 17–31** extend to sketches, derivations and orbital distances. Exs. 21–23 are the section’s proof references for cases of the polar conic theorem. Separate model parameters from computed extrema of the radius. Ex. 31 reuses the Mercury data in Ex. 29 and specifies numerical or calculator integration.

## Chapter 10 Review and Problems Plus

| Component | Pages | Method boundary |
|---|---|---|
| Concept Check 1–9 and True-False Quiz 1–10 | 729 / 761 | Recall definitions and formulas, and justify or refute claims about tangents, repeated parametrizations, branch choices and conics. |
| Review Exercises 1–58 | 730–731 / 762–763 | Convert or sketch curves, compute tangents, areas, lengths and surfaces, and classify conics. Exs. 25–26 distinguish first from second parametric derivatives; 37–40 group lengths and 41–42 group surface areas. Ex. 58 combines parametric, Cartesian and polar representations of the folium, with CAS evaluation in part (h). |
| Problems Plus 1–6 | 732 / 764 | Use geometry and symmetry, compare polar or Cartesian forms, optimize a graphing window, model a spiral by a tangent angle, and analyze a rolling-circle construction. Problem 2(c) is CAS-marked, Problem 3 is graphing-marked, and Problem 6 provides its own rolling geometry and introduces the epitrochoid case. |

## Page checks

The section headings on pp. 689, 698 and 709 follow continued Laboratory Projects. Pages 714 and 722 likewise have prior exercises above the incoming section. The diagram controls angle choices and radii in the rolling-circle Project, the curvature exercise on p. 697, the tangent-to-radius exercise on p. 708, and the final Problems Plus panel. Use the displayed axis and signed radius when plain text loses accents, Greek symbols or numerator grouping. Problems Plus begins directly with numbered problems. Its final item is Problem 6(d), p. 732 / PDF 764. Chapter 11 starts on p. 733 / PDF 765.
