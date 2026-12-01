# Chapter 3 — Determinants

David C. Lay, Steven R. Lay, and Judi J. McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. References pair the printed page with the one-based PDF page. In this chapter, the PDF page is the printed page plus one.

**A** records what a reader can use after the exposition, before attempting the section’s Practice Problems or Exercises. **B** records what changes after an exercise is worked or a worked solution is read. A theorem becomes available at its statement, while a problem assigning its proof still requires the specified argument. Method requests and technology marks apply to their printed scopes.

## Chapter order and shared pages

| Unit | Opening printed / PDF | Numbered exercises | Worked practice solutions |
| --- | --- | --- | --- |
| Introductory Example, *Weighing Diamonds* | 195 / 196 | — | — |
| 3.1 *Introduction to Determinants* | 196 / 197 | 1–52, pp. 201–203 / PDF 202–204 | p. 203 / PDF 204 |
| 3.2 *Properties of Determinants* | 203 / 204 | 1–54, pp. 209–211 / PDF 210–212 | p. 211 / PDF 212 |
| 3.3 *Cramer's Rule, Volume, and Linear Transformations* | 212 / 213 | 1–41, pp. 219–221 / PDF 220–222 | p. 221 / PDF 222 |
| *Chapter 3 Projects* | 221 / 222 | A–B, directory | Full tasks online |
| *Chapter 3 Supplementary Exercises* | 221 / 222 | 1–34, pp. 221–223 / PDF 222–224 | Selected answers in the back matter |

On p. 196 / PDF 197, the weighing vignette ends above the §3.1 heading. On p. 203 / PDF 204, §3.1 Exercise 52 and its worked Practice Problem end before §3.2 begins. On p. 221 / PDF 222, §3.3 Exercise 39 continues at the top, followed by Exercises 40–41, the Practice Problem solution, Projects and Supplementary Exercises. PDF 225 is an intentionally blank leaf. Chapter 4 begins on p. 225 / PDF 226.

## Introductory Example — Weighing Diamonds

The design matrix $D$ has one row per weighing and one column per object. With the book’s convention, the entry is $-1$ for the left pan and $+1$ for the right pan. The vignette supplies $\det(D^TD)$ as the criterion for comparing designs in this model, with a larger value preferred. The criterion is an application assumption at this point. §3.1 Exercises 51–52 reuse it to compare the supplied matrices and interpret their rows. The vignette also previews the use of determinants for area, volume, and the Jacobian.

## 3.1 Introduction to Determinants

| Available at A | Source and scope |
| --- | --- |
| For a $1\times1$ matrix, the determinant is its sole entry. For square $A$ of size $n\ge2$, $A_{ij}$ is the submatrix obtained by deleting row $i$ and column $j$. The determinant is defined recursively by the signed first-row expansion. The cofactor is the **number** $C_{ij}=(-1)^{i+j}\det A_{ij}$. The signs refer to positions in the matrix being expanded. | pp. 196–198 / PDF 197–199, definition and Example 1. §2.2 already supplied the $2\times2$ determinant. The opening $3\times3$ elimination motivates the definition and anticipates the general invertibility criterion in §3.2. |
| Theorem 1 extends cofactor expansion to every row or column, so $\det A=\sum_j a_{ij}C_{ij}$ for a fixed row and $\det A=\sum_i a_{ij}C_{ij}$ for a fixed column. Choose a line with many zeros for efficient hand calculation. Theorem 2 gives the product of the diagonal entries for a triangular matrix. | pp. 198–199 / PDF 199–200, Theorems 1–2 and Examples 2–3. The exposition omits the proof of Theorem 1 and explains Theorem 2 by repeated cofactor expansion. |
| Cofactor expansion is useful when a row or column is sparse. General recursive expansion has factorial-scale cost on dense matrices. The section previews cheaper computation by elimination but develops it in §3.2. | p. 200 / PDF 201, *Numerical Note* and the adjacent Practice Problem. |

### Check on the printed bound

The *Reasonable Answers* box (p. 200 / PDF 201) gives the bound $|\det A|\le np$, where $p$ is the product of the $n$ largest entry magnitudes, counted with multiplicity. The estimate works for $n=2$. The stated general bound fails already for $n=3$. For example, $A=\begin{bmatrix}1&1&1\\1&-1&1\\1&1&-1\end{bmatrix}$ has $p=1$ and determinant $4$, as seen by subtracting the first row from each of the other rows and expanding. The recursive expansion has at most $n!$ signed products, each of magnitude at most $p$, so $|\det A|\le n!p$ is a valid general bound. It is a plausibility check. To show that a candidate value is attainable under entry constraints, give a matrix attaining it. This distinction applies to Exercise 46, which uses $3\times3$ matrices.

**B and prompt scope.** The Practice Problem uses the sparse third column, then a sparse column in the resulting minor. Exercises 1–8 specify first-row expansion, and 1–4 also require second-column expansion. Exercises 9–14 ask for the least work at each expansion step. Exercises 15–18 use the displayed diagonal shortcut for $3\times3$ only. Exercises 19–24 ask for observed effects of elementary row operations from given pairs. Exercises 25–30 form elementary matrices and compute their determinants. Exercises 31–32 use those examples to justify the requested general observations. Exercises 33–36 check $\det(EA)=\det E\det A$ in the supplied $2\times2$ cases. §3.2 uses these checks as the base case of Theorem 3. Exercises 37–38 investigate scaling, and 39–42 require justified true/false verdicts. Exercises 43–44 compare determinant and parallelogram area before the general geometric theorem. Exercise 43 varies one entry. Exercise 44 reverses the column order. Both ask for a drawing and explanation. Exercises 45–46 ask about reasonable determinant values under entry bounds.

**T** applies to Exercises 47–52. Exercises 47–50 compare determinants under inverses, products, sums, transpose and scalar changes. These are experiments and conjecture prompts. The general identities become available in §3.2. Exercise 47 specifies what to do if a randomly generated matrix is singular. Exercise 50 refers to §2.1 Exercise 44 and asks for checks at additional sizes. Exercises 51–52 reuse the weighing criterion, with the placement rule determined by each row’s signs.

## 3.2 Properties of Determinants

| Available at A | Source and scope |
| --- | --- |
| Theorem 3 gives the determinant changes from elementary row operations on square matrices. Replacement preserves it, interchange negates it, and scaling a row by $r$ multiplies it by $r$. In elimination using only replacements and $s$ interchanges, $\det A=(-1)^s\det U$ for echelon form $U$. If any row scaling is used, account for its factor as well. In the nonsingular case the unscaled echelon pivots give the diagonal product. The singular case has determinant zero. | pp. 203–205 / PDF 204–206, Theorem 3, Examples 1–3 and equation (1). The proof on p. 208 / PDF 209 uses induction by expansion on an unchanged row, beginning from §3.1 Exercises 33–36. The *Numerical Notes* on p. 205 connect elimination to practical determinant computation. |
| Theorem 4 proves that square $A$ is invertible exactly when $\det A\ne0$. It extends the Invertible Matrix Theorem from §2.3. A dependent set of columns or rows forces zero determinant. Repeated or zero rows and columns are immediate sufficient cases. | p. 205 / PDF 206, Theorem 4 and Example 3. Echelon form proves the equivalence. |
| Theorem 5 gives $\det(A^T)=\det A$, with an induction proof using row and column expansions. It carries the row-operation laws over to columns. Theorem 6 gives $\det(AB)=\det A\det B$ for square matrices of the same order. Its proof handles singular $A$ using §2.3 Exercise 35 and handles invertible $A$ by factoring it into elementary matrices. | pp. 206–209 / PDF 207–210, Theorems 5–6, Example 5 and the proof block. |
| The determinant is linear in any one column while every other column is fixed. The analogous row property follows by transposition. The book states the column additivity property and points to Exercise 49 for its cofactor-expansion argument. | pp. 207–208 / PDF 208–209, *A Linearity Property of the Determinant Function*. The preceding warning notes that, for arbitrary matrix sums, $\det(A+B)$ can differ from $\det A+\det B$. |

**B and prompt scope.** Practice Problems 1–3 use determinant reduction, test independence, and derive $\det A=\pm1$ under $A^2=I$. Exercises 1–4 identify the property illustrated. Exercises 5–10 prescribe reduction to echelon form, and 11–14 require combining reduction and expansion. Exercises 15–20 take the displayed determinant values as givens for symbolic computations. Exercises 21–23 require determinants for invertibility, 24–26 require determinants for independence, and 27–34 ask for justified true/false verdicts. Exercise 35 treats a matrix power. Exercise 36 specifically requests Theorem 3 instead of Theorem 4 and asks readers to extend the repeated-row result to columns.

Exercises 37–42 require naming a supporting theorem. They derive the reciprocal rule $\det(A^{-1})=1/\det A$, consequences for powers, equality of $\det(AB)$ and $\det(BA)$, determinant invariance under similarity, the $\pm1$ conclusion for $U^TU=I$, and $\det(rA)=r^n\det A$. These are deductions from the section at A and proof targets in the corresponding exercises. Exercises 43–44 check the product identity without Theorem 6. Exercises 45–46 use determinant rules for specified expressions. Exercises 47 and 49 explore single-row or single-column additivity. Exercise 48 tests additivity for a full matrix sum, and Exercise 50 relates right multiplication by an elementary matrix to column operations. Exercises 51–52 ask whether reported numerical outputs fit determinant identities. **T** Exercise 53 compares Gram determinants for rectangular examples. **T** Exercise 54 tests the relation between a small determinant and near singularity. Keep exact singularity (Theorem 4) distinct from numerical sensitivity (§2.3).

## 3.3 Cramer's Rule, Volume, and Linear Transformations

| Available at A | Source and scope |
| --- | --- |
| For invertible $A$ and $\mathbf b\in\mathbb R^n$, define $A_i(\mathbf b)$ by replacing column $i$ of $A$ with $\mathbf b$. Cramer’s Rule gives $x_i=\det A_i(\mathbf b)/\det A$. The proof writes $A_i(\mathbf b)$ as $A$ times an identity matrix with one column replaced by the solution vector, then uses the product theorem. A parameter-dependent system can use the quotient at values for which the denominator is nonzero. | pp. 212–214 / PDF 213–215, Theorem 7, Examples 1–2 and *Application to Engineering*. Laplace transforms motivate the parametric algebraic example. The section supplies the resulting system and does not teach that transform method. |
| The adjugate is the transpose of the matrix of cofactors, so $(\operatorname{adj}A)_{ij}=C_{ji}$. For invertible $A$, $A^{-1}=(\operatorname{adj}A)/\det A$. The derivation uses Cramer’s Rule with the coordinate vectors as right-hand sides to compute the columns of the inverse. | pp. 213–215 / PDF 214–216, equation (4), Theorem 8 (*An Inverse Formula*) and Example 3. *Numerical Notes* on p. 215 describe the theoretical value and computational cost of the formulas. |
| For columns in $\mathbb R^2$ or $\mathbb R^3$, $|\det A|$ is the area of their parallelogram or the volume of their parallelepiped. The scalar can be zero in a degenerate case. For a figure described by vertices, use edge vectors with the same base vertex. The proof uses the preservation of the absolute determinant and geometric size under shears and interchanges. | pp. 215–217 / PDF 216–218, Theorem 9, figures and Example 4. The text assumes ordinary Euclidean area and volume. The margin *Study Guide* pointer on p. 215 directs readers to an additional geometric proof. |
| Under a linear map with standard matrix $A$, parallelogram area in $\mathbb R^2$ and parallelepiped volume in $\mathbb R^3$ scale by $|\det A|$. Multiply the edge matrix on the left by $A$ and use determinant multiplicativity. Translation of the region does not affect the computation. The text extends the conclusion to regions of finite area or volume, sketching a limiting argument using small squares in 2D. | pp. 217–219 / PDF 218–220, Theorem 10, Figures 5–7 and Example 5. The latter sends a disk to an ellipse by coordinate scaling. A general nonlinear change-of-variables theorem is outside this exposition. |

**B and prompt scope.** The Practice Problem uses Theorem 10 on a parallelogram and its image. Exercises 1–6 explicitly require Cramer’s Rule. Exercises 7–10 ask for both the parameter range of unique solvability and the solution in that range. Exercises 11–16 explicitly require the adjugate and Theorem 8. Exercise 17 reconciles the formula with the $2\times2$ result of §2.2, and Exercise 18 uses integer entries and determinant 1. Exercises 19–24 use determinant area or volume from vertices. Exercise 25 demands a geometric argument for the $3\times3$ singularity criterion without §3.2 Theorem 4. Exercise 26 proves the translation-of-an-image identity used in the proof of Theorem 10. Exercises 27–28 apply the area-scaling formula, 29–30 develop triangle formulas with 30 reusing 29, and 31–32 extend the method to an ellipsoid and tetrahedra. Exercises 33–34 check an inverse and the plausibility of a geometric result. Exercises 35–38 require justification. **T** Exercises 39–41 compare the formulas with numerical methods. Exercise 39 spans pp. 220–221, and Exercise 41 conditions its flop-count request on MATLAB having the named command.

## Chapter 3 Projects

The directory on p. 221 / PDF 222 lists two online projects. These entries record the printed scope. Results obtained in a project become available to a reader after the relevant task is worked.

| ID and title | Directory scope |
| --- | --- |
| A. *Weighing Design* | Extend the opening weighing model and its design matrices for small, light objects. |
| B. *Jacobians* | Explore how a Jacobian determinant enters changes of variables for double and triple integrals. The full instructions are online. |

## Chapter 3 Supplementary Exercises

| Printed / PDF | Coverage and timing |
| --- | --- |
| pp. 221–222 / PDF 222–223, Exercises 1–20 | Exercises 1–15 assume square matrices and require justified true/false verdicts. Exercises 16–18 require row operations to establish zero determinants. Exercises 19–20 compute the displayed determinants. |
| p. 222 / PDF 223, Exercises 21–27 | Exercises 21–22 use a determinant for a line through two distinct points. Exercises 23–24 treat Vandermonde determinants and quadratic interpolation, building on the Vandermonde setup in Chapter 2 Supplementary Exercise 25. The area interpretation and adjugate reasoning from §3.3 recur in 25–27. |
| pp. 222–223 / PDF 223–224, Exercises 28–32 | Determinant formulas for block matrices, a block elimination construction, and structured determinants. Exercises 31–32 point to Exercise 16 in print. The matching matrix and formula are in Exercise 30, while Exercise 16 gives a specific numerical determinant to show is zero. Treat 30 as the working cross-reference. **T** Exercise 32 asks for software confirmation and continues onto p. 223. |
| p. 223 / PDF 224, Exercises 33–34 | **T** Exercises explore structured determinant patterns. Exercise 34 explicitly requires justifying the conjecture using 28(c) and 33 as indicated. |

## Source and grading checkpoints

- **Signs and factors.** Check the cofactor sign pattern separately from row-swap parity and scaling. The diagonal product rule applies to triangular matrices, and the pivot shortcut needs the determinant factors from the chosen reduction.
- **Solution methods.** Check whether a prompt requests expansion, reduction, a combination of the two, or a specific theorem. For Cramer’s Rule or the adjugate formula, establish the nonzero denominator under the given hypotheses.
- **Geometry.** Confirm that the edge vectors share a vertex and use the absolute determinant for area or volume. Image-size scaling by $|\det A|$ uses the standard matrix of the stated linear map.
- **Page checks.** Rendered p. 200 / PDF 201 confirms that the printed bound is $np$. On p. 201 / PDF 202, the determinant bars, diagonal arrows and two columns distinguish the $3\times3$ shortcut from nearby exercise groups. On pp. 217–219 / PDF 218–220, use the figures and the formula boxes together to distinguish transformed vertices, approximating squares and image areas. On p. 221 / PDF 222, use the section content and headings together to assign the last exercises and worked solution correctly.
- **Coverage.** The record ends at Supplementary Exercise 34 on p. 223 / PDF 224. Chapter 3 selected answers start at A-15 / PDF 715, and the Supplementary Exercises answer block starts at A-16 / PDF 716. Full online project instructions and Study Guide contents are outside the inspected PDF.
