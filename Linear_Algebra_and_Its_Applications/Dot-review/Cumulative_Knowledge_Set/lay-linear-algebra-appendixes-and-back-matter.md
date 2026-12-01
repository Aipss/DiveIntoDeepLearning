# Appendixes and Back Matter — Linear Algebra and Its Applications

David C. Lay, Steven R. Lay, and Judi J. McDonald, *Linear Algebra and Its Applications*, Sixth Edition, Global Edition, 2022. This note continues after Chapter 10 and covers the remaining pages of the supplied PDF. Locations distinguish the printed label from the one-based PDF page.

## Page map

| Source block | Printed label | PDF page |
| --- | --- | --- |
| Appendix A, *Uniqueness of the Reduced Echelon Form* | 597 | 683 |
| Appendix B, *Complex Numbers* | 599–603 | 685–689 |
| *Credits* | 604 | 690 |
| *Glossary* | 605–614 | 691–700 |
| *Answers to Odd-Numbered Exercises*, Chapters 1–9 | A-1–A-41 | 701–741 |
| *Index* | I-1–I-9 | 743–751 |
| *Advice on Reading Linear Algebra* | Unnumbered | 753–755 |

PDF pages 682, 684, 742 and 752 are deliberately blank. For the numbered 597–614 block, PDF page equals printed page plus 86. For A-$k$ in the answer block use PDF $700+k$, and for I-$k$ in the index use PDF $742+k$. Chapter 10 has its own numbered appendixes and selected answers in the C-series. Their locations are in the Chapter 10 note.

## Appendix A — Uniqueness of the Reduced Echelon Form

**Statement and availability.** Every $m\times n$ matrix $A$ is row equivalent to exactly one reduced echelon matrix. §1.2 states the theorem and provides the reduction algorithm. Appendix A, p. 597 / PDF 683, supplies the proof. It uses the column-dependence fact developed in §4.3 that row operations preserve all linear relations among the corresponding columns. In particular, if $B=EA$ for an invertible product of elementary matrices, then $A\mathbf x=0$ exactly when $B\mathbf x=0$. This fact concerns the coefficient vectors of relations and does not identify the two column spaces.

**Proof structure.**

1. The row-reduction algorithm gives existence. Let $U$ and $V$ be two reduced echelon matrices row equivalent to $A$. In each one, locate its own leading ones directly.
2. In a reduced echelon matrix, a column is a pivot column exactly when it contributes a new independent direction to the span of the columns to its left. For the first column use the zero space as the preceding span. Since $U$ and $V$ preserve the same column relations, they have the same pivot-column indices.
3. If there are $r$ pivots, their columns in either matrix are the first $r$ standard coordinate vectors in $\mathbb R^m$, in order. Each other column is a combination of preceding pivot columns, including the zero combination. The coefficient relation from $U$ holds in $V$ as well, so the corresponding nonpivot columns also agree. Hence $U=V$.

**Application boundary.** Different legal sequences of row operations can produce different ordinary echelon forms and still produce the same reduced form. In grading a pivot-column basis for $\operatorname{Col}A$, use the pivot indices to select columns of $A$ as in §4.3. The uniqueness proof instead compares columns of two matrices already in reduced form. If a task asks for the proof of uniqueness, the three steps above provide the required argument.

## Appendix B — Complex Numbers

| Printed / PDF | Content and conditions |
| --- | --- |
| 599 / 685 | Write $z=a+bi$ with $a,b\in\mathbb R$ and $i^2=-1$. Equality matches real and imaginary parts. Add and subtract componentwise. Expand multiplication using $i^2=-1$, giving $(a+bi)(c+di)=(ac-bd)+(ad+bc)i$. Example 1 demonstrates expansion. |
| 600 / 686 | $\overline z=a-bi$, $z\overline z=a^2+b^2$, and $\lvert z\rvert=\sqrt{a^2+b^2}$. Conjugation respects sums and products, the modulus is multiplicative, and the triangle inequality holds. For $z\ne0$, $z^{-1}=\overline z/\lvert z\rvert^2$. Examples 2–3 show conjugation and division by multiplying by the conjugate of the denominator. |
| 601 / 687 | Identify $a+bi$ with the plotted point $(a,b)$. The modulus is the distance from the origin, and conjugation reflects across the real axis. For $z\ne0$ the book uses a principal argument $\phi$ with $-\pi<\phi\le\pi$, giving $z=\lvert z\rvert(\cos\phi+i\sin\phi)$. Zero has no argument. |
| 602 / 688 | For nonzero factors, multiply moduli and add arguments for a product. Divide moduli and subtract arguments for a quotient. Reduce angles modulo $2\pi$ when a principal argument is wanted. Example 4 interprets multiplication by a unit-modulus number as rotation. De Moivre's formula is $[r(\cos\phi+i\sin\phi)]^k=r^k(\cos k\phi+i\sin k\phi)$ for positive integers $k$. |
| 603 / 689 | The plane gives a correspondence of points and matches addition. Complex multiplication is an extra operation on pairs under this correspondence. It is distinct from the real vector space's scalar multiplication or its dot product. |

**Where it becomes useful.** §5.5 uses conjugation, modulus and angle in complex eigenpairs of real matrices and in the real rotation–scaling block. For a real matrix, conjugate the eigenvector equation to obtain the conjugate eigenpair. Check the selected sign of the imaginary part against the block and basis order. §5.7 supplies the construction of real differential-equation solutions from complex modes. The appendix provides arithmetic and polar powers. It contains four worked examples and no separate exercise set.

## Credits and glossary

**Credits, p. 604 / PDF 690.** The page attributes sources for the cover and for selected illustrations or data, organized by chapter and source page. For example, it identifies the nutrient data behind the Chapter 1 diet example and includes a C-1 credit for the Chapter 10 opener. Use the chapter and printed source page to match an attribution to its illustration or table.

**Glossary, pp. 605–614 / PDF 691–700.** The alphabetical definitions are a retrieval aid. Several recurring distinctions repay a check against the exposition before relying on a short entry.

| Lookup | Glossary anchor | Exposition for hypotheses or method |
| --- | --- | --- |
| Classical adjoint and adjugate | p. 605 / PDF 691 | §3.3 distinguishes the cofactor transpose from the full inverse formula, which requires nonzero determinant. |
| Coordinate mapping and covariance matrix | p. 607 / PDF 693 | §4.4 fixes the basis and its ordering. §7.5 requires centered observation columns and divides by $N-1$ for sample covariance. |
| Implicit description and inner product | p. 609 / PDF 695 | §4.2 distinguishes a homogeneous equation description from a spanning list. §6.7 defines the chosen product and its axioms. |
| Null space, orthogonality and projection | p. 611 / PDF 697 | §§4.2–4.3 distinguish the input and output spaces. §§6.2–6.3 distinguish orthogonal from orthonormal bases in projection formulas. |
| Supporting hyperplane and vector space | p. 614 / PDF 700 | §§8.4–8.5 separate support, separation and faces. §4.1 fixes the operations and axioms for the space under discussion. |

## Answer-key locator

The keyed pages below are where each heading begins. A heading or its continuation can share a leaf with another section or chapter. Match the section and exercise number in the printed body, then match the subpart. Some keyed entries provide a numerical result, short reason, or hint. A reason or derivation requested in a problem still has to be supplied. Chapter 10's bound-in answer block is C-79–C-87 / PDF 673–681.

| Chapter | Section answer headings → printed answer page | Supplementary answer heading |
| --- | --- | --- |
| 1 | §1.1 A-1, §1.2 A-1, §1.3 A-2, §1.4 A-3, §1.5 A-4, §1.6 A-5, §1.7 A-5, §1.8 A-6, §1.9 A-7, §1.10 A-7 | A-8 / PDF 708 |
| 2 | §2.1 A-9, §2.2 A-9, §2.3 A-10, §2.4 A-11, §2.5 A-12, §2.6 A-12, §2.7 A-13, §2.8 A-13, §2.9 A-14 | A-15 / PDF 715 |
| 3 | §3.1 A-15, §3.2 A-16, §3.3 A-16 | A-16 / PDF 716 |
| 4 | §4.1 A-17, §4.2 A-18, §4.3 A-19, §4.4 A-19, §4.5 A-20, §4.6 A-20, §4.7 A-21, §4.8 A-21 | A-22 / PDF 722 |
| 5 | §5.1 A-22, §5.2 A-23, §5.3 A-23, §5.4 A-24, §5.5 A-24, §5.6 A-25, §5.7 A-25, §5.8 A-26, §5.9 A-26 | A-27 / PDF 727 |
| 6 | §6.1 A-28, §6.2 A-28, §6.3 A-29, §6.4 A-29, §6.5 A-30, §6.6 A-30, §6.7 A-31, §6.8 A-31 | A-31 / PDF 731 |
| 7 | §7.1 A-32, §7.2 A-33, §7.3 A-33, §7.4 A-34, §7.5 A-34 | A-35 / PDF 735 |
| 8 | §8.1 A-35, §8.2 A-36, §8.3 A-36, §8.4 A-37, §8.5 A-37, §8.6 A-38 | A-39 / PDF 739 |
| 9 | §9.1 A-39, §9.2 A-40, §9.3 A-40, §9.4 A-41 | A-41 / PDF 741 |

**Printed cross-reference.** On A-31 / PDF 731, the Chapter 6 supplementary-answer heading cites exercise page 439. The actual exercise set begins on p. 438 / PDF 439 and continues on p. 439 / PDF 440.

## Index

The alphabetical index occupies I-1–I-9 / PDF 743–751. Use primary entries, their indented subentries, and the *See* or *See also* redirects. For example, *Affine coordinates* redirects to *Barycentric coordinates*. A reference tagged with *n* points to a note on the cited page. An ordinary page reference points to a printed body page. References of the form C-$k$ use Chapter 10's local pagination, with the two skipped labels noted in the Chapter 10 document.

Some appendix pointers use older labels or are imprecise in this PDF. At I-8 / PDF 750 the reduced-echelon entry includes **A1**, corresponding to Appendix A on p. 597 / PDF 683. At I-1 / PDF 743, the absolute-value and argument entries both point to **A2**. In this copy, the complex modulus is defined on p. 600 / PDF 686 and the argument is defined on p. 601 / PDF 687. Verify destination headings before quoting a page reference.

## Advice on Reading Linear Algebra

These three unnumbered leaves explain notation through typography and object shape. They complement the earlier front-matter guide and are usable as a reference at any stage.

| PDF page | Convention and reading check |
| --- | --- |
| 753 | Italic lowercase letters commonly represent scalars or indices, and italic uppercase letters often represent matrices. A lowercase two-index entry $a_{ij}$ uses row first, column second. Uppercase $A_{ij}$ can mean a block in §2.4 or a row-and-column deletion in §3.1. A single subscript on a matrix symbol can label one member of a list, such as elementary matrices $E_1,E_2$. |
| 754 | An italic $T$ often names a transformation. Bold $\mathbf v_j$ typically names a whole vector in a list, while italic $v_j$ is typically one component of $\mathbf v$. The coordinate vector $\mathbf e_j$ has a 1 in position $j$ and zeros elsewhere, with length set by context. $I_n$ is an identity of specified order. For square matrices, $A^0=I$ and positive integer powers use repeated multiplication. Negative powers require invertibility. The superscript $T$ denotes transpose. |
| 755 | $\mathbb R^n$ gives the number of real entries. $V$ and $H$ commonly name a vector space and subspace. Script letters name bases, and $[\mathbf v]_{\mathcal B}$ is the coefficient vector in the ordered basis. Greek letters may name eigenvalues. Check multiplication order in $AB$ and size in $A\mathbf x$. The symbol $\times$ can give matrix dimensions or denote a cross product, while a centered dot can denote scalar multiplication or a vector inner product. A superscript $\perp$ denotes orthogonal complement in its stated ambient space. Single bars often give scalar absolute value or complex modulus, and double bars indicate a vector norm. Determinant bars in Chapter 3 are another context-specific use. |

A practical reading test is to identify each object and its size before expanding an expression. For a matrix product, check the dimensions and factor order. For an equation with a basis subscript, check the coordinate convention. When the typography alone is ambiguous, use the nearest definition or first occurrence.

## Source checks

Rendered checks covered the Appendix A theorem and proof, Appendix B's polar diagrams, the start and end of the glossary, selected answer leaves, the three-column index, and the unnumbered notation guide. In extraction, a conjugation bar and the distinction between bold and italic letters can disappear, and the index and answers can mix columns. Use the original layout for these details. Coverage ends on PDF 755.
