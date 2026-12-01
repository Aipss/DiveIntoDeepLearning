# Chapter 9 — Optimization

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. References pair printed page with one-based PDF page. Add one to the printed page throughout Chapter 9. **A** records the methods and facts available after reading the exposition. **B** tracks local exercise requirements and results assigned for proof.

| Unit | Opening printed / PDF | Numbered exercises (printed pages) | Worked practice (printed pages) |
| --- | --- | --- | --- |
| *The Berlin Airlift* | 545 / 546 | — | — |
| 9.1 *Matrix Games* | 546 / 547 | 1–34, 557–559 | 559–560 |
| 9.2 *Linear Programming—Geometric Method* | 560 / 561 | 1–21, 567–568 | 568–569 |
| 9.3 *Linear Programming—Simplex Method* | 570 / 571 | 1–22, 583–584 | 584–585 |
| 9.4 *Duality* | 585 / 586 | 1–29, 592–593 | 594 |
| *Chapter 9 Project* | 594 / 595 | A | Online task |
| *Chapter 9 Supplementary Exercises* | 594 / 595 | 1–32, 594–595 | Selected answers at A-41 / PDF 741 |

The opener motivates constrained resource allocation. On pp. 560 and 585 the previous practice solution precedes the new heading. On p. 594 the §9.4 solutions precede the project and review. Chapter 9 ends on p. 595 / PDF 596. The next leaf starts the C-series pagination for Chapter 10.

## 9.1 Matrix Games

**A.** In a two-player zero-sum matrix game, $a_{ij}$ is the payoff to the row player for pure choices $i,j$. The row player maximizes and the column player minimizes this same payoff. A saddle entry is a row minimum and a column maximum, providing a pure optimal pair. Mixed strategies $\mathbf x,\mathbf y$ are probability vectors. Under independent choices the expected row payoff is $E(\mathbf x,\mathbf y)=\mathbf x^TA\mathbf y$. For a fixed strategy of either player the opponent can optimize against it by a pure choice, since the mixed payoff is an average. Thus the row player maximizes a minimum and the column player minimizes a maximum.

Theorem 1 (p. 551) proves $v_R\le v_C$. The Minimax Theorem (Theorem 2, p. 552) gives equality, and Theorem 3 states that optimal strategies exist. The discussion refers to a separation proof for minimax and supplies a compactness-based existence argument using minimax in footnote 5. For a $2\times n$ game, graph the lower envelope of column-response payoffs over the row mixing parameter $0\le t\le1$ and maximize it. For an $m\times2$ game the column problem uses the upper envelope and minimizes it. Theorem 4 (pp. 554–555) proves that positively weighted pure strategies in an optimal mixture tie at the game value against the other optimal strategy. In general only the used strategies are forced to tie. Theorem 5 (p. 556) allows removal of an inferior row or a superior column in the stated dominance sense. Restore the discarded option with zero probability.

**B.** Exercises 1–4 build payoff matrices. Exercises 11–18 request both strategies and the value. Exercises 21–30 require true/false explanations. Exercise 33(b) develops invariance of the optimal strategies under a common additive payoff shift, with a matching shift of the game value. §9.4 explicitly uses that result. Exercises 9–10 return in §9.4 Exercises 25–26 because the smaller-game tools here do not settle them. Check probabilities, payoff orientation and feasibility after any support assumption.

## 9.2 Linear Programming—Geometric Method

**A.** The canonical problem maximizes $f(\mathbf x)=\mathbf c^T\mathbf x$ subject to $A\mathbf x\le\mathbf b$ and $\mathbf x\ge0$, interpreted componentwise. Express an equality by the corresponding pair of inequalities if a canonical representation is requested. Switch a minimization into maximization by negating the objective. The feasible set is a finite intersection of closed half-spaces. Infeasibility means there is no feasible point. Unbounded objective means the objective can grow without bound over the feasible set. An unbounded feasible set can still have a bounded objective.

Theorem 6 (p. 563) says a nonempty canonical feasible set with objective bounded above has an optimal solution at an extreme point. The text cites the proof externally. This extends the compact-polytope result usable from §8.5. In two variables, use each boundary to determine its half-plane, intersect them, calculate feasible corners, and evaluate the objective. Objective level lines show the direction of improvement and explain ties along an optimal edge. Examples on pp. 560–566 model constraints and move from two- to three-dimensional geometry.

**B.** Exercises 3–6 explicitly request $A,\mathbf b,\mathbf c$ in canonical form. Exercises 7–10 ask for solutions and 11–14 for true/false justifications. The later modelling exercises are reused by simplex and duality tasks. For p. 568–569's worked practice, the plotted feasible region, candidate intersections and objective comparison form a single solution. Intersection of boundary equations gives only candidates until the other inequalities are checked.

## 9.3 Linear Programming—Simplex Method

**A.** Introduce nonnegative slack variables to convert the inequalities into equalities. A basic solution sets nonbasic variables to zero and solves in the basic variables. It is feasible when all components required to be nonnegative are nonnegative. Under the section's convention the objective row has $M-\mathbf c^T\mathbf x=0$ initially. When the slack basis is feasible, an all-nonnegative objective row (before the RHS) certifies optimality. A negative reduced entry supplies a possible entering variable. The boxed algorithm on p. 577 selects a most negative entry. In that pivot column, among positive coefficients take a smallest nonnegative RHS-to-coefficient ratio to preserve feasibility. The tableau is updated by elementary row operations, and the new basic solution can be read from the pivot columns. An improving column with no positive constraint coefficient gives an unbounded objective from a feasible tableau. Zero steps and ratio ties may cause degeneracy, and cycling is possible.

Later examples address a negative initial RHS and a minimization model (pp. 579–583). Establish a feasible basis before applying the standard optimization pivots. Changing inequality direction by multiplying by a negative number requires the inequality to reverse. A basic slack value describes unused capacity in its model. Do not report it as an original decision variable.

**B.** Exercises 1–2 ask for initial tableaus. Exercises 13–18 prescribe simplex, Exercise 19 practices obtaining a feasible starting tableau, and Exercises 20–22 apply the method to earlier models. Exercise 21 solves the model from §9.2 Exercise 17 and its final tableau is reused in §9.4 Exercises 21–22.

**Check on the pivot explanation.** Footnote 3 (p. 577 / PDF 578) describes the most negative row entry as aiming for the greatest immediate increase. Treat that as an entering-variable rule. Actual improvement also depends on the feasible step length. For example, maximize $2x+y$ with $0\le x\le1$ and $0\le y\le10$ from the origin. Entering $x$ gives a gain of 2, while entering $y$ gives a gain of 10. With a zero ratio the gain can be zero.

## 9.4 Duality

**A.** For canonical max with $(A,\mathbf b,\mathbf c)$, the dual minimizes $\mathbf b^T\mathbf y$ under $A^T\mathbf y\ge\mathbf c$, $\mathbf y\ge0$. Rows become variables and columns become constraints. The dual of the dual restores the original problem under the section's conventions. A primal and dual feasible pair bounds the objectives by $\mathbf c^T\mathbf x\le\mathbf y^TA\mathbf x\le\mathbf b^T\mathbf y$. Equal values certify optimality of both. Theorem 7(a)–(b) (p. 586) gives strong duality when both problems are feasible or when either has an optimum. The text states the result and refers to geometric proof material. Part (c) (p. 588) relates final simplex-tableau entries in slack columns to the dual solution under that tableau convention.

The marginal-value examples interpret a dual coordinate as the value of a change in a resource RHS where the same optimal basis remains applicable. A positive slack means its corresponding optimal marginal value is zero. On pp. 589–592, a positive payoff matrix gives a pair of primal and dual linear programs with all-ones vectors. Normalize the nonnegative optimal vectors by the common positive objective $\lambda$ to get mixed strategies. The game value is $1/\lambda$. If a common constant was added to the payoff matrix, subtract it from the new game value. The exposition assigns the justification of the normalization to Exercise 29.

**B.** Exercises 1–4 form duals of §9.3 problems, and 5–8 use their final tableaus to recover dual solutions. Exercises 9–16 require true/false justification. Exercises 17–20 specifically solve a minimization problem through its dual. Exercises 21–22 require the final tableau of §9.3 Exercise 21 and ask for marginal values in context. Exercises 23–26 prescribe linear programming for matrix games, with 25–26 returning to §9.1 Exercises 9–10. Exercise 28 assigns the proof of weak duality and the equality certificate. Exercise 29 derives the matrix-game link in the notation of the section.

## Chapter end

**Project, p. 594 / PDF 595.** *Cycling* investigates cycling in the simplex method. The source gives the directory and points to the complete online task.

**Supplementary Exercises, pp. 594–595 / PDF 595–596.** Exercises 1–24 require justified true/false answers for games, feasible sets, simplex and duality. Exercises 25–32 ask for setups, solutions and comparisons. Some specifically ask what happens when simplex is attempted with given constraints. Keep feasibility, unboundedness and a degenerate pivot distinct.

Original-page checks included the payoff diagrams, the simplex tableau and pivot layout, and the §9.4/project/review junction. Coverage ends at Supplementary Exercise 32. Chapter 9 selected answers start at A-39 / PDF 739. The online project is described by its printed listing.
