# Chapter 16 — Vector Calculus

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 1107–1192 / PDF pp. 1139–1224. Add 32 to the printed number for the one-based PDF page. **A** is the start-of-exercises knowledge after the text. **B** records instructions, dependencies and conclusions that arise from doing the exercises or Project. Personal completion is unverified.

| Section | Text starts, printed / PDF | Exercises, printed / PDF |
|---|---|---|
| §16.1 Vector Fields | 1108 / 1140 | 1–36, 1113–1114 / 1145–1146 |
| §16.2 Line Integrals | 1115 / 1147 | 1–52, 1124–1126 / 1156–1158 |
| §16.3 The Fundamental Theorem for Line Integrals | 1127 / 1159 | 1–36, 1134–1135 / 1166–1167 |
| §16.4 Green’s Theorem | 1136 / 1168 | 1–31, 1141–1143 / 1173–1175 |
| §16.5 Curl and Divergence | 1143 / 1175 | 1–39, 1149–1151 / 1181–1183 |
| §16.6 Parametric Surfaces and Their Areas | 1151 / 1183 | 1–64, 1160–1162 / 1192–1194 |
| §16.7 Surface Integrals | 1162 / 1194 | 1–49, 1172–1174 / 1204–1206 |
| §16.8 Stokes’ Theorem | 1174 / 1206 | 1–20, 1179–1180 / 1211–1212 |
| §16.9 The Divergence Theorem | 1181 / 1213 | 1–32, 1185–1186 / 1217–1218 |
| §16.10 Summary | 1187 / 1219 | See Chapter Review |

## §16.1 Vector Fields

**A.** A vector field assigns a vector to each point of its domain (pp. 1108–1111). Plot or interpret magnitudes and directions in applications such as velocity and force. The gradient of a scalar function gives a vector field, and a conservative field has a potential with $\mathbf F=\nabla f$ (pp. 1111–1113). Away from a zero gradient, its direction is perpendicular to a regular level set.

**B.** Exs. 1–14 sketch and match fields; 15–36 use components, pictures, models and gradient relationships. Exs. 27–28 use CAS to compare a gradient field with contours, and Ex. 36 studies flow lines. Validate the domain and remember that a vector field’s output is a vector at each point.

## §16.2 Line Integrals

**A.** For a piecewise smooth curve $\mathbf r(t)$, integrate a scalar against arc length as $\int f(\mathbf r(t))|\mathbf r'(t)|\,dt$ (pp. 1115–1119). Arc length does not change sign on reversal. Integrals against $dx,dy,dz$ use signed coordinate derivatives. The vector work integral is $\int\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt$ and changes sign on reversal (pp. 1119–1124). Add contributions of pieces and use a parametrization that traces the specified path.

**B.** Exs. 1–16 explicitly evaluate the supplied curve integrals. Later tasks use work, mass, moments, multiple paths or geometric models. Preserve the differential in the question when choosing the integrand.

## §16.3 The Fundamental Theorem for Line Integrals

**A.** For a smooth potential along the given curve, $\int_C\nabla f\cdot d\mathbf r=f(B)-f(A)$ by the Chain Rule (pp. 1127–1129). On the appropriate open connected domain, path independence and vanishing circulation on closed paths characterize conservative fields under the stated regularity (pp. 1129–1132). For a planar field with continuous partials, $P_y=Q_x$ is sufficient on a simply connected open region. Recover a potential by integrating one component and checking the others (pp. 1132–1134). A hole can invalidate the sufficiency argument.

**B.** Exs. 3–10 test conservativeness and later tasks recover potentials or use endpoints to compute work. Check the field’s domain before treating equality of cross partials as enough.

## §16.4 Green’s Theorem

**A.** For the stated smoothness and positively oriented plane boundary, circulation $\oint_C P\,dx+Q\,dy$ equals $\iint_D(Q_x-P_y)\,dA$ (pp. 1136–1139). The boundary follows the region on the left, so holes reverse the inner-component orientation. Special choices yield area formulas. Extensions and examples on pp. 1139–1141 use multiple components and distinguish singular fields from valid simply bounded setups.

**B.** Exs. 1–4 specifically require direct and theorem methods; Exs. 5–10 use the theorem. Later exercises use area, piecewise boundaries and proof. Inspect all boundary components and places where the field is undefined.

## §16.5 Curl and Divergence

**A.** Curl $\nabla\times\mathbf F$ is a vector and divergence $\nabla\cdot\mathbf F$ is a scalar (pp. 1143–1148). Curl of a gradient and divergence of a curl vanish when the required mixed partials commute. A curl-free test for conservativeness needs the stated domain conditions. For planar fields, Green’s Theorem can be read as circulation versus normal flux, with $Q_x-P_y$ and $P_x+Q_y$ respectively (pp. 1148–1149).

**B.** Exs. 1–8 calculate both operations, 9–11 infer signs or directions from plots, and 13–18 test fields for conservativeness. Later exercises establish identities and use the curl and divergence interpretations. Keep output types and smoothness explicit.

## §16.6 Parametric Surfaces and Their Areas

**A.** A surface map $\mathbf r(u,v)$ has parameter curves and tangent vectors $\mathbf r_u,\mathbf r_v$ (pp. 1151–1157). At regular points their cross product is normal, and its magnitude gives the local area scale (pp. 1157–1160). Integrate $|\mathbf r_u\times\mathbf r_v|$ over a parameter domain covering the desired patch once. Check parameter restrictions when the formulas are periodic.

**B.** Exs. 1–18 read representations and use graphing where directed. Exs. 19–26 ask for parametrizations. Later tasks use normals, tangent planes and area. If a cross product vanishes, determine whether the point is singular or the chosen parameters degenerate there.

## §16.7 Surface Integrals

**A.** For scalar integrals use $\iint f(\mathbf r)|\mathbf r_u\times\mathbf r_v|\,du\,dv$ (pp. 1162–1166). For flux use the oriented cross product rather than its norm (pp. 1166–1172). An upward, downward, outward or inward requirement determines the sign. Scalar area and mass are independent of orientation; flux reverses sign with the orientation. Use outward normals on each piece of a closed surface when directed.

**B.** Exs. 5–20 evaluate surface integrals and 21–32 explicitly use vector flux. Later tasks involve models, area and orientation. Check whether the prompt specifies a side or requires completing an open surface.

## §16.8 Stokes’ Theorem

**A.** For a smooth enough field near an oriented surface and its suitable boundary, the flux of curl through the surface equals the circulation around its compatibly oriented boundary (pp. 1174–1179). Use the right-hand rule. A different surface spanning the same oriented boundary can simplify the calculation when the theorem applies on that surface. Check boundary orientation by the specified normal.

**B.** Exs. 2–6 convert curl flux to circulation. Exs. 7–10 use Stokes’ Theorem to compute line integrals, and 13–15 verify both sides. The **Writing Project *Three Men and Two Theorems*** (p. 1180 / PDF 1212) follows Ex. 20 and asks for source-based historical work on Green, Stokes and Thomson. Its historical claims require the indicated references.

## §16.9 The Divergence Theorem

**A.** For a suitable solid $E$ and a sufficiently smooth field on a neighborhood of it, total outward flux through its closed boundary equals $\iiint_E \nabla\cdot\mathbf F\,dV$ (pp. 1181–1185). Close a partial surface with an auxiliary cap if appropriate, then subtract the cap flux with its actual orientation. A singularity inside the intended region invalidates the direct application. The field example on pp. 1184–1185 addresses excision and orientation.

**B.** Exs. 5–15 explicitly request the theorem. Exs. 21–22 use field plots to infer divergence behavior, and 25–30 state the objects and hypotheses for identity proofs. Later exercises use geometric and flux comparisons. A numerical flux is meaningful with its normal orientation.

## §16.10 Summary

**A.** The chart on p. 1187 / PDF 1219 places the one-variable FTC beside the fundamental theorem for line integrals, Green’s Theorem, Stokes’ Theorem and the Divergence Theorem. Each integrates a derivative over a region and gives an integral or evaluation on the appropriate boundary.

**B.** Use the chart together with the original section’s field regularity, topology, region and orientation hypotheses. The chart is a reference for the mixed Review; no separate exercise set follows it.

## Review and Problems Plus

- **Concept Check 1–16 and True-False Quiz 1–13, p. 1188 / PDF 1220.** Distinguish scalar and vector integrals, field operations, orientations and boundary-theorem conditions. Give reasons or counterexamples in the quiz.
- **Review Exercises 1–41, pp. 1189–1190 / PDF 1221–1222.** Select among direct parametrization, potentials and the chapter theorems. Exs. 13–14 explicitly use conservativeness; Exs. 27–30 evaluate surface integrals.
- **Problems Plus 1–6, pp. 1191–1192 / PDF 1223–1224.** Synthesize geometry, flux and circulation. Problem 1 supplies the solid-angle definition and asks for a flux expression by the Divergence Theorem. Problem 3 uses a positively oriented planar space curve and its unit normal to recover area. Problem 6 derives work for a modeled cycle and interprets it using the oriented areas of two loops.

The original chart on p. 1187 and the diagrams on p. 1192 supply the boundary and orientation cues. The final item is Problems Plus 6(b) on p. 1192 / PDF 1224. Chapter 17 begins on p. 1193 / PDF 1225.
