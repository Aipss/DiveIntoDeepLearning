# Chapter 6 — Orthogonality and Least Squares

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. Locations give printed page / one-based PDF page. Add one to the printed page throughout. **A** records what is available after reading a section. **B** records exercise-stage arguments and local requirements. Distinguish the standard dot product on coordinate spaces from the inner products introduced in §6.7.

| Unit | Opening printed / PDF | Exercises (printed pages) | Worked practice (printed pages) |
| --- | --- | --- | --- |
| *Artificial Intelligence and Machine Learning* | 373 / 374 | — | — |
| 6.1 *Inner Product, Length, and Orthogonality* | 374 / 375 | 1–42, 380–381 | 382 |
| 6.2 *Orthogonal Sets* | 382 / 383 | 1–44, 388–390 | 390–391 |
| 6.3 *Orthogonal Projections* | 391 / 392 | 1–38, 398–399 | 399 |
| 6.4 *The Gram–Schmidt Process* | 400 / 401 | 1–30, 404–405 | 406 |
| 6.5 *Least-Squares Problems* | 406 / 407 | 1–34, 412–413 | 414 |
| 6.6 *Machine Learning and Linear Models* | 414 / 415 | 1–26, 421–422 | 423 |
| 6.7 *Inner Product Spaces* | 423 / 424 | 1–34, 430 | 431 |
| 6.8 *Applications of Inner Product Spaces* | 431 / 432 | 1–16, 436–437 | 437 |
| *Projects* | 437 / 438 | A–B | Online tasks |
| *Supplementary Exercises* | 438 / 439 | 1–38, 438–439 | Selected answers in the back matter |

The chapter opener motivates fitting and prediction. Prior practice solutions share pp. 382, 391, 406, 414, 423, and 431 with a new heading. On p. 437 the remaining §6.8 exercises and solutions precede the Projects. The Supplementary Exercises start on the next page. PDF 441 is blank. Chapter 7 starts on p. 441 / PDF 442.

## 6.1 Inner Product, Length, and Orthogonality

**A.** The dot product in $\mathbb R^n$ is $\mathbf u^T\mathbf v$. Theorem 1 (p. 375) states symmetry, distributivity, homogeneity, and positivity. Define $\|\mathbf v\|=\sqrt{\mathbf v\cdot\mathbf v}$ and distance by $\|\mathbf u-\mathbf v\|$. Normalization requires a nonzero vector. Orthogonality means dot product zero, so zero is orthogonal to every vector. Theorem 2 (p. 378) gives the Pythagorean equivalence. For a subspace $W$, $W^\perp$ consists of vectors orthogonal to all of $W$ and is a subspace. Testing against a spanning list suffices. Theorem 3 (p. 379) proves $(\operatorname{Row}A)^\perp=\operatorname{Nul}A$ and $(\operatorname{Col}A)^\perp=\operatorname{Nul}A^T$, in the corresponding input and output spaces.

**B.** Exercises 9–12 ask for unit vectors in the given directions, 15–18 test orthogonality, and 19–28 require true/false justification. Exercise 38 establishes that the orthogonal complement is a subspace. Practice Problem 3 asks for $\dim W+\dim W^\perp=n$. **T** Exercises 40–42 use computed vectors and matrices to test or construct relations. Full orthogonal decomposition and best approximation are introduced in §6.3.

## 6.2 Orthogonal Sets

**A.** Theorem 4 (pp. 382–383) proves that an orthogonal list of **nonzero** vectors is independent. Theorem 5 (p. 383) retrieves the coefficient in an orthogonal basis as $(\mathbf y\cdot\mathbf u_i)/(\mathbf u_i\cdot\mathbf u_i)$. For projection onto one line, multiply this scalar by its nonzero direction vector. An orthonormal list also has unit norms. Theorems 6–7 (p. 387) identify orthonormal columns with $U^TU=I$ and give preservation of length, dot products and orthogonality by $U$. For square $U$, $U^T=U^{-1}$ and $U$ is an orthogonal matrix.

**B.** Exercises 7–10 establish an orthogonal basis before expanding the given vector. Exercises 17–22 distinguish orthonormal lists from orthogonal ones and normalize as directed. Exercises 23–32 require true/false reasons. **T** Exercise 43 checks column orthogonality. Exercise 44 normalizes that matrix and compares $U^TU$ with $UU^T$. For a rectangular matrix these products act on different spaces.

## 6.3 Orthogonal Projections

**A.** Theorem 8 (p. 392) proves unique decomposition $\mathbf y=\widehat{\mathbf y}+\mathbf z$ with $\widehat{\mathbf y}\in W$ and $\mathbf z\in W^\perp$. Compute $\widehat{\mathbf y}$ by summing the individual projections onto an orthogonal basis. The result is independent of the chosen basis. Theorem 9 (p. 394) uses the Pythagorean theorem to prove that $\widehat{\mathbf y}$ is the unique closest point in $W$. Distance is $\|\mathbf z\|$. Theorem 10 (p. 395) gives $\operatorname{proj}_W\mathbf y=UU^T\mathbf y$ when $U$ has **orthonormal** columns spanning $W$. Example 5 uses an orthogonal residual for pattern checking.

**B.** Exercises 1–2 grant orthogonality of the stated basis. Exercises 3–6 ask the reader to verify it first. Exercises 7–14 use the decomposition, closest point or best approximation, and 21–30 require reasons. Exercises 33–36 encode the pattern as zeros and ones and explicitly use Example 5. **T** Exercises 37–38 use the earlier matrix from §6.2 Exercise 43. Check whether its columns have been normalized before using the $UU^T$ formula.

## 6.4 The Gram–Schmidt Process

**A.** Theorem 11 (pp. 401–402) proves the Gram–Schmidt construction for a basis of a nonzero subspace. At step $k$ subtract the projection of $\mathbf x_k$ onto the preceding span. Each prefix spans the same space as the corresponding input prefix. Starting with an independent list makes every new residual nonzero. Normalize for an orthonormal basis. Theorem 12 (p. 403) proves the thin QR factorization for $m\times n$ $A$ with independent columns: $Q$ is $m\times n$ with orthonormal columns and $R=Q^TA$ is invertible upper triangular with positive diagonal in the given construction. The Numerical Notes on p. 404 discuss loss of orthogonality from roundoff.

**B.** Exercises 1–6 specify Gram–Schmidt and request an orthogonal basis. Later groups ask for orthonormal outputs or QR factors. Exercises 13–14 supply $Q$ from Gram–Schmidt and ask for $R$. Exercises 17–22 require justifications. **T** Exercises 28–30 link orthogonal basis construction, QR for the same matrix, and the stated orthonormal recurrence. The QR least-squares solver is proved in §6.5.

## 6.5 Least-Squares Problems

**A.** A least-squares solution minimizes $\|\mathbf b-A\mathbf x\|$. The fitted vector $A\widehat{\mathbf x}$ is the unique projection of $\mathbf b$ onto $\operatorname{Col}A$, even when coefficients are nonunique. Theorem 13 (pp. 407–408) proves that the solution set is exactly the nonempty solution set of $A^TA\mathbf x=A^T\mathbf b$. Theorem 14 (p. 409) equates uniqueness for every $\mathbf b$, independent columns and invertibility of $A^TA$. When $A=QR$ has full column rank, Theorem 15 (p. 411) gives $R\widehat{\mathbf x}=Q^T\mathbf b$ with a unique coefficient vector. The adjacent note favors triangular solving and discusses computational practice.

**B.** Exercises 1–4 prescribe normal equations, 5–6 ask for all minimizers, 9–12 distinguish projection from coefficients, and 15–16 prescribe QR. Exercises 17–26 require justified true/false under the stated size assumptions. **T** Exercise 34 returns to the filter in §4.8 Example 2. The same minimum residual may arise from several coefficient vectors.

## 6.6 Machine Learning and Linear Models

**A.** Put model features in the columns of a design matrix $X$, observations in $\mathbf y$, and coefficients in $\boldsymbol\beta$. A straight-line model uses a ones column and a predictor column. Other curves may use transformed features such as polynomial powers, and sometimes a transformed response. The linear least-squares step minimizes residuals in the chosen response scale. With independent columns, solve $X^TX\widehat{\boldsymbol\beta}=X^T\mathbf y$. Fitted observations are projections onto $\operatorname{Col}X$. The examples on pp. 415–420 develop line fitting, learned prediction, other curves and multiple regression. The Study Guide pointer on p. 420 concerns model geometry.

**B.** Exercises 1–4 specify a least-squares line. Subsequent examples and exercises select features and response transformations from model assumptions. **T** Exercises 17–19 use orbit, blood-pressure and takeoff data. The takeoff dataset is reused in §6.8 Exercise 15 with a weighting change. Exercises 25–26 state their design-matrix setting and ask for properties of the fitted system. Rebuilding features as specified is part of a model-construction task.

## 6.7 Inner Product Spaces

**A.** A real inner product is symmetric, linear in one argument (and thus both), and positive definite. It gives a norm, distance and orthogonality. Examples on pp. 423–426 use positive coordinate weights and polynomial evaluation at distinct nodes. For $\mathcal P_n$, $n+1$ distinct nodes ensure that zero sampled values imply the zero polynomial. Orthogonal projection and Gram–Schmidt use the stated inner product. Theorems 16–17 (p. 427) prove Cauchy–Schwarz and the triangle inequality. Example 7 introduces $\langle f,g\rangle=\int_a^bf(t)g(t)\,dt$ on continuous real functions on a nondegenerate interval. This uses integral calculus.

**B.** Exercises 3–8 specify evaluation at $-1,0,1$. Exercises 19–24 require justified true/false answers. Exercises 27–30 use the integral product in the stated function space. **T** Exercises 33–34 extend orthogonal polynomial or function bases using the given product. Standard coordinate lengths cannot be substituted for the chosen norm.

## 6.8 Applications of Inner Product Spaces

**A.** Weighted least squares uses the book’s convention $W=\operatorname{diag}(w_1,\ldots,w_n)$ with $w_i>0$. The objective is $\|W(\mathbf y-A\mathbf x)\|^2=\sum_i w_i^2(y_i-\widehat y_i)^2$. Solve ordinary least squares on $WA$ and $W\mathbf y$. When the prompt supplies $W$ itself, its entries are the row multipliers. Trend analysis uses orthogonal polynomial features under a discrete data inner product. In *Fourier Series (Calculus required)*, pp. 433–436, use the integral inner product and the orthogonality of the constant, sine and cosine terms to find the finite-order best approximation. The coefficients are projections with the corresponding norm-squared denominators. The text describes mean-square convergence in its stated setting. A finite projection calculation does not give a pointwise convergence theorem.

**B.** Exercises 1–4 concern weighting or trend analysis. Exercises 5–14 use the integral in equation (6). Exercise 10 supplies a discontinuous square wave, so compute its coefficients by integrating separately across the jump. Exercises 11–12 forbid integration calculations and use trigonometric identities instead. **T** Exercise 15 revisits §6.6 Exercise 19 under a new weight assumption. **T** Exercise 16 compares finite Fourier approximations to the square wave from Exercise 10.

## Chapter end

**Projects, p. 437 / PDF 438.** *The QR Method for Finding Eigenvalues* connects QR and eigenvalue computation. *Finding the Roots of a Polynomial with Eigenvalues* combines a matrix representation with the QR method. The PDF indexes the online tasks.

**Supplementary Exercises, pp. 438–439 / PDF 439–440.** Exercises 1–19 use the standard inner product and require true/false justifications. Exercises 20–32 combine orthogonality, projections, approximation and matrix arguments. Exercise 27 asks for least-squares approximation without first constructing an orthogonal basis. Exercise 29 spans the pages. Exercises 33–34 introduce the real Schur factorization under the specified assumptions and use QR of a diagonalizing matrix. The nearby footnote distinguishes the complex Schur form. **T** Exercises 35–38 test the condition-number estimate (2) by solving the original and perturbation equations, referring to ill-conditioning from §2.3.

Rendered checks at pp. 391, 399, 423 and 437–439 distinguish the Study Guide pointers, basis/normalization cues, technology markers and section boundaries. Coverage ends at Supplementary Exercise 38. Selected answers begin at A-28 / PDF 728, and the supplementary answer heading appears at A-31 / PDF 731.
