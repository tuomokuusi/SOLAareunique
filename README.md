# SOLA are unique, in Lean

[![Build and
verify](https://github.com/tuomokuusi/SOLAareunique/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/tuomokuusi/SOLAareunique/actions/workflows/build.yml)
[![Comparator](https://github.com/tuomokuusi/SOLAareunique/actions/workflows/comparators.yml/badge.svg?branch=main)](https://github.com/tuomokuusi/SOLAareunique/actions/workflows/comparators.yml)

**Cristiana De Filippis, Tuomo Kuusi and Giuseppe Mingione**

A Lean 4 and Mathlib formalization of the five main theorems of

> C. De Filippis, T. Kuusi and G. Mingione, *SOLA are unique*, 2026,
> [arXiv:2612.27173](https://arxiv.org/abs/2612.27173).

Let $\Omega\subset\mathbb R^n$ be a bounded domain with Lipschitz boundary and $2<p<n$. The paper studies the
equation

$$-\operatorname{div}a(x,Du)=\mu\qquad\text{in }\Omega,$$

where $\mu$ is a signed measure with finite total variation and $a$ is a Carathéodory vector field, strongly
monotone and of $p$-growth (condition (growth)), which at infinity approaches a principal field $A$ at a rate
given by a Dini-type condition (rate). The field $A$ is itself Carathéodory, strongly monotone, positively
homogeneous of degree $p-1$, and satisfies
$\lvert A(x,z_1)-A(x,z_2)\rvert\le\Lambda(\lvert z_1\rvert+\lvert z_2\rvert)^{p-2}\lvert z_1-z_2\rvert$
(condition (hom)). The model case is the $p$-Laplacean $a(x,z)=A(x,z)=\lvert z\rvert^{p-2}z$. The three
conditions are stated exactly [below](#the-definitions-in-the-statements).

For general measure data the equation need not have a solution of finite energy. Boccardo and Gallouët (J.
Funct. Anal. 87, 1989; Comm. Partial Differential Equations 17, 1992) obtained solutions as limits of
approximations, which after Dall'Aglio (Ann. Mat. Pura Appl. 170, 1996) are called SOLA. When $\mu$ charges no
set of zero $p$-capacity, uniqueness is settled by entropy and renormalized solutions (Bénilan, Boccardo,
Gallouët, Gariepy, Pierre and Vázquez, Ann. Scuola Norm. Sup. Pisa Cl. Sci. 22, 1995; Boccardo, Gallouët and
Orsina, Ann. Inst. H. Poincaré Anal. Non Linéaire 13, 1996). For general measures, Dal Maso, Murat, Orsina and
Prignet introduced renormalized solutions of the homogeneous Dirichlet problem and proved their existence
(*Renormalized solutions of elliptic equations with general measure data*, Ann. Scuola Norm. Sup. Pisa Cl.
Sci. (4) 28 (1999), 741–808; abbreviated DMOP). Whether the renormalized solution is unique for an
arbitrary measure had remained open since then.

The paper proves that renormalized solutions are unique, for arbitrary signed measure data. This holds in the
Dirichlet problem, for every boundary trace in $W^{1-1/p,p}$, and in the Neumann problem, where the measure is
allowed to charge the boundary; there a solution exists exactly for balanced data, and it is unique up to
additive constants. Uniqueness comes along with stability: energy solutions whose data have bounded total
variations and converge (vaguely in $\Omega$ for the Dirichlet problem, weakly on $\overline\Omega$ for the
Neumann problem) converge to the renormalized solution, even when the positive and negative parts of the data
cancel in the limit. In particular, Solutions Obtained as Limits of Approximations
(SOLA) are unique. This repository proves these theorems in Lean:

- **Theorem 1** (`absoluteRenormalized_dirichlet_wellPosed`). For every finite signed measure $\mu$ on
  $\Omega$, every trace $g$ and every load $\mathcal L\in W^{-1,p'}(\Omega)$, there is exactly one absolute
  renormalized solution with trace $g$. It is also the unique lifted solution, and every strict energy
  approximation of the data converges to it; such approximations exist, with smooth densities of compact
  support in $\Omega$ and with $\mathcal L$ and $g$ kept fixed. In Lean a trace is a class in
  $W^{1,p}(\Omega)/W^{1,p}_0(\Omega)$; its identification with $W^{1-1/p,p}(\partial\Omega)$ is not formalized
  ([item 10](doc/deviations.md)).
- **Theorem 2** (`absoluteRenormalized_neumann_wellPosed`). For a finite signed measure $\lambda$ on
  $\overline\Omega$ and a load $\mathcal L$, the Neumann problem has a solution if and only if
  $\lambda(\overline\Omega)+\mathcal L(1)=0$. Then there is exactly one solution with zero mean, the others are
  its translates by constants. Every strict energy approximation converges to the zero-mean solution; in the
  Neumann problem a strict energy approximation has balanced data,
  $\lambda_j(\overline\Omega)+\mathcal L_j(1)=0$, and energy solutions of zero mean. Such approximations exist,
  with smooth densities of compact support in $\Omega$ and $\mathcal L$ kept fixed.
- **Theorem 3** (`selects_of_sola_dirichlet`). For the homogeneous Dirichlet problem with $a(x,0)=0$, the energy
  solutions for any bounded densities $\mu_j$ with bounded $L^1$ norms that converge to $\mu$ in the sense of
  distributions converge to the absolute renormalized solution of Theorem 1: SOLA are unique. The comparator
  statement names the limit in this form. That it is also the renormalized solution of Dal Maso, Murat, Orsina
  and Prignet (the remark after Theorem 2 in the paper) is proved in the library, in
  [`thm1.homogeneous_dmop`](PLaplace/Paper/Intro/Thm1/HomogeneousDmop.lean#L91) and
  [`thm3.sola_identification`](PLaplace/Paper/Intro/Thm3/SolaIdentification.lean#L58).
- **Theorem 4** (`selects_of_vague_dirichlet`). The same holds in the Dirichlet problem for energy measures
  $\lambda_j$ of bounded total variation which converge vaguely on $\Omega$, with traces and loads converging
  in norm: the energy solutions converge to the solution of Theorem 1 for the limit data.
- **Theorem 5** (`selects_of_weak_neumann`). In the Neumann problem the energy measures $\lambda_j$, of bounded
  total variation, converge weakly on $\overline\Omega$, the loads $\mathcal L_j$ converge in norm, each pair
  is balanced, $\lambda_j(\overline\Omega)+\mathcal L_j(1)=0$, and the energy solutions have zero mean. Then
  the limit data are balanced, and the solutions converge to the zero-mean solution of Theorem 2. The
  normalization is needed: with zero data every constant is a solution, so solutions which are not normalized
  need not converge.

The theorems assume only the hypotheses of the paper. Every result which the proof takes from the literature is
proved, here or in Mathlib. The library contains no `sorry` and uses only Lean's standard axioms (`propext`,
`Classical.choice`, `Quot.sound`). It has about 221,000 lines of Lean in 803 files (190,000 lines without
comments and blank lines).

## Main results

| Result | Lean theorem | File |
|---|---|---|
| Theorem 1: the signed Dirichlet problem | `absoluteRenormalized_dirichlet_wellPosed` | [AbsoluteRenormalizedDirichletWellPosed.lean](PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean) |
| Theorem 2: the signed Neumann problem | `absoluteRenormalized_neumann_wellPosed` | [AbsoluteRenormalizedNeumannWellPosed.lean](PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean) |
| Theorem 3: solutions obtained as limits of approximations are unique | `selects_of_sola_dirichlet` | [SelectsOfSolaDirichlet.lean](PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean) |
| Theorem 4: arbitrary approximations, traces and loads | `selects_of_vague_dirichlet` | [SelectsOfVagueDirichlet.lean](PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean) |
| Theorem 5: arbitrary approximations, the Neumann problem | `selects_of_weak_neumann` | [SelectsOfWeakNeumann.lean](PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean) |
| Definition 1 and Lemma 2.8: the capacitary decomposition exists and is unique | `existsUnique_capacitaryDecomposition` | [ExistsUniqueCapacitaryDecomposition.lean](PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean) |
| Section 1.3: an energy measure has exactly one pairing with the test space | `existsUnique_energyPairing` | [ExistsUniqueEnergyPairing.lean](PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean) |
| Definition 4: the energy lift $u_0$ exists and is unique | `existsUnique_liftEnergySolution` | [ExistsUniqueLiftEnergySolution.lean](PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean) |

All eight are in the namespace `PLaplace`. The last three are the supporting statements on which the
definitions rest: Definition 1 speaks of *the* capacitary decomposition, Section 1.3 of *the* pairing of an
energy measure, and Definition 4 of *the* energy lift.

## The definitions in the statements

The Challenge writes out all 46 definitions which the eight statements use. In words, with the paper's
labels (the full explanation of each statement is in [doc/statements.md](doc/statements.md)):

### The setting

Points and gradients are coordinate vectors `Fin n → ℝ`. Lean gives this type the supremum norm, so the
Euclidean product and length are written out as [`dot`](PLaplace/Frozen/Definitions.lean#L53) and
[`len`](PLaplace/Frozen/Definitions.lean#L58).

| Paper | Lean | In words |
|---|---|---|
| bounded domain with Lipschitz boundary, Section 1.2 | `Ω : TopologicalSpace.Opens (Fin n → ℝ)` with `hΩb`, `hΩc`, `hΩL` | `Ω` is open, bounded, connected, and [`IsLipschitzDomain`](PLaplace/Frozen/Definitions.lean#L63): near each boundary point it is the region above the graph of a Lipschitz function |
| $2<p<n$ | `hp : 2 < p`, `hpn : p < n` | `[Fact (1 ≤ p)]` is also assumed, because Lean's $L^p$ spaces need it; it follows from `2 < p` |
| Carathéodory field | [`IsCaratheodory`](PLaplace/Frozen/Definitions.lean#L90) | measurable in $x$ for each $z$, continuous in $z$ for almost every $x$ |
| (1.2) | [`SatisfiesGrowth`](PLaplace/Frozen/Definitions.lean#L98) | $\lvert a(x,z)\rvert\le\Lambda(1+\lvert z\rvert^{p-1})$ and strong monotonicity with constant $\nu$ |
| (1.3) | [`SatisfiesHomogeneity`](PLaplace/Frozen/Definitions.lean#L109) | the principal field $A$ is strongly monotone, $(p-1)$-homogeneous, and $\lvert A(x,z_1)-A(x,z_2)\rvert\le\Lambda(\lvert z_1\rvert+\lvert z_2\rvert)^{p-2}\lvert z_1-z_2\rvert$ |
| (1.4) | [`SatisfiesRate`](PLaplace/Frozen/Definitions.lean#L121) | $\lvert a-A\rvert\le\Lambda+\lvert z\rvert^{p-1}\omega(\lvert z\rvert)$ for $\lvert z\rvert\ge1$, with $\omega$ bounded, nonincreasing and $\int_1^\infty\omega^{p'}\,dr/r<\infty$ |
| $W^{1,p}(\Omega)$ | [`SobolevSpace`](PLaplace/Frozen/Definitions.lean#L236) | pairs $(u,Du)$ in $L^p(\Omega)\times L^p(\Omega;\mathbb R^n)$ with $Du$ the weak gradient of $u$ ([`HasWeakGradient`](PLaplace/Frozen/Definitions.lean#L135)) |
| $W^{1,p}_0(\Omega)$ | [`zeroTraceSubspace`](PLaplace/Frozen/Definitions.lean#L268) | the closure of the smooth functions with compact support in $\Omega$ |
| the trace space $W^{1-1/p,p}(\partial\Omega)$ | [`TraceSpace`](PLaplace/Frozen/Definitions.lean#L349) | the quotient $W^{1,p}(\Omega)/W^{1,p}_0(\Omega)$ with its quotient norm; `Tr G = g` is written `Submodule.Quotient.mk G = g` |
| $\mathcal M$ and $V$, Section 1.3 | [`Problem`](PLaplace/Frozen/Definitions.lean#L72), [`Problem.carrier`](PLaplace/Frozen/Definitions.lean#L78), [`Problem.testSubmodule`](PLaplace/Frozen/Definitions.lean#L278) | the measure lives on $\Omega$ (Dirichlet) or $\overline\Omega$ (Neumann); the test space is $W^{1,p}_0(\Omega)$ or $W^{1,p}(\Omega)$ |
| capacity, polar sets, quasi continuity | [`capacity`](PLaplace/Frozen/Definitions.lean#L357), [`IsPolar`](PLaplace/Frozen/Definitions.lean#L365), [`IsQuasiRepOn`](PLaplace/Frozen/Definitions.lean#L393) | the Sobolev $p$-capacity, its null sets, and the quasi continuous representative of a Sobolev function on $\mathcal M$ |

A finite signed measure on $\mathcal M$ is a `SignedMeasure` on the subtype `↥(P.carrier Ω)`. A load is a
continuous linear functional `ℒ` on the test space.

### Data and solutions

| Paper | Lean | In words |
|---|---|---|
| (1.5), Definition 1 | [`IsCapacitaryDecomposition`](PLaplace/Frozen/Definitions.lean#L419) | $\mu=\mu_d+\mu_c^+-\mu_c^-$, with $\mu_d$ charging no polar set and $\mu_c^\pm$ mutually singular finite measures carried by polar sets |
| Definition 2 | [`IsStrictlyConvergent`](PLaplace/Frozen/Definitions.lean#L462) | convergence against $C_c(\Omega)$ (Dirichlet) or $C(\overline\Omega)$ (Neumann), and convergence of the total variations |
| energy measure, Section 1.3 | [`IsEnergyMeasure`](PLaplace/Frozen/Definitions.lean#L435), [`IsEnergyPairing`](PLaplace/Frozen/Definitions.lean#L447) | $\lvert\int\varphi\,d\mu\rvert\le c\lVert\varphi\rVert_{W^{1,p}}$ on smooth tests ([`Problem.IsSmoothTest`](PLaplace/Frozen/Definitions.lean#L409)); the pairing $\langle\mu,\cdot\rangle$ is the continuous extension to the test space |
| (1.6) | [`SatisfiesEnergyEquation`](PLaplace/Frozen/Definitions.lean#L578), [`IsEnergyDirichletSolution`](PLaplace/Frozen/Definitions.lean#L597), [`IsEnergyNeumannSolution`](PLaplace/Frozen/Definitions.lean#L610) | $\int_\Omega a(x,DU)\cdot D\varphi\,dx=\langle\mu,\varphi\rangle+\mathcal L(\varphi)$ for all $\varphi$ in the test space, with trace $g$ in the Dirichlet problem |
| balance condition | [`IsNeumannBalanced`](PLaplace/Frozen/Definitions.lean#L698) | $\mu(\overline\Omega)+\mathcal L(1)=0$, with $1$ the constant function [`oneSobolev`](PLaplace/Frozen/Definitions.lean#L289) |
| Definition 3, (R1), (R2), (R4), (R5) | [`SatisfiesAbsoluteRenormalizedConditions`](PLaplace/Frozen/Definitions.lean#L493) | the conditions common to both problems: Sobolev regularity below $s_*=n(p-1)/(n-1)$, quasi continuous truncations, the compact-value identity (1.7) and the band limits (1.8) |
| Definition 3, (R3) | [`HasTruncatedTraces`](PLaplace/Frozen/Definitions.lean#L478) | $\operatorname{Tr}T_ku=T_kg$ for every $k>0$, with [`trunc`](PLaplace/Frozen/Definitions.lean#L84) the truncation |
| absolute renormalized solution | [`IsAbsoluteRenormalizedDirichletSolution`](PLaplace/Frozen/Definitions.lean#L551), [`IsAbsoluteRenormalizedNeumannSolution`](PLaplace/Frozen/Definitions.lean#L566) | (R1)–(R5) in the Dirichlet problem, (R1), (R2), (R4), (R5) in the Neumann problem |
| Definition 7 | [`IsDMOPRenormalizedSolution`](PLaplace/Frozen/Definitions.lean#L622) | the renormalized solution of the homogeneous Dirichlet problem that the paper recalls in Section 2.7 |
| Definition 4 | [`IsLiftedSolution`](PLaplace/Frozen/Definitions.lean#L674) | $u=u_0+v$, with $u_0$ the energy lift (1.10) and $v$ a solution in the sense of Definition 7 for the shifted field $a_0(x,z)=a(x,Du_0+z)-a(x,Du_0)$ |
| Definition 5 | [`IsStrictEnergyApproximationDirichlet`](PLaplace/Frozen/Definitions.lean#L707), [`IsStrictEnergyApproximationNeumann`](PLaplace/Frozen/Definitions.lean#L724) | energy measures converging strictly, loads converging in norm, traces converging (Dirichlet), balanced data and zero-mean solutions (Neumann), with their energy solutions |
| (1.11) | [`Selects`](PLaplace/Frozen/Definitions.lean#L743) | $U_j\to u$ in $W^{1,s}(\Omega)$ for every $1\le s<s_*$, and $a(\cdot,DU_j)\to a(\cdot,Du)$ in $L^q$ for every $1\le q<n/(n-1)$ |

Each solution notion is a predicate on a function `u : (Fin n → ℝ) → ℝ`; uniqueness means uniqueness almost
everywhere in $\Omega$.

The documentation has three parts:

- **[The main theorems in Lean](doc/statements.md)**: the eight formal statements, with an explanation in
  words.
- **[Correspondence with the paper](doc/correspondence.md)**: the Lean counterpart of each theorem,
  proposition, lemma and definition of the paper.
- **[Differences from the paper](doc/deviations.md)**: every place where a formal statement or proof departs
  from the printed one. No erratum was found; there are 61 deviations, and none of them changes a main
  theorem.

## What is formalized

Besides the eight compared theorems, the repository states and proves the paper's propositions, lemmas and
Corollary 1, in [`PLaplace/Paper`](PLaplace/Paper), with one folder per section: preliminaries on capacities,
quasi continuity, measures and energy solutions (Section 2); flux estimates and the comparison at a
concentrated measure (Sections 3 and 4); selection by strict approximation for pure measure data and with
loads (Sections 5 and 6); the absence of excess mass (Section 7); existence (Section 8); uniqueness (Section
9); arbitrary approximations (Section 10). The Lean declarations carry the labels of the paper's LaTeX source,
listed in [doc/correspondence.md](doc/correspondence.md).

The analysis which the proof cites and Mathlib does not have is in [`PLaplace/Library`](PLaplace/Library). It
includes Sobolev spaces on Lipschitz domains and their charts, the Sobolev capacity and quasi continuous
representatives, signed Radon measures and their vague and narrow convergence, superharmonic functions, Riesz
measures and Wolff potential bounds, the existence theory of renormalized solutions for the homogeneous
Dirichlet problem, and the Browder–Minty theorem.

## Verification

Besides the build, the main theorems are checked by Lean's comparator.
[`Comparator/SOLA/Challenge.lean`](Comparator/SOLA/Challenge.lean) restates the eight theorems in one file
which imports only Mathlib and writes out every definition they use. Its eight `sorry`, in place of the
proofs, are intentional. [`Solution.lean`](Comparator/SOLA/Solution.lean) imports the same theorems from the
library. The comparator checks that the two statements agree, definition by definition, that only the three
standard axioms are used, and replays the proofs in Lean's kernel and in two independent kernels (NanoDa and
con-ron). [`comparator.json`](Comparator/SOLA/comparator.json) names the eight theorems.

Lean checks the proofs. The Lean definitions and the statements of the eight theorems were approved by
Cristiana De Filippis before the proofs were written, as recorded in the approval issues of the authors'
private development repository, and the statements were not changed afterwards. Tuomo Kuusi directed the
formalization and reviewed the statements. That they express the statements of the paper is a judgement, not a
machine check; [doc/deviations.md](doc/deviations.md) records every difference.

**Palomar.** The repository follows the requirements of the [Palomar registry](https://palomar-registry.org/)
of formalizations. The comparator needs the definitions which the Challenge writes out to be the same
declarations, with the same automatically generated auxiliary proofs, as those of the library. For this reason
the 46 definitions sit in one module, [`PLaplace/Frozen/Definitions.lean`](PLaplace/Frozen/Definitions.lean),
whose text is identical to the definitions part of the Challenge, and the one-definition files of
`PLaplace/Frozen` re-export it. Because every library file then sees all the Mathlib imports of the Challenge,
one proof step differs from the authors' working project: in
`PLaplace/Library/Classical/DominatedSubsequence.lean` the call `simp [hx]` became
`simp only [hx, zero_le_one, le_refl]`; the statement is unchanged.
[`scripts/check_palomar.py`](scripts/check_palomar.py) runs the offline checks of the submission format.

## Building

Requirements: [elan](https://github.com/leanprover/elan). The toolchain `leanprover/lean4:v4.37.1` is selected
by `lean-toolchain`, and Mathlib is pinned in `lakefile.toml` and `lake-manifest.json`.

```bash
git clone https://github.com/tuomokuusi/SOLAareunique && cd SOLAareunique
lake exe cache get                # Mathlib build artifacts
lake build PLaplace Comparator    # the library and the comparator files
```

The build of the Challenge reports its eight intentional `sorry`; no other `sorry` is reported. On a recent
laptop, with Mathlib's cache, the build takes about half an hour and needs about 12 GB of memory.

Then the comparator:

```bash
scripts/verify-comparator.sh      # needs Linux, bubblewrap and at least 5 GB of memory
```

The script runs the `lake comparator` of the project's toolchain on
[`Comparator/SOLA/comparator.json`](Comparator/SOLA/comparator.json), with the toolchain's kernels NanoDa and
con-ron. Without bubblewrap, for example on macOS, `lake comparator` can be run with
`--inadvisably-no-sandbox` on a copy of the configuration without `enable_nanoda`; it then reports that the run
is not trustworthy. The offline checks of the metadata need no build, only Python 3.11 or later:

```bash
python3 -B scripts/check_palomar.py --root .
```

## Repository layout

- [`PLaplace/Frozen/`](PLaplace/Frozen): the definitions
  ([`Definitions.lean`](PLaplace/Frozen/Definitions.lean)) and the statements of the eight main theorems
  ([`Theorem/`](PLaplace/Frozen/Theorem), [`WellDefined/`](PLaplace/Frozen/WellDefined)). They were fixed
  before the proofs were written.
- [`PLaplace/Provider/`](PLaplace/Provider): the proofs of the main theorems, assembled from the results below.
- [`PLaplace/Paper/`](PLaplace/Paper): the statements and proofs of the paper, one folder per section.
- [`PLaplace/Library/`](PLaplace/Library): the analysis behind them.
- [`Comparator/SOLA/`](Comparator/SOLA): the comparator challenge, its solution and its configuration.
- [`doc/`](doc): the documentation.
- [`scripts/`](scripts): the comparator script and the offline checks (`check_palomar.py`, which uses
  `check_lean_modules.py` for its Lean lexer).

## Authors and AI use

The formalization is by the authors of the paper: **Cristiana De Filippis**, **Tuomo Kuusi** and
**Giuseppe Mingione**. The Lean code was written by AI agents, directed by Tuomo Kuusi, who also reviewed the
statements. Cristiana De Filippis approved the Lean definitions and the statements of the main theorems, as
recorded in the approval issues of the authors' private development repository, which is not public. The
paper's AI
declaration describes the use of AI in the paper itself, and [`formalization.yaml`](formalization.yaml) gives
more details on the formalization.

To cite this formalization, use [`CITATION.cff`](CITATION.cff), together with the paper.

## Other formalizations

We know of no earlier formalization of these theorems. The repositories of Scott Armstrong named below
formalize other results; only the workflows and scripts listed there are taken from them.

## Acknowledgements

The continuous-integration workflows and the scripts `check_palomar.py`, `check_lean_modules.py` and
`verify-comparator.sh` are adapted from the public formalizations of Scott Armstrong
([drift-lean](https://github.com/scottnarmstrong/drift-lean),
[LiebThirring](https://github.com/scottnarmstrong/LiebThirring)), which are under the same license. Each file
says where it comes from.

## License

The Lean development is licensed under the Apache License 2.0; see [`LICENSE`](LICENSE). The paper is © its
authors, is available on [arXiv](https://arxiv.org/abs/2612.27173), and is not part of this repository.
