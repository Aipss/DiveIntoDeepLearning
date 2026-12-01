# Chapter 13 — Vector Functions

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed chapter opening p. 887 / PDF 919. Last numbered content p. 925 / PDF 957. Add 32 to printed page numbers for PDF locations. **A** gives methods available after the section text. **B** gives task-specific conditions and exercise or Project developments. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §13.1 Vector Functions and Space Curves | 888 / 920 | 1–54, 893–895 / 925–927 |
| §13.2 Derivatives and Integrals of Vector Functions | 895 / 927 | 1–58, 900–901 / 932–933 |
| §13.3 Arc Length and Curvature | 901 / 933 | 1–68, 908–910 / 940–942 |
| §13.4 Motion in Space: Velocity and Acceleration | 910 / 942 | 1–46, 918–919 / 950–951 |

## §13.1 Vector Functions and Space Curves

**A.** A vector-valued function gives coordinate functions at each parameter value. Intersect the component domains and take limits and continuity componentwise (pp. 888–890). The vector can describe a point on a space curve, whose orientation and possible retracing depend on the parameter. The examples parametrize lines, helices and intersections of surfaces (pp. 890–893). Elimination must preserve domain restrictions.

**B.** Exs. 1–6 isolate domains and limits. Exs. 7–20 sketch or find parametrizations. Exs. 21–54 extend to intersections, curve matching, projections and geometry, with graphing or CAS according to each marked prompt.

## §13.2 Derivatives and Integrals of Vector Functions

**A.** Differentiate or integrate componentwise (pp. 895–900, Examples 1–5). A nonzero derivative is a tangent vector and normalizing it gives $\mathbf T$. Use the point and direction to write a tangent line. The product rules for dot and cross products retain their operand order. If $|\mathbf r|$ is constant, differentiating $\mathbf r\cdot\mathbf r$ gives $\mathbf r\cdot\mathbf r'=0$. Indefinite integration uses a constant vector.

**B.** Exs. 9–26 ask for derivative, tangent-vector, and tangent-line computations. Exs. 35–40 evaluate vector integrals. Later exercises use product identities, geometry and boundary data. An expression that computes a vector derivative still needs a nonzero tangent before normalization.

## §13.3 Arc Length and Curvature

**A.** For a regular curve, length integrates $|\mathbf r'(t)|$ over a single traversal, and the running length from the chosen start has derivative $|\mathbf r'(t)|$ (pp. 901–903). Reparametrize by length where the length coordinate is invertible. Curvature, the norm of $d\mathbf T/ds$, is $|\mathbf T'|/|\mathbf r'|$, or $|\mathbf r'\times\mathbf r''|/|\mathbf r'|^3$ under the stated smoothness and nonzero-speed conditions (pp. 903–906). Where curvature is nonzero, $\mathbf N=\mathbf T'/|\mathbf T'|$ and $\mathbf B=\mathbf T\times\mathbf N$. The normal plane, osculating plane and osculating circle use this local frame (pp. 906–908).

**B.** Exs. 1–14 work with exact or approximate length and arc-length functions. Exs. 34–39 use plotting or graph interpretation for curvature. The latter exercises apply the frame and osculating geometry. An osculating circle needs nonzero curvature with radius $1/\kappa$. For repeated points, match the parameter and local direction to the requested branch.

## §13.4 Motion in Space: Velocity and Acceleration

**A.** For position $\mathbf r(t)$, velocity is $\mathbf r'$ and acceleration is $\mathbf r''$, while speed is $|\mathbf r'|$. Use initial vectors to recover position from acceleration (pp. 910–912). In the regular frame, $\mathbf a=v'\mathbf T+\kappa v^2\mathbf N$ with $v$ denoting speed (pp. 914–916). The projectile model assumes uniform gravity and the stated simplifications (pp. 912–914). The end of the section uses central acceleration and conservation of $\mathbf r\times\mathbf v$ to obtain the orbit form (pp. 916–918).

**B.** Exs. 3–16 connect derivatives and position recovery. The remaining exercises use projectile models, relative geometry and acceleration components. The **Applied Project *Kepler’s Laws*** (pp. 920–921 / PDF 952–953) starts from the orbit setup and proves the second and third laws from the stated model. The previous text supplies the first-law derivation. Problems 3–4 apply the period relation to Earth and a satellite under the given assumptions.

## Review and Problems Plus

- **Concept Check 1–9 and True-False Quiz 1–14, p. 921 / PDF 953.** State the calculus, frame formulas and laws with their conditions. Quiz answers require justification.
- **Review Exercises 1–24, pp. 922–923 / PDF 954–955.** Parametrizations, tangents, curvature, osculating geometry, motion and synthesis. Ex. 23 develops rotating-coordinate acceleration. Ex. 24 uses continuity of curvature to assess a proposed transfer curve and asks for a polynomial alternative.
- **Problems Plus 1–9, pp. 924–925 / PDF 956–957.** Combine spatial curves, motion and curvature. Problems 4–5 use specified launch or fall geometry. Problems 7–9 extend projectile, cable, and space-curve reasoning.

The rendered p. 921 places the final Project questions above the Review. The last item is Problems Plus 9 on p. 925 / PDF 957, followed by a blank leaf before Chapter 14 opens on p. 927 / PDF 959.
