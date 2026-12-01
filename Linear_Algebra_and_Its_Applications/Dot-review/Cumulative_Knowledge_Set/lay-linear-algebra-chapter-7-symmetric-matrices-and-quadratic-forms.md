# Chapter 7 — Symmetric Matrices and Quadratic Forms

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. Locations give printed page / one-based PDF page. Add one to the printed page. **A** records results available after the exposition. **B** records exercise-stage arguments and local permissions. This chapter uses real matrices and combines Chapter 5 diagonalization with Chapter 6 orthogonality.

| Unit | Opening printed / PDF | Exercises (printed pages) | Worked practice (printed pages) |
| --- | --- | --- | --- |
| *Multichannel Image Processing* | 441 / 442 | — | — |
| 7.1 *Diagonalization of Symmetric Matrices* | 443 / 444 | 1–46, 447–448 | 448–449 |
| 7.2 *Quadratic Forms* | 449 / 450 | 1–36, 454–455 | 456 |
| 7.3 *Constrained Optimization* | 456 / 457 | 1–17, 462 | 462 |
| 7.4 *The Singular Value Decomposition* | 463 / 464 | 1–29, 472–473 | 473 |
| 7.5 *Applications to Image Processing and Statistics* | 473 / 474 | 1–13, 479 | 480–481 |
| *Projects* and *Supplementary Exercises* | 481 / 482 | A–B and 1–32 (481–482) | Selected answers in the back matter |

The opener motivates principal components using multichannel imagery. On pp. 449, 456 and 473 the previous practice answer precedes the new section. On p. 481 the last §7.5 practice discussion precedes the Projects and review. Chapter 8 starts on p. 483 / PDF 484.

## 7.1 Diagonalization of Symmetric Matrices

**A.** A symmetric matrix satisfies $A=A^T$. Orthogonal diagonalization means $A=PDP^T$ with $P^TP=I$ and $D$ diagonal. Theorem 1 (p. 444) proves orthogonality of eigenvectors belonging to distinct eigenvalues. Within a repeated eigenspace, use Gram–Schmidt and normalization to choose an orthonormal basis. Theorem 2 (p. 444) states that real orthogonal diagonalizability is equivalent to symmetry. Theorem 3 (p. 445) collects the spectral properties, including real eigenvalues, equality of algebraic and geometric multiplicities, and an orthonormal eigenbasis. The discussion on p. 446 identifies dependencies, including §5.5 Exercise 28 and Chapter 6 Supplementary Exercise 34, and omits the full diagonalization argument. Spectral decomposition expresses $A$ as $\sum_i\lambda_i\mathbf u_i\mathbf u_i^T$ using the rank-one projections of an orthonormal eigenbasis.

**B.** Exercises 1–6 check symmetry. Exercises 7–12 check orthogonality and request inverses where appropriate. Exercises 25–32 require true/false justification. Exercises 37–38 address parts of the spectral-theorem argument referenced in the exposition. **T** Exercises 43–46 request orthogonal diagonalization. For a repeated eigenvalue, an arbitrary eigenspace basis still needs orthonormalization.

## 7.2 Quadratic Forms

**A.** A real quadratic form is $Q(\mathbf x)=\mathbf x^TA\mathbf x$ with symmetric $A$. Diagonal entries are square-term coefficients. Each off-diagonal pair contributes twice its common entry to the mixed coefficient. Orthogonally diagonalize $A$ and set $\mathbf x=P\mathbf y$. The Principal Axes Theorem (Theorem 4, p. 451) removes all mixed terms, giving $Q=\sum_i\lambda_i y_i^2$. The eigenvectors describe the principal axes. Theorem 5 (pp. 453–454) proves classification by sign: all positive eigenvalues give positive definiteness, all negative give negative definiteness, and mixed signs give indefiniteness. Zero eigenvalues require checking the remaining signs. The Numerical Notes mention a positive-diagonal triangular square-root factor for positive definite matrices.

**B.** Early exercises identify symmetric form matrices and make orthogonal changes of coordinates. Exercises 9–18 combine classification with a change of variables, with **T** on 15–18. Exercises 21–30 require reasons. Exercises 31–32 develop criteria for the supplied $2\times2$ form matrix. Exercise 34 supplies a factor used by Supplementary Exercise 23. The chapter review later asks for the Cholesky equivalence.

## 7.3 Constrained Optimization

**A.** Theorem 6 (p. 458) proves that the minimum and maximum of $\mathbf x^TA\mathbf x$ for $\|\mathbf x\|=1$ are the smallest and largest eigenvalues of symmetric $A$. They are attained at unit vectors in the corresponding eigenspaces. In principal coordinates the fractions $y_i^2$ sum to one. Theorems 7–8 (pp. 459–460) maximize on the unit sphere under orthogonality to successive previously chosen unit eigenvectors. The maximum is the next eigenvalue in descending order, with multiplicities. Theorem 7’s proof idea is illustrated by a diagonal example. Theorem 8 is stated without proof. Example 6 uses rescaling to turn its ellipsoidal boundary constraint into a spherical one.

**B.** The exercises ask for both extremal values and vectors in the prescribed constraints. Exercises 14–17 are **T** and follow the instructions for 3–6. For a repeated extreme eigenvalue there can be many unit extremizers. On an inequality-constrained set, a boundary calculation alone requires a separate argument that the desired extremum is attained there.

## 7.4 The Singular Value Decomposition

**A.** For real $m\times n$ $A$, $A^TA$ is symmetric positive semidefinite since $\mathbf v^TA^TA\mathbf v=\|A\mathbf v\|^2$. The singular values are the square roots of the eigenvalues of $A^TA$ in descending order, with zero values included by the book’s convention. Theorem 9 (p. 465) proves that for an orthonormal eigenbasis $\mathbf v_i$, the nonzero $A\mathbf v_i$ form an orthogonal basis of $\operatorname{Col}A$ and their count is $\operatorname{rank}A$.

Theorem 10 (p. 466) proves $A=U\Sigma V^T$ for orthogonal $U$ and $V$ of orders $m$ and $n$. The rectangular $\Sigma$ holds the positive singular values on its leading diagonal and zeros elsewhere. For $\sigma_i>0$, set $\mathbf u_i=A\mathbf v_i/\sigma_i$, then complete the left basis orthonormally. The singular values are determined by $A$ while the singular vectors can vary. Example 6 identifies bases for the four fundamental subspaces: the first $r$ columns of $U$ for the column space, the rest for the left null space, the first $r$ columns of $V$ for the row space, and the rest for the null space. The Invertible Matrix Theorem conclusion (p. 470) adds (s)–(v), including full row space and $n$ positive singular values for a square invertible matrix.

Examples 7–8 (pp. 470–471) give the reduced decomposition $A=U_rDV_r^T$ and pseudoinverse $A^+=V_rD^{-1}U_r^T$. They show that $A(A^+\mathbf b)$ is the orthogonal projection of $\mathbf b$ and point to the chapter review for the minimum-length proof. The numerical notes distinguish exact rank from effective numerical rank and favor direct numerical SVD over forming $A^TA$. For square invertible $A$, $\sigma_1/\sigma_n$ is the condition number in the Euclidean norm.

**B.** Exercises 1–4 ask for singular values and 5–12 for complete SVDs. Exercises 17–24 specify the shapes of $U,\Sigma,V$ and ask for consequences of the factorization. Exercise 19 establishes identification of the singular values from any SVD. Exercises 26–27 require two-decimal results under their stated method, and **T** Exercises 28–29 revisit §2.3 test matrices for condition numbers.

**Printed correction.** Practice Problem 2 on p. 471 / PDF 472 repeats $A^TA$ on both sides of the displayed similarity equation. The remark below it and the worked solution on p. 473 / PDF 474 give the intended identity $AA^T=Q^T(A^TA)Q$ for square $A$, with $Q=VU^T$. Use that identity for the exercise-stage result.

## 7.5 Applications to Image Processing and Statistics

**A.** Store $N$ observations as columns and subtract their sample mean $\overline{\mathbf x}$ to form a mean-deviation matrix $B$. For $N>1$ the sample covariance is $S=BB^T/(N-1)$. Ordered orthonormal eigenvectors of $S$ give principal directions, and their eigenvalues give the variances of the corresponding centered scores. The diagonal covariance in those coordinates expresses lack of correlation, not statistical independence. Successive directions maximize variance subject to the given unit and orthogonality conditions from §7.3. Explained variance for the first $k$ components is $\sum_{j=1}^k\lambda_j/\sum_j\lambda_j$ when total variance is positive. The SVD of $B^T/\sqrt{N-1}$ supplies those directions as right singular vectors. See pp. 474–478, including the p. 478 Numerical Notes.

**B.** Exercises 1–2 construct centered data and covariance. **T** Exercises 5–6 use stated satellite data. Exercises 7–10 work variance-maximizing directions for earlier data or a given covariance, with **T** on 10. Exercises 11–13 establish covariance and centering properties for the stated data. The practice solution that runs onto p. 481 briefly links best-direction fitting to orthogonal regression.

## Chapter end

**Projects, p. 481 / PDF 482.** *Conic Sections and Quadric Surfaces* applies the Principal Axes Theorem to geometric classification. *Extrema for Functions of Several Variables* uses quadratic forms to examine extrema. The PDF identifies both as online tasks.

**Supplementary Exercises, pp. 481–482 / PDF 482–483.** The opening true/false block requires justifications. Later problems include Cholesky (23–24), Gram matrices and positive semidefiniteness (25–26), and a polar decomposition derived from the SVD (27). In Exercise 24(b), keep the symmetric-matrix setting and the unit-lower-triangular convention for $L$ from §2.5. Positive LU pivots alone do not imply a positive quadratic form for an arbitrary nonsymmetric matrix. For example, $A=\begin{bmatrix}1&4\\0&1\end{bmatrix}$ has positive pivots, yet $(1,-1)A(1,-1)^T=-2$.

Exercises 28–30 develop the two orthogonal projections $AA^+$ and $A^+A$, verify identities, and prove the minimum-length exact or least-squares solution result. **T** Exercises 31–32 use the SVD and verify the stated norm comparisons. Exercise 29 specifically invokes §6.3 Exercise 31. These arguments distinguish an already-stated pseudoinverse formula from the proof expected at the chapter end.

Rendered checks at pp. 449, 456, 466, 471, 473 and 481–482 distinguish previous practice, block shapes, the printed similarity mismatch, and cross-page review prompts. Coverage ends at Supplementary Exercise 32. Selected answers begin at A-32 / PDF 732 and the supplementary answer heading appears at A-35 / PDF 735.
