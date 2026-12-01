# Chapter 10 — Finite-State Markov Chains

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. The contents marks this chapter “Available Online.” This copy includes the chapter, its two numbered appendixes and its selected answers. **A** records results available after exposition. **B** records exercise-stage derivations and local instructions. Chapter 10 uses column-stochastic matrices throughout.

| Unit | Opening printed / PDF | Exercises (printed / PDF) | Worked practice (printed / PDF) |
| --- | --- | --- | --- |
| *Googling Markov Chains* | C-1 / 597 | — | — |
| 10.1 *Introduction and Examples* | C-2 / 598 | 1–37, C-9–C-12 / 605–608 | C-12 / 608 |
| 10.2 *The Steady-State Vector and Google’s PageRank* | C-13 / 609 | 1–43, C-21–C-24 / 617–620 | C-24–C-25 / 620–621 |
| 10.3 *Communication Classes* | C-25 / 621 | 1–40, C-31–C-33 / 627–629 | C-33 / 629 |
| 10.4 *Classification of States and Periodicity* | C-33 / 629 | 1–33, C-40–C-42 / 636–638 | C-42 / 638 |
| 10.5 *The Fundamental Matrix* | C-42 / 638 | 1–43, C-50–C-52 / 646–648 | C-53–C-54 / 649–650 |
| 10.6 *Markov Chains and Baseball Statistics* | C-54 / 650 | 1–18, C-61–C-62 / 657–658 | C-63 / 659 |
| Appendix 1, *Proof of Theorem 1* | C-65 / 660 | — | — |
| Appendix 2, *Probability* | C-69 / 664 | — | — |
| *Chapter 10: Answers to Selected Exercises* | C-79 / 673 | Selected answers through C-87 / 681 | — |

Use PDF $=596+k$ for C-$k$ from C-1 through C-63. The attached file has no separate leaf for C-64 or C-78. From C-65 through C-77 use $595+k$, and from C-79 through C-87 use $594+k$. PDF 682 is intentionally blank. The book's Appendix A starts at PDF 683 and is separate from Chapter 10's numbered appendixes. On C-25, C-33, C-42 and C-54, prior-section material is above the new heading. The included chapter has no separate Projects or Supplementary Exercises heading.

## 10.1 Introduction and Examples

**A.** A finite time-homogeneous model has fixed probabilities $p_{ij}$ of moving **from** state $j$ **to** state $i$ in one step, depending on the current state. The columns are nonnegative and sum to 1. State distributions are probability vectors and $\mathbf x_n=P^n\mathbf x_0$. In particular, $(P^n)_{ij}$ is the $n$-step transition probability starting in $j$. The examples on C-3–C-9 use signal transmission, urns, bounded random walks and graphs. For a simple random walk distribute mass equally among the allowed neighbors. Use the direction of each edge and the particular boundary, self-loop or sink rule. An absorbing state retains all probability once entered. The formal conditional-probability definition is in Appendix 2, C-72–C-73. §5.9 supplies the earlier probability-vector and stochastic-matrix language.

**B.** Exercises 1–2 test stochasticity, 3–4 require two ways to compute the third state vector, and 5–8 use specified initial states. Exercises 13–20 build transitions from undirected graphs, directed graphs or the particular maze rules. Exercises 21–26 require true/false justification. The later prompts construct other models or prove a stochastic-matrix property. Exercise 37 proves a lower bound on entries of powers when the entries of $P$ share the stated lower bound.

## 10.2 The Steady-State Vector and Google’s PageRank

**A.** A steady-state vector is a probability vector satisfying $P\mathbf q=\mathbf q$. Solve the homogeneous equation and impose normalization and nonnegativity. A stationary vector describes an invariant distribution. Convergence to it requires additional reasoning. Examples on C-16–C-18 distinguish failure of uniqueness, dependence on the start and oscillation. *Regular* means that some power is strictly positive. Theorem 1 (C-18) states that for regular $P$, $P^n\to\mathbf q\mathbf1^T$, all initial probability vectors converge to the same unique steady state, and all eigenvalues other than 1 have modulus below 1. Its proof is in Appendix 1.

For the textbook PageRank model (C-19–C-21), replace each dangling column by a uniform column to obtain $P_*$. Then use $G=pP_*+(1-p)K$, where $K=\mathbf1\mathbf1^T/n$ and $0<p<1$. The strictly positive teleportation term ensures regularity. Rank by the stationary entries of $G$. The printed example uses $p=.85$. This is the book's mathematical model and parameter choice.

**B.** Exercises 1–4 ask for two methods of finding the steady state. Exercises 5–8 ask for limits or regularity. Exercises 13–16 interpret long-run fractions for stated walks, and 21–26 require defended true/false answers. Exercises 29–30 construct a Google matrix from a graph. Exercises 40–41 supply a general existence argument for a stationary probability vector even without regularity. Exercise 43 uses an eigenvector decomposition under its given hypotheses. Stationarity, uniqueness and convergence must be justified separately.

## 10.3 Communication Classes

**A.** States communicate when each is reachable from the other through a path of positive probability. Zero steps are permitted for reflexivity in this relation. Communication is an equivalence relation. Classes partition the state space, and a chain with one class is irreducible. Theorem 2 (C-28–C-29) proves regularity implies irreducibility by using a common positive power. Irreducibility alone still allows periodicity. Sorting states by class changes the matrix representation via a simultaneous reordering of rows and columns.

For finite irreducible chains, Theorem 3 (C-30) gives the expected first positive return time to state $i$ as $1/q_i$. This is an expectation rather than a guaranteed duration. Appendix 2 proves it by conditioning on the first step. Transit times between different states are developed in §10.5.

**B.** Exercises 1–6 find communication classes from transition matrices. Exercises 9–10 use the webpage graph itself, and 13–16 combine irreducibility with the requested calculations. Exercises 21–26 require true/false justification. Later prompts revisit earlier urn, webpage and sports models. Exercise 39 studies dangling nodes in the graph model. Exercise 40 proves transitivity by composing paths or bounding an entry of a product of powers.

## 10.4 Classification of States and Periodicity

**A.** A finite communication class is recurrent when it is closed against exit. A class that can reach an outside state is transient. Every finite chain has a recurrent class. Reorder all recurrent states first and transient states last to give $P=\begin{bmatrix}R&S\\0&Q\end{bmatrix}$. Here $R$ is block diagonal by recurrent class, $S$ describes entry into those classes, and $Q$ describes transitions within the transient set. The diagrams and examples on C-34–C-38 show how to classify and reorder without changing the process.

The period is the gcd of positive return lengths with $(P^n)_{ii}>0$ where return lengths exist. Communicating states share their period (proof in Appendix 2, C-75). Theorem 4 (C-39) proves that finite irreducible aperiodic chains are regular, using the existence of sufficiently long returns. Theorem 5 states that for an irreducible chain of period $d>1$, the average of the $d$ consecutive distributions $P^{n+1}\mathbf x_0,\ldots,P^{n+d}\mathbf x_0$ tends to $\mathbf q$. The text refers elsewhere for this proof. The individual distributions can oscillate even when the averaged limit exists.

**B.** Exercises 1–10 classify and reorder from matrices and directed graphs. Exercises 21–26 require defended true/false answers. Exercises 29–31 test the periodic averaging theorem in concrete examples. Exercises 32–33 develop the permutation-matrix implementation of a simultaneous reordering.

## 10.5 The Fundamental Matrix

**A.** For the transient block $Q$ of a finite chain, the fundamental matrix is $M=(I-Q)^{-1}=\sum_{k\ge0}Q^k$. Theorem 6 (C-44) identifies $M_{ij}$ as expected visits to transient state $i$ from start $j$, counting the time-zero visit when $i=j$. The sum of column $j$ is the expected number of transitions before entry into a recurrent class. For the time to first hit a target from a different state in an irreducible chain, make only the target absorbing and use the new transient block. The starting state's column then gives that passage time. Keep the verbal start-to-target order visible, since the passage-time notation in this discussion and the return-time proof use different index conventions for distinct states.

With singleton absorbing classes, Theorem 7 (C-47) gives $SM$ as the absorption-probability matrix, whose row is the destination and column is the start. A recurrent class can be collapsed to a single absorbing target if the quantity of interest is the probability of entering that class. Collapsing the class loses its internal dynamics. The section also makes specified target states absorbing to compute which target is reached first. Appendix 2 gives first-step proofs behind the visit and absorption formulas.

**Check on the printed convergence statement.** C-43 phrases $Q^k\to0$ as holding for any substochastic $Q$. The transient-block hypothesis matters. For example, $\operatorname{diag}(1,1/2)$ has column sums at most 1, with one strictly below 1, but its powers retain the 1. In a finite chain where every state represented in $Q$ can reach a recurrent class, there is a common finite step bound and a positive minimum probability of exit within that bound. Repeating the bound makes the remaining transient mass tend to zero.

**B.** Exercises 1–3 request $M$ with the given state ordering and 4–6 request the limiting absorption block. Exercises 21–26 require true/false reasons. Later exercises apply first-passage and absorption calculations to graphs and scoring models. Exercises 41–42 explore what entry into a recurrent class says about the limiting behavior. Exercise 43 derives the block-power formula.

## 10.6 Markov Chains and Baseball Statistics

**A.** The model covers completed offensive half-innings. Its 24 transient states combine eight base configurations with zero, one or two outs. Four absorbing states distinguish the number of runners left on base after the third out. Pages C-54–C-57 fix the state order, batter-event probabilities and runner-advance rules. The team model uses a fixed average-batter distribution, with walks and hit batters combined in the transition calculation. Use the book's limited event set and one-out-at-a-time assumption, or the explicit variant in a prompt.

From the empty-base, zero-out start, the appropriate column sum of $M$ is the expected remaining plate appearances. The matching column of $SM$ gives the distribution of runners left on base. The counting identity gives $E[R]=E[B]-E[L]-3$ from this initial state (C-59–C-60). For another state, count runners already on base and the outs still to be made. An individual-player comparison models a lineup of identical players and scales the expected runs per full half-inning by nine. The examples compare a model output with historical data.

**B.** Exercises 1–6 justify transition probabilities for given initial states using Table 2 and Example 1. Exercises 7–12 apply the batting data and compare estimates. Exercise 13 interprets a different starting-state column of $M$ and $SM$. Exercises 14–18 compare run expectation from specific states and evaluate a proposed steal via its success and failure probabilities. Use the exercise's initial state and available transition probabilities rather than assuming a fresh half-inning.

## Chapter appendixes and selected answers

**Appendix 1, C-65–C-68 / PDF 660–663.** Proves all parts of Theorem 1. It uses componentwise order and shrinking differences between row maxima and minima of the powers. For a regular matrix first use a positive power, then carry the bounds to intermediate powers. The equal-column limit gives convergence of state distributions and determines the stationary vector. The final argument bounds the other eigenvalues.

**Appendix 2, C-69–C-77 / PDF 664–672.** Defines discrete probability, conditional probability and expected value, including the laws of total probability and total expectation. It formalizes a discrete-time homogeneous Markov chain and proves the return-time formula, equality of periods within a communication class, and the fundamental-matrix visit and absorption formulas. Its first-step equations are useful when a problem requests the derivation rather than a formula citation.

**Selected answers, C-79–C-87 / PDF 673–681.** The answer block is separate from Practice Problem solutions. The six exercise groups start on C-9, C-21, C-31, C-40, C-50 and C-61 respectively. Use the answer block after an independent attempt.

Original-page checks included the arrow directions on transition diagrams, the simultaneous row and column ordering near the start of §10.5, the baseball state tables and the shift in printed C pagination at the appendixes. Coverage reaches §10.6 Exercise 18, both chapter appendixes and the selected answer block. The source is the supplied Global Edition PDF.
