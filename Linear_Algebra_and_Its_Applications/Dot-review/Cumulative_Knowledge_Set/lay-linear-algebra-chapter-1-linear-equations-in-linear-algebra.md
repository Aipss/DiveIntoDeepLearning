# Chapter 1 — Linear Equations in Linear Algebra

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. This chapter uses real scalars. Introduction points are based on continuous coverage of the printed sequence from the front matter through the relevant section. The notation guide provides earlier access by lookup only. Locations below give **printed page / one-based PDF page**. For a printed range here, add 1 to either endpoint to get the PDF location.

**A** is the reader who has finished the exposition and is about to attempt the Practice Problems or Exercises. **B** records what changes after a particular task has been completed or its worked solution has been consulted. Task instructions and hints travel with their numbered scope. A task asking for a proof still requires that proof even when the result has already been stated. Answer-key and Study Guide lookups are post-attempt references. The chapter record describes the textbook sequence and makes no inference about personal progress.

## Chapter order and shared pages

| Unit | Opening printed / PDF | Numbered exercises | Worked practice solutions |
| --- | --- | --- | --- |
| Introductory Example, *Linear Models in Economics and Engineering* | 25 / 26 | — | — |
| 1.1 *Systems of Linear Equations* | 26 / 27 | 1–44, pp. 34–36 / PDF 35–37 | pp. 36–37 / PDF 37–38 |
| 1.2 *Row Reduction and Echelon Forms* | 37 / 38 | 1–46, pp. 47–49 / PDF 48–50 | pp. 49–50 / PDF 50–51 |
| 1.3 *Vector Equations* | 50 / 51 | 1–42, pp. 58–60 / PDF 59–61 | pp. 60–61 / PDF 61–62 |
| 1.4 *The Matrix Equation* $A\mathbf x=\mathbf b$ | 61 / 62 | 1–52, pp. 66–68 / PDF 67–69 | pp. 68–69 / PDF 69–70 |
| 1.5 *Solution Sets of Linear Systems* | 69 / 70 | 1–52, pp. 75–76 / PDF 76–77 | p. 77 / PDF 78 |
| 1.6 *Applications of Linear Systems* | 77 / 78 | 1–14, pp. 82–83 / PDF 83–84 | pp. 83–84 / PDF 84–85 |
| 1.7 *Linear Independence* | 84 / 85 | 1–50, pp. 89–90 / PDF 90–91 | pp. 90–91 / PDF 91–92 |
| 1.8 *Introduction to Linear Transformations* | 91 / 92 | 1–48, pp. 97–99 / PDF 98–100 | p. 99 / PDF 100 |
| 1.9 *The Matrix of a Linear Transformation* | 99 / 100 | 1–48, pp. 106–108 / PDF 107–109 | pp. 108–109 / PDF 109–110 |
| 1.10 *Linear Models in Business, Science, and Engineering* | 109 / 110 | 1–14, pp. 115–117 / PDF 116–118 | p. 117 / PDF 118 |
| *Chapter 1 Projects* | 117 / 118, after the last practice solution | A–F, directory | Full project instructions online |
| *Chapter 1 Supplementary Exercises* | 117 / 118, below Projects | 1–49, pp. 117–120 / PDF 118–121 | Selected odd answers begin A-1 / PDF 701 under their own headings |

An opening page may begin with solutions from the preceding section. In particular, p. 99 / PDF 100 contains §1.8 Exercises 45–48 and its practice solutions above §1.9. On p. 117 / PDF 118, finish §1.10 Exercise 14 and its Practice Problem solution before entering the two chapter-end blocks. A footer or running head alone cannot locate a specific exercise.

## Entry vignette

*Linear Models in Economics and Engineering*, pp. 25–26 / PDF 26–27, motivates describing Leontief's sector data by simultaneous linear equations. It points ahead to §§1.6 and 2.6. At this point it is an application preview. The equilibrium-price computation becomes available in §1.6 and the later input–output model retains its §2.6 location.

## 1.1 Systems of Linear Equations

| Available at A | Source and scope |
| --- | --- |
| A linear equation uses first-power variables with constant coefficients. A solution tuple satisfies each equation; the solution set collects all such tuples. Equivalent systems have equal solution sets. Real systems are consistent with one or infinitely many solutions and inconsistent with zero. With two variables, intersections of the associated lines illustrate the three cases. | pp. 26–28 / PDF 27–29, definitions and geometry. |
| A coefficient matrix records coefficients in a fixed variable order, using zeros for missing variables. An augmented matrix adds the right-hand side. Matrix size is rows by columns. | p. 28 / PDF 29. |
| Replacement by a multiple of a different row plus the original row, interchange, and scaling by a nonzero constant are reversible. Row-equivalent augmented matrices describe equivalent systems. Eliminate and back-solve using the transformed equations. A row with zero coefficient entries and a nonzero right-hand side is a contradiction. | Example 1, pp. 29–31 / PDF 30–32, and Examples 2–3, pp. 31–33 / PDF 32–34, worked demonstrations. |
| Substitute a candidate into the original equations. In applied floating-point calculations distinguish computed approximations from exact elimination. | *Reasonable Answers* and *Numerical Note*, p. 33 / PDF 34. The former gives a verification method and the latter computational context. |

**B and prompt scope.** Practice Problems 1–4 cover choosing a row operation, inconsistency, testing a proposed tuple, and deriving a parameter condition for dependent equations. Exercises 1–4 ask for elementary row operations, on equations or on the augmented matrix, including finding line intersections; 5–6 use the given matrices as augmented and ask for the next two operations in words; 7–10 continue a partially reduced matrix. Exercises 15–18 explicitly verify 11–14 in the original equations. Exercises 21–26 use common intersections or parameter values, and 27–34 require a true/false verdict with justification. Exercises 35–38 derive consistency constraints or construct systems; 39–42 require the forward and reverse elementary operation. Exercises 43–44 share a steel-plate model: set it up first, then solve it using the local row-swap hint if useful. §1.10 Exercise 14 explicitly returns to this model. The general echelon algorithm and the pivot terminology enter in §1.2.

## 1.2 Row Reduction and Echelon Forms

| Available at A | Source and scope |
| --- | --- |
| Echelon form has zero rows below nonzero rows, leading entries stepping right, and zeros below leading entries. Reduced echelon form also makes each leading entry 1 and the only nonzero entry in its column. Ordinary echelon forms can differ. | Definition and Example 1, pp. 37–38 / PDF 38–39. Its schematic uses boxed pivots, stars for arbitrary entries and explicit zeros. |
| Every matrix is row equivalent to exactly one reduced echelon matrix. Pivot positions in the original matrix correspond to the leading ones of that reduced form. A pivot column contains such a position. A pivot, as a working entry in the algorithm, can change as rows are operated on. | Theorem 1, p. 38 / PDF 39, and definition/examples, pp. 39–42 / PDF 40–43. The proof of Theorem 1 is in Appendix A, p. 597 / PDF 683, for readers who consult it. It uses a column-dependence fact attributed to §4.3. |
| Forward reduction moves through successive pivot columns to make zeros below each pivot. The backward phase scales pivots to 1 and clears above. Partial pivoting chooses a largest-magnitude candidate in the active column for numerical accuracy. The forward phase dominates the operation count for large square-coefficient systems. | Row Reduction Algorithm, Examples 2–3 and Numerical Notes, pp. 39–45 / PDF 40–46. Partial pivoting is computational guidance; hand reduction can select another nonzero pivot. The Gaussian-elimination footnote (p. 37 / PDF 38) gives historical context. |
| Variables in pivot columns of the **coefficient** matrix are basic, and the others are free. A system is consistent exactly when the **augmented** column is free of a pivot. If consistent, it has a unique solution when there are no free variables, and infinitely many when at least one is free. Express basic variables in terms of freely assigned parameters. | Examples 4–5, Theorem 2 (*Existence and Uniqueness Theorem*), solution procedure and *Reasonable Answers*, pp. 43–46 / PDF 44–47. The theorem consolidates the preceding analysis; substitute assignments to check a parametrization. |

**B and prompt scope.** Practice Problems 1–3 rehearse parametric solutions, dependent rows and how four coefficient pivots in a four-row system settle consistency for any right-hand side. Exercises 1–6 classify forms, find pivots and enumerate schematic cases. Exercises 7–14 ask for general solutions, and 15–18 verify 9–12 by substitution. Exercises 19–20 borrow Example 1's matrix notation; 21–24 make consistency or solution counts depend on parameters; 25–34 require justification of true/false claims. Exercises 35–40 make the coefficient/augmented distinction explicit. Exercises 41–43 introduce the terms *underdetermined* and *overdetermined* locally and test what equation counts can guarantee. Exercise 44 uses the Numerical Note's flop estimates. Exercise 45 introduces polynomial interpolation as a task; Exercise 46 is **T** and asks for a data interpolation model. The project directory repeats interpolation and adds splines; its online instructions are a separate source.

## 1.3 Vector Equations

| Available at A | Source and scope |
| --- | --- |
| Vectors in $\mathbb R^n$ are columns of $n$ real numbers, with entrywise addition and scalar multiplication. In two and three dimensions they have point and arrow interpretations. The parallelogram rule displays a sum in the plane. | pp. 50–53 / PDF 51–54, Examples 1–3 and the boxed algebraic properties of $\mathbb R^n$. |
| A linear combination of fixed vectors has arbitrary real weights, including zero. A vector equation asks for weights. Matching each component produces an equivalent scalar system, with the vectors as columns of its augmented matrix. | pp. 53–56 / PDF 54–57, Examples 4–5 and accompanying statements. |
| $\operatorname{Span}\{\mathbf v_1,\ldots,\mathbf v_p\}$ consists of all linear combinations. To test whether $\mathbf b$ belongs, test consistency of the corresponding augmented system. One nonzero vector spans a line through the origin; in $\mathbb R^3$, two nonzero vectors that are not collinear span a plane through the origin. Degenerate choices can produce a smaller set. | Definition p. 56 / PDF 57 and Examples 6–7, p. 57 / PDF 58. |

**B and prompt scope.** Practice Problems 1–3 ask for a componentwise identity, parameter-dependent span membership, and proof that the sum of two vectors from a common span remains in that span. Exercises 1–16 practice arithmetic, arrows, converting between vector and scalar forms and constructing sample combinations. In 15–16 give the weights and entries, as requested, with no sketch. Exercises 17–22 investigate span and geometric membership; 23–32 are justified true/false. Exercises 33–34 distinguish a listed vector from an element of the span. Exercises 35–36 model quantities by weighted production vectors, with **T** on their part (c). Exercises 37–39 provide or use the center-of-mass formula for the specific point-mass setup, with 38 referring back to 37. Exercise 40 asks for a visual explanation of existence and uniqueness. Exercises 41–42 require componentwise verification of selected stated vector laws. The notation $A\mathbf x$ enters §1.4.

## 1.4 The Matrix Equation $A\mathbf x=\mathbf b$

| Available at A | Source and scope |
| --- | --- |
| For an $m\times n$ matrix $A$ and $\mathbf x\in\mathbb R^n$, $A\mathbf x=\sum_{j=1}^n x_j\mathbf a_j\in\mathbb R^m$. By Theorem 3, $A\mathbf x=\mathbf b$, the corresponding column-combination equation, and the system with augmented matrix $[A\mid\mathbf b]$ have the same solution set. For one fixed $\mathbf b$, the existence condition is membership in the column span. | Definition and Examples 1–3, pp. 61–63 / PDF 62–64; Theorem 3, p. 62 / PDF 63. |
| Theorem 4 equates solvability for **every** $\mathbf b\in\mathbb R^m$, expressibility of every such $\mathbf b$ as a column combination, columns spanning $\mathbb R^m$, and a pivot position in every row of $A$. The proof uses echelon form and the reversibility of row operations. | Theorem 4, p. 63 / PDF 64; its proof is on p. 66 / PDF 67 immediately before the practice block. One successful right-hand side establishes only its own membership. |
| The row rule computes the same product by summing row-entry times vector-entry products. Example 5 illustrates identity matrices. Theorem 5 gives $A(\mathbf u+\mathbf v)=A\mathbf u+A\mathbf v$ and $A(c\mathbf u)=cA\mathbf u$ for conformable dimensions. | Examples 4–5, pp. 64–65 / PDF 65–66; Theorem 5 and proof using three columns as the representative case, p. 65 / PDF 66. *Numerical Note*, p. 66 / PDF 67, compares row- and column-oriented storage when implementing the product. |

**B and prompt scope.** Practice Problems 1–3 contrast one right-hand side with every right-hand side and ask for a matrix with one solvable and one unsolvable case. Exercises 5–10 specify equivalent equation forms; 17–20 use the two supplied matrices; 23–34 require true/false justification. Exercise 35 prohibits row operations and supplies a product to use; 39–40 require constructed matrices outside echelon form. Exercises 41–44 connect row and column counts, span, and uniqueness for a particular right-hand side. Exercises 45–46 call for the relevant property of Theorem 5. Exercises 47–50 test span; **T** Exercises 51–52 reuse matrices from 49–50 and ask what columns can be deleted while preserving span of $\mathbb R^4$. Those selection arguments are exercise work. They do not bring in a general basis theorem from a later chapter.

## 1.5 Solution Sets of Linear Systems

| Available at A | Source and scope |
| --- | --- |
| $A\mathbf x=\mathbf 0$ is homogeneous and always has the trivial solution. It has a nontrivial solution exactly when there is a free variable. Reduce the system, use free variables as parameters, then group their coefficients into constant direction vectors. | pp. 69–73 / PDF 70–74, Examples 1–3 and the boxed parametric-vector procedure. |
| If $A\mathbf x=\mathbf b$ is consistent and $\mathbf p$ is one solution, every solution is $\mathbf p+\mathbf v_h$, with $A\mathbf v_h=\mathbf0$. The homogeneous directions are shared by the consistent systems for this matrix. A line through a point in a nonzero direction is $\mathbf p+t\mathbf v$. | Theorem 6, p. 73 / PDF 74, and nearby examples and diagrams, pp. 71–74 / PDF 72–75. The exposition illustrates the translation. Practice Problem 3 and Exercise 37 ask for the forward and reverse inclusions respectively. The adjacent warning rules out a translation description for an inconsistent system. In the homogeneous case the theorem itself permits the particular solution zero. |
| Verify a particular solution with $A\mathbf p=\mathbf b$ and check homogeneous directions by multiplying by $A$. A full parametrization also accounts for every free variable. | *Reasonable Answers*, pp. 73–74 / PDF 74–75. |

**B and prompt scope.** Practice Problems 1–2 treat plane intersection and comparison with the homogeneous example. Practice Problem 3 proves the first inclusion in Theorem 6 by taking the product of $A$ with the translated vector. Exercises 1–4 ask for as few row operations as possible; 5–6 explicitly invoke Examples 1–2 for parametric vector form. Exercises 7–22 work homogeneous or inhomogeneous parametrizations and comparisons, with 19–20 asking for the geometric comparison. Exercises 23–26 give line directions, including $\mathbf q-\mathbf p$ for the two-point form; 27–36 are justified true/false. Exercise 37 completes the proof of Theorem 6 using $\mathbf w-\mathbf p$. Exercise 38 asks for the uniqueness equivalence when a solution exists. Exercises 41–44 test nontrivial homogeneous solution and solvability for every $\mathbf b$ separately. Exercises 51–52 require proofs of closure under scaling and addition, which use Theorem 5. These proofs are available as completed work; general subspace theory is introduced later.

## 1.6 Applications of Linear Systems

| Available at A | Source and scope |
| --- | --- |
| In a closed exchange economy, each column of the distribution table allocates one sector's entire output. Using sector prices, equate each sector's total receipts and expenditure. This produces a homogeneous linear system after terms are brought to the same side. Any acceptable prices must also suit the economic interpretation. | *A Homogeneous System in Economics*, pp. 77–79 / PDF 78–80, Example 1. |
| Balance a reaction by representing each chemical species as an element-count vector and equating weighted sums for reactants and products. Solve the resulting homogeneous conservation equations and scale a feasible solution to whole-number coefficients. | *Balancing Chemical Equations*, pp. 79–80 / PDF 80–81, worked exposition. |
| At each network node, inflow equals outflow. Known boundary flows become data; their incidence, orientation and units come from the diagram. Solve the linear balance equations, then enforce the model's directional restrictions to obtain feasible parameter ranges. | *Network Flow*, pp. 80–82 / PDF 81–83, Example 2. A negative value in an oriented model represents reverse flow if reverse flow is allowed; a one-way constraint rules it out. |

**B and prompt scope.** Practice Problem 1 sets up the distribution matrix and price equations; its solution explains why column percentages total 100%. Practice Problem 2 reuses Example 2 and adds feasible ranges for two flows. Exercises 1–4 use closed exchange models; 2 explicitly returns to Example 1 with a change of currency. The technology mark applies to 3(c) and 4(b). The group instruction for 5–10 requires the vector equation approach, with **T** and exact/rational arithmetic instructions on 9–10 (9 says “if possible”). Exercises 11–14 use the printed arrows and admit only the directions and conditions each problem permits. A road closure or nonnegativity requirement is local to its stated prompt.

## 1.7 Linear Independence

| Available at A | Source and scope |
| --- | --- |
| An indexed set is independent when its homogeneous vector equation has only the zero-weight solution. Dependence means a relation with at least one nonzero coefficient. For matrix columns, apply this to $A\mathbf x=\mathbf0$, hence independence corresponds to a pivot in every column. | Definition and Examples 1–2, pp. 84–85 / PDF 85–86. |
| For two nonzero vectors, dependence means one is a scalar multiple of the other. For an ordered list of two or more vectors, Theorem 7 says dependence is equivalent to some vector being a combination of the others. In a dependent list with first vector nonzero, some later vector is a combination of its predecessors. | Examples 3–4 and Theorem 7, p. 86 / PDF 87. Proof of Theorem 7 appears on p. 88 / PDF 89. |
| More vectors than entries per vector forces dependence, as does containing the zero vector. The first claim follows from a free variable and the second from a relation supported at the zero vector. | Theorems 8–9 and proofs, pp. 87–88 / PDF 88–89, with Examples 5–6. |

**B and prompt scope.** Practice Problems 1–2 ask for diagnoses involving a scalar multiple or a span, and for a proof that adjoining a vector preserves dependence. Exercises 1–20 involve row tests, span and dependence with parameters or visual data. Exercises 21–28 require justification for true/false; 29–32 explicitly reuse §1.2 Example 1's echelon notation. Exercises 33–36 relate pivot counts to independence and span. Exercises 37–38 prohibit row operations. Exercises 39–44 are **T/F-C**, with a counterexample for a false statement and a justification for a true one. Exercises 45–46 connect column independence or pivots to at-most-one solutions. **T** Exercises 47–50 first choose as many independent columns as possible and then test an omitted column against their span. Exercises 49 and 50 respectively depend on the constructions in 47 and 48. This is an exercise-stage construction before the later systematic treatment of bases.

## 1.8 Introduction to Linear Transformations

| Available at A | Source and scope |
| --- | --- |
| A transformation assigns one output to each input. Domain and codomain specify the input and output spaces; $T(\mathbf x)$ is the image of $\mathbf x$, and the range consists of attained outputs. For $T(\mathbf x)=A\mathbf x$ with $A$ of size $m\times n$, the domain is $\mathbb R^n$, the codomain $\mathbb R^m$, and the range is the column span. Solving $A\mathbf x=\mathbf b$ finds preimages. | pp. 91–93 / PDF 92–94, Examples 1–3 and the domain/range diagrams. |
| Linearity requires preservation of addition and scalar multiplication. Equivalently, preserve every combination of two domain vectors with arbitrary scalar weights. Then $T(\mathbf 0)=\mathbf0$ and $T$ preserves finite linear combinations. Every matrix transformation is linear by §1.4 Theorem 5. | Definition and equations (3)–(5), p. 94 / PDF 95. Examples 4–6, pp. 95–96 / PDF 96–97, illustrate geometry and superposition in a cost model. |

**B and prompt scope.** Practice Problems 1–3 determine matrix dimensions, identify a reflection, and show what happens to an origin-to-vector segment. Exercises 3–6 ask for a preimage and its uniqueness; 9–10 find all vectors mapped to zero. Exercises 13–16 specify a plot using the stated vectors. Exercises 21–30 are justified true/false. The converse statement about matrix representation appears as a question in Exercise 27 here and receives its theorem in §1.9. Exercises 32–36 use spanning vectors and ask for the image of lines, planes, segments or a parallelogram, with collapse allowed where the problem provides for it. Exercises 37–38 test a scalar formula and introduce *affine transformation* in the prompt. Exercise 39 derives preservation of dependence under linear maps. Exercises 40–44 use the stated row-style notation for column-vector inputs. They include proving nonlinearity, deriving a nonzero vector mapped to zero, and verifying reflection and projection in three dimensions. The **T** group in 45–46 finds all inputs mapped to zero, while **T** 47–48 reuse 45–46 respectively to test specified outputs on the same shared page as the §1.9 opening.

## 1.9 The Matrix of a Linear Transformation

| Available at A | Source and scope |
| --- | --- |
| A linear $T:\mathbb R^n\to\mathbb R^m$ has standard matrix $A=[T(\mathbf e_1)\ \cdots\ T(\mathbf e_n)]$. Use the standard coordinate vectors in the domain to determine the columns. Theorem 10 asserts uniqueness and shows the representation using linearity. The text assigns an explicit uniqueness verification to Exercise 41. | Examples 1–3 and Theorem 10, pp. 99–101 / PDF 100–102. Tables 1–4, pp. 102–104 / PDF 103–105, show reflections, contractions and expansions, shears, and projections on the unit square. |
| Onto means every codomain element has at least one preimage. One-to-one means each codomain element has at most one preimage. For linear $T$, one-to-one is equivalent to $T(\mathbf x)=\mathbf0$ having only the trivial solution. Thus the standard matrix columns span the codomain exactly when $T$ is onto, and are independent exactly when it is one-to-one. | Definitions pp. 101 and 104 / PDF 102 and 105; Theorems 11–12 and their proofs pp. 105–106 / PDF 106–107. Together with §§1.4 and 1.7 these are pivot-in-every-row and pivot-in-every-column tests respectively. The proof of Theorem 11 models contrapositive reasoning. |
| To implement a succession of geometric rules in the stated order, track the images of each standard input vector. Practice Problem 1 calls for its application. | Prompt p. 106 / PDF 107; worked solution p. 108 / PDF 109. The general composition proof is exercise work. |

**B and prompt scope.** Practice Problem 1 performs a shear followed by reflection and builds the matrix by following the coordinate vectors. Practice Problem 2 compares onto and one-to-one from five pivots in a $7\times5$ matrix. Exercises 1–10 explicitly grant that $T$ is linear. Exercises 15–16 assume the formula holds for every input; 17–20 ask for a matrix as proof of linearity. Exercises 23–32 need true/false justification. Exercises 33–36 reference transformations in 17, 2, 19 and 14 respectively; 37–38 borrow §1.2 Example 1's pivot notation. Exercises 39–40 require the direct pivot formulations; 41 completes the uniqueness check for Theorem 10 by testing the coordinate vectors; 43 derives dimension inequalities; 44 asks the reader to prove that the composite of two compatible linear maps is linear. **T** applies to 45–48, with one-to-one in 45–46 and onto in 47–48. A general theorem on multiplication of two matrices belongs to Chapter 2.

## 1.10 Linear Models in Business, Science, and Engineering

| Available at A | Source and scope |
| --- | --- |
| Under proportional nutrient amounts and additivity, nutrient-per-unit columns make a matrix whose product with the food-quantity vector is the nutrient total. Interpret any solution in light of units and feasible quantities. | *Constructing a Nutritious Weight-Loss Diet*, pp. 109–111 / PDF 110–112, Example 1 and its table. |
| Assign loop-current directions and apply the signed loop voltage rule, using Ohm's law for resistive drops. A resistance shared by loops contributes current terms with signs set by their relative orientations. A negative solved current reverses the assigned direction. With fixed resistances, the example exhibits linear superposition by adding solutions for different voltage data. | *Linear Equations and Electrical Networks*, pp. 111–113 / PDF 112–114, Example 2. |
| A time-invariant proportional migration model applies one fixed matrix $M$ to each successive state, $\mathbf x_{k+1}=M\mathbf x_k$. The initial state is given separately. A column records the fractions from one current group to each next group; the model uses consistent time increments and the stated population assumptions. | *Difference Equations*, pp. 113–115 / PDF 114–116, Example 3. Successive matrix–vector multiplication is sufficient here. |

**B and prompt scope.** The Practice Problem rewrites Example 1 in matrix form. Exercises 1–4 vary nutrient tables or targets. Technology is marked on 2(b), 3(a)–(b), and 4(b). The **T** group 5–8 explicitly requires the matrix equation; use the original circuit diagrams. The group requests numerical solutions if MATLAB or another matrix program is available. Exercises 9–10 ask for a two-year state from the specified 2020 initial state. **T** Exercises 11–13 iterate population or fleet models; 13 draws on Example 3 and asks readers to interpret their results for two initial states. **T** Exercise 14 refers to §1.1 Exercises 43–44, reuses the averaging model, then asks for checks and a general conjecture about the boundary-to-interior correspondence. That conjecture is work for the exercise. The later eigenvalue and Markov-chain material retains its own introduction and assumptions.

## Chapter 1 Projects

The directory is printed on p. 117 / PDF 118. The PDF provides summaries and sends readers online for the complete instructions. A reader can use the project topics to select an extension. Completion, specific prompts and what each project proves require the actual project material.

| ID and title | Directory scope |
| --- | --- |
| A. *Interpolating Polynomials* | Fit a polynomial through data points by solving a linear system. Related in-book tasks appear in §1.2 Exercises 45–46. |
| B. *Splines* | Fit a piecewise polynomial curve through given points. |
| C. *Network Flows* | Extend the use of systems to model flows, following the §1.6 setting. |
| D. *The Art of Linear Transformations* | Transform polygons to create a geometric design. |
| E. *Loop Currents* | Work with larger loop-current examples of the kind introduced in §1.10. |
| F. *Diet* | Explore nutrient balancing through vector equations. |

## Chapter 1 Supplementary Exercises

| Printed / PDF | Coverage and timing |
| --- | --- |
| pp. 117–118 / PDF 118–119, Exercises 1–25 | The opening instruction requires a justification for every true/false verdict. The set revisits consistency and pivots, homogeneity and translation, span and independence, and the transformation tests. A false statement can be disposed of by a counterexample that satisfies the stated hypotheses. |
| pp. 118–119 / PDF 119–120, Exercises 26–37 | Cases of a scalar equation, constructing planes and solution sets, parameter cases, distinguishing particular and universal right-hand sides, and schematic echelon forms. Exercise 32 expressly points back to §1.2 Example 1. |
| p. 119 / PDF 120, Exercises 38–46 | Parameter-dependent independence, explicit use of §1.7 Theorem 7 in Exercise 40, construction of independent combinations, collinear points and dependence, and transformation arguments. Exercise 46 uses the square standard-matrix case to derive one-to-one from onto. |
| pp. 119–120 / PDF 120–121, Exercises 47–49 | Exercise 47 introduces a Givens rotation locally and provides the relevant standard-matrix setup. Exercise 48 asks for parameters in the given rotation equation. Exercise 49 crosses the page and combines apartment counts with a linear-combination model. The **T** mark appears on 49(c), which asks about feasibility and uniqueness. |

## Grading checkpoints

| Question asked | Available basis at the relevant point |
| --- | --- |
| Does the system have a solution for this $\mathbf b$? | §1.1 equivalent systems and contradiction rows, §1.2 Theorem 2, or §§1.3–1.4 membership in the span of the given columns. |
| Is it solvable for every $\mathbf b$? | §1.4 Theorem 4 or, for a linear transformation into the stated codomain, §1.9 Theorem 12. Check pivots by **row** in the coefficient matrix. |
| Is a solution unique? | Check consistency first. Use no free variables (§1.2) or only the trivial solution of the homogeneous system (§1.5). Independence and one-to-one supply related **column** criteria in §§1.7 and 1.9. |
| Is an expression a proof or a test? | Substitution verifies a candidate. A general solution also accounts for all parameters. A specific theorem statement may be cited once available, while an exercise-assigned proof needs the requested argument. |
| What does a side note allow? | The *Study Guide* pointers in the margins near the ends of §§1.4, 1.7, 1.8 and 1.9 (pp. 68, 90, 99, 108 / PDF 69, 91, 100, 109) direct readers to external study support. *Numerical Notes* and *Reasonable Answers* supply computational guidance and solution checks in their local contexts. Figure captions carry their associated geometric or model data. |

Coverage ends at the continuation of Supplementary Exercise 49 on p. 120 / PDF 121. Section starts, exercise ends and shared-page transitions were checked against the PDF's text and page layouts. Exercise ranges are grouped by their implications for grading. The full online Projects and external Study Guide were outside the inspected source.
