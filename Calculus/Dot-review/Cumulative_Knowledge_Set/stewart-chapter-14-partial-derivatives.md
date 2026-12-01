# Chapter 14 — Partial Derivatives

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 927–1026 / PDF pp. 959–1058. Add 32 to the printed number for the PDF page. **A** records what is available after the section text. **B** records exercises, Projects, and results established only after the relevant work. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §14.1 Functions of Several Variables | 928 / 960 | 1–76, 939–943 / 971–975 |
| §14.2 Limits and Continuity | 943 / 975 | 1–46, 950–951 / 982–983 |
| §14.3 Partial Derivatives | 951 / 983 | 1–105, 963–967 / 995–999 |
| §14.4 Tangent Planes and Linear Approximations | 967 / 999 | 1–46, 974–976 / 1006–1008 |
| §14.5 The Chain Rule | 977 / 1009 | 1–59, 983–986 / 1015–1018 |
| §14.6 Directional Derivatives and the Gradient Vector | 986 / 1018 | 1–70, 996–999 / 1028–1031 |
| §14.7 Maximum and Minimum Values | 999 / 1031 | 1–60, 1007–1010 / 1039–1042 |
| §14.8 Lagrange Multipliers | 1011 / 1043 | 1–50, 1017–1018 / 1049–1050 |

## §14.1 Functions of Several Variables

**A.** The domain contains input tuples for which the formula or model makes sense, and the range contains realized scalar outputs (pp. 928–931). For two variables use a graph in three dimensions, traces, or the level curves $f(x,y)=k$ (pp. 931–938). For three variables use domains in space and level surfaces. A contour spacing suggests a rate only with known coordinates and contour increments.

**B.** Exs. 1–34 combine values, domains and representations. Exs. 35–66 include contour and model interpretations. Exs. 67–76 extend to level surfaces and several inputs. Graphing a level set does not determine the full graph without additional level values or other information.

## §14.2 Limits and Continuity

**A.** A limit requires control as the point approaches through the domain from every admissible direction (pp. 943–945). Two admissible paths with different limits disprove existence, while agreement on selected paths leaves the general limit to be proved (pp. 945–947, Examples 1–4). Use limit laws, estimates and squeezing to prove limits, and use continuity of well-defined compositions on their domains (pp. 947–950). At the origin polar coordinates can help when the bound is uniform in angle.

**B.** Exs. 1–20 exercise limits and domains of continuity. Exs. 21–46 include piecewise definitions, path constructions and proofs. A formula at the target point matters for continuity, and the punctured neighborhood determines the limit.

## §14.3 Partial Derivatives

**A.** Vary one input and hold the others fixed to define a partial derivative (pp. 951–956). It is the slice slope or the local rate in that input’s units. Use ordinary derivative rules with held variables constant. Implicitly defined quantities require tracking which variable is held fixed (p. 957, Example 5). Iterated partials keep their specified order. Under Clairaut’s continuity conditions the mixed partials agree (pp. 958–960). The PDE examples check candidate functions against the stated equations.

**B.** Exs. 1–41 move between graphical, numerical and symbolic evidence. Exs. 42–79 include higher and mixed derivatives and implicit dependence. Exs. 80–105 include applications, modeled PDEs and proof cases. Review the order of differentiation and the continuity assumptions before interchanging mixed partials.

## §14.4 Tangent Planes and Linear Approximations

**A.** For a differentiable graph $z=f(x,y)$, the tangent plane and linearization at $(a,b)$ use $f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b)$ (pp. 967–971). Differentiability means the error after subtracting the linear term is small relative to the length of the input increment. Continuous partials in a neighborhood give the section’s sufficient condition (pp. 971–972). With given increments, $dz=f_x\,dx+f_y\,dy$ approximates actual change. Error estimates depend on units and the input tolerances (pp. 972–974).

**B.** Exs. 1–18 find tangent planes and verify linear approximations. Exs. 19–42 estimate changes and uncertainties or infer a tangent plane from curve data. Exs. 43–44 explicitly verify differentiability via the definition; Exs. 45–46 investigate differentiability and continuity conditions. The **Applied Project *The Speedo LZR Racer*** (pp. 976–977 / PDF 1008–1009) supplies a drag model and asks students to connect model sensitivity to observed performance. The chart and assumptions belong to the Project.

## §14.5 The Chain Rule

**A.** For $z=f(x,y)$ with $x,y$ functions of $t$, sum $f_x\,dx/dt+f_y\,dy/dt$ when the functions are differentiable and derivatives are evaluated at the corresponding points (pp. 977–979). For several independent inputs, take one input at a time and sum contributions along every dependency path (pp. 979–982). The implicit formulas on pp. 982–983 follow by differentiation and division by the appropriate nonzero partial, under the relevant local differentiability assumptions.

**B.** Exs. 1–12 prescribe one- and two-input versions of the Chain Rule. Exs. 13–54 use dependency data, implicit relations or repeated differentiation. Exs. 55–59 finish the synthesis. The notation for a partial derivative depends on which variables are held fixed.

## §14.6 Directional Derivatives and the Gradient Vector

**A.** A unit direction $\mathbf u$ gives a rate per unit distance. When $f$ is differentiable, $D_{\mathbf u}f=\nabla f\cdot\mathbf u$ (pp. 986–991). The maximum rate is $|\nabla f|$ in its direction when the gradient is nonzero, and the minimum is its negative in the opposite direction (pp. 991–993). Along a smooth level set the gradient is orthogonal to its tangent directions. At a regular level surface $F=k$, a nonzero gradient is a normal vector used for the tangent plane and normal line (pp. 993–996).

**B.** Exs. 1–34 estimate and compute directions and rates, including maximum-rate problems. Exs. 35–53 apply gradients to models and geometry. Exs. 54–70 extend tangent, normal and proof problems. A zero gradient gives zero first-order change in all directions and supplies no distinguished normal.

## §14.7 Maximum and Minimum Values

**A.** For an interior differentiable extremum both first partials vanish. Include points where a first partial fails to exist as candidates (pp. 999–1001). For a twice continuously differentiable function near a stationary point, write $D=f_{xx}f_{yy}-f_{xy}^2$. Positive $D$ with positive $f_{xx}$ gives a local minimum and with negative $f_{xx}$ gives a local maximum. Negative $D$ gives a saddle, while zero $D$ leaves classification open (pp. 1001–1005). On a closed bounded domain, a continuous function attains both absolute extrema. Check interior candidates and the whole boundary, including corners and endpoints (pp. 1005–1007).

**B.** Exs. 27–30 specify technology-assisted investigation, and 31–38 ask for absolute extrema on given regions. Later exercises use geometric constraints and least squares, with the normal equations developed in Ex. 59. The **Applied Project *Designing a Dumpster*** (p. 1010 / PDF 1042) develops a cost model using observations and supplied fabrication assumptions. The **Discovery Project *Quadratic Approximations and Critical Points*** (pp. 1010–1011 / PDF 1042–1043) extends the Chapter 11 Taylor polynomial to two variables and relates the quadratic part to classification.

## §14.8 Lagrange Multipliers

**A.** On a regular equality constraint $g=k$, interior constrained extrema satisfy $\nabla f=\lambda\nabla g$ when $\nabla g\ne0$. Solve together with the constraint and compare values (pp. 1011–1015). For two regular constraints, the objective gradient is in the span of the constraint gradients under the independence condition (pp. 1015–1017). Assess existence separately and handle endpoints, singularities and inequality boundaries as their geometry requires.

**B.** Exs. 1–30 solve one or more constraint equations or compare extrema. Exs. 31–43 explicitly give alternate solutions to earlier §14.7 tasks. Exs. 44–50 extend constraint reasoning. Ex. 50 uses two normalization constraints to obtain Cauchy–Schwarz. The **Applied Project *Rocket Science*** (pp. 1019–1020 / PDF 1051–1052) uses an idealized multistage constrained-minimization model and changes variables before using multipliers. The **Applied Project *Hydro-Turbine Optimization*** (pp. 1020–1021 / PDF 1052–1053) supplies power functions and feasible ranges and compares which operating configurations are feasible. Its active-bound and operating-case checks belong to the Project.

## Review and Problems Plus

- **Concept Check 1–19 and True-False Quiz 1–12, pp. 1021–1022 / PDF 1053–1054.** Review representations, limits, partial derivatives, linearization, gradient and extremum hypotheses. Explain decisions or give counterexamples.
- **Review Exercises 1–65, pp. 1022–1024 / PDF 1054–1056.** Move from domains, contours and limits to derivative, tangent plane, directional-rate and optimization tasks.
- **Problems Plus 1–8, pp. 1025–1026 / PDF 1057–1058.** Synthesize models, extrema and proof. Problem 6 uses an iterative intersection computation, while Problem 8 explicitly points to §12.3 Ex. 61 for Cauchy–Schwarz.

The p. 1010 page image separates §14.7 exercises and two distinct Projects. The final optimization Project continues above the Review on p. 1021. The last item is Problems Plus 8 on p. 1026 / PDF 1058. Chapter 15 starts on p. 1027 / PDF 1059.
