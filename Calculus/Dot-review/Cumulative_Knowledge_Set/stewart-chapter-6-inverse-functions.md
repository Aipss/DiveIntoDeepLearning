# Chapter 6 — Inverse Functions

*Exponential, Logarithmic, and Inverse Trigonometric Functions*

James Stewart, *Calculus*, 8th edition, copyright 2016. Printed pp. 399–510 / PDF pp. 431–542. Add 32 to a chapter page number to obtain the one-based PDF page number. The routing sources are *Contents*, p. v / PDF 7, and *Preface*, p. xiv / PDF 16, under *Dual Treatment of Exponential and Logarithmic Functions*.

**A — After the section text** records the methods available when starting its exercises. **B — After the relevant work** records results established or additional premises provided by exercises or Projects. Each route below follows its own order. The chapter index records textbook coverage and personal completion is unverified.

## Reading order and locations

| Stage | Exponential first | Logarithm first |
|---|---|---|
| Shared start | §6.1 | §6.1 |
| First route-specific section | §6.2, pp. 408–421 / PDF 440–453 | §6.2*, pp. 438–447 / PDF 470–479 |
| Second route-specific section | §6.3, pp. 421–428 / PDF 453–460 | §6.3*, pp. 447–455 / PDF 479–487 |
| Third route-specific section | §6.4, pp. 428–438 / PDF 460–470 | §6.4*, pp. 455–465 / PDF 487–497 |
| Shared continuation | Jump from the end of §6.4 Exercises on p. 438 to §6.5 on p. 466. Then §§6.5–6.8, Review, Problems Plus. | Continue from p. 465 to §6.5 on p. 466. Then §§6.5–6.8, Review, Problems Plus. |

The Preface allows much of the exponential-first treatment before Chapters 4 and 5. In that placement, derivative and inverse-function arguments remain available on schedule, and antiderivative, definite-integral, substitution, area, and volume tasks wait for their Chapter 4 or 5 prerequisites. The already completed Chapters 4 and 5 in this record supply those prerequisites. The logarithm-first route uses a definite integral and FTC1 at its first definition.

## Shared start — §6.1 Inverse Functions

Text pp. 400–406 / PDF 432–438, Examples 1–7. Exercises 1–50, pp. 406–407 / PDF 438–439.

### A — After the section text

- **One-to-one and inverse, pp. 400–404.** A one-to-one function assigns distinct outputs to distinct inputs, so its inverse can map its range back to its domain. The Horizontal Line Test detects this property graphically. Inverse composition cancels on the appropriate domain, and inverse graphs reflect across $y=x$. Examples 3–5 use values, algebra, and graphs, respectively.
- **Restrictions, continuity and derivative, pp. 405–406.** A branch restriction such as $x\ge0$ for $x^2$ can produce an inverse. Use the section’s continuity and differentiability hypotheses and a nonzero original derivative at the corresponding input: $(f^{-1})'(a)=1/f'(f^{-1}(a))$. If inverse differentiability is already known, implicit differentiation of the cancellation identity gives the formula. The numbered Note explains that shortcut.

### B — After the relevant work

- **Exs. 1–34, pp. 406–407.** Test injectivity, reverse inputs and outputs, choose a restriction where needed, and derive algebraic or reflected graphical inverses. The original range gives the inverse domain.
- **Exs. 35–50, p. 407.** Compute and interpret inverse derivatives, sometimes using only values or an implicitly given inverse. Exs. 39–42 explicitly ask for $(f^{-1})'(a)$. Locate the original input before taking the reciprocal. Ex. 47 uses CAS for an inverse and asks which branch is relevant. Ex. 48 establishes the derivative of the inverse of sine on the given restricted branch as an exercise result. The systematic inverse-trig treatment is in §6.6.

## Route 1 — Exponential functions first

### §6.2 Exponential Functions and Their Derivatives

Text pp. 408–418 / PDF 440–450, Examples 1–9. Exercises 1–111, pp. 418–421 / PDF 450–453.

**A — After the section text.** Extend positive-base powers from rational exponents to real exponents by limits (pp. 408–410, Definition 1). The graphs distinguish increasing bases $b>1$, decreasing bases $0<b<1$, and the constant base $b=1$. On pp. 412–414 the difference quotient yields $f'(x)=f'(0)b^x$ once the derivative at zero exists. The text invokes existence of the limiting slopes and selects $e$ as the base with unit slope at zero. Hence $(e^x)'=e^x$. The explicit coefficient $\ln b$ for an arbitrary base arrives in §6.4. Examples 2–7 combine the natural exponential with differentiation rules, models, optimization and graph analysis. Examples 8–9 use exponential antiderivatives and substitution.

**B — After the relevant work.** Exs. 1–50 (pp. 418–419) cover the real-power construction, graphs, fitted forms and differentiation. Exs. 51–82 (pp. 419–420) add tangents, higher derivatives and graph analysis. Exs. 83–94 (p. 420) are the integration group. Exs. 95–111 (pp. 420–421) apply and extend the patterns. Exs. 109–111 build lower bounds for $e^x$ and an exponential-versus-power result under the specified hypotheses. The induction and growth comparison in Ex. 111 are targets at that exercise.

### §6.3 Logarithmic Functions

Text pp. 421–425 / PDF 453–457, Examples 1–8. Exercises 1–74, pp. 426–428 / PDF 458–460.

**A — After the section text.** For $b>0$, $b\ne1$, define $\log_b$ as the inverse of $b^x$ on positive inputs (pp. 421–422). From the exponent laws derive the logarithm laws for positive arguments (pp. 422–423). Read graph, monotonicity, and limits from the base and inversion. The natural logarithm uses base $e$. Use cancellation for equations and $\log_b x=\ln x/\ln b$ for changing base (pp. 423–425, Examples 4–8). A decreasing log base reverses inequalities.

**B — After the relevant work.** Exs. 1–26 (p. 426 and into p. 427) practice exact values, laws, graphing and inverse relationships. Exs. 27–64 (pp. 427–428) cover equations, inequalities, limits, domains and inverse functions. Exs. 65–74 (p. 428) extend comparison and modeling. Ex. 71 is an explicit proof reference from §6.2’s limits at infinity. Logarithm derivative and integral rules become available from the next section.

### §6.4 Derivatives of Logarithmic Functions

Text pp. 428–436 / PDF 460–468, Examples 1–16. Exercises 1–94, pp. 436–438 / PDF 468–470.

**A — After the section text.** Apply §6.1 and the derivative of $e^x$ to derive $(\ln x)'=1/x$ on $x>0$. Change base gives $(\log_b x)'=1/(x\ln b)$; composition adds the inner derivative (Examples 1–4, pp. 429–430). On any interval avoiding zero, $(\ln|x|)'=1/x$, giving the logarithmic antiderivative (pp. 431–432, Examples 7–11). Writing $b^x=e^{x\ln b}$ gives the arbitrary-base derivative and its integral for $b\ne1$ (pp. 433–434, Examples 12–14). Logarithmic differentiation uses logs on a domain with fixed sign and nonzero factors, followed by implicit differentiation. For a positive variable base, rewrite a variable power as $e^{v\ln u}$ or log-differentiate. The section proves the general Power Rule on its applicable positive-base domain and gives the limit representation of $e$ (pp. 434–436).

**B — After the relevant work.** Exs. 1–34 (pp. 436–437) connect formulas and domains. Exs. 35–70 (pp. 437–438) work with tangent lines, graph shape, logarithmic differentiation and data. Exs. 71–82 (p. 438) evaluate integrals. Exs. 83–94 include a check of the tangent antiderivative, further integral applications, and limits. Ex. 93 calls for the derivative definition and Ex. 94 generalizes the compound-power limit. The starred route begins below these exercises on p. 438. Continue at §6.5.

## Route 2 — The natural logarithm first

### §6.2* The Natural Logarithmic Function

Text pp. 438–445 / PDF 470–477, Examples 1–14. Exercises 1–89, pp. 445–447 / PDF 477–479.

**A — After the section text.** Define $\ln x=\int_1^x dt/t$ for $x>0$ (p. 438) using Chapter 4. FTC1 gives $1/x$ as its derivative (p. 439), then calculus proves the product and quotient laws on positive inputs (pp. 439–440). The rational-power law is stated here and its proof is assigned in Ex. 86. Its range is all real numbers and it increases strictly. Define $e$ by $\ln e=1$ and estimate it from the graph (p. 441, Example 4). Apply the Chain Rule, extend the derivative to $\ln|x|$ away from zero, and integrate $1/x$ and suitable quotients (pp. 441–444). Logarithmic differentiation is demonstrated with the natural logarithm (p. 445, Example 14). The proof of the general Power Rule waits until §6.4*. At this point $e$ is a defined number and general exponential functions are developed in the next two sections.

**B — After the relevant work.** Exs. 1–36 (pp. 445–446) use laws, graphs, limits and derivatives. Exs. 37–75 (p. 446) add applications, logarithmic differentiation and integral work. Exs. 76–89 (p. 447) mix area, volume, numerical bounds, proof of a remaining log law, and logarithmic growth comparisons. Ex. 89 asks for the derivative-definition limit rather than a later limit rule.

### §6.3* The Natural Exponential Function

Text pp. 447–452 / PDF 479–484, Examples 1–9. Exercises 1–112, pp. 452–455 / PDF 484–487.

**A — After the section text.** Define $\exp$ as the inverse of $\ln$ on all real inputs (p. 447). Cancellation gives $\exp(0)=1$ and $\exp(1)=e$. The natural-log laws give the exponential laws and the notation $e^x$ (pp. 448–450). Because $\ln$ has nonzero derivative on $x>0$, §6.1 establishes differentiability of its inverse and yields $(e^x)'=e^x$ (p. 450). Read end limits from the inverse graph. Examples 4–9 use the derivative, Chain Rule, graphing, optimization, substitutions and antiderivatives of the natural exponential.

**B — After the relevant work.** Exs. 1–32 (pp. 452–453) cover inverse relations, equations, domains, and limits. Exs. 33–82 (pp. 453–454) apply derivative and graph analysis, and 83–94 evaluate integrals. Later exercises use data and exponential models. Exs. 107–108 prove remaining exponent laws. Exs. 109–112 (p. 455) develop or illustrate lower bounds and exponential dominance. General-base derivatives and logarithms arrive in §6.4*.

### §6.4* General Logarithmic and Exponential Functions

Text pp. 455–463 / PDF 487–495, Examples 1–6. Exercises 1–70, pp. 463–465 / PDF 495–497.

**A — After the section text.** Define $b^x=e^{x\ln b}$ for $b>0$ (p. 455), which now supplies real powers from an already constructed natural exponential. Use the natural laws to recover general power laws. Differentiation gives $b^x\ln b$, and for $b\ne1$ divide by $\ln b$ for the antiderivative (pp. 456–459). The section proves the general Power Rule and uses log differentiation for variable powers (pp. 459–460). Define $\log_b$ as the inverse for $b>0$, $b\ne1$, then derive change of base, its graph and $1/(x\ln b)$ on $x>0$ (pp. 461–462). The limit representation of $e$ follows on pp. 462–463.

**B — After the relevant work.** Exs. 1–24 (pp. 463–464) practice definition, conversion, graphs, fits and limits. Exs. 25–61 (p. 464) add generalized derivatives, integrals or applications. Exs. 62–70 (p. 465) cover fitted models, derivations of laws, and the compound-power limit. Exs. 67–69 explicitly derive laws from the section’s formulas. After this section, the natural and general functions and their calculus match the exponential-first endpoint. Continue at §6.5.

## Shared continuation — §§6.5–6.8

### §6.5 Exponential Growth and Decay

Text pp. 466–471 / PDF 498–503, Examples 1–4. Exercises 1–22, pp. 471–473 / PDF 503–505.

**A — After the section text.** A constant relative change law $y'=ky$ gives $y(t)=y(0)e^{kt}$, justified by differentiating $e^{-kt}y(t)$ and using constancy when the derivative is zero. Positive or negative $k$ determines growth or decay for positive initial value. Doubling time and half-life follow by ratios. Newton’s law of cooling applies to the difference from a fixed ambient temperature. Continuous compounding follows by a limit from discrete compounding. Examples 1–4 give distinct models and time units.

**B — After the relevant work.** Exs. 1–22 choose parameters from given data or units, use elapsed time and ratios, and check model implications. The **Applied Project, *Controlling Red Blood Cell Loss During Surgery*, p. 473 / PDF 505**, uses an idealized dilution model. The mathematical work relates a rate to the changing concentration and applies the supplied assumptions. Treat the setup and its conclusions as a textbook model.

### §6.6 Inverse Trigonometric Functions

Text pp. 474–481 / PDF 506–513, Examples 1–9. Exercises 1–80, pp. 481–483 / PDF 513–515.

**A — After the section text.** Restrict sine to $[-\pi/2,\pi/2]$, cosine to $[0,\pi]$, and tangent to $(-\pi/2,\pi/2)$ before inversion. The range convention determines the branch of each answer. The inverse derivative theorem and identities give $1/\sqrt{1-x^2}$ for arcsine, its negative for arccosine, and $1/(1+x^2)$ for arctangent. The arcsine and arccosine formulas apply on $|x|<1$. Other inverse trig functions use the textbook’s chosen restrictions. The end of the section derives standard integrals leading to arcsine or arctangent. Match the scaling constant, domain and sign.

**B — After the relevant work.** Exs. 1–42 (p. 481) use branch values, identities, graphs and derivatives. Exs. 43–80 (pp. 482–483) use limits, optimization, curve sketching and integrals. The **Applied Project, *Where to Sit at the Movies*, p. 483 / PDF 515**, extends Ex. 48’s viewing-angle optimization to a sloped setting. The Project is CAS-marked. It asks for a graphical maximum, a CAS derivative and numerical root check, and a comparison of the average and extreme viewing angles.

### §6.7 Hyperbolic Functions

Text pp. 484–489 / PDF 516–521, Examples 1–6. Exercises 1–71, pp. 489–491 / PDF 521–523.

**A — After the section text.** Define $\sinh x=(e^x-e^{-x})/2$ and $\cosh x=(e^x+e^{-x})/2$ and obtain the other functions by ratios and reciprocals. Exponential algebra yields $\cosh^2 x-\sinh^2 x=1$. Differentiate using the exponential definitions. For inverse functions, use the specified one-to-one branches such as $x\ge0$ for $\cosh$. Examples 3–6 connect logarithmic expressions, inverse derivatives and integrals under their respective domains.

**B — After the relevant work.** Exs. 1–29 (pp. 489–490) use identities, limits and graphs. Exs. 30–58 (pp. 490–491) work with derivatives, models and inverse relations. Exs. 59–67 (p. 491) form the integral group. Apply branch and domain checks in the remaining synthesis items.

### §6.8 Indeterminate Forms and l’Hospital’s Rule

Text pp. 491–499 / PDF 523–531, Examples 1–10. Exercises 1–104, pp. 499–503 / PDF 531–535.

**A — After the section text.** For a quotient of type $0/0$ or the infinite-over-infinite type, apply l’Hospital’s Rule under its differentiability, nonzero denominator-derivative and derivative-quotient-limit hypotheses. Check them at every repeated application, with the relevant one-sided or infinite input direction. The rule takes the quotient of derivatives. Reformulate indeterminate products, differences and powers into quotients, using logarithms with positive bases for powers (pp. 495–498). The theorem discussion uses the generalized Mean Value Theorem and gives a proof for the $0/0$ setting under the stated conditions (pp. 498–499). The particular limit from Chapter 2 Problems Plus 20 is an earlier special case. The general rule enters here.

**B — After the relevant work.** Exs. 1–7 (p. 499) diagnose eligibility. Exs. 8–68 (pp. 499–500) ask for limits and allow the rule where appropriate. Exs. 69–82 (pp. 500–501) compare graphs and proof or curve-sketch methods. Exs. 83–104 (pp. 501–503) synthesize limits and growth or differentiability; check the specified approach direction and any local definition. The **Writing Project, *The Origins of l’Hospital’s Rule*, p. 503 / PDF 535**, asks for a source-based historical report and a comparison of the original formulation with §6.8. The sources and historical task are in the Project panel.

## Chapter 6 Review and Problems Plus

| Component | Pages | Method boundary |
|---|---|---|
| Concept Check 1–9 and True-False Quiz 1–19 | 503–504 / 535–536 | State inverse domains, derivatives, growth laws, and rule hypotheses. For $e$, state the definition of the chosen route and identify later equivalent expressions. Justify quiz answers or give counterexamples. |
| Review Exercises 1–122 | 505–507 / 537–539 | Inverses, equations, derivatives, graph shape, limits, integrals, models and synthesis. Exs. 63–78 are the limit group and 92–105 the integration group. Both completed routes provide the shared calculus at this point. |
| Problems Plus worked example and Problems 1–20 | 508–510 / 540–542 | Combine transcendental equations, branch restrictions, inequalities, asymptotics and optimization. Problem 13 supplies continuity at the origin and cites §4.3 Ex. 64. Problems 17–20 ask for ranges of parameters through extrema, intersection or inflection arguments. |

## Page checks

The alternate text has blue page shading and starts under §6.4 Ex. 94 on p. 438. The in-page note directs exponential-first readers to skip the starred block. Pages 447 and 455 place the next starred heading below the preceding exercises. The Projects share pages with earlier exercises on pp. 473, 483 and 503. On p. 503 the writing task is also above the Review. The running header can name a different region from the one under review. Use the rendered original for inverse superscripts and branch bounds, especially where the text layer prints an inverse as a negative power. Problems Plus 20 on p. 510 / PDF 542 is the final item. Chapter 7 opens on p. 511 / PDF 543.
