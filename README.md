# Fractional De Giorgi Conjecture

This repository collects manuscripts and drafts on the fractional De Giorgi conjecture for the fractional Allen–Cahn equation $(-\Delta)^s u = u - u^3$. Together the drafts cover dimension four across $0 < s < 1$, dimension five for small $s > 0$, dimension seven for $s = 1/20$ via a nonplanar entire minimizer, dimension eight at $s = 1/20$ via a monotone nonplanar entire minimizer, dimension eight in the two regimes near the endpoints $s = 1/2$ and $s = 1$, and dimension eight/nine for $0 < s < 1/2$ via nonplanar entire solutions and minimizers. The first five manuscripts concern one-dimensional symmetry and related rigidity results; the two new manuscripts construct nonplanar entire solutions and minimizers, complementing those symmetry results and illustrating the interplay between dimension and the fractional range. Additionally, Manuscripts 11 and 12 extend the dimension-seven and dimension-eight nonplanar constructions to the full stable range $0 < 2s \le \sigma_{4,3}$ of the $(4,3)$ Lawson cone.

**Draft status:** All manuscripts present candidate proofs. The team is
continuing to verify every argument. The summaries below describe the
statements and proofs as currently drafted.

---

## Manuscripts

### 1. Stable nonlocal cones and the fractional De Giorgi conjecture in dimension four below one half

📄 **[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N4_less-half.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 4 |
| **Range** | $0 < s < 1/2$ |
| **Length** | 57 pages |

The manuscript proves one-dimensional symmetry for bounded entire classical
solutions in $\mathbb{R}^4$ that are strictly increasing in one coordinate,
with no prescribed directional limits (Theorem 1.2). Its geometric statement
classifies nontrivial stationary stable nonlocal perimeter cones in
$\mathbb{R}^3$ as halfspaces for every perimeter order $0 < p < 1$, where
$p = 2s$. The hypotheses require a locally one-sided smooth boundary away
from the origin, a compact smooth spherical link, and stability under compact
variations away from the origin; connectedness of the link is not assumed
(Theorem 1.3). The proof develops angular-kernel estimates and normal-flux
pinching, then connects the cone classification to the fractional Allen–Cahn
equation.

---

### 2. The fractional De Giorgi conjecture in dimension four for \(1/2 < s < 1\)

📄 **[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N4_bigger-half.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 4 |
| **Range** | $1/2 < s < 1$ |
| **Length** | 124 pages |

The manuscript proves one-dimensional symmetry for bounded entire classical
solutions in $\mathbb{R}^4$ that are strictly increasing in one coordinate,
with no prescribed directional limits (Theorem 1.1). The argument first
establishes the classification of bounded stable entire classical solutions
in $\mathbb{R}^3$ as constant wells or planar layers (Theorem 1.2). Its main
ingredients include transition-sheet separation, profile and curvature
estimates, a tangential trace operator, surface stability, and a capacity
argument. The four-dimensional conclusion then employs directional limits,
global minimality, and minimizer rigidity.

---

### 3. Fractional De Giorgi rigidity in dimension eight near one

📄 **[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N8_near_one.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 8 |
| **Range** | $s$ sufficiently close to $1$ |
| **Length** | 105 pages |

The manuscript gives an argument for one-dimensional symmetry of bounded
entire solutions of $(-\Delta)^s u = u - u^3$ in $\mathbb{R}^8$ that are
strictly monotone in one direction, for $s$ sufficiently close to $1$
(Theorem 1.1). The proof uses the classical stable Allen–Cahn classification
in $\mathbb{R}^7$ (Theorem 1.2) and the stable Bernstein theorem for
complete two-sided stable minimal immersions $M^6 \to \mathbb{R}^7$
(Theorem 1.3). Its analytic core consists of intrinsic sheet separation,
two-component interaction estimates, quantitative profile preparation, signed
row capacities, and curvature retention on a complete intrinsic limit. A
residual calculation and a global physical test show that this limit is
minimal and stable, giving stable classification in $\mathbb{R}^7$ near the
local endpoint. The directional limits of a monotone solution then yield
global minimality in $\mathbb{R}^8$; a monotone perimeter blow-down and
asymptotic flatness give the claimed symmetry. No energy-growth bound,
prescribed end states, or restriction on the number of transition components
is imposed.

---

### 4. The fractional De Giorgi conjecture in dimension eight near the half-Laplacian

📄 **[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N8_less_near_half.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 8 |
| **Range** | $s_0 < s < 1/2$ for some $s_0 \in (0, 1/2)$ |
| **Length** | 84 pages |

The manuscript gives an argument for one-dimensional symmetry of bounded
entire solutions of $(-\Delta)^s u = u - u^3$ in $\mathbb{R}^8$ with
$\partial_{x_8} u > 0$, whenever $s_0 < s < 1/2$, for some
$s_0 \in (0, 1/2)$. No limits in the monotone direction are prescribed
(Theorem 1.1). The geometric argument first establishes separation of
neighboring stable interfaces at scale $\sqrt{1-2s}$. Averaged stability
then passes to classical minimal laminations, and the stable Bernstein
theorem in $\mathbb{R}^7$ gives uniform curvature bounds. Compactness of
cone links and a homogeneous gap inequality yield regular stable-cone
rigidity in ambient dimensions four through seven. This classifies the stable
end profiles of the eight-dimensional solution and makes it a global
minimizer. Its directed minimizing blow-downs are half-spaces, producing the
oriented phase trapping required by improvement of flatness. The threshold is
obtained by compactness and is not quantified; the argument does not address
all exponents below $1/2$.

---

### 5. A sharp-growth extension of the fractional De Giorgi method through dimension eight

📄 **[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional_de_giorgi_N8_BV.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 8 |
| **Range** | $1/2 < s < 1$ |
| **Length** | 178 pages |

The manuscript establishes one-dimensional symmetry for bounded entire
solutions of $$(-\Delta)^s u = u - u^3$$ in $\mathbb{R}^8$ that are
monotonicity and BV condition — e.g. strictly increasing in one coordinate,
and of bounded variation, for $1/2 < s < 1$ (Theorem 1.1). The proof works in a
bounded-variation framework and combines compactness of BV
minimizers, interface separation at scale,
and propagation of stability / dimensional reduction.

---


### 6. Monotone nonplanar solutions of the fractional Allen–Cahn equation in R9

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/monotone-fractional-allen-cahn-r9.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 9 |
| **Range** | $0 < s < 1/2$ |
| **Length** | 46 pages |

For every $0 < s < 1/2$, the manuscript constructs a bounded entire solution of $(−Δ)^s u = u − u³$ in $R^9$ that is strictly increasing in its ninth variable and depends on more than one linear coordinate (Theorem 1). The solution is an entire minimizer of the fractional Allen–Cahn energy and is nonplanar. The geometric input is the strict fractional mean curvature inequality for an explicit cap inside a chamber of the eight-dimensional Simons cone. Transport of the diffuse saddle to dilates of this cap gives ordered barriers and a reflection-symmetric minimizer in dimension eight; an infinite-cylinder comparison and a centered slope selection then produce the nine-dimensional entire minimizer. This yields a nonplanar monotone solution in dimension nine for the fractional equation, in analogy with the classical del Pino–Kowalczyk–Wei construction.

* * *

### 7. Nonplanar entire minimizers of the fractional Allen–Cahn equation in dimension eight

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/nonplanar-fractional-allen-cahn-r8.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 8 |
| **Range** | $0 < s < 1/2$ |
| **Length** | 42 pages |

For every $0 < s < 1/2$, the manuscript constructs a smooth, sign-changing, nonplanar entire minimizer $v : R^8 → (−1, 1)$ of the cubic fractional Allen–Cahn energy, invariant under O(4) × O(4) (Theorem 1). The construction uses the geometry and strict fractional curvature bound for an explicit cap from the companion manuscript. It transports the exact saddle to dilates of the cap and employs a weighted correction near the wells to obtain strict barriers. Minimization on balls with saddle exterior data produces a limit that approaches the saddle at rate $O(|P|^{−5/2})$, and whose exterior zero set is a smooth normal graph of the same order over the Simons cone. This supplies a nonplanar entire minimizer in dimension eight for the nonlocal equation with $0 < s < 1/2$.

* * *

### 8. The fractional De Giorgi conjecture in dimension five for small orders

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional-de-giorgi-5d-small-s.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | 5 |
| **Range** | $0 < s < s_0$ for some $s_0 \in (0, 1/2)$ |
| **Length** | 20 pages |

The manuscript proves one-dimensional symmetry for bounded entire classical solutions of $$(-\Delta)^s u = u - u^3$$ in $$\mathbb{R}^5$$ that are strictly increasing in one coordinate, for all sufficiently small $$s > 0$$ (Theorem 1.1). No hypothesis is imposed on the limits as $$x_5 \to \pm\infty$$. The geometric input is flatness of smooth stable nonlocal cones in $$\mathbb{R}^4$$ for small perimeter order $$p = 2s$$. At order zero, a signed estimate for the angular kernel and a spherical moment bound give a lower bound on the total conormal; a weighted stability test then forces the conormal to be constant. Cone flatness yields minimization of the monotone solution and flatness of its limiting interfaces. It also gives finite Morse index rigidity for the Allen–Cahn equation and a nonlocal Bernstein theorem in $$\mathbb{R}^4$$. The draft status note states that the candidate proof was obtained on November 10, 2026, through AI-assisted dialogue training and is currently under verification.

* * *

### 9. A nonplanar entire minimizer for the fractional Allen–Cahn energy in dimension seven

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/nonplanar_fractional_allen_cahn_minimizer_r7.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | $7$ |
| **Range** | $s = 1/20$ |
| **Length** | 152 pages |

For the fixed order $s = 1/20$, the manuscript constructs a smooth, sign-changing entire minimizer of the fractional Allen–Cahn energy in $\mathbb{R}^7$ that is invariant under $O(4) \times O(3)$ and is not a function of one linear coordinate. Its blow-down is the two-phase function of the stationary $(4,3)$ Lawson cone. The analytic construction starts with a matched profile on a graph of height $a_1 r^{9/10}$, where the first residual coefficient determines $a_1$. The manuscript proves a projected inverse with radial and first normal estimates, and a finite sequence of phase corrections reduces the residual to $O(r^{-18/5})$. This decay permits the transfer of the two canonical caps to global ordered sub- and supersolutions. These barriers trap unrestricted minimizers on expanding balls and preserve two fixed points of opposite sign. The resulting minimizer has energy growth of order $R^{69/10}$. The draft status note states that the candidate proof was obtained on November 14, 2026, through extensive dialogue-based training with AI and is currently under verification.

* * *

### 10. A construction of a monotone nonplanar fractional Allen–Cahn solution in dimension eight

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional_allen_cahn_r8_construction.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | $8$ |
| **Range** | $s = 1/20$ |
| **Length** | 178 pages |

For the fixed order $s = 1/20$, the manuscript constructs a smooth entire minimizer of $(-\Delta)^{1/20}U = U - U^3$ in $\mathbb{R}^8$ that is strictly increasing in its last variable and is not one-dimensional. The construction starts from an explicit matched profile near the stationary $(4,3)$ cone in $\mathbb{R}^7$, using the cone, radial spectral estimates, and canonical cap theorems of M. Zhao et al. A projected inverse with weighted radial and first-normal estimates is proved, and a finite sequence of phase corrections makes the exterior residual smaller than the canonical cap margin. Global ordered diffuse caps then trap unrestricted minimizers on expanding balls. A cylinder construction adds the monotone variable and fixes a central slope that excludes a planar layer. The proof establishes the example at the stated exponent; it does not assert prescribed vertical limits for the final solution. The draft status note states that the candidate proof was obtained on November 14, 2026, through extensive dialogue-based training with AI and is currently under verification.

* * *

### 11. A construction of nonplanar fractional Allen–Cahn minimizers in dimension seven

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/non_planar_N7_minimizer.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | $7$ |
| **Range** | $0 < 2s \le \sigma_{4,3}$ |
| **Length** | 155 pages |

For each fixed $0 < 2s \le \sigma_{4,3}$, the manuscript constructs a family of nonplanar minimizers of the fractional Allen–Cahn energy in dimension seven, where the sharp interface has order $\sigma = 2s$ for the equation $(-\Delta)^s u = u - u^3$. The construction uses the stationary $(4,3)$ Lawson cone and its two strict cap comparisons. The draft status note states that the candidate proof was obtained on November 17, 2026, through extensive dialogue-based training with AI and is currently under verification.

* * *

### 12. A nonplanar monotone solution of the fractional Allen–Cahn equation in dimension eight

**[Read the PDF](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/non_planar_N8_monotone.pdf)**

| Detail | Value |
|---|---|
| **Dimension** | $8$ |
| **Range** | $0 < 2s \le \sigma_{4,3}$ (including the critical order) |
| **Length** | 14 pages |

For each $0 < 2s \le \sigma_{4,3}$, the manuscript constructs a bounded entire solution of the fractional Allen–Cahn equation on $\mathbb{R}^8$ whose derivative in the eighth coordinate is positive everywhere and which is not a function of one linear coordinate. The solution minimizes the energy against all compact perturbations. The proof uses the reflection symmetry and unrestricted minimality of a seven-dimensional minimizer, fixes the value at the origin and the increase over one vertical unit on expanding cylinders, and shows that the prescribed increase is smaller than that of the vertical layer with the same value at the origin. The construction also applies at the critical order. The draft status note states that the candidate proof was obtained on November 20, 2026, through extensive dialogue-based training with AI and is currently under verification.

* * *

## Citing a manuscript

Use the full manuscript title and the date printed in the PDF, use M. Zhao et al. as the author of PDF files. Include the
[repository URL](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture)
and the commit hash or a commit-specific PDF link for the version consulted,
so that the cited draft can be identified after revisions.

---

## Repository structure

| File | Description |
|---|---|
| [`fractional_degiorgi_N4_less-half.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N4_less-half.pdf) | Dimension 4, $0 < s < 1/2$ |
| [`fractional_degiorgi_N4_bigger-half.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N4_bigger-half.pdf) | Dimension 4, $1/2 < s < 1$ |
| [`fractional_degiorgi_N8_near_one.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N8_near_one.pdf) | Dimension 8, $s$ near 1 |
| [`fractional_degiorgi_N8_less_near_half.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/fractional_degiorgi_N8_less_near_half.pdf) | Dimension 8, $s$ slightly below $1/2$ |
| [`fractional_de_giorgi_N8_BV.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional_de_giorgi_N8_BV.pdf) | Dimension 8 |
| [`monotone-fractional-allen-cahn-r9.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/monotone-fractional-allen-cahn-r9.pdf) | Dimension 9, $0 < s < 1/2$, nonplanar monotone entire solution |
| [`nonplanar-fractional-allen-cahn-r8.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/nonplanar-fractional-allen-cahn-r8.pdf) | Dimension 8, $0 < s < 1/2$, nonplanar entire minimizer |
| [`fractional-de-giorgi-5d-small-s.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional-de-giorgi-5d-small-s.pdf) | Dimension 5, small $$s$$ |
| [`nonplanar_fractional_allen_cahn_minimizer_r7.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/nonplanar_fractional_allen_cahn_minimizer_r7.pdf) | Dimension 7, $s = 1/20$, nonplanar entire minimizer |
| [`fractional_allen_cahn_r8_construction.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/fractional_allen_cahn_r8_construction.pdf) | Dimension 8, $s = 1/20$, monotone nonplanar entire minimizer |
| [`non_planar_N7_minimizer.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/non_planar_N7_minimizer.pdf) | Dimension 7, $0 < 2s \le \sigma_{4,3}$, nonplanar minimizers |
| [`non_planar_N8_monotone.pdf`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture-Results/blob/main/non_planar_N8_monotone.pdf) | Dimension 8, $0 < 2s \le \sigma_{4,3}$, monotone nonplanar solution |
| [`docs/`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/tree/main/docs) | Documentation site files |
| [`SECURITY.md`](https://github.com/mingfeng87/Fractional-De-Giorgi-Conjecture/blob/main/SECURITY.md) | Security policy |


---

## Keywords

Fractional De Giorgi conjecture; fractional Allen–Cahn equation;
one-dimensional symmetry; monotone solutions; stable solutions; nonlocal
minimal cones; spherical links; curvature estimates; layer separation; stable
Bernstein theorem; improvement of flatness.
