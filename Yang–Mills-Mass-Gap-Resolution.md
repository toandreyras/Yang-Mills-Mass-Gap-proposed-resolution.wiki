# Yang–Mills Mass Gap Proposed Resolution, Version 1 December 2026 (V13.1)

**A Conditional Finite-Volume–Doubling–Continuum System of Reductions with an Explicit Kernel of Open Hypotheses, Three Closure Routes, and a Coupling Ladder**

---

---

## Epistemic status and version note

This description consolidates the sources and the harmonized Master system `V13.1`. The proposed proof architecture is organized around one conditional chain with three closure fronts:

1. the lattice front: **Route K** (H-box + K3) or **Route F** (Simon–Lieb finite-size criterion) $\Rightarrow$ uniform lattice gap;
2. the continuum front: transition operator and Osterwalder–Schrader limit (**T-OP**, **L12**);
3. the identification front: decay $\Rightarrow$ gap, non-triviality, model identification (**L13**, **L14**).

A third route (**Route L**, the ladder) replaces the finite-volume criterion by a chain of certified mass comparisons along $`a_k=a_02^{-k}`$. Note: The Hamiltonian branch `V8.1` of the source system is an auxiliary small-volume input and is not part of the critical path.

---

## Abstract

This project description fixes the proof-dependency specification of the Yang–Mills Mass Gap (YMG) proposed resolution. Every one of the 64 lines carries exactly one status: `PROVEN-LEAN`, `PROVEN-LIT`, `PROVEN-CAP`, `VERIFIED-PY`, `CONDITIONAL`, `HYPOTHESIS-OPEN`, or `OPEN-FINITE`. The final line T9 is derived formally from an explicit kernel of open hypotheses. The unconditional content comprises the sharp spectral doubling inequalities, the doubling identities, the iteration, telescope, and finite-size theorems, closure results for the continuum limit, the lemma "decay $\Rightarrow$ gap" for finite Borel measures, certified two-sided lattice mass brackets on $`\beta\in[10^{-20},10^{-3}]`$, and an exact lattice mass gap for $`SU(2)`$ (T9-lat, $`\beta\le0.165`$). Exact solvable models show that H-box at fixed physical volume is a quantitative finite-volume mass-gap statement, so the reduction does not lower the difficulty of the problem. The resulting document is a proof-dependency specification and is not a completed proof.

This version distinguishes four kinds of statements:

- **Theorem / lemma:** follows from explicitly stated definitions and hypotheses (machine-checked where marked).
- **Literature result:** a published theorem; not re-formalized.
- **Conditional bridge:** a valid implication once its hypotheses are supplied.
- **Open goal:** a global assertion that still requires a proof.

Finite numerical checks are evidence about finite instances only. They do not establish statements for all volumes, couplings, or lattice spacings.

---

## 0. Status scale and notation

| Tag | Meaning |
| :--- | :--- |
| `PROVEN-LEAN` | Machine-checked in Lean 4 / Mathlib; no `sorry`; standard axioms only |
| `PROVEN-LIT` | Published theorem; not re-formalized |
| `PROVEN-CAP` | Computer-assisted proof with interval (ball) arithmetic |
| `VERIFIED-PY` | Exact / high-precision check of a finite instance |
| `CONDITIONAL` | Follows from preceding lines, including open hypotheses |
| `HYPOTHESIS-OPEN` | Open; enters Lean only as an argument / structure field |
| `OPEN-FINITE` | Open, but each instance is a finite statement (finite volume, finite $`\beta`$) |
| `DEFINITION` | Definition |

$$
\Lambda_n = \prod_{i=1}^{4}\mathbb{Z}/n_i\mathbb{Z}, \qquad F(n) = \log Z_\beta(n), \qquad p_i(x) = 2F(x) - F(D_i x), \tag{YMG13.1.0}
$$

where $`D_i`$ doubles the $`i`$-th side. The doubling defect and the mean plaquette energy are

$$
\Delta_4(n) := 16F(n^4) - F\big((2n)^4\big), \qquad e_n(\beta) := -\frac{\partial_\beta F(n^4)}{6n^4}. \tag{YMG13.1.1}
$$

With $`r_k=\lambda_k/\lambda_0`$ and $`s(m)=\sum_{k\ge1}r_k^m`$,

$$
p(m) = 2\log(1+s(m)) - \log(1+s(2m)), \qquad \varphi(x) = -\log\!\Big(1 - \tfrac12 (e^x-1)^2\Big). \tag{YMG13.1.2}
$$

The target statement is

$$
\text{T9:}\quad H_G \ge \Delta\,(I - P_\Omega), \quad \Delta > 0. \tag{YMG13.1.3}
$$

Equation (YMG13.1.3) is the Jaffe–Witten formulation of the mass gap, not a result of this document.

---

## 1. Lattice and doubling layer (machine-checked)

For $`SU(N)`$, $`\beta=2N/g_0^2`$.

| ID | Statement | Status |
| :--- | :--- | :--- |
| L0 | $`S_\beta(U)=\beta\sum_p\big(1-\tfrac1{d_R}\mathrm{Re}\,\chi_R(U_p)\big)`$, $`Z=\int e^{-S}\,d\mu_{\mathrm{Haar}}`$ | `DEFINITION` |
| L1 | $`Z(n)=\mathrm{Tr}\,T^{n_i}=\sum_r\lambda_r^{n_i}`$, $`T\ge0`$ trace class, $`\lambda_0`$ simple | `PROVEN-LIT` |
| L2 | $`SU(2)`$: $`c_j=2(2j+1)e^{-\beta}I_{2j+1}(\beta)/\beta>0`$ | `VERIFIED-PY` |
| L3 | $`\log(1+s)\le p\le2\log(1+s)`$; $`r_1^m\le s(m)\le e^{p(m)}-1`$ | `PROVEN-LEAN` (also trace class) |
| L4 | $`p(2m)\le\varphi(p(m))`$ if $`(e^{p(m)}-1)^2<2`$; sharp (equality for one excited level) | `PROVEN-LEAN` (also trace class) |
| L5 | $`0\le x\le\tfrac14\Rightarrow\varphi(x)\le\tfrac23x^2`$ ($`\max\varphi/x^2=0.6587\ldots`$) | `PROVEN-LEAN` |
| L6 | $`2p_i(n)+p_j(D_in)=2p_j(n)+p_i(D_jn)`$; $`\Delta_4=8p_0+4p_1+2p_2+p_3\ge8p_0\ge0`$ | `PROVEN-LEAN` |
| L7 | $`\partial_\beta\Delta_4(n;\beta)=96\,n^4(e_{2n}-e_n)`$ | `PROVEN-LEAN` |

L3–L6 hold for any positive transfer matrix, including massless theories. They carry no dynamical information about the gap.

---

## 2. Hypothesis kernel and lattice closure

Fix $`\delta>0`$, $`c\ge2`$, $`c\delta\le1`$.

**S (Symanzik–Balaban core, `HYPOTHESIS-OPEN`).** For every box quantity $`Q`$ at physical scale $`L_*`$: $`\lvert Q(a/2)-Q(a)\rvert\le Ca^2`$ uniformly in $`a`$; and $`\lvert f_a(Rx)-f_a(x)\rvert\le Ca^2`$ for hypercubic rotations $`R`$.

### 2.1 Route K (doubling)

| ID | Statement | Status |
| :--- | :--- | :--- |
| L8a | Finite-lattice anchor: $`\Delta_4(n_0;\beta_0)\le\delta_0`$ at one regulator ($`n_0a_0=L_*`$) | `HYPOTHESIS-OPEN` |
| L8b | RG-step stability: $`\lvert\Delta_4(2n_k;\beta_{k+1})-\Delta_4(n_k;\beta_k)\rvert\le\varepsilon_k`$, $`\sum\varepsilon_k<\infty`$, $`\delta_0+\sum\varepsilon_k\le\delta`$ (absorbed into S) | `HYPOTHESIS-OPEN` |
| L8 | H-box: $`\exists L_*:\ \Delta_4(n_k;\beta_k)\le\delta`$ for $`n_ka_k=L_*`$, $`k\ge k_0`$ (via `rg_telescope`) | `CONDITIONAL` |
| L9 | K3: $`\Delta_4(m)\le\delta\Rightarrow\Delta_4(2m)\le c\,\Delta_4(m)^2`$ | `HYPOTHESIS-OPEN` |
| L10 | $`\rho^{\,n}\le c\delta`$ at every level $`j`$; $`m_{\mathrm{latt}}\ge\mu/(na)`$, $`\mu=-\log(c\delta)`$ | `CONDITIONAL` |

Telescope: if $`\Delta_{k+1}-\Delta_k\le\varepsilon_k`$, $`\sum\varepsilon_k<\infty`$, $`\Delta_0\le\delta_0`$, $`\delta_0+\sum\varepsilon_k\le\delta`$, then $`\Delta_k\le\delta`$ for all $`k`$; for $`\varepsilon_k=Cq^k`$ the sum equals $`C/(1-q)`$ (`PROVEN-LEAN`). Bridges (`PROVEN-LEAN`): H-box $`\Leftrightarrow`$ exponential upper bound $`\Leftrightarrow`$ gap with bounded multiplicity (`Hbox_of_upper`, `upper_of_gap`); K3 $`\Leftarrow`$ two-sided exponential asymptotics with $`c=B/A^2`$ (`K3_of_two_sided`); one lattice estimate $`mL_*\ge\log(B_0/\delta)`$ plus two-sided asymptotics $`\Rightarrow`$ H-box, K3, uniform gap (`lattice_gap_closure`).

| Branch | $`c`$ | $`\delta`$ | $`\mu`$ |
| :---: | :---: | :---: | :---: |
| A | $`81`$ | $`2^{-11}`$ | $`\log(2048/81)=3.2301698315`$ |
| B | $`485`$ | $`2^{-11}`$ | $`\log(2048/485)=1.4404700952`$ |

Both branches are special cases of the hypothesis pair $`(c,\delta)`$.

### 2.2 Route F (finite-size criterion; replaces K3)

| ID | Statement | Status |
| :--- | :--- | :--- |
| L9′ | Simon–Lieb type: $`G(x)\le\sum_{y\in\partial B_{L_*}}K(y)G(y)`$, $`\sum K\le\varepsilon(a)`$ (known for ferromagnetic models via GKS; no non-abelian gauge analogue) | `HYPOTHESIS-OPEN` |
| L9e | $`\varepsilon(a;L_*)\le\varepsilon_*<1`$ for all $`a`$ (anchor at $`a_0`$ + S); equivalent in strength to a finite-scale gap | `HYPOTHESIS-OPEN` |
| L10′ | $`m_{\mathrm{phys}}(a)\ge\log(1/\varepsilon_*)/L_*>0`$ for every $`a`$, infinite volume | `CONDITIONAL` |

$$
D_k \le \varepsilon^{k}D_0, \qquad m \ge \frac{\log(1/\varepsilon)}{L}. \tag{YMG13.1.4}
$$

For a massless Gaussian field $`\varepsilon=1`$ exactly: the criterion carries no information without a mass scale.

---

## 3. Strong-coupling windows and lattice theorem (fixed $`\beta`$)

These lines are exact lattice statements at fixed lattice spacing. They do **not** feed L10′ or T9.

| ID | Statement | Status |
| :--- | :--- | :--- |
| L9D | $`\alpha(\beta)=18\tanh\beta<1`$ for $`0<\beta<\tfrac12\log\tfrac{19}{17}\approx0.0556`$ (sharp $`TV\le\tanh(o/4)`$); $`18(1-e^{-4\beta})<1`$ for $`\beta<1/72`$; unique state, decay $`\alpha^k`$, mass $`\ge\log(1/\alpha)`$ | `PROVEN-LIT` + Lean |
| L9W | $`SU(2)`$: $`\alpha(\beta)\le9\beta e^{3\beta}<1`$ for $`\beta<1/12`$; certified $`\alpha<1`$ at $`\beta=0.125`$ (single-link TV limit $`0.131`$) | `PROVEN-CAP` |
| L9X | Axial gauge (14 neighbours): $`\alpha_{\mathrm{ax}}<1`$ for $`\beta\le0.165`$; analytic $`7\beta e^{3\beta}<1`$ for $`\beta<1/10`$; $`m_{\mathrm{latt}}\ge1.171,\,0.713,\,0.494,\,0.274`$ at $`\beta=0.05,\,0.08,\,0.1,\,0.125`$ | `PROVEN-CAP` |
| L9P | Certified lattice-mass upper bound (polymer), $`\beta\le1.3\times10^{-20}`$: $`44.1\le m_{\mathrm{latt}}\le192.3`$ at $`\beta=10^{-20}`$; ratio $`\approx0.23`$ | `PROVEN-CAP` |
| L9T | Tube lemma: clusters joining $`t=0`$ to $`t=n`$ have $`\ge4n`$ plaquettes; $`163.9\le m_{\mathrm{latt}}\le192.3`$ at $`\beta=10^{-20}`$ (ratio $`0.852`$) | `PROVEN-CAP` |
| LL1, LL2 | Lattice OS reconstruction; time-direction Dobrushin clustering $`\langle F,T^nF\rangle\le C_F\alpha^n`$ | `PROVEN-LIT` |
| T9-lat | $`H_{\mathrm{latt}}\ge\log(1/\alpha(\beta))(I-P_\Omega)`$, $`SU(2)`$, $`d=4`$, infinite volume, $`\beta\le0.125`$; extended to $`\beta\le0.165`$ via L9X. **Not the Clay statement** (fixed spacing, no continuum limit) | `PROVEN-LEAN` (+ Arb + LL1, LL2) |

---

## 4. Continuum and identification layer

| ID | Statement | Status |
| :--- | :--- | :--- |
| L11 | $`\lvert C_{\mathrm{per}}-C_{\mathrm{cyl}}\rvert\le\lVert A\rVert\lVert B\rVert(R_{M-s}+R_M)`$ (scalar core) | `PROVEN-LEAN` |
| T-OPa | Subsequence limit $`S_{\varphi(k)}(i)\to S(i)`$; reflection positivity and uniform clustering are preserved | `PROVEN-LEAN` |
| T-OPb1 | Non-triviality: renormalised bounded observable with uniform lower bound on the connected correlator | `HYPOTHESIS-OPEN` |
| T-OPb2 | $`O(4)`$ restoration: $`\lvert f_a(Rx)-f_a(x)\rvert\le Ca^2\Rightarrow f(Rx)=f(x)`$ | `CONDITIONAL` (S) |
| T-OPb3 | Gap bound holds for every subsequential limit; uniqueness not required | `PROVEN-LEAN` |
| T-OPb4 | Renormalised local fields (e.g. gradient-flow $`F_{\mu\nu}`$), uniform moments, OS0 | `HYPOTHESIS-OPEN` |
| T-OPb | Conjunction of T-OPb1–4 | `CONDITIONAL` |
| T-OP | $`(a_k,\beta_k,j_k)\to(0,\infty,\infty)`$; $`S_r^k\to S_r`$; lattice-gap input from L10 **or** L10′ | `CONDITIONAL` |
| L12 | OS continuum limit: OS0–OS4, Euclidean invariance restored (called E1 in the source system) | `HYPOTHESIS-OPEN` |
| L13 | H-ID: $`b_t(F,F)\le e^{-\Delta t}b_0(F,F)\ \forall t\Rightarrow\mathrm{supp}\,\sigma_F\subset[\Delta,\infty)`$. The lemma for arbitrary finite Borel spectral measures is `PROVEN-LEAN` | `HYPOTHESIS-OPEN` |
| L14 | H-Exc, H-nt, Model-ID: non-trivial, non-Gaussian limit identified with pure YM | `HYPOTHESIS-OPEN` |
| **T9** | $`H_G\ge\Delta(I-P_\Omega)`$, $`\Delta>0`$ | **`CONDITIONAL`** |

Gap constants by route:

```math
\Delta \ge \frac{\log\left(\frac{1}{c\delta}\right)}{L_{*}}\ \ (\text{K}), \qquad \Delta \ge \frac{\log\left(\frac{1}{\varepsilon_{*}}\right)}{L_{*}}\ \ (\text{F}), \qquad \Delta \ge M_{0}e^{-2S}\ \ (\text{L}). \tag{YMG13.1.5}
```

---

## 5. Quantitative status of H-box (exactly solvable models)

In the 4D Gaussian model, $`\Delta_4`$ is computed through one-dimensional chains (agreement with $`\log\det`$ to $`10^{-15}`$):

$$
p_t = \sum_k \log\frac{1+x_k}{1-x_k}, \qquad x_k = e^{-n\theta_k}. \tag{YMG13.1.6}
$$

At fixed $`L=na`$, $`\Delta_4`$ converges to a function of $`ML`$ only. The condition $`\Delta_4\le2^{-11}`$ requires $`ML_*\gtrsim16`$; the telescope budget closes for $`ML\ge24.9`$; recursion constants are $`c_j\le0.026\ll81`$. For $`M=0`$, $`\Delta_4`$ does not decrease. In the 2D Gaussian model ($`m=1`$, $`L_*=4`$): $`\varepsilon(a;L_*)=0.06877,\,0.06663,\,0.06609,\,0.06595`$ for $`a=0.5,\,0.25,\,0.125,\,0.0625`$, i.e. $`\log(1/\varepsilon)/L_*=0.669\to0.680\le m`$; for $`M\to0`$, $`\varepsilon=1`$. Green-function anisotropy scales as $`a^2`$. For 2D $`SU(2)`$, the analogous defect is small only for $`g^2L^2\gtrsim30`$.

Consequently, H-box (route K) and L9e (route F) are each equivalent in strength to a finite-scale mass gap, and the reduction is correct but does not make the problem easier: a "circle of difficulty", not a logical circle.

---

## 6. Coupling ladder and scale ladder (Route L)

### 6.1 $`\beta`$-ladder (E2-B0 … E2-B4)

| Rung | $`\beta`$-interval | Method added | lo/up | Status |
| :--- | :--- | :--- | :---: | :--- |
| B0 | $`\le1.3\times10^{-20}`$ | Tube lemma + polymer bound (L9P, L9T) | 0.85 | `PROVEN-CAP` |
| B1 | $`[10^{-20},\,1.5\times10^{-6}]`$ | Insertion nodes; exact clusters ≤ 7 plaquettes; 670 sub-intervals | ≥ 0.535 | `PROVEN-CAP` |
| B2a | $`[1.5\times10^{-6},\,2.2\times10^{-5}]`$ | KP over non-vanishing polymers; 56 sub-intervals | ≥ 0.5054 | `PROVEN-CAP` |
| B2b1 | $`[2.2\times10^{-5},\,6\times10^{-5}]`$ | Finner weights, link-based KP; 21 | ≥ 0.5069 | `PROVEN-CAP` |
| B2b2 | $`[6\times10^{-5},\,10^{-4}]`$ | Exact clusters ≤ 9 plaquettes, sharp normalisation; 11 | ≥ 0.5027 | `PROVEN-CAP` |
| B2c1 | $`[10^{-4},\,1.8\times10^{-4}]`$ | Hypergraph entropy ($`x_c=0.02538`$); 13 | ≥ 0.5023 | `PROVEN-CAP` |
| B2c2a | $`[1.8\times10^{-4},\,2.3\times10^{-4}]`$ | Link-rooted exploration (2-coverage); 9 | ≥ 0.5028 | `PROVEN-CAP` |
| B2c2b | $`[2.3\times10^{-4},\,4.5\times10^{-4}]`$ | Anisotropic temporal tilt; 34 | ≥ 0.5047 | `PROVEN-CAP` |
| B2c3 | $`[4.5\times10^{-4},\,10^{-3}]`$ | Counts for 10–11 plaquettes, exact tube (Schur), caps lemma; 81 | ≥ 0.5036 | `PROVEN-CAP` |
| B3a | $`(10^{-3},\,4\times10^{-3}]`$ | Polymer zone; barriers $`1.17\times10^{-3}`$ (lower), $`\approx1.8\times10^{-3}`$ (upper) | — | `OPEN-FINITE` |
| B3b | $`(4\times10^{-3},\,0.039]`$ | Polymer zone up to KP ceiling $`\varepsilon_F<x_c`$ | — | `OPEN-FINITE` |
| B3c | $`(0.039,\,0.165]`$ | Above polymer ceiling; inside Dobrushin window; O1, O2 | — | `OPEN-FINITE` |
| B4a | $`(0.165,\,0.75]`$ | $`\varepsilon(\beta)<1`$, no convergent expansion, no Dobrushin bound | — | `OPEN-FINITE` |
| B4b | $`(0.75,\,2.2]`$ | $`\varepsilon(\beta)\ge1`$; crossover near $`2.2`$ (Bhanot–Creutz 1981) | — | `OPEN-FINITE` |

The break at $`4\times10^{-3}`$ is an artefact of the method. Obstructions for non-polymer methods: **O1** — reflection positivity yields only non-negative channel terms and meets the extensive factor $`Z/(c_0^EZ_+^2)`$ (`channel_lower`); **O2** — Dobrushin-type bounds lose one plaquette per step, $`2\,\mathrm{lo}\le\mathrm{up}`$ (`dobrushin_ratio_obstruction`). B3c and B4 need a method that is neither. Certified lower bounds exist up to $`\beta=0.165`$; no certified upper bound or scale $`a(\beta)`$ exists above $`10^{-3}`$.

### 6.2 Scale ladder

| ID | Statement | Status |
| :--- | :--- | :--- |
| E0 | $`M_0>0,\ 0\le\varepsilon_k\le\tfrac12,\ \sum_{j<k}\varepsilon_j\le S,\ (1-\varepsilon_k)M_k\le M_{k+1}\Rightarrow M_k\ge M_0e^{-2S}`$ | `PROVEN-LEAN` |
| E1 | Anchor: $`M_0=a_0^{-1}m_{\mathrm{latt}}(\beta_0)>0`$, $`\beta_0\le0.165`$ | `PROVEN-CAP` |
| E2 | Finite rungs $`k<K`$ across the crossover, $`a_{k+1}=a_k/2`$ (would follow from L9e at each $`\beta_k`$) | `OPEN-FINITE` |
| E2b | Brackets $`\Rightarrow`$ rung: $`\varepsilon_k=1-\mathrm{lo}_{k+1}/\mathrm{up}_k`$ | `PROVEN-LEAN` |
| E3 | Symanzik rate $`\varepsilon_k\le C\,4^{-k}`$; equivalent in strength to S | `HYPOTHESIS-OPEN` |
| E3r | $`\varepsilon_k\le Cq^k\Rightarrow\sum\varepsilon_j\le C/(1-q)`$, $`M_k\ge M_0e^{-2C/(1-q)}`$ | `PROVEN-LEAN` |
| E3s | $`\lvert M_k-M_*\rvert\le KM_*a_k^2\Rightarrow\varepsilon_k\le2Ka_0^24^{-k}`$ | `PROVEN-LEAN` |
| E4 | Transition operator along the ladder | `CONDITIONAL` |
| E5a | $`\lvert f_k\rvert\le Ce^{-M_kt},\ M_k\ge m,\ f_k\to L\Rightarrow\lvert L\rvert\le Ce^{-mt}`$ | `PROVEN-LEAN` |
| E5 | $`(\forall k:\ m\le M_k)\Rightarrow m\le\Delta_{\mathrm{phys}}`$ | `CONDITIONAL` |
| T9-ladder | $`\mathrm{E1}\wedge\mathrm{E2}\wedge\mathrm{E3}\wedge\mathrm{E5}\Rightarrow0<M_0e^{-2S}\le\Delta_{\mathrm{phys}}`$ | `CONDITIONAL` |

---

## 7. Logic of the proof

**Step 1 — Identities (unconditional).** For any positive transfer matrix: exchange identity and telescoping (L6), $`\Delta_4\ge8p_0\ge0`$; sharp doubling inequality $`p(2m)\le\varphi(p(m))`$ (L3–L5); $`\beta`$-derivative (L7).

**Step 2 — Lattice gap at scale $`L_*`$ (open).** One quantitative finite-volume gap is needed, supplied in three alternative forms: (K) anchor L8a + RG stability L8b (from S) $`\Rightarrow`$ H-box, plus the recursion K3; (F) Simon–Lieb L9′ with $`\varepsilon_*<1`$ uniformly (L9e); (L) a chain of certified mass brackets along $`a_k`$ (E1, E2, E3).

**Step 3 — Uniform lattice mass (conditional).** Iteration gives $`m_{\mathrm{latt}}\ge\mu/(na)`$ (L10) or $`m_{\mathrm{phys}}\ge\log(1/\varepsilon_*)/L_*`$ (L10′) or $`M_k\ge M_0e^{-2S}`$ (E0), uniformly in $`a`$.

**Step 4 — Continuum limit (partly proved).** Compactness, reflection positivity, and clustering pass to subsequential limits (T-OPa); gap bounds hold for every limit (T-OPb3); $`O(4)`$ follows from S (T-OPb2). Non-triviality and local fields (T-OPb1, T-OPb4) are open; together with L10/L10′ they give T-OP, and L12 is the OS axiom hypothesis.

**Step 5 — Gap in the continuum (conditional).** The uniform lower bound transfers to the limit (E5a, E5); decay $`\Rightarrow`$ gap on finite Borel spectral measures (L13 lemma) gives $`\mathrm{supp}\,\sigma_F\subset[\Delta,\infty)`$; L14 identifies the theory.

**Step 6 — Gate against kernel replacement.** If $`\text{Core}\Rightarrow\text{YMG}`$ is proved, a proof of Core is a proof of YMG; a replacement not implying YMG proves another theorem (`core_replacement_gate`). No such Core is known.

---

## 8. Dependency graph and non-implications

$$
\begin{aligned}
&\textbf{K:}\ \ \text{L1–L7}\to\{\text{L8}(\text{L8a}+\text{L8b}),\ \text{L9}\}\to\text{L10},\\
&\textbf{F:}\ \ \{\text{S},\ \text{L8a},\ \text{L9′},\ \text{L9e}\}\to\text{L10′},\\
&\textbf{L:}\ \ \{\text{E0},\text{E1},\text{E2},\text{E2b},\text{E3},\text{E3r},\text{E3s}\}\to\text{E4}\to\text{E5}\to\text{T9-ladder},\\
&\textbf{shared:}\ \ \text{T-OPa},\text{T-OPb1–4}\to\text{T-OP}\to\text{L12}\to\{\text{L13},\text{L14}\}\to\text{T9}.
\end{aligned} \tag{YMG13.1.7}
$$

The three routes are alternatives. The machine-readable `depends` list of T9 contains T9-ladder next to L13, L14; it must be read as a disjunction over routes, not a conjunction. These are proof-dependency maps, not a formal `CategoryTheory.Functor`. The SFG protocol uses $`C_1`$ (lattice objects) and $`C_2`$ (continuum objects); edges $`C_1\to C_2`$ must pass through the declared transition operator.

There is no valid implication, from the stated hypotheses alone,

$$
\text{K1}\wedge\text{K2}\not\Longrightarrow\text{K3}, \qquad \text{T9-lat}\not\Longrightarrow\text{T9}, \qquad \text{Dobrushin windows}\not\Longrightarrow\text{uniformity in }a, \qquad \text{L10 or L10′}\not\Longrightarrow\text{L12}. \tag{YMG13.1.8}
$$

---

## 9. Lean 4 / Mathlib architecture and reproduction

Pinned: Lean `v4.37.0-rc1`, Mathlib `d014d2de`. 33 modules, 133 key theorems; neither `axiom` nor `sorry`; `#print axioms` returns only `propext`, `Classical.choice`, `Quot.sound` (none for `core_replacement_gate`, `neighbours_full`, `neighbours_axial`).

| Group | Representative Lean theorems |
| :--- | :--- |
| Doubling | `K1_2`, `K1_strong`, `K1_sharp`, `K2_exchange`, `K2_telescope`, `HB1`; trace class: `K1_2_inf`, `K1_strong_inf` |
| Uniform gap | `uniform_transfer_gap(_inf)`, `K4_iter`, `K4_ratio`, `mass_bound`, `rg_telescope`, `Hbox_uniform_of_RG`, `lattice_gap_closure` |
| Finite-size criterion | `simon_lieb_step`, `fsc_iter`, `fsc_physical_mass`, `eps_small_of_gap` |
| Continuum | `subseq_limit`, `rp_closed`, `cluster_closed`, `rotation_restoration`, `gap_every_subseq`, `decay_implies_gap_measure` |
| Strong coupling | `strong_coupling_decay`, `dobrushin_alpha_lt_one`, `window_analytic`, `cert_reduction`, `neighbours_axial`, `axial_mass_pos` |
| Ladder / polymer | `ladder_uniform_mass`, `E2_of_brackets`, `tail_geometric`, `rate_of_symanzik`, `kp_*`, `aniso_*`, `cap_monomial`, `bracket_ratio`, `T9_ladder` |
| Master | `core_replacement_gate`, `lattice_mass_gap_of_clustering`, `T9_conditional` (K), `T9_v11` (F), `T9_ladder` (L) |

**Limitations.** Theorem A1 (L1) is an interface (`A1Data`, `A1DataInf`); OS reconstruction is absent from Mathlib. Every open hypothesis enters as an explicit theorem argument or structure field.

---

## 10. Open goals and acceptance criteria

* **S (Symanzik–Balaban).** $`O(a^2)`$ control of box quantities and rotation violations; equivalent in strength to E3.
* **L8a.** Rigorous (interval) computation of $`\Delta_4(n_0;\beta_0)\le\delta_0`$ at one regulator.
* **L9 (K3).** Geometric derivation of the recursion; only $`C_4<81`$ arithmetic is reproduced.
* **L9′, L9e.** Simon–Lieb for non-abelian gauge theories; uniform box constant $`\varepsilon_*<1`$.
* **Ladder.** Close B3a, B3b (non-polymer or longer polymer bounds), B3c, B4a, B4b; certified scale $`a(\beta)`$; E2 across the crossover.
* **Continuum.** T-OPb1 (non-triviality), T-OPb4 (local fields, OS0), L12 (OS0–OS4), L13 (identification and decay), L14 (model identification).
* **Formalization.** OS reconstruction and the trace-class A1 theorem in Mathlib.
* **Lean acceptance criteria.** Every theorem claimed as kernel-verified compiles under the pinned toolchain; the audit publishes all `#print axioms` outputs, confirms the absence of `sorryAx`, and archives `lake-manifest.json`, `stdout`/`stderr`, and source hashes. A successful compile verifies only the propositions actually encoded.

---

## 11. Routes assessed

| Route | Rigorous content | Missing for T9 |
| :--- | :--- | :--- |
| K (H-box + K3) | T9 $`\Leftarrow`$ S, L8a, K3, T-OPb1, T-OPb4, L12–L14 | Anchor, recursion, uniformity as $`\beta\to\infty`$; continuum |
| F (Simon–Lieb) | T9 $`\Leftarrow`$ S, L9′, L9e, T-OPb1, T-OPb4, L12–L14 | Non-abelian Simon–Lieb; uniform $`\varepsilon_*<1`$; continuum |
| L (ladder) | Certified brackets on $`[10^{-20},10^{-3}]`$; E0, E2b, E3r, E3s | B3–B4, scale setting, E3 ($`=`$ S); continuum |
| Balaban RG | UV stability in finite volume | Large-field control in infinite volume; IR analysis |
| Stochastic quantization / Bakry–Émery | Gap at strong coupling | Weak coupling; continuum |
| Small-volume Hamiltonian (`v8.1`, auxiliary) | Gap on a small torus ($`\sim g^{2/3}/L`$) | Passage to large volume |
| Finite gauge groups, weak coupling (Adhikari–Cao) | Decay of correlations | Continuous group; continuum |

Note: No route, including those proposed in `V13.1`, currently gives an unconditional proof.

---

## 12. Crosswalk to the source system and to the description 

| Source system (`v7/v8.1`) | Status there | V13.1 lines | Change |
| :--- | :--- | :--- | :--- |
| A1 | `PROVEN-LIT` | L1 | unchanged |
| K1 | `PROVEN-LEAN` | L3–L5 | sharp inequality added |
| K2 | `PROVEN-LEAN` | L6, L7 | HB-1/2 proved in Lean |
| Hbox | `HYPOTHESIS-OPEN` | L8 (from L8a + L8b) | now conditional, split |
| K3 | `HYPOTHESIS-OPEN` | L9; alternative L9′ + L9e | replaceable (route F) |
| K4 | `CONDITIONAL` | L10, L10′ | two routes |
| G2p | `CONDITIONAL` | L11 | scalar core proved |
| HAM | `HYPOTHESIS-OPEN` | auxiliary only | removed from critical path |
| E1 | `HYPOTHESIS-OPEN` | T-OP, L12 | transition operator made explicit |
| HID | `HYPOTHESIS-OPEN` | L13, L14 | lemma proved; split |
| T9 | `CONDITIONAL` | T9, T9-ladder | three routes |

| Article hypothesis | JSON line |
| :---: | :--- |
| A | S (with L8b absorbed) |
| B | L8a |
| C | L9 |
| D | L9′ |
| E | L9e |
| F | T-OPb1 |
| G | T-OPb4 |
| H | L12 (+ E5 for mass transfer) |
| I | L14 |

---

## 13. Final status

`V13.1` is a consolidated research specification. Its strongest presently justified content consists of the machine-checked doubling inequalities and identities, the iteration, telescope, finite-size, and continuum-closure theorems, certified two-sided lattice mass brackets on $`\beta\in[10^{-20},10^{-3}]`$, the exact lattice theorem T9-lat, and explicitly typed proof obligations. S, L8a, L9 (or L9′ + L9e), E2, E3, T-OPb1, T-OPb4, and L12–L14 remain open.

Accordingly, `V13.1` is not a completed (finite) proof of the YMG. The status of YMG is `OPEN` (OPEN-CRITICAL). Further progress requires additional non-perturbative extensions.

---

## References

[1] **Jaffe, A., & Witten, E.** Quantum Yang–Mills theory. Clay Mathematics Institute, Millennium Problems.

[2] **Osterwalder, K., & Seiler, E. (1978).** Gauge field theories on a lattice. *Ann. Phys.* 110, 440–471.

[3] **Lüscher, M. (1977).** Construction of a selfadjoint, strictly positive transfer matrix for Euclidean lattice gauge theories. *Commun. Math. Phys.* 54, 283–292.

[4] **Lüscher, M. (1983).** Some analytic results concerning the mass spectrum of Yang–Mills gauge theories on a torus. *Nucl. Phys. B* 219, 233–261.

[5] **Simon, B. (1983).** Some quantum operators with discrete spectrum but classically continuous spectrum. *Ann. Phys.* 146, 209–220.

[6] **van Baal, P., & Koller, J. (1987).** QCD on a torus and electric flux energies from tunneling. *Ann. Phys.* 174, 299.

[7] **Balaban, T.** Renormalization group for lattice gauge theories, *Commun. Math. Phys.* (1983–1989).

[8] **Shen, H., Zhu, R., & Zhu, X. (2023).** A stochastic analysis approach to lattice Yang–Mills at strong coupling. *Commun. Math. Phys.* 400, arXiv:2204.12737.

[9] **Adhikari, A., & Cao, S. (2025).** Correlation decay for finite lattice gauge theories at weak coupling. *Ann. Probab.* 53(1), arXiv:2202.10375.

[10] **Chatterjee, S. (2019).** Yang–Mills for probabilists, arXiv:1803.01950.

[11] **Bakry, D., & Émery, M. (1985).** Diffusions hypercontractives. *Sém. Probab. XIX*, LNM 1123.

[12] **Dobrushin, R. L. (1968).** The problem of uniqueness of a Gibbsian random field. See also **Georgii, H.-O. (1988).** *Gibbs Measures and Phase Transitions*, de Gruyter, Ch. 8.

[13] **Simon, B. (1980)**; **Lieb, E. H. (1980).** Correlation inequalities for ferromagnetic models (Simon–Lieb inequality); **Griffiths, R. B.** GKS inequalities.

[14] **Kotecký, R., & Preiss, D. (1986).** Cluster expansion for abstract polymer models. *Commun. Math. Phys.* 103, 491–498.

[15] **Finner, H. (1992).** A generalization of Hölder's inequality and some probability inequalities. *Ann. Probab.* 20, 1893–1901.

[16] **Seiler, E. (1982).** *Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical Mechanics.* Lecture Notes in Physics 159, Springer.

[17] **Johansson, F. (2017).** Arb: efficient arbitrary-precision midpoint-radius interval arithmetic. *IEEE Trans. Comput.* 66, 1281–1292.

[18] **Amos, D. E. (1974).** Computation of modified Bessel functions and their ratios. *Math. Comp.* 28, 239–251.

[19] **Bhanot, G., & Creutz, M. (1981).** Variant actions and phase structure in lattice gauge theory. *Phys. Rev. D* 24, 3212–3217.

---

**Document status:** Research specification and proof-dependency map.
This document does **not** claim a completed proof of the YMG.

**Mathematical areas:** Primary: `math-ph`; Secondary: `hep-th`, `hep-lat`, `math.PR`, `math.LO`, `cs.LO`, `math.SP`.

**ACM CCS 2012**: Theory of computation → Logic → Automated reasoning; Software and its engineering → Formal software verification; Applied computing → Physical sciences and engineering → Physics.

**Keywords**: Yang–Mills mass gap; lattice gauge theory; transfer operator spectral gap; finite-volume doubling criterion; finite-size criterion; Dobrushin uniqueness; polymer expansion; interval arithmetic; conditional proof; Lean 4 formal verification; Osterwalder–Schrader axioms; proof-dependency specification

#YangMillsMassGap #LatticeGaugeTheory #TransferOperatorSpectralGap #PinnacleProblems #JustinSunPrize #MillenniumPrizeProblems #ClayMath

---

## Licensing
The source code and mathematical formulas in this repository are licensed under the GNU Affero General Public License v3 (AGPL-3.0). The text content is licensed under the CC BY-NC 4.0 License.  December 1, 2026. **HardyScience**

**Vlassov, A.<sup>1</sup>, & Osipov, S.**

<sup>1</sup> Conceptualization, Methodology, and Lead author.
