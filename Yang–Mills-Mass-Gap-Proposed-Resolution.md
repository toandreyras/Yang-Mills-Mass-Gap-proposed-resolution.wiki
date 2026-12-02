# Vlasov Yang–Mills Mass Gap Master System, Version 30 November 2026, V9.1

**A Conditional Finite-Volume–Doubling–Continuum System of Reductions with an Explicit Kernel of Open Hypotheses**

---
---

## Epistemic status and version note

This description consolidates the previous source editions and the audited Master System `V9.1` (30 November 2026). The proof architecture is organized around one conditional chain and three closure fronts:

1. the lattice front: finite-volume doubling criterion (**H-box** + **K3** $\Rightarrow$ uniform transfer gap);
2. the continuum front: transition operator and Osterwalder–Schrader limit (**T-OP**, **E1**);
3. the identification front: decay $\Rightarrow$ gap, non-triviality, model identification (**H-ID**, **H-Exc/H-nt/Model-ID**).

The Hamiltonian branch `V8.1` (Lüscher–van Baal small-volume analysis) is included as an **auxiliary small-volume input**. It does not close any of the three fronts and does not imply the mass gap.

---

## Abstract

This project description consolidates the line-by-line audit of the source system and the formally verified core (Lean 4 / Mathlib) and fixes the proof-dependency specification of the Yang–Mills Mass Gap (YMG) proposed resolution. Every line carries exactly one status: `PROVEN-LEAN`, `PROVEN-LIT`, `VERIFIED-PY`, `CONDITIONAL`, or `HYPOTHESIS-OPEN`. The final line T9 is derived formally from an explicit kernel of open hypotheses. Exact solvable models show that H-box at fixed physical volume is a quantitative finite-volume mass-gap statement, so the reduction does not lower the difficulty of the problem. The resulting document is a proof-dependency specification (`V9.1`), and it is not marked as a completed proof.

This version distinguishes four kinds of statements:

- **Theorem / lemma:** follows from explicitly stated definitions and hypotheses (machine-checked where marked).
- **Literature result:** a published theorem; not re-formalized.
- **Conditional bridge:** a valid implication once its hypotheses are supplied.
- **Open goal:** a global assertion that still requires a proof.

Finite numerical checks are evidence about finite instances only. They do not establish statements for all volumes, couplings, or lattice spacings.

---

## 0. Core notation

$$
\Lambda_n = \prod_{i=1}^{4}\mathbb{Z}/n_i\mathbb{Z}, \qquad F(n) = \log Z_\beta(n), \qquad p_i(x) = 2F(x) - F(D_i x), \tag{YMG9.1.0}
$$

where $`D_i`$ doubles the $`i`$-th side. The doubling defect is

$$
\Delta_4(n) := 16F(n^4) - F\big((2n)^4\big). \tag{YMG9.1.1}
$$

With $`s(m) = \sum_{r\ge1}(\lambda_r/\lambda_0)^m`$,

$$
p(m) = 2\log(1+s(m)) - \log(1+s(2m)), \qquad \varphi(x) = -\log\!\Big(1 - \tfrac12 (e^x-1)^2\Big). \tag{YMG9.1.2}
$$

The target statement is

$$
\text{T9:}\quad H_G \ge \Delta\,(I - P_\Omega), \quad \Delta > 0. \tag{YMG9.1.3}
$$

Equation (YMG9.1.3) is the Jaffe–Witten formulation of the mass gap, not a result of this document.

---

## 1. Lattice layer

For $`SU(N)`$, $`\beta = 2N/g_0^2`$ and

$$
S_\beta(U) = \beta\sum_p\Big(1 - \tfrac{1}{d_R}\mathrm{Re}\,\chi_R(U_p)\Big), \qquad Z = \int e^{-S_\beta}\,d\mu_{\mathrm{Haar}}. \tag{YMG9.1.4}
$$

**L1 (A1, `PROVEN-LIT`).** $`Z(n) = \mathrm{Tr}\,T^{n_i} = \sum_r \lambda_r^{n_i}`$, with $`T \ge 0`$ trace class and $`\lambda_0`$ simple (Osterwalder–Seiler 1978; Lüscher 1977). Lean: interface `A1Data`.

**L2 (A1-PD, `VERIFIED-PY`).** For $`SU(2)`$:

$$
c_j = \frac{2(2j+1)\,e^{-\beta} I_{2j+1}(\beta)}{\beta} > 0. \tag{YMG9.1.5}
$$

**L7 (HB-1/HB-2, `VERIFIED-PY`, not formalized).**

$$
\partial_\beta \Delta_4(n,\beta) = 96\,n^4\,(e_{2n} - e_n), \qquad \Delta_4(n;\beta) = 96\,n^4\!\int_0^\beta (e_{2n}-e_n)\,du. \tag{YMG9.1.6}
$$

---

## 2. Doubling layer (K1, K2) — machine-checked

**L3 (K1.2, `PROVEN-LEAN`, finite spectral truncation).**

$$
\log(1+s(m)) \le p(m) \le 2\log(1+s(m)), \qquad (\lambda_1/\lambda_0)^m \le s(m) \le e^{p(m)} - 1. \tag{YMG9.1.7}
$$

**L4 (K1-strong, `PROVEN-LEAN`, sharp).** If $`(e^{p(m)}-1)^2 < 2`$, then

$$
p(2m) \le \varphi\big(p(m)\big), \tag{YMG9.1.8}
$$

with equality for a single excited level.

**L5 (K1-sharp, `PROVEN-LEAN`).**

$$
0 \le x \le \tfrac14 \;\Longrightarrow\; \varphi(x) \le \tfrac23 x^2. \tag{YMG9.1.9}
$$

**L6 (K2, `PROVEN-LEAN`).**

$$
2p_i(n) + p_j(D_i n) = 2p_j(n) + p_i(D_j n), \qquad \Delta_4 = 8p_0 + 4p_1 + 2p_2 + p_3 \ge 8p_0 \ge 0. \tag{YMG9.1.10}
$$

K1 and K2 are identities and inequalities valid for any positive transfer matrix, including massless theories. They carry no dynamical information about the gap.

---

## 3. Kernel of open hypotheses and the uniform lattice gap

Fix $`\delta > 0`$ and $`c \ge 2`$ with $`c\delta \le 1`$.

**L8 (H-box, `HYPOTHESIS-OPEN`).**

```math
\exists\, L_{*},\, k_{0} : \quad \Delta_{4}(n_{k}; \beta_{k}) \le \delta \quad \text{for} \quad n_{k} a_{k} = L_{*},\ k \ge k_{0}. \tag{YMG9.1.11}
```

**L9 (K3, `HYPOTHESIS-OPEN`).**

$$
\Delta_4(m) \le \delta \;\Longrightarrow\; \Delta_4(2m) \le c\,\Delta_4(m)^2, \qquad m = 2^j n_k. \tag{YMG9.1.12}
$$

**L10 (K4, `CONDITIONAL`; Lean-proved given L8, L9).** For every level $`j`$ and all excited ratios $`\rho = \lambda_r/\lambda_0`$ on the cube of side $`2^j n`$,

$$
\rho^{\,n} \le c\delta, \qquad m_{\mathrm{latt}} \ge \frac{\mu}{n a}, \qquad \mu = -\log(c\delta). \tag{YMG9.1.13}
$$

**Parameter table (`VERIFIED`).**

| Branch | $`c`$ | $`\delta`$ | $`\mu`$ |
| :---: | :---: | :---: | :---: |
| A | $`81`$ | $`2^{-11}`$ | $`\log(2048/81) = 3.2301698315`$ |
| B | $`485`$ | $`2^{-11}`$ | $`\log(2048/485) = 1.4404700952`$ |

Both branches are special cases of the hypothesis pair $`(c,\delta)`$, $`c \ge 2`$, $`c\delta \le 1`$. No choice between them is required.

---

## 4. Continuum and identification layer

**L11 (G2′, `PROVEN-LEAN`, scalar core).**

$$
\lvert C_{\mathrm{per}} - C_{\mathrm{cyl}} \rvert \le \lVert A\rVert\,\lVert B\rVert\,\big(R_{M-s} + R_M\big). \tag{YMG9.1.14}
$$

The operator form is on paper only (WS-9).

**T-OP (`HYPOTHESIS-OPEN`).** There exists $`(a_k,\beta_k,j_k) \to (0,\infty,\infty)`$ such that $`S^{k}_r \to S_r`$ (Schwinger functions converge).

**L12 (E1, `HYPOTHESIS-OPEN`).** A common Osterwalder–Schrader limit exists, satisfies OS0–OS4, and Euclidean invariance is restored.

**L13 (H-ID, `HYPOTHESIS-OPEN`).**

$$
b_t(F,F) \le e^{-\Delta t}\,b_0(F,F)\ \ \forall t \;\Longrightarrow\; \mathrm{supp}\,\sigma_F \subset [\Delta,\infty). \tag{YMG9.1.15}
$$

The lemma H-ID.5 (`decay_implies_gap`) is `PROVEN-LEAN` for finite spectral measures. H-ID.1–4 remain open.

**L14 (`HYPOTHESIS-OPEN`).** H-Exc, H-nt, Model-ID: the limit is non-trivial, non-Gaussian, and identified with pure Yang–Mills.

**T9 (`CONDITIONAL`).**

```math
H_{G} \ge \Delta\,(I - P_{\Omega}), \qquad \Delta = \frac{\mu\,\xi_{*}}{L_{*}} > 0. \tag{YMG9.1.16}
```

The constant $`\xi_*`$ is not defined in the source JSON; its definition is an open bookkeeping obligation (WS-13, see §10).

---

## 5. Quantitative status of H-box (computational evidence)

In the exactly solvable 4D Gaussian model, $`\Delta_4`$ is computed through one-dimensional chains:

$$
p_t = \sum_k \log\frac{1+x_k}{1-x_k}, \qquad x_k = e^{-n\theta_k}. \tag{YMG9.1.17}
$$

At fixed physical size $`L = na`$, $`\Delta_4`$ converges to a function of $`ML`$ only. The condition $`\Delta_4 \le 2^{-11}`$ requires $`ML_* \gtrsim 16\text{–}20`$. In the massless case $`\Delta_4`$ does not decrease. For 2D $`SU(2)`$ (character expansion), the analogous quantity is small only for $`g^2 L^2 \gtrsim 30`$.

Consequently, H-box at fixed $`L_*`$ is the quantitative form of a finite-volume mass gap, and the reduction

$$
\text{T9} \Leftarrow \text{H-box} + \text{K3} + \text{E1} + \text{H-ID} \tag{YMG9.1.18}
$$

is correct but does not make the problem easier. This is a "circle of difficulty", not a logical circle.

---

## 6. Auxiliary input: Hamiltonian branch v8.1

The ground-state transform

$$
\Delta_{\mathrm{inv}} = \kappa\,\lambda_{\mathrm{inv}}\,P(\mu) \tag{YMG9.1.19}
$$

is verified on a model (agreement to $`10^{-10}`$). The torus, quartet-model, and discreteness-of-spectrum analysis (Batch 285–289) agrees with Lüscher (1983), van Baal, and Simon (1983) in small volume. The bound $`E_0 \le \gamma_n\lvert P\rvert`$ (Batch 270) was withdrawn by the source (Batch 283 §1); the withdrawal is confirmed.

This branch gives a gap of order $`g^{2/3}/L`$ on a small torus, tending to $`0`$ as $`g_0 \to 0`$. It is a small-volume statement only. It does not imply H-box, T-OP, or T9.

---

## 7. Certificate bridges and non-implications

$$
\{\text{L8},\text{L9}\} \xrightarrow{K_4} \text{L10}, \qquad \{\text{L10},\text{L11}\} \xrightarrow{} \text{T-OP} \to \text{L12} \to \{\text{L13},\text{L14}\} \to \text{T9}. \tag{YMG9.1.20}
$$

These are proof-dependency maps between certificates. They are not claimed to be a formal `CategoryTheory.Functor` in Lean. The SFG protocol uses the categories $`C_1`$ (lattice objects L0–L11) and $`C_2`$ (continuum objects L12–T9).

There is no valid implication, from the stated hypotheses alone,

$$
\text{K1} \wedge \text{K2} \not\Longrightarrow \text{K3}, \qquad \text{Hamiltonian branch} \not\Longrightarrow \text{H-box}, \qquad \text{L10} \not\Longrightarrow \text{L12}, \qquad \text{any listed lemma} \not\Longrightarrow \text{T9}. \tag{YMG9.1.21}
$$

The arithmetic $`C_4 < 81`$ is reproduced, but it does not prove the geometric recursion K3.

---

## 8. Minimal proof core

$$
\begin{aligned}
&\text{H-box} + \text{K3} \Longrightarrow \text{uniform lattice gap (L10)}, \\
&\text{L10} + \text{G2}' + \text{T-OP} \Longrightarrow \text{E1}, \\
&\text{E1} + \text{H-ID} + \text{H-Exc/H-nt/Model-ID} \Longrightarrow \text{T9}.
\end{aligned} \tag{YMG9.1.22}
$$

The kernel of open hypotheses is $`\{\text{H-box},\,\text{K3},\,\text{T-OP/E1},\,\text{H-ID},\,\text{H-Exc/H-nt/Model-ID}\}`$. A proof is complete only when every element of the kernel and every bridge used has been proved independently.

---

## 9. Lean 4 / Mathlib architecture

Pinned: Lean toolchain `v4.37.0-rc1`, Mathlib `d014d2de` (in `lakefile.toml`). Neither `axiom` nor `sorry` is used. `#print axioms` for all 15 key theorems returns only `propext`, `Classical.choice`, `Quot.sound`.

| Module | Formal content | Status |
| :--- | :--- | :--- |
| `YMG/K1.lean` | Spectral defect, K1.2, K1-strong | Proven (finite truncation) |
| `YMG/K1Sharp.lean` | $`\varphi(x) \le \tfrac23 x^2`$ on $`[0,\tfrac14]`$ | Proven |
| `YMG/K2.lean` | Exchange, telescoping, $`0\le 8p_0\le\Delta_4`$ | Proven |
| `YMG/K4.lean` | Iteration, decay, ratio, root extraction, `mu_81` | Conditional theorem |
| `YMG/G2.lean` | Periodic/cylinder bridge (scalar core) | Proven (scalar) |
| `YMG/Gap.lean` | `decay_implies_gap` | Proven (finite spectral measures) |
| `YMG/Master.lean` | `A1Data`, `ContinuumInterface`, `uniform_transfer_gap`, `mass_bound`, `T9_conditional` | Interfaces + conditional composition |
| `YMG/Audit.lean` | `#print axioms` | Audit source |

**Limitations.** The transfer-operator spectrum is a finite family; the trace-class passage is a monotone limit on paper (WS-7). A1 and the continuum interface are interfaces, because Mathlib has no theory of lattice gauge measures or OS reconstruction. HB-1 is a symbolic check only (WS-8).

---

## 10. Open goals and acceptance criteria

* **H-box (WS-1).** Prove a finite-volume gap with bounded multiplicity $`\Rightarrow`$ exponential bound on the defect $`\Rightarrow`$ H-box in Lean, then a computer-assisted bound at one $`\beta`$. This would already be a new rigorous lattice result, though not a solution of the Clay problem.
* **K3 (WS-2).** Prove two-sided asymptotics of $`\Delta_4`$ $`\Rightarrow`$ K3 with $`c = B/A^2`$; the geometric derivation is missing.
* **T-OP (WS-3).** Split into a provable part (subsequential limit, transfer of reflection positivity and of the gap) and an open part (non-triviality, renormalization, $`O(4)`$).
* **E1 (WS-4).** Keep as an explicit interface field; this is the central problem of constructive QFT in $`d=4`$.
* **H-ID (WS-5).** Prove H-ID.1–4; H-ID.5 for finite Borel measures via Mathlib measure theory.
* **H-Exc / H-nt / Model-ID (WS-6).** Separate rung: lower bound on a connected correlator.
* **Formalization gaps (WS-7, WS-8, WS-9).** Trace-class case via partial sums and `tsum`; `HB-1` via `HasDerivAt`; bounded-operator API for G2′.
* **Off-path items (WS-10, WS-11, WS-12).** Z-2/Z-3 ($`+R I_6`$ term not derived, AUDIT-115 matrices not reproducible; excluded from the master system); CG inputs of SPEC-B186 §13–16; Batch 290–294 (nonlinear couplings, Feshbach correction, renormalization).
* **Definitional (WS-13).** Define $`\xi_*`$ and $`e_n`$ in the master JSON; fix the encoding of Lean names in the `lean` fields of L6; add `DEFINITION` to `status_legend`.
* **$`\beta`$-segmentation.** Split L8 into strong, intermediate, and weak coupling. The gap is known at small $`\beta`$ (Osterwalder–Seiler 1978; Shen–Zhu–Zhu 2023); the K-route needs $`\beta_k \to \infty`$ at fixed $`L_*`$.
* **Lean acceptance criteria.** Every theorem claimed as kernel-verified must compile under the pinned toolchain. The audit must publish all `#print axioms` outputs, confirm the absence of `sorryAx`, archive `lake-manifest.json`, `stdout`/`stderr`, and source hashes. A successful compile verifies only the propositions actually encoded.

---

## 11. Routes assessed

| Route | Rigorous content | Missing for T9 |
| :--- | :--- | :--- |
| K-branch (v9.0) | Conditional theorem T9 $`\Leftarrow`$ H-box + K3 + E1 + H-ID | H-box, K3 as $`\beta\to\infty`$ at fixed $`L_*`$; continuum |
| Balaban RG | UV stability in finite volume | Large-field control in infinite volume; IR analysis; gap |
| Stochastic quantization / Bakry–Émery | Gap and Poincaré inequality at strong coupling | Weak coupling; continuum |
| Small-volume Hamiltonian (v8.1) | Gap on a small torus | Passage to large volume |
| Finite gauge groups, weak coupling (Adhikari–Cao) | Decay of correlations | Continuous group; continuum |

Note: No route, including those proposed in `V9.1`, currently gives an unconditional proof.

---

## 12. Final status

`V9.1` is a consolidated research specification. Its strongest presently justified content consists of the machine-checked lemmas K1–K2–K4–G2′ and H-ID.5, the sharp inequality K1-strong, the conditional derivation of T9, and explicitly typed proof obligations. H-box, K3, T-OP/E1, H-ID, and H-Exc/H-nt/Model-ID remain open.

Accordingly, `V9.1` is not a completed proof of the YMG. The status of YMG is `OPEN` (OPEN-CRITICAL). 
Further progress requires additional perspective non-perturbative ideas.

---

## References and links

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

---

**Document status:** Research specification and proof-dependency map. 
This document does **not** claim a completed proof of the Yang–Mills Mass Gap.

**Mathematical areas:** Primary: `math-ph`; Secondary: `hep-th`, `math.PR`, `math.LO`, `cs.LO`, `math.SP`.

**ACM CCS 2012**: Theory of computation → Logic → Automated reasoning; Software and its engineering → Formal software verification; Applied computing → Physical sciences and engineering → Physics.

**Keywords**: Yang–Mills mass gap; lattice gauge theory; transfer operator spectral gap; finite-volume doubling criterion; conditional proof; Lean 4 formal verification; Osterwalder–Schrader axioms; proof-dependency specification 

#YangMillsMassGap; #LatticeGaugeTheory #TransferOperatorSpectralGap #PinnacleProblems #JustinSunPrize #MillenniumPrizeProblems #ClayMath

---

## Licensing

The source code and mathematical formulas in this repository are licensed under the GNU Affero General Public License v3 (AGPL-3.0). The text content is licensed under the CC BY-NC 4.0 License. November, 30 2026

---
