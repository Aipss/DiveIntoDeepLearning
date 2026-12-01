# Chapter 2 — Derivatives

James Stewart, *Calculus*, 8th edition, copyright 2016. Chapter 2 runs from printed pp. 105–202, or PDF pages 137–234 in the supplied file. The next chapter starts on p. 203 / PDF 235. Page pairs below use **printed page / PDF page**, counting the first PDF page as 1. In this chapter, add 32 to any printed page to recover the PDF page. Appendix pages keep their printed A-prefix.

## How to use this record

- **A — After the section text.** This is the baseline for the section exercises. Earlier material remains available under its original assumptions. An explicit instruction such as “from first principles” still determines the method for that exercise.
- **B — After the relevant exercises or Project.** A conclusion developed by an exercise becomes available after it has been established, subject to any later instruction to prove it again. During the exercise, it is the target. A model, definition, formula, or tool instruction supplied by a prompt is available within its stated scope.
- **Progress.** Textbook coverage reaches §2.9, Chapter 2 Review, and Problems Plus 28. This records textbook scope. Personal completion is unverified except for the stated decision to defer the §2.1 Writing Project. Notebook calibration was skipped as requested.
- **Starting inventory.** Chapter 1 supplies functions and composition (§1.3), secants and tangent estimates (§1.4), one-sided and two-sided limits, limit laws and the Squeeze Theorem (§§1.5–1.6), continuity (§1.8), and radian-angle conventions in Appendix D as referenced by the book. §1.4 motivates slope and velocity. Chapter 2 supplies the general differentiation rules.

## Location and progress index

| Textbook section | Exposition | Exercises | Project or boundary |
|---|---|---|---|
| §2.1 Derivatives and Rates of Change | 106–113 / 138–145 | 1–61, 113–116 / 145–148 | Writing Project above §2.2 on 117 / 149 |
| §2.2 The Derivative as a Function | 117–125 / 149–157 | 1–65, 125–130 / 157–162 | §2.3 starts below the last exercises on 130 / 162 |
| §2.3 Differentiation Formulas | 130–140 / 162–172 | 1–110, 140–144 / 172–176 | Applied Project between Ex. 110 and §2.4 on 144 / 176 |
| §2.4 Derivatives of Trigonometric Functions | 144–150 / 176–182 | 1–58, 150–152 / 182–184 | §2.5 starts below the last exercises on 152 / 184 |
| §2.5 The Chain Rule | 152–158 / 184–190 | 1–90, 158–160 / 190–192 | Applied Project above §2.6 on 161 / 193 |
| §2.6 Implicit Differentiation | 161–166 / 193–198 | 1–62, 166–168 / 198–200 | Laboratory Project 168–169 / 200–201, then §2.7 |
| §2.7 Rates of Change in the Natural and Social Sciences | 169–177 / 201–209 | 1–36, 178–181 / 210–213 | §2.8 starts below Exs. 35–36 on 181 / 213 |
| §2.8 Related Rates | 181–185 / 213–217 | 1–50, 185–188 / 217–220 | §2.9 starts below Exs. 48–50 on 188 / 220 |
| §2.9 Linear Approximations and Differentials | 188–192 / 220–224 | 1–42, 192–194 / 224–226 | Laboratory Project 194–195 / 226–227, then Chapter 2 Review |
| Chapter 2 Review and Problems Plus | Concept Check 1–12 and True-False Quiz 1–15, 195–196 / 227–228 | Review Exercises 1–92, 196–199 / 228–231 | Problems Plus worked example and Problems 1–28, 200–202 / 232–234 |

## §2.1 Derivatives and Rates of Change

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| A tangent at $P=(a,f(a))$ has slope given by the finite limit of secant slopes as the second point approaches $P$. Use the point and slope to write its line. | pp. 106–107, Eqs. 1–2 and Examples 1–2. The parabola and reciprocal examples take limits directly. The zoom illustration shows local appearance in an example. |
| Average velocity is displacement divided by elapsed time. Instantaneous velocity is the limit of average velocities. Velocity carries a sign and has distance-per-time units. | pp. 107–108, Example 3 and Eq. 3. |
| The derivative at a fixed number $a$ is $f'(a)=\lim_{h\to0}[f(a+h)-f(a)]/h$, when this limit exists. Equivalently let $x=a+h$ and use $[f(x)-f(a)]/(x-a)$. | p. 109, Definitions 4–5 and Example 4. Example 5 uses the resulting slope for a tangent on p. 110. |
| For general dependent and independent variables, $\Delta y/\Delta x$ measures average rate. Its limit at the specified input gives the instantaneous rate in output units per input unit. | pp. 110–113, Eq. 6 and Examples 6–7. Example 6 interprets a derivative of cost. Example 7 estimates the derivative from tabulated debt data. |

### B — After the relevant work

- **Exs. 1–10, p. 113.** Work from slope estimates and the limit definition to tangent lines. **Exs. 11–16, pp. 113–114** move to average and instantaneous velocity. **Exs. 17–26, p. 114** use graphical slopes, tangent data, or sketches.
- **Exs. 27–36 and 37–42, pp. 114–115.** The first group computes the derivative at a specified input using the definition. The second recovers a function and evaluation point from a difference quotient. A simplified expression still needs to be identified as a limit.
- **Exs. 43–58, pp. 115–116.** Apply and interpret rates in context. The salmon graph in Ex. 58 connects to the chapter opener. Treat graph-based values as estimates and state the units, the input, and the sign.
- **Exs. 59–60, p. 116.** The piecewise functions require the quotient at zero. Their related oscillations can lead to different existence results. **Ex. 61** has three graphing and zoom subparts. Estimates from the successive windows are provisional. A direct calculation, if used to verify them, is an independent check.
- **Writing Project — *Early Methods for Finding Tangents*, p. 117 / PDF 149, upper panel.** The Project asks the reader to compare the §2.1 tangent method with Fermat's or Barrow's method using at least one listed reference. Its test case is the tangent to $y=x^3+2x$ at $(1,3)$. The historical method is a research target within this Project. Personal status is **deferred**.

## §2.2 The Derivative as a Function

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| Let the evaluation point vary in the difference quotient. The derivative function assigns $f'(x)$ at each input where the limit exists. Read its value as the slope on the original graph. | pp. 117–119, Eqs. 1–2 and Examples 1–3. Example 1 constructs a slope graph. Example 3 computes the derivative of $\sqrt{x}$ on $(0,\infty)$. |
| Prime and Leibniz notations identify the differentiated function and variable. Differentiability at a point means a finite derivative exists there. Interval differentiability is stated on the open intervals given in the definition. | pp. 120–121, Definition 3 and Example 4. |
| Differentiability at $a$ implies continuity there. The proof factors the difference into the difference quotient times the input increment, using the Chapter 1 Product Law for limits. | pp. 121–122, Theorem 4 and proof. Example 5 and the following printed Note show that $\lvert x\rvert$ at zero supplies a counterexample to the converse. |
| Corners, discontinuities, and vertical tangents are illustrated as failures of finite differentiability. Graphs can suggest where to check. Higher derivatives mean successive differentiations wherever each derivative exists. | pp. 121–125, Figures 5–9 and Examples 6–7. If the original function gives position as a function of time, the second derivative is acceleration. |

**Margin Note.** The problem-solving note beside the proof on p. 122 connects a known limit to the quantity the proof needs. It points to *Principles of Problem Solving* on p. 98. The theorem's mathematical conclusion is in the main proof. The historical column beside derivative notation on p. 120 supplies context.

### B — After the relevant work

- **Exs. 1–18, pp. 125–127.** Read slopes and sketch derivative functions from graphs. Exercises that ask readers to guess a power pattern give an exploration. The general rule comes from §2.3.
- **Exs. 19–29, pp. 127–128.** The group asks for the derivative from the definition and for the domains of the original and derivative functions. **Exs. 30–50, pp. 128–129** compare algebraic, graph, or data results and assess differentiability. Where a graphing check is requested, use it alongside the specified analytic work.
- **Exs. 51–60, pp. 129–130.** Compute or interpret successive derivatives and use graph or piecewise information. Exs. 51–52 explicitly use the definition for the first and second derivative.
- **Ex. 61, p. 129** develops the derivative parity of even and odd functions. **Ex. 62, p. 130** supplies left- and right-hand derivative definitions for its subparts. For a piecewise join, the finite one-sided derivative limits must agree. **Exs. 63–65, p. 130** apply graphical reasoning and tangent geometry before §2.3 begins lower on the page.

## §2.3 Differentiation Formulas

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| The derivative of a constant is zero. For positive integer $n$, $(x^n)'=nx^{n-1}$. | pp. 130–132, formula and proofs by factoring and by the Binomial Theorem, then Example 1. |
| Constant multiples, sums, and differences differentiate term by term for differentiable functions. | pp. 132–135, proofs for constant multiple and sum, difference by linearity, and Examples 2–5. Polynomial tangent, velocity, and acceleration work is now available through these rules. |
| $(fg)'=f'g+fg'$ and $(f/g)'=(f'g-fg')/g^2$ for differentiable factors, with $g\ne0$ for the quotient. | pp. 135–137, proofs and Examples 6–8. The proofs use the continuity that differentiability supplies. |
| Negative integer powers are derived with the Quotient Rule on their nonzero domain. The General Power Rule is stated for real exponents where the relevant real powers and derivative are defined. Check domain and differentiability, especially at zero or negative bases. | pp. 137–138, Examples 9–11. The text points to §2.6 Ex. 48 for the rational-power argument and Chapter 6 for the general real-exponent proof. The statement is available here for applicable calculations. |
| A normal is perpendicular to the tangent. For a finite nonzero tangent slope $m$, the normal slope is $-1/m$. Handle horizontal and vertical lines geometrically. A prescribed parallel tangent imposes equality of slopes. | p. 139, Examples 12–13. |

**Margin Notes.** Beside Example 8 on p. 137 the note suggests graphing the function and derivative as a reasonableness check. Beside Example 11 on p. 138 the note clarifies that $a$ and $b$ are constants.

### B — After the relevant work

- **Exs. 1–50, pp. 140–141.** Rule practice includes alternate routes (such as simplifying first), determining derivatives from first principles where directed, and graph or zoom checks in Exs. 49–50. Match the method to the individual prompt.
- **Exs. 51–86, pp. 141–143.** Work with tangent and normal conditions, higher derivatives, application units, and derivatives from numerical or abstract data. When a line must pass through an external point, treat the tangency coordinate as unknown.
- **Exs. 87–110, pp. 143–144.** Develop extensions and synthesize rules with problem-specific conditions. Ex. 87 extends the Product Rule to three factors. Ex. 88 investigates higher derivatives of powers. Ex. 90 introduces the differential equation within its problem. Ex. 102 asks for second, third, and fourth derivatives of a product and a guess for the tenth derivative. The final four exercises precede the Project on p. 144.
- **Applied Project — *Building a Better Roller Coaster*, p. 144 / PDF 176, middle panel.** Problem 1 joins lines to a quadratic by matching height and slope at the two joins. Problem 2 places cubic transitions between the lines and the inner quadratic and asks for matching values, first derivatives, and second derivatives. The matching conditions belong to the Project. The graphing mark is at 1(c), and the CAS mark is at 2(b).

## §2.4 Derivatives of Trigonometric Functions

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| The trigonometric derivative formulas use radian inputs. Sine and cosine are continuous on the real line, and the other trigonometric functions are continuous on their own domains. | p. 144 below the roller-coaster Project. The sidebar refers readers to Appendix D, *Trigonometry*, pp. A24–A33 / PDF 1278–1287. |
| $\lim_{h\to0}\sin h/h=1$ and $\lim_{h\to0}(\cos h-1)/h=0$. For positive small angles, the geometry gives $\cos h<\sin h/h<1$. Squeezing and evenness give the two-sided limit. The second limit follows by multiplying by the conjugate factor and using the first. | pp. 145–146, geometric proof and limit calculations. Appendix F, p. A43 / PDF 1297, provides the supplementary justification for the arc inequality using the later arc-length definition. |
| Derivatives of $\sin,\cos,\tan,\cot,\sec,\csc$ are respectively $\cos x,-\sin x,\sec^2 x,-\csc^2 x,\sec x\tan x,-\csc x\cot x$ on their domains. | pp. 145–148, difference-quotient proof for sine and tangent derived by quotient. Exs. 17–20 assign the remaining derivative proofs. |
| Combine trig derivatives with linear, product, and quotient rules. Successive derivatives yield periodic sign and function patterns. Special trig limits can be used with algebraic factoring and the Squeeze Theorem. | pp. 147–150, Examples 1–6. Example 3 uses a displacement model with a radian input and illustrates successive derivatives for velocity and acceleration. §2.5 supplies the general rule for composite inputs. |

**Margin Note.** The note beside the cosine-limit calculation on p. 146 explains the multiplication by $\cos h+1$. The adjacent geometric diagram and its labels belong to Figure 2.

### B — After the relevant work

- **Exs. 1–16 and 17–20, p. 150.** Routine calculations use the stated rules. Exs. 17–19 ask for remaining trig derivative proofs and Ex. 20 specifies the difference-quotient proof for cosine. The requested proof determines which previously stated formula can serve as a premise.
- **Exs. 21–38, pp. 150–151.** Tangent, graph, and motion applications use trig derivatives and higher derivatives. **Exs. 39–50, pp. 151–152** practice limits and squeeze reasoning.
- **Exs. 51–58, pp. 151–152.** Develop higher-order patterns and use derivative conditions, geometry, and limits. Finish these above the §2.5 heading.

## §2.5 The Chain Rule

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| For $F=f\circ g$, if $g$ is differentiable at $x$ and $f$ is differentiable at $g(x)$, then $F'(x)=f'(g(x))g'(x)$. The equivalent Leibniz notation is $dy/dx=(dy/du)(du/dx)$, with the outer derivative evaluated at the inner value. | pp. 152–154, statement, notation, Examples 1–2. Example 2 distinguishes $\sin(x^2)$ from $\sin^2 x$. |
| For a power of a differentiable input $g$, apply $[g(x)^n]'=n g(x)^{n-1}g'(x)$ where the outer power is differentiable at $g(x)$. Repeated composition contributes a factor for each differentiable layer. | pp. 154–157, the power rule for a composite and Examples 3–8. Product or quotient operations still have their own rules. |
| The heuristic product of difference quotients can encounter $\Delta u=0$. The full proof writes the change in a differentiable function as its linear term plus $\varepsilon$ times the input increment, defining the error factor to be zero at a zero increment. This gives a limit proof that covers the zero-increment case. | p. 153 for the heuristic and pp. 157–158 for the complete proof in the section text. |

**Margin Note.** The James Gregory sidebar on p. 153 is historical. The zero-increment issue is explained in the proof discussion in the main text.

### B — After the relevant work

- **Exs. 1–6 and 7–46, p. 158.** First identify layers and differentiate the composition as instructed, then work through routine and nested composites. **Exs. 47–60, pp. 158–159** add second derivatives, tangents, and graphical checks.
- **Exs. 61–74, p. 159.** Evaluate outer derivatives at the inner input when using supplied values, tables, or graphs. Ex. 64 explicitly reuses Ex. 63. The final group seeks higher-derivative patterns.
- **Exs. 75–80, pp. 159–160.** Apply the rule to supplied models. Ex. 78 refers to the daylight model in §1.3 Example 4. Exs. 79–80 preview change through an intermediate variable. **Exs. 81–82, p. 160** are CAS exercises with interpretation and comparison subparts.
- **Exs. 83–90, p. 160.** Prove parity and an alternative Quotient Rule, work with degree-angle scaling and absolute values, and derive higher composite derivatives. Ex. 87 establishes the $\pi/180$ factor for degree-valued input. Ex. 90 calls for a third-derivative formula analogous to Ex. 89's second-derivative formula.
- **Applied Project — *Where Should a Pilot Start Descent?*, p. 161 / PDF 193, upper panel.** Fit a cubic path from height and slope conditions at touchdown and cruise. Use constant horizontal speed and two time differentiations to derive the vertical-acceleration bound. The minimum-distance calculation depends on the Project's model and consistent units. Problem 4 is marked for graphing.

## §2.6 Implicit Differentiation

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| A relation in $x,y$ can determine multiple local branches. For a branch taken to be differentiable with $y=y(x)$, differentiate both sides with respect to $x$, apply the Chain Rule to terms in $y$, and collect the terms in $y'$. | pp. 161–164, Examples 1–3. The circle can be checked against an explicit branch. The folium illustrates computing tangent slopes without solving explicitly for $y$. |
| An algebraic slope formula applies where the branch and derivative exist and the divisor used to solve for $y'$ is nonzero. Check the original relation and the geometry when the divisor vanishes. An implicit equation alone can contain more than one branch. | pp. 162–164, assumptions and examples. A general theorem guaranteeing the existence of local implicit functions is outside the section's presentation. |
| Differentiate a slope equation again to compute $y''$, then substitute the known first derivative where useful. | pp. 165–166, Example 4 and its curve illustration. |

### B — After the relevant work

- **Exs. 1–22, p. 166.** The first four compare implicit and explicit routes. Then compute derivatives of equations or evaluate them using point data. **Exs. 23–24** explicitly make $y$ independent and call for $dx/dy$. **Exs. 25–40, pp. 166–167** use tangents and higher derivatives. Verify the required differentiation variable before substituting coordinates.
- **Exs. 41–48, pp. 167–168.** Use graphs or implicit slopes for geometric problems. Exs. 41–42 are marked CAS and Ex. 43 refers to the lemniscate in Ex. 31. Ex. 48 starts near the bottom of p. 167 and continues on p. 168. It asks readers to recover the rational Power Rule from $y^q=x^p$ using implicit differentiation, with the differentiable-power setting stipulated in the prompt and the algebra restricted to where the division is valid.
- **Exs. 49–54, p. 168.** The group heading for Exs. 49–52 defines orthogonal curves and orthogonal trajectories. Exs. 53–54 extend that idea. At a claimed intersection, verify both curve equations and the perpendicularity of the tangents. **Exs. 55–62** apply the method to supplied models and geometric constraints. Ex. 55 keeps temperature constant when differentiating volume with respect to pressure. Ex. 61 supplies the Bessel equation as data.
- **Laboratory Project — *Families of Implicit Curves*, pp. 168–169 / PDF 200–201.** The CAS mark applies to the Project. Problem 1 varies a parameter and compares intersections, with zooming suggested when needed. Problem 2 investigates a different family, requests an algebraic explanation for the special case $c=-1$, and compares the implicit derivative with the graph. The screen observation is evidence to investigate. The algebraic verification remains part of the task.

## §2.7 Rates of Change in the Natural and Social Sciences

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| A derivative measures a local rate with respect to the specified input. Its units are output units divided by input units. For motion on a line, $v=s'$, speed is $\lvert v\rvert$, and $a=v'=s''$. Away from zero velocity, equal signs of velocity and acceleration give increasing speed, and opposite signs give decreasing speed. | pp. 169–171, rate recap, Figure 1 and Example 1. Interpret points where velocity vanishes using behavior on the neighboring intervals. |
| With accumulated mass $m(x)$, linear density is $dm/dx$. With accumulated charge $Q(t)$, current is $dQ/dt$. Reaction rate uses the time derivative of the concentration specified in the model. | pp. 171–173, Examples 2–4. Each derivative has units tied to the measured quantity and its input. |
| Isothermal compressibility is $-V^{-1}dV/dP$ at fixed temperature. Population growth rate is $dn/dt$. A blood-velocity gradient in the supplied laminar model differentiates velocity with respect to distance from the axis with other parameters fixed. | pp. 173–176, Examples 5–7. These are interpretations of supplied models. |
| Marginal cost at output $x$ is $C'(x)$. In the smooth cost model this approximates the extra cost for one additional item, which is exactly $C(x+1)-C(x)$. | pp. 176–177, Example 8, whose calculation spans both pages. The ensuing text names other marginal functions and points forward to Chapter 3 for optimization. |

### B — After the relevant work

- **Exs. 1–10, p. 178.** Work with position, velocity, speed, and acceleration from formulas and graphs. For total distance, break up the interval wherever direction reverses.
- **Exs. 11–24, pp. 178–179.** Interpret rates and apply given measurement models. Exs. 19, 23, and 24 refer back to the current, compressibility, or reaction examples. Match a sign and unit to the specific derivative requested.
- **Exs. 25–36, pp. 179–181.** Use supplied data and application models. Ex. 27 refers to the laminar-flow law in Example 7. Exs. 35–36 are still §2.7 exercises on the top of p. 181. Model-specific assumptions belong to their own exercises.

## §2.8 Related Rates

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| Treat the varying quantities as functions of time. Choose a relation among them, use the Chain Rule or implicit differentiation with respect to time, and then substitute values and signed rates for the requested instant. Constants of the model can enter the relation before differentiation. | pp. 181–184, Examples 1–3 and the problem-solving strategy. Example 1 relates sphere radius and volume, Example 2 uses the fixed-length ladder, and Example 3 uses similar triangles to eliminate a variable. |
| A useful diagram or coordinate choice identifies the distance, angle, and time origin. When angles vary, use radian rates in the calculus formulas. | pp. 184–185, Examples 4–5. The two-car problem uses relative positions, and the searchlight problem relates the light angle to position on the wall. |

### B — After the relevant work

- **Exs. 1–12, p. 185.** Use geometry or an equation supplied in the problem. **Exs. 13–16, pp. 185–186** share a structured prompt for identifying given and unknown rates, drawing the model, writing a relation, and differentiating. That shared checklist applies to those four problems.
- **Exs. 17–29, p. 186.** Use changing distances, proportions, and volumes. Ex. 25 distinguishes input flow from net accumulation by giving leakage. Similarity or a cross-section can reduce the number of variables in a tank problem.
- **Exs. 30–36, p. 187.** Use angular and linear rates and examine limiting behavior. **Ex. 34, p. 187** asks for a critique of Example 2's ladder model. For the ladder with the foot moving outward at a fixed positive rate, $y'=-xx'/y$ tends to $-\infty$ as $y\to0^+$. At $y=0$ this expression is undefined. The unbounded prediction makes the prescribed constant-speed, wall-contact model unsuitable arbitrarily close to the ground. Ex. 36, marked for graphing, supplies the spherical-segment volume formula for use in its problem.
- **Exs. 37–50, pp. 187–188.** Work with relations supplied for gases, circuits, mechanical devices, and sight lines. **Ex. 38, p. 187** gives the adiabatic law $PV^{1.4}=C$. With $P,V>0$, differentiation yields $V'=-VP'/(1.4P)$, so a falling pressure gives a positive volume rate. Exs. 48–50 finish before the §2.9 heading on p. 188.

## §2.9 Linear Approximations and Differentials

### A — After the section text

| Knowledge and conditions | Location and role |
|---|---|
| If $f$ is differentiable at $a$, its linearization is $L(x)=f(a)+f'(a)(x-a)$. Use it near $a$, where the given function is defined. Choose the base point to simplify evaluation and make the input increment small. | pp. 188–189, definition and Example 1. Example 2 uses graphical tolerance bands to estimate an accuracy interval. |
| The independent differential $dx$ is assigned a value and $dy=f'(x)dx$. For $dx=\Delta x$, the actual increment is $\Delta y=f(x+\Delta x)-f(x)$. The picture compares the tangent-line increment with the actual change along the curve. | pp. 190–192, differential notation, Figure 5 and Example 3. |
| Propagate a small measurement error by the differential. Use the magnitude for an error-size estimate, divide by the nominal output for a relative error magnitude when the output is positive, and multiply by 100 for a percentage. | p. 192, Example 4 and the following Note. These estimates are first-order and require input units consistent with the formulas. |

### B — After the relevant work

- **Exs. 1–10, p. 192.** Find linearizations, estimate nearby values, and use graphing in the marked tolerance checks. **Exs. 11–22, p. 193** calculate differentials and compare $dy$ with $\Delta y$, using a diagram for Exs. 19–22.
- **Exs. 23–39, p. 193.** Approximate numerical values, explain near-equalities, estimate measurement errors, and establish differential rules. Exs. 27–28 use degree-valued target angles, so the angle increments for the standard derivative formulas must be in radians. Ex. 38 supplies a fourth-power model for comparing relative changes. Ex. 39 asks readers to establish the differential rules from the differentiation rules.
- **Exs. 40–42, pp. 193–194.** Ex. 40 verifies the small-angle approximation for sine and uses a graphing device in part (b) to check the stated percent accuracy. Exs. 41–42 estimate function values from a known base value and derivative information, then ask for the direction of error. Compare the relevant slopes to the slope at the base point.
- **Laboratory Project — *Taylor Polynomials*, pp. 194–195 / PDF 226–227.** The graphing mark is at the Project heading. Problems 1–4 construct and compare quadratic approximations using value, first-derivative, and second-derivative matching, including a specified graphical tolerance. Problem 5 develops the polynomial about $a$ with coefficients $f^{(k)}(a)/k!$ by matching derivatives through order $n$. Problem 6 compares several cosine Taylor polynomials on a prescribed window. After the Project, finite derivative matching and the polynomial formula are available results. General Taylor series convergence and remainder estimates are later topics.

## Chapter 2 Review

| Component | Location | Knowledge and method boundaries |
|---|---|---|
| Concept Check 1–12 | 195 / 227, below the Taylor project | Reconstruct the limit definitions, interpretations, differentiability implications, higher derivatives, rule statements, implicit differentiation, and linearization/differentials. The heading points to the back endpapers for the Concept Check answers. |
| True-False Quiz 1–15 | 196 / 228, upper portion | A decision must come with a justification or a counterexample as appropriate. Check theorem direction, product and chain rule structure, domain of radical derivatives, the meaning of the second derivative, and exact versus presumed identities. |
| Exercises 1–12 | 196–197 / 228–229 | Average and instantaneous rates, derivative graphs, recognition of definitions, context, and first principles. Ex. 8 continues across the page turn. Exs. 10–11 explicitly require first principles and Ex. 12(a) explicitly requires the definition. |
| Exercises 13–50 | 197 / 229 | Mixed ordinary and implicit differentiation, higher derivatives, limits, and tangent lines. By this stage the appropriate rules from §§2.3–2.6 are available whenever the individual prompt permits them. In Exs. 49–50, find both tangent and normal lines. |
| Exercises 51–76 | 197–198 / 229–230 | Tangent and normal conditions, identities, derivative data, composition, motion and model-based rates. Exs. 59–60 use supplied values or graphs. Exs. 61–68 ask for symbolic derivatives of expressions in an unspecified function. Exs. 69–71 ask for expressions in terms of the derivatives of the input functions. |
| Exercises 77–92 | 199 / 231 | Related rates, linearization and differential errors, limits interpreted with chapter methods, and synthesis. The prompt's assumptions control each case, including the inverse-composition relation supplied in Ex. 90. |

## Problems Plus

Printed pp. 200–202 / PDF pp. 232–234. The opening worked example uses symmetry and equality between the connecting line's slope and the two tangent slopes to find the common tangents of two parabolas. The heading invites a first attempt before reading the worked solution. The example may then inform the numbered problems.

| Problems | Location | Knowledge developed in the problems |
|---|---|---|
| 1–6 | 200 / 232 | Combine geometry with tangent conditions, derivative identities and limits. The graphing mark belongs to Problem 2. Problem 5 asks for the derivative of a function that itself is defined by a limit. |
| 7–16 | 201 / 233 | Higher derivatives, difference-quotient transformations, tangent and normal geometry, and moving-linkage rates. Problem 13 supplies the crank geometry and rotational speed. Problem 15 invites a graphical prediction followed by a calculus justification. |
| 17–19 | 201–202 / 233–234 | Problem 17(a) explicitly cites Appendix D, Eq. 14b (p. A29 / PDF 1283), to derive the tangent of the angle between lines. Work with finite slopes and account separately for perpendicular or vertical cases. Part (b) gives the tangent-based definition of angle between curves at an intersection. Problems 18–19 develop a parabolic reflection result and the limiting behavior of reflected rays for a circular profile. |
| 20–21 | 202 / 234 | Problem 20 asks the reader to prove that if $f,g$ are differentiable at zero, $f(0)=g(0)=0$, and $g'(0)\ne0$, then $\lim_{x\to0}f(x)/g(x)=f'(0)/g'(0)$. Divide numerator and denominator by $x$ and use the quotient limit law. This special result is available after the proof. Problem 21's centered second-difference limit needs its own algebra or derivative argument. General L’Hôpital’s Rule is introduced in Chapter 3. |
| 22–28 | 202 / 234 | Synthesize implicit tangents, common tangents or normals, lattice geometry, and related rates. Problem 27 supplies a leakage model and the lateral cone area formula. Problem 28 applies CAS to investigate and prove a tangent property for cubics with three distinct roots. Its property becomes available after the proof. |

## Page checks and scope

- The reading sequence follows the printed headings and their positions on pp. 117, 130, 144, 152, 161, 168–169, 181, 188, and 194–196. The generic running header can name the incoming section while the top of that page still belongs to the previous section or Project.
- The PDF text layer can transcribe equality, addition and subtraction signs incorrectly and can flatten derivative primes, roots, and powers. For examples of the risk, compare the two piecewise formulas and the subtraction in §2.1 Ex. 61 (p. 116 / PDF 148), and the exponent in the adiabatic law in §2.8 Ex. 38 (p. 187 / PDF 219) against the rendered pages. The two columns also interleave in plain-text extraction. Exercise groups and tool marks use the page positions, including the split §2.6 Ex. 48 and the CAS-marked Problems Plus 28.
- Confirmed sample locations for margin material include §2.2 p. 122, §2.4 p. 146, and §2.5 p. 153. Keep nearby numbered figure captions with their figures. Other side material can be located by the neighboring example if needed for a future grading decision.
- Last checked chapter item is Problems Plus 28 on p. 202 / PDF 234. The next entry point is the *Applications of Differentiation* chapter opener on p. 203 / PDF 235.
