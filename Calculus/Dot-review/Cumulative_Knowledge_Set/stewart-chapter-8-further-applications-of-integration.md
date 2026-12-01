# Chapter 8 — Further Applications of Integration

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 583–624 / PDF pp. 615–656. Add 32 to the printed page for the PDF page. Entry methods include definite integrals and net change, slices and average values, transcendental functions, and the exact, numerical, and improper integration tools in Chapter 7.

**A — After the section text** records the starting methods for the exercises. **B — After the relevant work** records methods or results supplied or established within the exercises and Projects. Model assumptions and marked technology instructions apply to the named tasks. Personal completion is unverified.

| Section | Text, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §8.1 Arc Length | 584–588 / 616–620 | 1–46, 588–590 / 620–622. *Arc Length Contest*, 590 / 622 |
| §8.2 Area of a Surface of Revolution | 591–595 / 623–627 | 1–39, 595–596 / 627–628. *Rotating on a Slant*, 597 / 629 |
| §8.3 Applications to Physics and Engineering | 598–605 / 630–637 | 1–51, 605–608 / 637–640. *Complementary Coffee Cups*, 608 / 640 |
| §8.4 Applications to Economics and Biology | 609–612 / 641–644 | 1–23, 612–613 / 644–645 |
| §8.5 Probability | 613–619 / 645–651 | 1–21, 619–621 / 651–653 |
| Chapter 8 Review and Problems Plus | Concept Check 1–10, 621 / 653 | Review Exercises 1–23, 621–622 / 653–654. Problems Plus 1–13, 623–624 / 655–656 |

## §8.1 Arc Length

### A — After the section text

- **Definition and formula, pp. 584–586, Examples 1–2.** Use the limit of lengths of inscribed polygonal paths. For a graph $y=f(x)$ with continuous derivative on $[a,b]$, the resulting formula is $L=\int_a^b\sqrt{1+[f'(x)]^2}\,dx$. The derivation uses the Mean Value Theorem to turn each chord length into a Riemann-sum term. With a smooth $x=g(y)$ representation, integrate $\sqrt{1+[g'(y)]^2}$ with respect to $y$.
- **Arc-length function, pp. 586–588, Examples 3–4.** Accumulate length from a specified start and apply FTC1 to get the rate of accumulation. The notation $ds=\sqrt{dx^2+dy^2}$ expresses the same positive length element when used with a consistently oriented integration variable. Recognize when exact integration, approximation, an alternate coordinate, or a limit at an endpoint is needed.

### B — After the relevant work

- **Exs. 1–24, pp. 588–589.** Interpret or derive lengths. Exs. 3–8 explicitly ask for an integral setup. Exs. 9–20 seek exact values and 23–24 compare visual guesses with calculations. **Exs. 25–28, p. 589** specify Simpson’s Rule with $n=10$.
- **Exs. 29–46, pp. 589–590.** Use length functions and geometric or supplied curve models. Ex. 42 concerns the Gateway Arch model indexed by the opener; Ex. 44 gives a catenary model; Ex. 46 asks for the limiting behavior of a family of closed curves.
- **Discovery Project — *Arc Length Contest*, p. 590.** Construct curves with prescribed endpoint values, nonnegativity and unit area. Compare the lengths of concrete candidates. The task is to submit short examples under those constraints.

## §8.2 Area of a Surface of Revolution

### A — After the section text

- **Surface element, pp. 591–594.** Approximate by conical frustums, whose lateral areas depend on slant height. The limit gives $S=\int 2\pi r\,ds$ for the smooth arc and rotation axis in the section. For rotation about the $x$-axis, $r$ is the distance to that axis; for rotation about the $y$-axis, use distance to the $y$-axis. Choose the expression for $ds$ that matches the variable in the bounds.
- **Examples 1–3, pp. 594–595.** Use the curved path length rather than its coordinate projection. Reversing representation can simplify the integral, and endpoint derivative issues may call for a different representation or a limit. The method gives the area swept by the stated arc. End caps require their own areas if a task includes them.

### B — After the relevant work

- **Exs. 1–18, pp. 595–596.** Distinguish integral setup from exact evaluation, and keep each axis with its indicated radius. **Exs. 19–26, p. 596** specify Simpson’s Rule with $n=10$, or use of a table or CAS, according to subgroup.
- **Exs. 27–39, p. 596.** Compare representations and geometric consequences. Ex. 27 links to §7.8 Ex. 63 and separates finite volume from infinite surface area. Ex. 33 supplies the shifted-axis setup used by the CAS-marked Ex. 34. Ex. 39 develops the absolute-radius extension when a graph can take negative values.
- **Discovery Project — *Rotating on a Slant*, p. 597.** Use a slanted axis and strip widths perpendicular to it to derive area, volume and surface-area formulas under the given geometry. The needed axis-distance and projection calculations are Project work. Problem 6 is CAS-marked and asks for exact and approximate surface area.

## §8.3 Applications to Physics and Engineering

### A — After the section text

- **Hydrostatic force, pp. 598–600, Examples 1–2.** For a fluid of constant weight density $w$, pressure at depth $d$ is $wd$. Integrate strip pressure times strip area over the submerged portion of the plate. Use the distance below the surface at the strip and distinguish pressure units from force units.
- **Moments and center of mass, pp. 600–604, Examples 3–6.** For point masses, the moment about an axis is the mass-weighted signed distance to that axis. For a lamina, pass to integrals and divide the relevant moments by total mass, so $\bar x=M_y/m$ and $\bar y=M_x/m$. Uniform density cancels in centroid formulas. Symmetry can locate one coordinate. The $x$- and $y$-axis subscripts describe the axes of the moments.
- **Theorem of Pappus, p. 605, Example 7.** For a region lying on one side of a coplanar rotation axis as stipulated, volume is area times the distance traveled by its centroid. The example applies it to a torus and points to §5.2 Ex. 63 for comparison.

### B — After the relevant work

- **Exs. 1–20, pp. 605–606.** Set up and compute hydrostatic force under the given depths and shapes, and follow any requirement for a strip sum. **Exs. 21–43, pp. 606–607** move from point-mass moments to centroid and composite-region problems.
- **Exs. 44–51, pp. 607–608.** Exs. 44–46 direct the use of Pappus for volume. Ex. 47 introduces the centroid of a curve with weighting by $ds$. Ex. 48 supplies the second Pappus theorem for surface area and asks for its proof in a specified setting. Ex. 49 applies that result to the torus. These curve-centroid and surface-area results are exercise developments.
- **Discovery Project — *Complementary Coffee Cups*, p. 608.** Model capacity by rotating complementary planar shapes, derive the equal-volume condition, relate it to planar areas, and apply Pappus. The final problem calls for measurements and a chosen curve model.

## §8.4 Applications to Economics and Biology

### A — After the section text

- **Consumer surplus, pp. 609–610, Example 1.** At fixed price $P$ and sales level $X$, the area between the demand curve $p(x)$ and $P$ on $[0,X]$ is $\int_0^X[p(x)-P]\,dx$ under the supplied demand model. A marginal rate integrates to the corresponding net change when the base value and units are accounted for.
- **Flow models, pp. 610–612, Example 2.** Model radial flow by annular areas and local speeds. In the dye-dilution example, a supplied indicator amount equals flow times the time integral of concentration under the example’s assumptions. Table data call for numerical integration. The mathematical relationship depends on the specified model and sampling.

### B — After the relevant work

- **Exs. 1–12, p. 612.** Apply demand, surplus and rate models. The exercises supply the producer-surplus counterpart using area above the supply curve and below the market price as stated. Its derivation or calculation belongs to the assigned item.
- **Exs. 13–23, p. 613.** Use the prompt’s financial or flow models and their units. Exs. 22–23 specify Simpson’s Rule for concentration data or a graph. The §8.5 heading below them begins the probability material.

## §8.5 Probability

### A — After the section text

- **Continuous density and probability, pp. 613–615, Examples 1–2.** A density is nonnegative and has total integral 1 over its support. Interval probabilities integrate the density over that interval, and single points have zero probability in the continuous model. Use improper integrals when the support is unbounded. Find a normalization constant from the total integral.
- **Mean and exponential and normal distributions, pp. 615–619, Examples 3–5.** The mean is $\int x f(x)\,dx$ when it exists. Use the support and parameters appropriate to the distribution. A normal model has center $\mu$ and spread $\sigma$ and often requires numerical integration or supplied values. Convert to a standardized variable when that transformation is useful.

### B — After the relevant work

- **Exs. 1–19, pp. 619–620.** Normalize densities, compute probabilities and expectations, and interpret exponential or normal models under the supplied assumptions. **Ex. 20, p. 621** explicitly defines standard deviation by the centered second moment and asks for an exponential case. Ex. 21 develops a radial probability example and includes a marked graphing part.
- The density formulas and model assumptions apply to each problem's support. An expectation integral may require a separate convergence check.

## Chapter 8 Review and Problems Plus

| Component | Pages | Method boundary |
|---|---|---|
| Concept Check 1–10 | 621 / 653 | Recover the geometric Riemann-sum setups, force and moments, Pappus, surplus, flow and density interpretation. The page moves directly from this list to Review Exercises. |
| Review Exercises 1–23 | 621–622 / 653–654 | Integrate arc lengths or surface areas, analyze hydrostatic and centroid applications, and apply surplus, flow and probability formulas. Exs. 13–16 group centroid tasks. |
| Problems Plus 1–7 | 623 / 655 | Connect area, centroids, spherical zones, visibility and hydrostatic models. Problem 5 supplies variable density and develops the pressure relation in the task. |
| Problems Plus 8–13 | 624 / 656 | Design a submerged plate, reason about balance, and use plane area as probability in Buffon’s needle problems. Problem 12 extends Problem 11 to a different range of needle length. Problem 13 asks for the centroid of an implicitly described ellipse. |

## Page checks

The Project panels on pp. 590, 597 and 608 each have their own geometry and instructions. The strip and slope labels in *Rotating on a Slant* need the diagram. Pages 613 and 621 switch from the preceding exercises to §8.5 or Review. The Chapter 8 Problems Plus heading opens directly with numbered problems. The final item is Problems Plus 13 on p. 624 / PDF 656. Chapter 9 opens on p. 625 / PDF 657.
