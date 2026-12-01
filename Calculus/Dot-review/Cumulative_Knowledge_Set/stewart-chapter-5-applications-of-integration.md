# Chapter 5 — Applications of Integration

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 355–398 / PDF pp. 387–430. Add 32 to the printed page number for the one-based PDF page number.

**A — After the section text** gives the methods available at the start of its exercises. **B — After the relevant work** records what the reader must derive, method instructions, given models, and dependencies on earlier tasks. A problem may supply a special formula or request an earlier method. Personal exercise and Project completion is unverified.

## Location index

| Section | Text and examples, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §5.1 Areas Between Curves | 356–362 / 388–394, Examples 1–7 | Exercises 1–64, 362–364 / 394–396. *The Gini Index*, 364–365 / 396–397 |
| §5.2 Volumes | 366–374 / 398–406, Examples 1–9 | Exercises 1–72, 374–377 / 406–409 |
| §5.3 Volumes by Cylindrical Shells | 377–381 / 409–413, Examples 1–4 | Exercises 1–48, 381–383 / 413–415 |
| §5.4 Work | 383–386 / 415–418, Examples 1–5 | Exercises 1–34, 386–388 / 418–420 |
| §5.5 Average Value of a Function | 389–390 / 421–422, Examples 1–3 | Exercises 1–24, 391–392 / 423–424. *Calculus and Baseball*, 392 / 424 |
| Chapter 5 Review and Problems Plus | Concept Check 1–6, 393 / 425 | Review Exercises 1–34, 393–394 / 425–426. Problems Plus 1–15, 395–398 / 427–430 |

## §5.1 Areas Between Curves

### A — After the section text

- **Vertical strips, pp. 356–358, Examples 1–3.** If continuous $f\ge g$ on $[a,b]$, each vertical strip has representative height $f(x)-g(x)$ and width $\Delta x$. The area is $\int_a^b[f(x)-g(x)]\,dx$. Find relevant intersection points and the actual region before setting the bounds. Example 3 separates a numerical intersection estimate from integral evaluation.
- **Net change and model interpretation, pp. 358–360, Examples 4–5.** Both curve labels and units determine what an area between rates represents. If the two cars start together, the signed integral of their velocity difference gives relative displacement. The pathogenesis example defines a context-specific threshold and area.
- **Changing order and horizontal strips, pp. 360–362, Examples 6–7.** Split where the top and bottom curves switch, or integrate $|f-g|$ with the correct bounds. If written horizontally as functions of $y$, use right minus left and integrate with respect to $y$. A sketch can identify which orientation simplifies the boundaries. Choose the interval from the region, including any limits specified separately from intersections.
- **Margin and figure context.** When illustrations show typical strips and their dimensions, read labels with the numbered figure. The discussion beside the horizontal-slice examples helps connect the chosen slice to the integrand.

### B — After the relevant work

- **Exs. 1–28, p. 362.** Evaluate shaded regions or build the region from equations. Exs. 5–12 explicitly ask for a choice between integrating with respect to $x$ and $y$, including a typical approximating rectangle. **Exs. 29–45, p. 363** add area relationships, triangles, interpreting given integrals, graphical intersections, and CAS.
- **Exs. 46–60, pp. 363–364.** Use the region restrictions and physical meaning of differences. Ex. 51 revisits the pathogenesis example. Ex. 53 ties shaded areas and shared initial position to relative distance. Ex. 54 interprets the difference between marginal revenue and marginal cost. Exs. 57–60 introduce equal-area or fixed-area conditions.
- **Exs. 61–64, p. 364.** The printed Chapter 6 gate governs this final set, including Ex. 64 following the subgroup 61–63. *The Gini Index* starts underneath the exercises.
- **Applied Project — *The Gini Index*, pp. 364–365.** The project defines the Lorenz curve by cumulative population and income fractions, and the Gini index as the area between the equality line and Lorenz curve divided by the area below the equality line. Problem 1 derives $G=2\int_0^1[x-L(x)]\,dx$. Problems 2–3 use tabulated data and a quadratic fit to estimate and compare indices. Problem 4 is CAS-marked and compares a power-function fit. The fitted model and estimated index depend on the dataset and fit.

## §5.2 Volumes

### A — After the section text

- **Volume by cross-sections, pp. 366–368, Definition of Volume and Example 1.** If cross-sectional area $A(x)$ is continuous along the slicing axis on $[a,b]$, then $V=\int_a^b A(x)\,dx$. The Riemann-sum term is area times thickness. Cross-sectional area has square units and the integral has cubic units. The sphere example obtains circular section radii from the geometry.
- **Disks and washers, pp. 368–372, Examples 2–6.** Slice perpendicular to the rotation axis. Use $\pi R^2$ for a disk and $\pi(R^2-r^2)$ for a washer. The outer and inner radii are distances from the stated axis. An offset axis changes these distances. If a slice crosses the axis, inspect the actual rotation to decide whether it fills the center. Use the variable along the axis and split where the section formulas change.
- **Other section shapes, pp. 372–374, Examples 7–9.** Derive the sectional area from the specified shape rather than assuming circles. Find its linear dimensions from the base region, similar triangles, or the relevant plane geometry. These examples use squares, a pyramid, and a wedge.

### B — After the relevant work

- **Exs. 1–30, pp. 374–375.** Rotate the stated or pictured regions about the indicated axes. Exs. 19–30 reuse different regions or axes from their shared figure. **Exs. 31–34, p. 375** ask for setup only. **Exs. 35–38** specify graph-based approximations or CAS, and **39–42** work backwards from a volume integral.
- **Exs. 43–65, pp. 375–376.** Estimate volume from section data, build cross-sections for named solids and supplied regions, and handle related geometric arguments. Preserve dependencies such as Ex. 57 on Ex. 56, Ex. 59 on Ex. 58, and Ex. 64 on Example 9. Ex. 65 supplies Cavalieri’s Principle and asks the reader to justify or apply it in its own subparts.
- **Exs. 66–72, p. 377.** Analyze overlap, fluid levels, bored solids, and geometric relations. Sketch what remains after a hole is removed and choose the appropriate sectional area. These exercises finish before the introduction of cylindrical shells later on p. 377.

## §5.3 Volumes by Cylindrical Shells

### A — After the section text

- **Shell construction, pp. 377–379, opening comparison and Example 1.** Slice parallel to the rotation axis. At radius $r$ the thin shell contributes approximately $2\pi r\,h\,\Delta r$. If the region lies on one side of the axis and successive parallel strips give distinct radii, integrate circumference times height over those radii. For a vertical rotation axis, strip heights are typically upper minus lower. For a horizontal rotation axis, strip lengths are typically right minus left.
- **Offset axes and method choice, pp. 379–381, Examples 2–4 and comparison.** Compute the radius as distance to the stated axis, and take the thickness in the slicing variable. Choose between shells and sections based on which boundaries are easier to express and how many pieces are needed. If the generating region spans both sides of an axis, check which strips sweep the same shell before adding contributions. Do not double-count overlaps.

### B — After the relevant work

- **Exs. 1–20, pp. 381–382.** Start with pictured regions and compute volumes by cylindrical shells about coordinate and shifted axes. Ex. 8 breaks the setup into circumference, height and volume steps.
- **Exs. 21–36, p. 382.** Exs. 21–26 ask for both a setup and calculator evaluation to five decimal places. Estimate with the Midpoint Rule in Ex. 27, and reconstruct solids from shell integrals or use marked graphical or CAS tools where directed.
- **Exs. 37–48, p. 383.** Compare choices of axes and methods. Exs. 45–47 explicitly require shells for familiar solids, including the torus from §5.2 Ex. 63. Ex. 48 revisits napkin-ring volume. Both methods are now available for tasks that allow a choice.

## §5.4 Work

### A — After the section text

- **Work along a line, pp. 383–384, Examples 1–2.** For a constant force parallel to the displacement, $W=Fd$. For a variable force component along the axis of motion, $W=\int_a^b F(x)\,dx$. The Riemann sum uses force times displacement. SI work uses newton-metres (joules). With pounds-force and feet, the unit is foot-pounds.
- **Spring, cable, and pumping models, pp. 385–386, Examples 3–5.** For the Hooke’s Law exercise, the applied force needed to hold a stretched spring has magnitude $kx$, with $x$ measured from the natural length. A cable can be partitioned by the amount lifted or by component distances. For pumping, use section area times slice thickness times weight density times the lifting distance. Write the distance from the slice to the outlet, with the chosen coordinate origin explicit. Convert mass density to weight density when needed.
- **Sign and model conditions.** Identify whether a problem asks for work done by the stated force, work required to oppose it, or net work. Treat rates of weight loss or different lift distances using the actual quantity being moved.

### B — After the relevant work

- **Exs. 1–12, pp. 386–387.** Constant and variable force, graphical or tabulated estimates, and spring calculations. Determine the extension from natural length before applying Hooke’s Law. **Exs. 13–22, p. 387** explicitly ask for a Riemann-sum approximation and a resulting integral for cables, chains, fluids and other loads.
- **Exs. 23–28, pp. 387–388.** Pump from the specified fill geometry to the specified outlet. Exs. 27–28 depend on Exs. 23–24 and alter the original amount or fluid. **Exs. 29–34, p. 388** develop applications involving gas, energy, gravitation, and construction. Ex. 31 states the Work-Energy Theorem and asks for its derivation for the one-dimensional model supplied. The theorem is the proof target there.

## §5.5 Average Value of a Function

### A — After the section text

- **Average value, p. 389, Example 1.** For an integrable function on $[a,b]$, with $b>a$, the interval average is $f_{\mathrm{ave}}=\frac{1}{b-a}\int_a^b f(x)\,dx$. It comes from averaging increasingly fine, equally spaced samples. Its units equal those of $f$. The independent variable decides the weighting, such as time average versus average across a radial coordinate.
- **Mean Value Theorem for Integrals, p. 390, Examples 2–3.** Continuity on $[a,b]$ guarantees at least one $c$ in $[a,b]$ with $f(c)=f_{\mathrm{ave}}$. Equivalently the integral equals $f(c)(b-a)$. The rectangle interpretation is shown in Figure 2 and elaborated in the nearby margin note. The theorem asserts existence, and the equation may have multiple solutions. The text refers the proof using §3.2 and FTC to Ex. 23.
- **Average velocity, p. 390, Example 3.** Net displacement divided by elapsed time equals the interval average of velocity, under the Net Change Theorem. Average speed uses the absolute velocity integrand instead.

### B — After the relevant work

- **Exs. 1–12, p. 391.** Compute the interval average and, in the next group, find a matching $c$ and draw an equal-area rectangle. **Exs. 13–22** work with unknown bounds or data from graphs and models. Ex. 18 explicitly averages with respect to radial distance. Ex. 21 cites §4.5 Ex. 57. Ex. 22 develops a concavity comparison.
- **Exs. 23–24, p. 392.** Ex. 23 proves the integral mean value theorem using the derivative Mean Value Theorem applied to an accumulation function. Ex. 24 establishes the length-weighted formula for combining averages over adjacent intervals.
- **Applied Project — *Calculus and Baseball*, p. 392.** Problem 1 uses a supplied momentum model to derive impulse as change in momentum and computes the average force during the stated contact interval. Direction and units matter for the velocity reversal. Problem 2 uses the Chain Rule and Newton’s Second Law to derive the work–kinetic energy relation for the supplied model and applies it to a pitch. The Project supplies its data and asks for the derivations even though the related Work-Energy result appears as §5.4 Ex. 31. The margin Note points to a later baseball problem on p. 678.

## Chapter 5 Review and Problems Plus

| Component | Pages | What is available and what is asked |
|---|---|---|
| Concept Check 1–6 | 393 / 425 | Explain strips and Riemann sums for area and volume, choose section or shell geometry, interpret work and units, and state the average-value theorem. The heading points to the back endpapers. The Review moves directly to Exercises. |
| Review Exercises 1–18 | 393 / 425 | Areas and volumes about various axes, with setup only in Exs. 12–14. Ex. 17 specifies the Midpoint Rule with its subdivision count. Ex. 18 has a graphing mark. |
| Review Exercises 19–34 | 394 / 426 | Recognize solids from their integrals, set up cross-sectional volumes and work, calculate averages, and combine applications. The chosen method must honor any stated slice or evaluation instructions. |
| Problems Plus 1–5 | 395 / 427 | Recover integrands from area or volume functions, bisect areas, and compare different slicing directions for a tilted glass. Problem 5 uses a spherical segment formula to support further reasoning, including a Newton approximation in part (b). |
| Problems Plus 6–9 | 396 / 428 | Problem 5 continues at the top. The new problems combine geometry with buoyancy, changing water levels, sphere intersections, or a condition on regions defined by a moving point. Archimedes’ Principle is supplied in Problem 6. |
| Problems Plus 10–12 | 397 / 429 | Model changing liquid volume and geometry. Problems 11–12 provide their own flow or surface assumptions. Use only the portion of the vessel described for each liquid level. |
| Problems Plus 13–15 | 398 / 430 | Compare equal areas through intersection parameters, optimize a volume modeled by cross-sectional area, and compare repeated tangent-defined regions. Problem 14 is CAS-marked and requests graphical optimization in part (b). |

## Page checks

On p. 364 the final §5.1 exercise set ends above the Gini Project, whose figures and data tables continue on p. 365. Pages 377 and 383 switch from exercises in the previous section to new exposition. Page 392 starts with §5.5 Exs. 23–24, then begins the baseball Project with its own numbered problems and sidebar. In Problems Plus, Problem 5 continues at the top of p. 396. The rendered diagrams help distinguish axis distances, cross-section heights and the orientation of shell strips when the text layer separates symbols from the relevant figure. The last item is Problems Plus 15 on p. 398 / PDF 430. Chapter 6 opens on p. 399 / PDF 431.
