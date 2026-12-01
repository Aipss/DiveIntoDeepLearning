# Chapter 9 — Differential Equations

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 625–678 / PDF pp. 657–710. Add 32 to the printed page to obtain the PDF page. Entry tools include the derivative and net change, Chapter 6’s exponential growth and decay law, and the Chapter 7 integration methods.

**A — After the section text** gives the baseline for the exercises. **B — After the relevant work** records exercise-specific premises, method restrictions and results the reader is asked to develop. Keep the initial condition, interval and model units with each solution. Personal completion is unverified.

| Section | Text, printed / PDF | Exercises and Projects, printed / PDF |
|---|---|---|
| §9.1 Modeling with Differential Equations | 626–630 / 658–662 | 1–17, 630–631 / 662–663 |
| §9.2 Direction Fields and Euler’s Method | 631–637 / 663–669 | 1–28, 637–639 / 669–671 |
| §9.3 Separable Equations | 639–645 / 671–677 | 1–54, 645–648 / 677–680. *How Fast Does a Tank Drain?*, 648–649 / 680–681. *Which Is Faster, Going Up or Coming Down?*, 649–650 / 681–682 |
| §9.4 Models for Population Growth | 650–657 / 682–689 | 1–25, 657–660 / 689–692 |
| §9.5 Linear Equations | 660–665 / 692–697 | 1–38, 665–666 / 697–698 |
| §9.6 Predator-Prey Systems | 667–671 / 699–703 | 1–12, 671–673 / 703–705 |
| Chapter 9 Review and Problems Plus | Concept Check 1–9 and True-False Quiz 1–7, 674 / 706 | Review Exercises 1–24, 674–676 / 706–708. Problems Plus 1–16, 677–678 / 709–710 |

## §9.1 Modeling with Differential Equations

### A — After the section text

- **Model and order, pp. 626–628.** An equation involving an unknown function and its derivative encodes a rule for change. Its order is that of the highest derivative present. The opening models compare unrestricted population growth to a carrying-capacity model and include a second-order spring equation. A constant solution has zero derivative everywhere and needs to satisfy the model at that value.
- **Solutions and initial values, pp. 628–630, Examples 1–2.** Verify a function by differentiation and substitution on an interval of definition. An initial condition specifies a value at a given independent-variable input and can select a member of a solution family. Look at the sign of the derivative for qualitative behavior before solving explicitly.

### B — After the relevant work

- **Exs. 1–11, p. 630.** Verify and interpret solutions, find equilibria or initial-value choices, and infer monotonicity from the equation when possible. **Exs. 12–17, p. 631** translate model assumptions into equations. The learning, growth, and cooling assumptions are problem-local. Later sections reuse named prompts, including §9.2 Ex. 28’s use of §9.1 Ex. 14.

## §9.2 Direction Fields and Euler’s Method

### A — After the section text

- **Direction fields, pp. 631–635, Examples 1–2.** For $y'=F(x,y)$, draw a short segment of slope $F(x,y)$ at each sample point. An integral curve follows the slopes and passes through the stated starting point. Horizontal segments show zero local slope; an equilibrium requires an entire constant solution. The electric-circuit example links a direction field to a limiting current under its given constants.
- **Euler’s method, pp. 635–637, Examples 3–4.** With step $h$, use $x_{n+1}=x_n+h$ and $y_{n+1}=y_n+hF(x_n,y_n)$. Start at the specified initial point and evaluate the slope at the step’s starting values. These are numerical approximations. The examples compare step sizes or methods; any requested step size controls the reported sequence.

### B — After the relevant work

- **Exs. 1–16, pp. 637–638.** Identify or construct fields and sketch solution curves. Exs. 15–16 specify CAS for drawing the field. **Exs. 17–26, pp. 638–639** develop numerical estimates and compare behavior or exact solutions where supplied.
- **Exs. 27–28, p. 639.** Apply field or Euler methods to the circuit and cooling models. §9.3 Exs. 37–38 revisit these problems with separable-equation methods.

## §9.3 Separable Equations

### A — After the section text

- **Separation and intervals, pp. 639–642, Examples 1–4.** For $y'=g(x)h(y)$, first test constant solutions from $h(y)=0$. Where $h(y)\ne0$, integrate $1/h(y)$ with respect to $y$ and $g(x)$ with respect to $x$. An implicit relation can describe the solution. If solving explicitly, choose the branch using the initial value and check the equation throughout the solution interval.
- **Orthogonal trajectories, pp. 642–644, Example 5.** Remove the parameter from the original family’s slope relation, turn the slope into the perpendicular slope where that relation applies, and solve for the new family. Check horizontal or vertical directions separately.
- **Mixing, pp. 644–645, Example 6.** In the well-mixed setting use amount change = input rate minus output rate. A solute rate is flow rate times concentration, and the outgoing concentration uses the current solute amount divided by the water volume. The example uses fixed volume; variable-volume mixing appears again in §9.5 exercises.

### B — After the relevant work

- **Exs. 1–28, p. 645.** Solve symbolic equations and initial-value problems with branch or interval checks, and compare qualitative and explicit information where asked. **Exs. 29–32, pp. 645–646** specify orthogonal families.
- **Exs. 33–54, pp. 646–648.** Turn integral equations into differential equations when justified and retain the original constraints. Exs. 37–38 explicitly reuse §9.2 Exs. 27–28. The later modeling exercises supply their own equations or rate assumptions; Ex. 54 continues onto p. 648.
- **Applied Project — *How Fast Does a Tank Drain?*, pp. 648–649.** Use the stated Torricelli model and chain relation between volume and height. Compare a theoretical and calibrated height model. Problem 2(b) has a classroom or small-group demonstration sidebar; the experimental activity belongs to that part. Problem 4 replaces the constant cylinder cross-section with an area function $A(h)$.
- **Applied Project — *Which Is Faster, Going Up or Coming Down?*, pp. 649–650.** Under the given linear drag model, solve for velocity and height, compare travel times with a numerical graph in the marked part, then use a sign argument for the general result. The margin note contrasts drag assumptions in the textbook models; the Project calculation uses its specified linear dependence on velocity.

## §9.4 Models for Population Growth

### A — After the section text

- **Natural and logistic growth, pp. 650–655, Examples 1–2.** $P'=kP$ has constant relative growth rate. The logistic model $P'=kP(1-P/M)$ uses positive carrying capacity $M$ and $k>0$. The zero and capacity equilibria follow directly. For positive initial populations, inspect the sign above and below capacity. Separation gives the nonconstant solution family; the logistic rate is largest at half capacity on $0\le P\le M$.
- **Fitting and model variation, pp. 655–657, Example 3.** Compare models with data over a specified range. Reading carrying capacity from a fit depends on the model and data. The section also illustrates modifications such as harvesting and a minimum viable threshold. Equilibria and their stability must be recomputed when the right side changes.

### B — After the relevant work

- **Exs. 1–13, pp. 657–658.** Work with equilibria, fields, inflection and parameter fitting under the stated logistic or modified growth equations. **Exs. 14–25, pp. 659–660** extend to additional data, harvesting, alternative rate models and seasonal variation. A named equation such as the Gompertz equation is usable as given in its prompt; its implications are part of the work.

## §9.5 Linear Equations

### A — After the section text

- **Standard form and integrating factor, pp. 660–663, Examples 1–3.** Write $y'+P(x)y=Q(x)$ on an interval where the coefficients are continuous. Use $I=e^{\int P(x)\,dx}$ so that $(Iy)'=IQ$. Integrate, divide by $I$, and fit the initial value. Check the interval after dividing by the original leading coefficient. A nonzero constant factor in $I$ cancels.
- **Circuit examples, pp. 664–665, Examples 4–5.** Apply the method to the supplied voltage, resistance and inductance data. The homogeneous contribution and driven contribution can behave differently at large times. Use the given model to justify transient or limiting behavior.

### B — After the relevant work

- **Exs. 1–22, p. 665.** Identify linear form, solve and impose initial values, then use technology where directed. **Exs. 23–26** develop substitutions or an order reduction, with Exs. 24–25 explicitly depending on Ex. 23.
- **Exs. 27–38, pp. 665–666.** Apply the method to given physical and rate models. Ex. 33 extends §9.3 mixing to variable volume. Use the resulting volume in the outgoing concentration and stop where the model interval ends.

## §9.6 Predator-Prey Systems

### A — After the section text

- **Coupled model, pp. 667–669, Example 1.** Lotka–Volterra equations couple prey growth and predator decline to interaction terms that involve both populations. Set both time derivatives to zero for equilibria, including possible zero-population states. Recognize the assumed population domain and the direction of change in different parts of the plane.
- **Phase plane and time behavior, pp. 669–671.** A phase point has the populations as coordinates and a phase trajectory records their motion as time passes. Away from a zero divisor, divide the two time equations to obtain a slope in the phase plane. Recover directions from the original system, especially at vertical directions or equilibria. Read population peaks and their lag from the trajectory’s direction and extrema, or from separate time plots.

### B — After the relevant work

- **Exs. 1–8, pp. 671–672.** Read signs, equilibria, phase trajectories and paired time plots. **Exs. 9–12, pp. 672–673** derive an implicit phase relationship or analyze modified systems. Ex. 12 reuses the model setting of Ex. 10 with a changed prey term and asks for CAS plotting. The modified model may behave differently from the original system.

## Chapter 9 Review and Problems Plus

| Component | Pages | Method boundary |
|---|---|---|
| Concept Check 1–9 and True-False Quiz 1–7 | 674 / 706 | State model types, Euler’s step, equilibria, separability, linearity, logistic growth and predator-prey assumptions. Give reasons or counterexamples for the quiz. |
| Review Exercises 1–24 | 674–676 / 706–708 | Read fields, compare numerical and explicit solutions, select a solution method, find orthogonal trajectories and analyze population systems. Exs. 13–14 specify orthogonal trajectories. |
| Problems Plus 1–9 | 677 / 709 | Differentiate integral relationships while preserving conditions, use slopes to recover geometry, and translate cooling, rate and pursuit situations into equations. Problem 9 supplies a derivative substitution for its reduction. |
| Problems Plus 10–16 | 678 / 710 | Problem 10 varies Problem 9's pursuit assumptions. Later problems use capacity, tangent or normal conditions, and a given baseball-motion model. Problem 16(c) is graphing-marked. |

## Page checks

Pages 631, 639 and 660 contain both a previous exercise tail and a new section. Pages 648–650 carry a continued exercise and two separate Project panels, with §9.4 beginning below the second Project on p. 650. The phase plots and their axis labels on pp. 672–673 control the reading order for the models, and the CAS mark on p. 673 belongs to Ex. 12. The final item is Problems Plus 16 on p. 678 / PDF 710. Chapter 10 opens on p. 679 / PDF 711.
