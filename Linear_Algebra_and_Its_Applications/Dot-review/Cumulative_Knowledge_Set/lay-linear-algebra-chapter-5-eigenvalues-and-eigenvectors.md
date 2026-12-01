# Chapter 5 — Eigenvalues and Eigenvectors

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. Locations give printed page / one-based PDF page. Add one to the printed page throughout the chapter. **A** records tools available after exposition. **B** records exercise-stage results, prescribed methods and assumptions. A theorem cited from a later chapter remains at that later proof stage.

| Unit | Opening printed / PDF | Exercises (printed pages) | Worked practice (printed pages) |
| --- | --- | --- | --- |
| *Dynamical Systems and Spotted Owls* | 297 / 298 | — | — |
| 5.1 *Eigenvectors and Eigenvalues* | 298 / 299 | 1–48, 304–305 | 305–306 |
| 5.2 *The Characteristic Equation* | 306 / 307 | 1–35, 312–313 | 313 |
| 5.3 *Diagonalization* | 314 / 315 | 1–42, 319–320 | 320–321 |
| 5.4 *Eigenvectors and Linear Transformations* | 321 / 322 | 1–35, 326–327 | 328 |
| 5.5 *Complex Eigenvalues* | 328 / 329 | 1–32, 334 | 335 |
| 5.6 *Discrete Dynamical Systems* | 335 / 336 | 1–18, 343–344 | 344 |
| 5.7 *Applications to Differential Equations* | 345 / 346 | 1–22, 351–352 | 352–353 |
| 5.8 *Iterative Estimates for Eigenvalues* | 353 / 354 | 1–21, 358–359 | 359 |
| 5.9 *Applications to Markov Chains* | 359 / 360 | 1–32, 367–368 | 369 |
| *Projects* and *Supplementary Exercises* | 369 / 370 | A–D and 1–48 (369–371) | Selected answers in the back matter |

The opener motivates age-structured population models. Chapter 5 returns to the owl model in §5.6. The prior section's exercise or practice material shares pp. 306, 321, 328, 335, 353, 359 and 369 with a new heading. PDF 373 is blank. Chapter 6 opens on p. 373 / PDF 374.

## 5.1 Eigenvectors and Eigenvalues

**A.** An eigenvector of square $A$ is nonzero and satisfies $A\mathbf v=\lambda\mathbf v$. A candidate $\lambda$ is an eigenvalue if $\operatorname{Nul}(A-\lambda I)$ contains a nonzero vector. That null space is the eigenspace and includes zero. Row-reduce $A-\lambda I$ when $\lambda$ is given. Theorem 1 (p. 302) identifies triangular eigenvalues as diagonal entries. Theorem 2 (p. 302) proves independence for eigenvectors from distinct eigenvalues. The *Reasonable Answers* box on p. 301 recommends checking $A\mathbf v=\lambda\mathbf v$, with $\mathbf v\ne0$.

**B.** Exercises 9–16 request eigenspace bases for listed eigenvalues, and 17–18 use triangular matrices. Exercises 21–30 require justified true/false answers. Exercises 39–40 use the geometry of the map without forming its matrix. The **T** group 45–48 pairs software eigenvalue estimates with the row-reduction method of Example 4. The characteristic polynomial method for finding unknown eigenvalues enters in §5.2.

## 5.2 The Characteristic Equation

**A.** Reuse §3.2 determinant identities (Theorem 3, p. 307). Eigenvalues are roots of $\det(A-\lambda I)=0$. Algebraic multiplicity is the root multiplicity. The Invertible Matrix Theorem gains condition (r), that zero is outside the spectrum (p. 308). If $B=P^{-1}AP$ with $P$ invertible, Theorem 4 (p. 310) proves equality of characteristic polynomials and thus equality of eigenvalues with multiplicities. Similarity changes coordinates. Row equivalence serves elimination and generally changes eigenvalues. The *Numerical Notes* on pp. 311–312 separate symbolic computation from the numerical methods used in practice.

**B.** Exercises 9–14 explicitly request cofactor expansion along a row or column for the characteristic polynomial. Exercises 21–30 ask for true/false explanations. **T** Exercises 33–35 use transpose, elimination and selected matrices to examine the determinant/eigenvalue relationships. A factored characteristic polynomial alone does not provide an eigenbasis.

## 5.3 Diagonalization

**A.** In $A=PDP^{-1}$, the columns of $P$ are an eigenvector basis and the entries of $D$ are their eigenvalues in the same order. Theorem 5 (p. 315) proves equivalence to $n$ independent eigenvectors by the column relation $AP=PD$. Then $A^k=PD^kP^{-1}$. Theorem 6 (p. 317) makes $n$ distinct eigenvalues sufficient. Theorem 7 (p. 318) states that each eigenspace dimension is at most the root multiplicity and gives the diagonalizability test when the polynomial splits over the working field. An independent basis from each eigenspace combines to an eigenbasis when the dimensions sum to $n$. The source refers out for the full proof of Theorem 7.

**B.** Exercises 1–4 prescribe use of the given factorization for powers, and 5–6 recover eigenvalues and eigenspace bases from given factors. Exercises 21–28 require true/false justification with the section’s theorems. Later construction and diagonalization prompts test repeated eigenvalues and whether the listed eigenspaces furnish enough independent vectors. The **T** group 39–42 uses software to find eigenvalues, then asks for eigenspace bases as in §5.1. Match any permutation of eigenvectors with the same permutation of eigenvalues.

## 5.4 Eigenvectors and Linear Transformations

**A.** The definition on p. 321 applies $T(v)=\lambda v$ to a linear operator from a vector space to itself, with $v\ne0$. In a basis $\mathcal B$, the matrix columns are $[T(b_j)]_\mathcal B$. For $\mathbb R^n$ and standard matrix $A$, the matrix in basis $\mathcal B$ is $P_\mathcal B^{-1}AP_\mathcal B$. An eigenbasis makes this matrix diagonal (Theorem 8, p. 324, proved through coordinate conversion). This connects similarity in §5.2 to two matrix representations of the same operator. The p. 326 Numerical Notes use $[P\mid AP]$ to compute the basis matrix by row reduction.

**B.** Exercises 7–8 specify a basis and 9–12 ask for a basis that makes the operator diagonal. Exercises 17–20 require justified true/false verdicts. Exercises 29–32 use the right-shift convention printed with that group, $S(\{y_k\})=\{y_{k+1}\}$, when applying the operator to the signal space of §4.7. **T** Exercises 33–35 compute operator matrices or an eigenbasis. Use the null-space or coordinate argument appropriate to the specified space.

## 5.5 Complex Eigenvalues

**A.** This section uses complex arithmetic, with Appendix B as a reference. For real $A$, conjugating an eigenpair gives another eigenpair. For a real $2\times2$ matrix with $\lambda=a-bi$ and $b\ne0$, Theorem 9 (p. 333) uses $P=[\operatorname{Re}\mathbf v\ \operatorname{Im}\mathbf v]$ and $C=\begin{bmatrix}a&-b\\b&a\end{bmatrix}$ to give $A=PCP^{-1}$. Real and imaginary parts are independent in this setup. The real block is scaling by $\sqrt{a^2+b^2}$ combined with a rotation. The signs depend on the choice of eigenvalue and column order. The preceding examples supply the calculations behind the form.

**B.** Exercises 7–12 follow Example 6 for rotation/scaling eigenvalues. Exercises 13–20 request the real block and similarity factors. Exercises 23–26 use the real $2\times2$ assumptions and require reasons. Exercises 27–28 ask for a reality result for the specified matrices. **T** Exercises 31–32 use a real block-diagonal matrix assembled from conjugate pairs.

## 5.6 Discrete Dynamical Systems

**A.** For $\mathbf x_{k+1}=A\mathbf x_k$, $\mathbf x_k=A^k\mathbf x_0$. In an eigenbasis, coefficients evolve as $c_j\lambda_j^k$. With a strictly dominant magnitude and nonzero coefficient in that mode, the leading term controls the asymptotics. A vanished coefficient changes which mode leads. Positive stage models attach biological meaning to the state components and ratios. The examples on pp. 336–342 classify simple attractors, repellers and saddles and use similarity to decouple the system. Real $2\times2$ complex blocks rotate and their modulus controls contraction or expansion. Magnitude equal to one is a boundary case.

**B.** Exercises 3–6 grant the leading-coefficient condition. Exercises 9–14 classify the origin and identify directions of greatest attraction or repulsion as requested. **T** Exercise 16 seeks a general evolution. Exercises 17–18 build or interpret stage models from supplied data. The assumptions of a particular population model are local to that exercise.

## 5.7 Applications to Differential Equations

**A.** For a homogeneous constant-coefficient system $\mathbf x'(t)=A\mathbf x(t)$, an eigenpair gives a solution $e^{\lambda t}\mathbf v$. Diagonalization separates the scalar equations and initial data determine the coefficients. For real $A$, the real and imaginary parts of a complex solution are real solutions. The examples on pp. 345–351 use circuit models and classify continuous trajectories. Growth and decay depend on the real part of $\lambda$, while the imaginary part governs oscillation. Differentiation and scalar exponential solutions are used as calculus background.

**B.** Exercises 3–6 prescribe initial data and a phase classification, 7–8 explicitly require the decoupling change of variables, and 9–18 require both the complex and the real solution descriptions. **T** Exercises 15–22 include numerical eigenanalysis and circuits, with 19–21 referring back to specific examples. Discrete iteration of §5.6 and continuous differentiation use different stability criteria.

## 5.8 Iterative Estimates for Eigenvalues

**A.** The power method repeatedly multiplies by $A$ and normalizes by a signed component of largest magnitude. The scale estimates the strictly dominant eigenvalue in magnitude when the iteration reaches its eigendirection. The text explains the spectral mechanism and omits full convergence proofs. A start with zero component in the dominant mode can miss it. Shifted inverse iteration uses $(A-\alpha I)^{-1}$, whose eigenvalues are $1/(\lambda-\alpha)$. For an invertible shift and a uniquely closest target, solve with $A-\alpha I$ at each step and recover an eigenvalue estimate by adding $\alpha$ to the reciprocal scale. See the algorithms and examples on pp. 353–357. The discussion relies on the separation and starting-vector conditions appropriate to each method.

**B.** Exercises 1–4 extract eigenvalue estimates from provided output. **T** Exercises 7–12 prescribe sequences or estimates at stated steps. Exercises 13–14 consider near-equal competing magnitudes. Exercises 17–20 use shifted or inverse methods with specified starts and targets. Exercise 21 challenges the claim that a strictly dominant eigenvalue guarantees success from every start.

## 5.9 Applications to Markov Chains

**A.** Probability vectors are nonnegative and sum to one. Stochastic matrices use probability-vector **columns**, with column $j$ giving transitions out of state $j$. A chain obeys $\mathbf x_{k+1}=P\mathbf x_k$. Theorem 10 (p. 362) proves that $1$ is an eigenvalue via the all-ones vector of $P^T$. A steady-state vector is a probability vector satisfying $P\mathbf q=\mathbf q$. Regularity means some positive power of $P$ has strictly positive entries. Theorem 11 (p. 365) states that regularity gives a unique steady-state vector and convergence from every initial probability vector. The proof is referred to standard Markov-chain texts. Solve the fixed-vector system together with normalization.

**B.** Exercises 5–8 find steady states, and 15–20 require reasons for true/false answers about stochastic matrices. **T** Exercises 25–26 use transition data and local time units. **T** Exercises 31–32 compare matrix powers and direct steady-state solutions. The convergence claim used for these examples depends on the regularity hypothesis.

## Chapter end

**Projects, p. 369 / PDF 370.** *Power Method for Finding Eigenvalues* develops the associated eigenvector computation. *Integration by Parts* connects antiderivatives with basis representations. *Robotics* investigates uses of 3D rotations. *Dynamical Systems and Markov Chains* connects the two applications. The PDF provides the directory.

**Supplementary Exercises, pp. 369–371 / PDF 370–372.** Exercises 1–23 require justifications under the square-matrix convention. The remaining questions combine eigenpair tests, determinants, diagonalization and dynamical reasoning. Exercises 41–45 provide the companion matrix for a monic polynomial and ask for its properties. **T** Exercise 46 investigates a software root-finding command, and 47–48 ask for numerical diagonalization. Exercise 43 explicitly asks for an induction proof of the characteristic polynomial of the companion matrix.

Original-page checks included pp. 328, 333, 335, 359, 365 and 369. They distinguish complex block signs, previous-section practice from new exposition, and regularity in the long-term theorem. Coverage ends at Supplementary Exercise 48. Selected answers begin at A-22 / PDF 722 and the supplementary answer heading is at A-27 / PDF 727. Project details beyond the printed directory are online.
