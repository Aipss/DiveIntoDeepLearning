# Chapter 8 — The Geometry of Vector Spaces

Lay, Lay, and McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. References give printed page / one-based PDF page. Add one to the printed page throughout this chapter. **A** records what a reader can use after the exposition. **B** identifies exercise-stage arguments, method requirements and local assumptions.

| Unit | Opening printed / PDF | Numbered exercises (printed pages) | Worked practice (printed pages) |
| --- | --- | --- | --- |
| *The Platonic Solids* | 483 / 484 | — | — |
| 8.1 *Affine Combinations* | 484 / 485 | 1–34, 491–492 | 492–493 |
| 8.2 *Affine Independence* | 493 / 494 | 1–34, 501–502 | 503 |
| 8.3 *Convex Combinations* | 503 / 504 | 1–28, 508–509 | 510 |
| 8.4 *Hyperplanes* | 510 / 511 | 1–36, 517–519 | 519 |
| 8.5 *Polytopes* | 519 / 520 | 1–28, 529–530 | 530 |
| 8.6 *Curves and Surfaces* | 531 / 532 | 1–22, 540–542 | 542 |
| *Chapter 8 Project* | 542 / 543 | A | Online task |
| *Chapter 8 Supplementary Exercises* | 543 / 544 | 1–35, 543–544 | Selected answers at A-39 / PDF 739 |

The Platonic-solids opener motivates vertices, faces and dimensions. Prior practice solutions precede new section headings on shared pp. 493, 503, 510 and 519. On p. 542, §8.6 exercises and practice solutions come before the project directory. Chapter 9 begins on p. 545 / PDF 546.

## 8.1 Affine Combinations

**A.** An affine combination $\sum_i c_i\mathbf v_i$ has $\sum_i c_i=1$, with arbitrary real coefficients. Its allowed coefficient signs distinguish an entire affine line from the line segment introduced in §8.3. The affine hull contains all finite affine combinations. Theorem 1 (p. 485) writes a finite affine hull as $\mathbf v_1+\operatorname{Span}\{\mathbf v_2-\mathbf v_1,\ldots,\mathbf v_p-\mathbf v_1\}$. Theorem 2 (p. 487) proves that closure under lines implies closure under all finite affine combinations. Theorem 3 (p. 488) proves every nonempty affine set is a translate of a linear subspace, called a flat. The direction subspace determines its dimension and the book's parallel-flat condition.

Theorem 4 (p. 490) turns an affine membership test into a linear system by appending 1 to each point. The equation $\widetilde{\mathbf y}=\sum_i c_i\widetilde{\mathbf v}_i$ enforces the coefficient sum in the last row. This revisits the homogeneous-coordinate representation from §2.7, here with the last coordinate fixed at 1.

**B.** Exercises 1–4 explicitly ask for an affine combination where possible. Exercises 5–10 work with affine hulls and flat representations, and 11–20 require justified true/false answers. Exercises 29–34 request proofs or planar examples, and the group allows results from earlier exercises as indicated. Check that coefficients sum to 1 even when a linear-combination test already succeeds.

## 8.2 Affine Independence

**A.** Affine dependence means there is a nontrivial coefficient vector with both $\sum_i c_i=0$ and $\sum_i c_i\mathbf v_i=\mathbf0$. Theorem 5 (p. 494) proves equivalence to a point being an affine combination of the rest, dependence of anchored differences, and dependence of appended-one vectors. In $\mathbb R^n$ this bounds an affinely independent list by $n+1$ points. Theorem 6 (p. 496) gives unique coefficients for points in the affine hull of an independent list. These are barycentric coordinates, with sum 1. Their entries can be negative. The later examples use them in geometric calculations, including intersections.

**B.** Exercises 1–6 ask for a nontrivial affine relation in the dependent cases, and 7–8 ask for barycentric coordinates. Exercises 9–18 require true/false justification. Exercise 25 assigns the uniqueness proof that the text states in Theorem 6. Exercises 29–32 use the shared noncollinear triangle setup and relate barycentric coordinates to geometric constructions. Use a difference matrix or the appended-one matrix when the prompt asks for affine independence.

## 8.3 Convex Combinations

**A.** A convex combination is an affine combination with nonnegative coefficients. A set is convex if it contains the segment between every pair of its points. Theorem 7 (p. 505) proves equivalence to containing all its finite convex combinations. Theorems 8–9 (p. 505) treat intersections and identify $\operatorname{conv}S$ as the smallest convex set containing $S$. For an affinely independent generating set, its unique barycentric coordinates give a convex-hull membership test by signs. Theorem 10 (pp. 506–507), Carathéodory's theorem, proves a point of $\operatorname{conv}S$ needs at most $n+1$ generators in $\mathbb R^n$. Its proof uses a dependence among too many generators to eliminate one coefficient while keeping all weights nonnegative.

**B.** Exercises 11–16 require true/false explanations. Exercises 21–24 are proofs with permission to use earlier exercises as indicated. The closing problems develop the quadratic Bézier construction by convex interpolation, which §8.6 extends. With a dependent generating list, one coefficient solution containing a negative entry does not decide whether a different nonnegative solution exists.

## 8.4 Hyperplanes

**A.** A real linear functional on $\mathbb R^n$ has the form $f(\mathbf x)=\mathbf n\cdot\mathbf x$. Theorem 11 (p. 514) proves a hyperplane is the set $f(\mathbf x)=d$ for nonzero $\mathbf n$, using the perpendicular direction to the associated $(n-1)$-dimensional subspace. A nonzero simultaneous scaling of $\mathbf n$ and $d$ preserves the hyperplane. A half-space uses one of the corresponding inequalities.

The section defines interior and boundary via balls and uses closed and bounded as the compactness criterion in $\mathbb R^n$. Separation puts the two sets in opposite closed half-spaces. Strict separation uses strict inequalities for every point. Theorem 12 (p. 516) states strict separation for disjoint nonempty convex sets when one is compact and the other closed, referring elsewhere for its proof. Theorem 13 proves that nonempty compact sets can be strictly separated exactly when their convex hulls are disjoint. Its argument invokes compactness of the convex hull and Theorem 12. Figure 4 warns that disjoint closed convex sets alone do not suffice.

**B.** Exercises 3–6 distinguish open, closed, compact and convex. Exercises 7–10 compute a normal and description from points. Exercises 15–20 prescribe a functional and level. Exercises 21–28 require justified true/false verdicts. The practice problem uses two candidate hyperplanes and their points/normals. Verify the direction and strictness of inequalities for the actual sets.

## 8.5 Polytopes

**A.** A polytope is the convex hull of finitely many points. A proper face is the intersection with a supporting hyperplane, subject to the nonempty and proper conditions. Extreme points are not strictly between two different points of the set. Theorem 14 (p. 521) proves that the minimal generator set, vertices and extreme points of a polytope agree. Theorem 15 (p. 522) states the corresponding hull result for nonempty compact convex sets, with an induction proof referenced. Theorem 16 (pp. 522–523) proves a linear functional on such a set has both extrema at extreme points, using compactness and the convex-combination description.

The examples on pp. 523–525 convert between a finite vertex description and a bounded half-space description. In the plane, intersect candidate boundaries and test feasibility against **all** inequalities. Supporting hyperplanes can expose several optimal vertices and the whole face they span. The later discussion constructs simplices and hypercubes and states Euler's alternating face-count formula $\sum_{k=0}^{n-1}(-1)^k f_k(P)=1+(-1)^{n-1}$ for an $n$-dimensional polytope (p. 529).

**B.** Exercises 5–8 require a minimal representation of the polytopes with the stated nonnegativity constraints. Exercises 16–23 require true/false justification. Later problems investigate face counts and supporting geometry. The compact extreme-point theorem does not supply the later Chapter 9 result for feasible sets that are unbounded but have a bounded objective.

## 8.6 Curves and Surfaces

**A.** A cubic Bézier curve is $\sum_{i=0}^3\binom{3}{i}(1-t)^{3-i}t^i\mathbf p_i$ on $0\le t\le1$. Its weights sum to 1 and are nonnegative, giving endpoint interpolation and the control-point hull bound. Applying an affine map to the control points gives the transformed curve. Differentiation gives the endpoint tangents, as demonstrated for the quadratic case on p. 532. At joins, $G^0$ means a common endpoint, regular $G^1$ means nonzero tangent vectors in the same direction, and $C^1$ requires matching derivatives in the chosen parameterization. $C^2$ additionally matches second derivatives. Degenerate zero tangents need separate handling.

The geometry and basis matrices on pp. 535–537 separate control-point data from the polynomial basis. A bicubic patch uses tensor products of cubic weights on a $4\times4$ control grid. The diagrams on pp. 538–539 describe midpoint subdivision and the smaller control hulls for approximation. The section uses elementary differentiation as needed.

**B.** The practice block on p. 540 supplies a cubic B-spline segment and asks for the endpoints and their barycentric coordinates under the indicated independence assumptions. Exercises 1–2 use translations and convex-hull properties, while Exercise 3 derives first and second endpoint derivatives for a cubic Bézier curve. Exercises 11–16 require justified true/false verdicts. Exercises 17–19 develop midpoint subdivision with the dependencies printed in Exercise 19. Exercises 20–21 connect endpoint data to cubic determination and degree elevation. Exercise 22 specifies partitioned matrix multiplication. Formulas or continuity results for a specific spline construction depend on its sharing of control points and parameter convention.

## Chapter end

**Project, p. 542 / PDF 543.** *Affine Combinations* explores combinations of a given point set. The PDF indexes the online project.

**Supplementary Exercises, pp. 543–544 / PDF 544–545.** Exercises 1–21 require justified true/false. Exercises 22–30 combine affine dimensions, separation and convex geometry. Exercises 31–35 introduce positive combinations and the positive hull as a local extension. Preserve the coefficient convention in that group, which permits zero weights and does not require the weights to sum to 1. Earlier chapters' affine and convex membership tests use different constraints.

Original-page checks covered shared boundaries, figures for separation and faces, control polygons and the project/review junction. Coverage ends at Exercise 35 on p. 544. Chapter 8 selected answers start at A-35 / PDF 735. The project instructions beyond the printed description are online.
