# Chapter 11 — Infinite Sequences and Series

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 733–830, PDF pp. 765–862. Add 32 to printed page numbers for the one-based PDF location. **A** records what is available after the section text. **B** records exercise methods, local premises, and results established after the relevant work. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §11.1 Sequences | 734 / 766 | 1–93, 744–746 / 776–778 |
| §11.2 Series | 747 / 779 | 1–92, 755–759 / 787–791 |
| §11.3 The Integral Test and Estimates of Sums | 759 / 791 | 1–46, 765–767 / 797–799 |
| §11.4 The Comparison Tests | 767 / 799 | 1–46, 771–772 / 803–804 |
| §11.5 Alternating Series | 772 / 804 | 1–36, 776–777 / 808–809 |
| §11.6 Absolute Convergence and the Ratio and Root Tests | 777 / 809 | 1–53, 782–784 / 814–816 |
| §11.7 Strategy for Testing Series | 784 / 816 | 1–38, 786 / 818 |
| §11.8 Power Series | 786 / 818 | 1–42, 791–792 / 823–824 |
| §11.9 Representations of Functions as Power Series | 792 / 824 | 1–42, 797–798 / 829–830 |
| §11.10 Taylor and Maclaurin Series | 799 / 831 | 1–86, 811–812 / 843–844 |
| §11.11 Applications of Taylor Polynomials | 814 / 846 | 1–39, 820–822 / 852–854 |

## §11.1 Sequences

**A.** The term index is discrete. A sequence limit is the eventual behavior of its terms (pp. 734–738). Use function-limit results when a continuous-variable formula agrees at the integers, and use limit laws, squeezing, or the absolute-value criterion under their hypotheses (pp. 738–741). A bounded monotone sequence converges (pp. 741–743, Monotone Sequence Theorem). For a recursion, first show the terms stay in the permissible interval and establish convergence before taking a fixed-point equation. A candidate fixed point alone gives no convergence proof.

**B.** Exs. 3–22 move between listings, formulas, and graphs. Exs. 23–56 practice convergence or divergence, and Exs. 72–78 check monotonicity or bounds. Later problems investigate recurrence and proof. The **CAS Laboratory Project *Logistic Sequences*** (p. 747 / PDF 779, above §11.2) supplies a discrete recurrence. Iteration and plots compare convergence, cycles and sensitivity as the parameter changes. The discrete model has its own behavior and is distinct from §9.4’s continuous model.

## §11.2 Series

**A.** Define the sum of an infinite series as the finite limit of its partial sums when that limit exists (pp. 747–750). A nonzero geometric series converges for $|r|<1$. For a telescoping series, cancel terms in finite partial sums before taking their limit (pp. 750–753). A convergent series has terms tending to zero. A nonzero limit or failure of the term limit yields divergence (pp. 753–755). Linearity applies to convergent series. A finite change of terms does not change convergence, though it can change the sum.

**B.** Exs. 3–14 work directly with partial sums. Exs. 17–56 combine geometric, telescoping, and divergent cases and repeating decimals. Exs. 57–63 ask for both a convergence set and sum where available. Exs. 65–66 specify CAS partial fractions and the remaining exercises extend the ideas. Numerical partial sums suggest behavior and require proof for convergence claims.

## §11.3 The Integral Test and Estimates of Sums

**A.** For positive, continuous, decreasing $f$ eventually, with $a_n=f(n)$, the series and matching improper integral converge or diverge together (pp. 759–763). The $p$-series benchmark converges exactly for $p>1$. When the test applies to a convergent series, bound the remainder after $n$ terms between the integrals from $n+1$ and $n$ to infinity (pp. 763–765). The integral is a comparison or error bound, with the sum still defined by partial sums.

**B.** Exs. 3–8 require the Integral Test, 27–28 investigate failure of its conditions, and 29–32 determine parameter ranges. Later problems quantify error or the number of terms. Keep monotonicity and starting index with the bound.

## §11.4 The Comparison Tests

**A.** For nonnegative terms, direct comparison uses convergence of a larger series or divergence of a smaller one (pp. 767–769). For positive terms, a finite positive limit of $a_n/b_n$ gives matching convergence behavior (pp. 769–770). Use a valid benchmark with the correct tail direction. Remainder estimates can transfer from a convergent majorant.

**B.** Exs. 3–32 select and justify comparisons. Exs. 33–36 estimate sums with a stated partial sum. Later proofs and parameter cases require checking the comparison beyond the dominant-term intuition.

## §11.5 Alternating Series

**A.** For an alternating series with nonnegative magnitudes eventually decreasing to zero, the alternating partial sums converge (pp. 772–775). The error magnitude for a partial sum in the decreasing regime is bounded by the next term, and the sign follows the next term. Check both decrease and decay.

**B.** Exs. 2–20 test convergence. Exs. 21–22 compare plots of terms and partial sums, and 23–30 apply error and approximation instructions. Oscillation by itself does not supply the test hypotheses.

## §11.6 Absolute Convergence and the Ratio and Root Tests

**A.** Absolute convergence implies convergence; a convergent series with divergent absolute series is conditionally convergent (pp. 777–779). A limit of the absolute ratio or nth root below 1 gives absolute convergence. A limit above 1, including infinity, gives divergence. The value 1 leaves the decision open (pp. 779–782). The text also discusses rearrangements and why absolute convergence matters.

**B.** Exs. 2–6 classify absolute or conditional behavior, 7–24 call for the Ratio Test, and 25–30 for the Root Test. Later items explore test failure, comparisons and rearrangements. At an inconclusive limit, return to tests already established.

## §11.7 Strategy for Testing Series

**A.** The checklist and examples on pp. 784–786 combine earlier results. Check the term limit first when it is easy. Recognize sums with known patterns, then use positive-term or absolute-term tests that fit the expression. Factorials often suit ratios, and nth powers often suit roots.

**B.** Exs. 1–38 mix methods without a single prescribed test. A valid proof names the criterion and checks its hypotheses. To show conditional convergence, justify convergence of the signed series and divergence of the absolute one.

## §11.8 Power Series

**A.** A power series centered at $a$ is $\sum c_n(x-a)^n$ (pp. 786–789). It converges absolutely inside its radius $R$ and diverges outside, with the cases $R=0$ and $R=\infty$ allowed (pp. 789–791). A ratio or root calculation frequently finds the radius. Test each finite endpoint separately.

**B.** Exs. 3–28 ask for both radius and interval. Exs. 29–42 use coefficient information or reason about where convergence follows. Substitute endpoint values before classifying them.

## §11.9 Representations of Functions as Power Series

**A.** Start with the geometric expansion and substitute, shift or multiply by appropriate factors (pp. 792–794, Examples 1–3). A power series can be differentiated and integrated term by term inside its radius, with the same radius (pp. 794–797). The new endpoints need their own convergence checks. Include the constant for an indefinite integral or use a known value to fix it.

**B.** Exs. 3–24 build representations and sometimes compare their graphs with partial sums. Exs. 25–32 require series integration or definite-integral estimates. Later items combine operations and check boundary behavior.

## §11.10 Taylor and Maclaurin Series

**A.** If a function equals a power series about $a$, its coefficients are $f^{(n)}(a)/n!$ (pp. 799–802). A Taylor series equals the function where the remainder tends to zero; Taylor’s Inequality bounds it when the next derivative is bounded on the interval between $a$ and $x$ (pp. 801–804). Maclaurin means $a=0$. The section develops standard exponential and trigonometric expansions and the generalized binomial series (pp. 804–810). Check the representation and interval separately. The finite Taylor-polynomial construction was available in the §2.9 Project for readers who completed it.

**B.** Exs. 5–26 explicitly use Taylor or Maclaurin definitions, and later groups exploit known series, the binomial pattern, integration, limits and identities. The **CAS Laboratory Project *An Elusive Limit*** (p. 813 / PDF 845) compares point samples and graphs, repeated l’Hospital differentiation, Taylor expansions, and a direct CAS limit. Resolve differing numerical appearances by checking the leading nonzero terms. The **Writing Project *How Newton Discovered the Binomial Series*** on the same page asks for historical source work and an explanation of the observed coefficient patterns.

## §11.11 Applications of Taylor Polynomials

**A.** Choose a center and degree for a local approximation, with the interval and error assessed separately (pp. 814–818). Taylor’s Inequality or the alternating-series bound can justify a tolerance under their respective conditions. The applications on pp. 818–820 retain leading terms under small-parameter assumptions and interpret the approximation in the model’s units.

**B.** Exs. 3–22 construct or graph polynomials and bound errors. Exs. 27–29 specifically allow alternating-series estimation or Taylor’s Inequality as directed. Follow the stated tolerance and interval in the remaining model applications. The **Applied Project *Radiation from the Stars*** (p. 823 / PDF 855) supplies two radiation laws and asks for endpoint limits, a long-wavelength approximation and graph comparisons. Problems 3 and 5 have graphing marks.

## Review and Problems Plus

- **Concept Check 1–12 and True-False Quiz 1–22, pp. 824–825 / PDF 856–857.** Distinguish terms, partial sums, sum, radius, interval, and equality to the represented function. Justify quiz conclusions or give counterexamples.
- **Review Exercises 1–62, pp. 825–826 / PDF 857–858.** Revisit sequences, test selection, convergence classification and sums, then radius, Taylor expansions and estimates.
- **Problems Plus worked example and Problems 1–26, pp. 827–830 / PDF 859–862.** The worked example recognizes an exponential series with its first terms removed. The numbered problems combine recurrences, bounds, integrals, power-series identities and geometry. Problem 20 develops the alternating harmonic sum through finite identities and a remainder argument. Problem 24 develops a Fibonacci generating function. Problem 26 asks for a proof about harmonic partial sums.

The rendered Project panels on pp. 747, 813 and 823 control the order and tool marks. Page 830 / PDF 862 ends with Problems Plus 26. Chapter 12 opens on p. 831 / PDF 863.
