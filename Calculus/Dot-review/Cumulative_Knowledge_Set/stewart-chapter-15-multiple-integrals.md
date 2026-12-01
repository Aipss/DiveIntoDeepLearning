# Chapter 15 — Multiple Integrals

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 1027–1106 / PDF pp. 1059–1138. Add 32 to the printed number for the PDF page. **A** is the exercise baseline after the section text. **B** identifies required methods and developments after the relevant work. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §15.1 Double Integrals over Rectangles | 1028 / 1060 | 1–52, 1039–1040 / 1071–1072 |
| §15.2 Double Integrals over General Regions | 1041 / 1073 | 1–70, 1048–1050 / 1080–1082 |
| §15.3 Double Integrals in Polar Coordinates | 1050 / 1082 | 1–41, 1054–1056 / 1086–1088 |
| §15.4 Applications of Double Integrals | 1056 / 1088 | 1–33, 1064–1066 / 1096–1098 |
| §15.5 Surface Area | 1066 / 1098 | 1–24, 1068–1069 / 1100–1101 |
| §15.6 Triple Integrals | 1069 / 1101 | 1–55, 1077–1079 / 1109–1111 |
| §15.7 Triple Integrals in Cylindrical Coordinates | 1080 / 1112 | 1–31, 1083–1084 / 1115–1116 |
| §15.8 Triple Integrals in Spherical Coordinates | 1085 / 1117 | 1–49, 1089–1091 / 1121–1123 |
| §15.9 Change of Variables in Multiple Integrals | 1092 / 1124 | 1–28, 1100 / 1132 |

## §15.1 Double Integrals over Rectangles

**A.** Subdivide into small rectangles and sum $f(x_{ij}^*,y_{ij}^*)\Delta A$ (pp. 1028–1032). A nonnegative integrand gives volume under its graph, and signed values give net volume. The Midpoint Rule uses each subrectangle’s center. Fubini’s Theorem for continuous functions over a rectangle permits either iterated order (pp. 1033–1037). Integrate the inner variable first with the outer one fixed. Divide the double integral by area for the average value (pp. 1037–1039).

**B.** Exs. 1–8 use sums or sampled data, 9–11 identify geometric volume, and 15–26 explicitly calculate iterated integrals. Later items apply Fubini and averaging. Ex. 52 compares Fubini and Clairaut, then uses an integral-defined function. Follow prescribed sample points even when exact integration is possible.

## §15.2 Double Integrals over General Regions

**A.** Extend the integrand by zero to a containing rectangle for the definition (pp. 1041–1042). A type I region uses vertical slices between functions of $x$ and type II uses horizontal slices between functions of $y$ (pp. 1042–1046). For reversal, redraw the domain and determine new limits, subdividing it where the active boundary changes. Positivity, linearity, additivity and region comparisons require their stated domain and sign conditions (pp. 1046–1048).

**B.** Exs. 13–16 explicitly ask for both descriptions or orders and 23–32 find volumes. Later items estimate, reverse order and reason about bounds or symmetry. Intersections and inequalities define the domain before the integration order is chosen.

## §15.3 Double Integrals in Polar Coordinates

**A.** Annular-sector sums give $dA=r\,dr\,d\theta$ for nonnegative $r$ (pp. 1050–1053). Substitute $x=r\cos\theta$ and $y=r\sin\theta$ in the integrand, and describe the region by radial bounds over angular intervals. Split where the inner or outer boundary changes. Use a trace that covers the region once. Examples on pp. 1053–1054 apply the change to circular domains or volume.

**B.** Exs. 1–4 ask for an appropriate coordinate choice, while 7–14 explicitly change to polar. Exs. 15–41 combine areas, volumes, symmetry and estimates. Ex. 40 develops the Gaussian integral by comparing expanding regions, and Ex. 41 explicitly reuses its result. Include the extra radial factor even when radii already occur in the integrand.

## §15.4 Applications of Double Integrals

**A.** Integrate density over the lamina for mass. Integrating density times $y$ gives moment about the $x$-axis, and density times $x$ gives moment about the $y$-axis (pp. 1056–1060). Divide first moments by nonzero mass for the center. Moments of inertia weight by squared distance to the named axis. For a joint density, use a nonnegative density of total mass 1, integrate over the event region for probability, and use coordinate weights for expectations (pp. 1061–1064).

**B.** Exs. 3–10 ask for mass and center of mass, with later tasks adding inertia and joint densities. Density that varies across a region must enter both its mass and its moments. Keep event inequalities in probability tasks.

## §15.5 Surface Area

**A.** For the smooth graph $z=f(x,y)$ over $D$, the area element is $\sqrt{1+f_x^2+f_y^2}\,dA$ (pp. 1066–1068). It comes from approximating patches with tangent-plane pieces. Project to the plane matching the graph and write separate patches when one graph cannot cover the surface.

**B.** Exs. 1–12 seek area and 13–14 specify numerical precision. Later exercises extend geometry and method choice. The bounds describe the projection while the factor accounts for slope.

## §15.6 Triple Integrals

**A.** A box sum uses $\Delta V$ and yields iterated integration under the stated hypotheses (pp. 1069–1071). For general solids, choose a projection and describe the remaining variable between bounding surfaces (pp. 1071–1075). Reordering can require splitting the projected region. Integrating 1 gives volume, integrating density gives mass, and weighted integrals give moments and averages (pp. 1075–1077).

**B.** Exs. 3–18 evaluate integrals, 19–22 specify triple integrals for volume, and 29–36 use different orders or rewrite the same region. Later tasks apply geometry, mass and averages. The **Discovery Project *Volumes of Hyperspheres*** (p. 1080 / PDF 1112) supplies a progression from circle and sphere to four and general dimensions, with a table reference and even/odd cases as stated. It precedes §15.7.

## §15.7 Triple Integrals in Cylindrical Coordinates

**A.** Use planar polar coordinates for the projection and retain $z$. The volume element is $r\,dz\,dr\,d\theta$ in the displayed order (pp. 1080–1083). Translate the solid, projection and density into the new coordinates. Bounds in $z$ can depend on the radial and angular variables.

**B.** Exs. 1–18 convert or sketch coordinates and set up solids. Exs. 19–31 use the geometry in calculations and applications. The **Discovery Project *The Intersection of Three Cylinders*** (pp. 1084–1085 / PDF 1116–1117) uses the drawn solid to derive volume, graph intersections with CAS in Problem 3, and examine changes in one cylinder’s radius. Problem 5 requests setup only.

## §15.8 Triple Integrals in Spherical Coordinates

**A.** Stewart measures $\phi$ from the positive $z$-axis and $\theta$ in the $xy$-plane. Use $z=\rho\cos\phi$, $r=\rho\sin\phi$ and $dV=\rho^2\sin\phi\,d\rho\,d\phi\,d\theta$ in the displayed order (pp. 1085–1089). Cones can fix $\phi$, spheres can fix $\rho$, and half-planes can fix $\theta$. Translate off-center boundaries into equations and check which radial interval belongs to the solid.

**B.** Exs. 1–10 convert points or surfaces and later groups set up and evaluate volume integrals. Exs. 35–40 allow a coordinate choice, while 41–43 explicitly change to spherical coordinates. The **Applied Project *Roller Derby*** (p. 1092 / PDF 1124) supplies a rolling-energy model and derives a time comparison using the appropriate moments of inertia and the chapter’s integral methods. §15.9 opens below it.

## §15.9 Change of Variables in Multiple Integrals

**A.** Represent a region as the image of a convenient parameter region and transform both the integrand and bounds. The area scale is the absolute Jacobian determinant $|\partial(x,y)/\partial(u,v)|$ (pp. 1092–1098). Use the theorem’s differentiability, one-to-one, and nonzero-Jacobian conditions on the relevant interiors. The three-variable analogue uses the corresponding $3\times3$ determinant and its absolute value (pp. 1098–1100). Distinguish the Jacobian of the forward map from that of the inverse.

**B.** Exs. 1–6 compute Jacobians, 7–10 find images, and 11–14 recover useful transformations. Exs. 15–20 give the transformation. Later cases combine method selection and geometric applications. Check any exceptional boundary or coordinate singularities in the setup.

## Review and Problems Plus

- **Concept Check 1–10 and True-False Quiz 1–9, p. 1101 / PDF 1133.** Explain definitions, order changes, geometric factors, densities and Jacobians. Justify decisions or give counterexamples.
- **Review Exercises 1–60, pp. 1102–1104 / PDF 1134–1136.** Combine estimates, geometric bounds, order changes, coordinate methods, volumes, and physical or probability interpretations.
- **Problems Plus 1–13, pp. 1105–1106 / PDF 1137–1138.** Combine slicing, coordinate changes, estimates, and proofs. Problems 5–7 link geometric series to improper multiple integrals. Problem 6 supplies a rotation for an exact sum. Problem 9 expresses Laplace’s equation in other coordinates with Chain Rule reasoning. Problem 12 treats a double Riemann-sum limit, and Problem 13 uses a plane cut through an ellipsoid.

The rendered pages distinguish the three Project panels, including the §15.7–§15.8 boundary on p. 1085 and §15.8–§15.9 boundary on p. 1092. The final item is Problems Plus 13 on p. 1106 / PDF 1138. Chapter 16 opens on p. 1107 / PDF 1139.
