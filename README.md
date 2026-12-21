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

### The solution notions, as printed

The paper's formulas, with $s_*=n(p-1)/(n-1)$, $T_k$ the truncation at height $k>0$, $\mathcal M$ and $V$ as
above, and $\lambda=\lambda_d+\lambda_c^+-\lambda_c^-$ the capacitary decomposition of the datum. The Lean
predicates differ from them only as described in items 17, 18 and 23 of the next section.

**Absolute renormalized solution** (Definition 3). A measurable function $u:\Omega\to\mathbb R$ is an absolute
renormalized solution for $(a,\lambda,\mathcal L)$ (with trace $g$ in the Dirichlet problem) if:

- (R1) $u\in W^{1,s}(\Omega)$ for every $1\le s<s_*$, and $T_ku\in W^{1,p}(\Omega)$ for every $k>0$;
- (R2) there is a function $\tilde u$, defined and finite quasi everywhere on $\mathcal M$, such that the quasi
  continuous representative of $T_ku$ is $T_k(\tilde u)$ quasi everywhere on $\mathcal M$, for every $k>0$;
- (R3) in the Dirichlet problem, $\operatorname{Tr}T_ku=T_kg$ for every $k>0$;
- (R4) (compact-value identity) for every Lipschitz function $f:\mathbb R\to\mathbb R$ with compact support
  and every $\eta\in W^{1,p}(\Omega)\cap L^\infty(\Omega)$ such that $f(u)\eta\in V$,

  $$\int_\Omega a(x,Du)\cdot D\big[f(u)\eta\big]\,dx=\int_{\mathcal M}f(\tilde u)\,\tilde\eta\,d\lambda_d+\mathcal L\big(f(u)\eta\big),$$

  with $\tilde\eta$ the quasi continuous representative of $\eta$;
- (R5) (band limits) for each sign $\sigma\in\lbrace-1,1\rbrace$, as $N\to\infty$,

  $$\frac1N\,\mathbf 1_{\lbrace N<\sigma u<2N\rbrace}\,a(x,Du)\cdot Du\,dx\ \rightharpoonup\ \lambda_c^{\sigma}$$

  against every bounded continuous function on $\mathcal M$, where $\lambda_c^{1}=\lambda_c^+$ and
  $\lambda_c^{-1}=\lambda_c^-$.

A Neumann solution is normalized if $\int_\Omega u\,dx=0$.

**Lifted solution** (Definition 4). Let $u_0\in W^{1,p}(\Omega)$ be the energy solution with trace $g$ of
$\int_\Omega a(x,Du_0)\cdot D\phi\,dx=\mathcal L(\phi)$ for all $\phi\in W^{1,p}_0(\Omega)$. A lifted solution is
$u=u_0+v$, where $v$ is a renormalized solution in the sense of Definition 7 for the field
$a_0(x,z)=a(x,Du_0(x)+z)-a(x,Du_0(x))$ and the datum $\mu$.

**Renormalized solution of Dal Maso, Murat, Orsina and Prignet** (Definition 7, which is Definition 2.13 of
DMOP). Let $a_0$ be a Carathéodory field with, for almost every $x$ and all $z,z_1,z_2$,

$$a_0(x,z)\cdot z\ge\nu_0\lvert z\rvert^p,\qquad \lvert a_0(x,z)\rvert\le\Lambda_0\big(\kappa_0(x)+\lvert z\rvert^{p-1}\big),\qquad \big(a_0(x,z_1)-a_0(x,z_2)\big)\cdot(z_1-z_2)>0\ \text{ for } z_1\ne z_2,$$

with constants $0<\nu_0\le\Lambda_0$ and $0\le\kappa_0\in L^{p'}(\Omega)$ (the conditions (2.26)). A measurable
function $v$, finite almost everywhere, is a renormalized solution of $-\operatorname{div}a_0(x,Dv)=\mu$ in
$\Omega$, $v=0$ on $\partial\Omega$, if $T_kv\in W^{1,p}_0(\Omega)$ for every $k>0$,
$\lvert Dv\rvert^{p-1}\in L^q(\Omega)$ for every $1\le q<n/(n-1)$, and

$$\int_\Omega a_0(x,Dv)\cdot Dw\,dx=\int_\Omega\tilde w\,d\mu_d+\int_\Omega w^{+\infty}\,d\mu_c^+-\int_\Omega w^{-\infty}\,d\mu_c^-$$

for every $w\in W^{1,p}_0(\Omega)\cap L^\infty(\Omega)$ for which there are $k>0$ and
$w^{+\infty},w^{-\infty}\in W^{1,r}(\Omega)\cap L^\infty(\Omega)$, $r>n$, with $w=w^{+\infty}$ almost everywhere
on $\lbrace v>k\rbrace$ and $w=w^{-\infty}$ almost everywhere on $\lbrace v<-k\rbrace$. Here $Dv$ is the field
with $DT_kv=\mathbf 1_{\lbrace\lvert v\rvert<k\rbrace}Dv$ for all $k>0$.

## Differences from the paper in the statements

[doc/deviations.md](doc/deviations.md) lists 61 deviations from the paper and no erratum. Items 1–23
concern the definitions and the eight statements, and are reproduced here in full. Items 24–61 concern
only intermediate statements and proofs: readings of undetermined text (24–30), intermediate statements
proved in a more general form (31–35), arguments the paper leaves to the reader and the Lean proof
supplies (36–53), and correct printed arguments replaced by other ones (54–61).

### Conventions used in every statement

These conventions are part of the statements of the definitions and of the eight main theorems. Items 1–7
are explained in the docstrings of [PLaplace/Frozen](PLaplace/Frozen); items 8 and 9 can be read off the
statements.

1. **Coordinate space and Euclidean structure** (Section 1.2, (1.2)–(1.4)). Points and gradients are
   coordinate vectors `Fin n → ℝ`. Lean gives this type the supremum norm, so the paper's $z_1\cdot z_2$ and
   $\lvert z\rvert$ are written out as [`PLaplace.dot`](PLaplace/Frozen/Definitions.lean#L53) and [`PLaplace.len`](PLaplace/Frozen/Definitions.lean#L58). The structure conditions and all
   Sobolev norms use these Euclidean quantities. Two places use the supremum norm on $\mathbb R^n$ instead:
   the $L^s$ and $L^q$ norms of vector fields in [`PLaplace.MemSobolev`](PLaplace/Frozen/Definitions.lean#L148) and [`PLaplace.Selects`](PLaplace/Frozen/Definitions.lean#L743). The two
   norms are equivalent, so membership and convergence are the same.
2. **Standing assumptions as explicit hypotheses** (Section 1.2). The standing assumptions are hypotheses of
   each of the eight main theorems: `Ω` is an open set (`TopologicalSpace.Opens`) with `hΩb` (bounded), `hΩc`
   (connected) and `hΩL` (Lipschitz boundary), and `2 < p`, `p < n`, together with `0 < ν`, `ν < Λ` in the
   theorems that involve the vector field (all but `existsUnique_capacitaryDecomposition` and
   `existsUnique_energyPairing`). Connectedness is kept in all eight theorems, as the paper assumes it,
   although the proofs of the three supporting statements do not use it. Lean's $L^p$ spaces take an
   exponent in $[0,\infty]$, and their norm needs it to be at least 1, so every declaration that uses a
   Sobolev space at the exponent `p` carries the hypothesis `[Fact (1 ≤ p)]`; the instance
   [`PLaplace.factOneLeOfReal`](PLaplace/Frozen/Definitions.lean#L156) turns it into the same inequality in $[0,\infty]$. Where `2 < p` is also
   assumed, `1 ≤ p` is redundant; both are stated.
3. **Total functions and representatives.** Lean functions are total. Solutions are functions
   $\mathbb R^n\to\mathbb R$ whose values outside $\Omega$ play no part; vector fields are functions
   $\mathbb R^n\to\mathbb R^n\to\mathbb R^n$ whose values for $x\notin\Omega$ play no part; the rate function
   $\omega$ is a function $\mathbb R\to\mathbb R$ of which only the values on $[1,\infty)$ enter. A function
   that the paper defines quasi everywhere (for example $\tilde u$ in (R2)) is a real-valued function defined
   everywhere, whose values on a polar set are never used; being real valued, it is finite everywhere. The
   truncation [`PLaplace.trunc`](PLaplace/Frozen/Definitions.lean#L84) takes the hypothesis $k>0$ as an argument, so it is never applied at a height
   the paper excludes.
4. **Sobolev spaces** (Sections 1.2, 1.3). $W^{1,p}(\Omega)$ is [`PLaplace.SobolevSpace`](PLaplace/Frozen/Definitions.lean#L236): the pairs $(u,G)$ in
   $L^p(\Omega)\times L^p(\Omega;\mathbb R^n)$ such that $G$ is a weak gradient of $u$
   ([`PLaplace.HasWeakGradient`](PLaplace/Frozen/Definitions.lean#L135)), with the norm $(\lVert u\rVert_{L^p}^p+\lVert G\rVert_{L^p}^p)^{1/p}$, $G$
   measured with the Euclidean length. Section 1 uses $\lVert\cdot\rVert_{W^{1,p}}$ without writing it out;
   the paper writes this norm, for $W^{1,p}(\mathbb R^n)$, in the proof of Lemma 7.2. The capacity
   [`PLaplace.capacity`](PLaplace/Frozen/Definitions.lean#L357) uses it; it takes values in $[0,\infty]$, and is $\infty$ when no admissible function
   exists. The value and the gradient of an element are $L^p$ classes (`SobolevSpace.value`,
   `SobolevSpace.grad`), used only in formulas that do not depend on the representative.
   $W^{1,p}_0(\Omega)$ is [`PLaplace.zeroTraceSubspace`](PLaplace/Frozen/Definitions.lean#L268), the closure of the classes of $C^\infty_c(\Omega)$;
   membership $u\in W^{1,s}(\Omega)$ with gradient $G$ at a real exponent $s\ge1$ is the predicate
   [`PLaplace.MemSobolev`](PLaplace/Frozen/Definitions.lean#L148); the constant function 1 of the Neumann balance condition is
   [`PLaplace.oneSobolev`](PLaplace/Frozen/Definitions.lean#L289).
5. **Measures, carrier and test space** (Section 1.3, Definition 1). The two problems are the two values of
   [`PLaplace.Problem`](PLaplace/Frozen/Definitions.lean#L72). The set $\mathcal M$ where the measure lives is [`PLaplace.Problem.carrier`](PLaplace/Frozen/Definitions.lean#L78)
   ($\Omega$ or $\overline\Omega$), and the test space $V$ is [`PLaplace.Problem.testSubmodule`](PLaplace/Frozen/Definitions.lean#L278)
   ($W^{1,p}_0(\Omega)$ or $W^{1,p}(\Omega)$); loads are continuous linear functionals on $V$. A finite
   signed Radon measure on $\mathcal M$ is a signed measure on the Borel sets of the subtype $\mathcal M$;
   positive parts are finite measures. On these spaces every finite Borel measure is Radon. A subset of
   $\mathcal M$ is polar when its image in $\mathbb R^n$ is polar. A measure with density $f\,dx$ is written
   with Lean's `withDensityᵥ`, which returns 0 when $f$ is not integrable; in every statement the density is
   smooth with compact support or essentially bounded on the bounded $\Omega$, hence integrable.
6. **Integrals and integrability.** Lean's integral of a non-integrable function is 0. Every predicate that
   states an integral identity or bound whose integrand is not integrable by construction also states that
   the integrand is integrable: the weak gradient, the energy-measure bound and the pairing of an energy
   measure, the energy equation, the equation (1.10) of $u_0$, (R4), (R5) and the identity of Definition 7.
   The paper states this integrability explicitly only for (R4), in the remark after Definition 3, and takes
   it for granted elsewhere; in every case it follows from the other hypotheses. Integrals that are
   integrable by construction carry no such clause.
7. **Uniqueness and the shape of the main theorems** (Theorems 1–5). "Unique" means unique almost
   everywhere: any two solutions agree almost everywhere in $\Omega$. Each main theorem asserts its several
   parts for one common witness `u`. The principal field $A$ and its hypotheses (Carathéodory, (1.3), (1.4))
   are explicit arguments.
8. **Standing assumptions of the definitions** (Sections 1.2, 2.1). The definitions assume only part of the
   standing assumptions, and every theorem applies them under all of them (item 2), where they are the
   paper's notions. No definition assumes $\Omega$ connected. [`PLaplace.IsLipschitzDomain`](PLaplace/Frozen/Definitions.lean#L63) is defined for
   an arbitrary set. Twenty-five definitions (the capacity and its relatives, the capacitary decomposition,
   energy measures and their pairing, the Sobolev spaces and the trace space, the energy solutions, the
   truncated traces, the balance condition and the strict energy approximations) assume $1\le p$ instead of
   $2<p<n$, and no condition on $n$. Weak gradients, the Sobolev spaces, the carrier, the smooth tests and
   the structure conditions are defined for every open set; the other definitions that involve $\Omega$
   assume it bounded, and those that involve boundary values or the density of smooth tests also assume
   Lipschitz boundary.
9. **The vector field in the solution notions** (Sections 1.2, 1.3, Definitions 3 and 5). The paper fixes a
   Carathéodory field $a$ satisfying (1.2), and its energy solutions, absolute renormalized solutions,
   strict energy approximations and selection refer to that field. In Lean these notions are predicates on
   an arbitrary function `a`, with no regularity or growth assumed; every main theorem assumes that `a` is
   Carathéodory and satisfies (1.2)–(1.4). By contrast, [`PLaplace.IsLiftedSolution`](PLaplace/Frozen/Definitions.lean#L674) takes the Carathéodory
   property and (1.2) of `a` as arguments (item 18), and [`PLaplace.IsDMOPRenormalizedSolution`](PLaplace/Frozen/Definitions.lean#L622) contains the
   structure conditions (2.26) as a conjunct (item 23).

### The definitions and the eight theorems compared with the paper

Every definition and main theorem is listed here, either in an item or in the list at the end of this
section. The reason given is the one recorded with the approved statement, in its docstring; where none is
recorded, the item says so.

10. **The trace space** (Section 1.2; used in every Dirichlet statement). *Reformulated.* Printed: "The space
    of the traces of functions in $W^{1,p}(\Omega)$ is endowed with the quotient norm
    $\lVert g\rVert:=\inf\lbrace\lVert G\rVert:\operatorname{Tr}G=g\rbrace$." Lean: [`PLaplace.TraceSpace`](PLaplace/Frozen/Definitions.lean#L349) is the
    normed quotient $W^{1,p}(\Omega)/W^{1,p}_0(\Omega)$, and $\operatorname{Tr}G=g$ is written
    `Submodule.Quotient.mk G = g`. Boundary data are thus classes of Sobolev functions, not functions on
    $\partial\Omega$. Reason: the authors chose this realization. On a bounded Lipschitz domain the trace
    operator has kernel $W^{1,p}_0(\Omega)$, so the quotient is isometric to the printed space with its
    quotient norm; no formal statement uses that identification. Effect: Theorems 1 and 4, the energy
    solutions with prescribed trace, (R3) (item 17) and the lifted solutions are stated for traces in this
    sense.
11. **Lipschitz boundary** (Section 1.2; (2.2)). *Reading of undetermined text.* The paper assumes that
    $\Omega$ has Lipschitz boundary without defining the term, and uses the boundary charts (2.2) as a
    consequence. Lean: [`PLaplace.IsLipschitzDomain`](PLaplace/Frozen/Definitions.lean#L63): at every boundary point there are a unit direction $e$,
    a cylinder and a Lipschitz function $\gamma$ on $e^\perp$ with $\gamma(0)=0$ such that, inside the cylinder,
    $\Omega$ is exactly the region above the graph of $\gamma$. This is the standard definition; the finite
    chart cover (2.2) is derived from it ([`PLaplace.Paper.eq_charts`](PLaplace/Paper/Prelim/Charts.lean#L21)). No further reason is recorded.
12. **Structure conditions** ((1.2)–(1.4)). *Convention.* [`PLaplace.IsCaratheodory`](PLaplace/Frozen/Definitions.lean#L90),
    [`PLaplace.SatisfiesGrowth`](PLaplace/Frozen/Definitions.lean#L98), [`PLaplace.SatisfiesHomogeneity`](PLaplace/Frozen/Definitions.lean#L109), [`PLaplace.SatisfiesRate`](PLaplace/Frozen/Definitions.lean#L121). Measurability
    in $x$ is almost-everywhere measurability on $\Omega$ with respect to Lebesgue measure (the same as
    Lebesgue measurability). "A bounded and nonincreasing function $\omega:[1,\infty)\to[0,\infty)$" is a real
    function on $\mathbb R$ that is bounded above, nonincreasing and nonnegative on $[1,\infty)$ (item 3). The
    condition $\int_1^\infty\omega(r)^{p'}dr/r<\infty$ says that the Lebesgue integral of the nonnegative
    function $\omega(r)^{p'}/r$ over the open half-line $(1,\infty)$, a value in $[0,\infty]$, is finite. The
    function $\omega$ is chosen once, independently of $x$, as the order of quantifiers in (1.4) says. The
    three conditions take $2<p$, $p<n$, $0<\nu$ and $\nu<\Lambda$ as arguments (item 2). Reason: recorded as
    transcriptions of Section 1.2.
13. **Quasi continuity and quasi continuous representatives** (Section 1.3; Lemma 2.6 (i), (ii)).
    *Specialized.* Printed: every $w\in W^{1,p}(\Omega)$ has a representative $\tilde w$, defined quasi
    everywhere on $\overline\Omega$, unique up to polar sets, which agrees quasi everywhere with the quasi
    continuous representative of every extension $\hat w$, and is quasi continuous on $\overline\Omega$. Lean:
    [`PLaplace.IsQuasiRepOn`](PLaplace/Frozen/Definitions.lean#L393) is the predicate "$f$ is quasi continuous on $\mathcal M$, equals $w$ almost
    everywhere in $\Omega$, and agrees quasi everywhere on $\mathcal M$ with the quasi continuous
    representative of every extension $\hat w\in W^{1,p}(\mathbb R^n)$ of $w$". It is stated on the carrier
    $\mathcal M$ ($\Omega$ in the Dirichlet problem) rather than on $\overline\Omega$, and existence and
    uniqueness are theorems, not part of the predicate. No reason for the choice of $\mathcal M$ is recorded;
    (R2), (R4) and the identity of Definition 7 use the representative only on $\mathcal M$.
    [`PLaplace.IsQuasiContinuousRep`](PLaplace/Frozen/Definitions.lean#L384) (Lemma 2.6 (i)) is the predicate "$f$ is quasi continuous on
    $\mathbb R^n$ and equals $w$ almost everywhere"; existence, uniqueness up to polar sets and (2.15) are
    theorems. [`PLaplace.IsQuasiContinuousOn`](PLaplace/Frozen/Definitions.lean#L376) is defined on an arbitrary set, where the paper speaks of an
    open set or of $\overline\Omega$; the statements apply it only to $\mathbb R^n$ and to $\mathcal M$.
    [`PLaplace.QuasiEverywhereOn`](PLaplace/Frozen/Definitions.lean#L370) differs from the print only as in item 3.
14. **Capacitary decomposition** (Definition 1, (1.5); Lemma 2.8). *Reformulated.* Printed:
    $\lambda=\lambda_d+\lambda_c^+-\lambda_c^-$, and "the decomposition in (1.5) exists and is unique, see
    Lemma 2.8". Lean: the predicate [`PLaplace.IsCapacitaryDecomposition`](PLaplace/Frozen/Definitions.lean#L419) on the triple
    $(\lambda_d,\lambda_c^+,\lambda_c^-)$, with "carried by a polar Borel set" written as "vanishes off a
    measurable set whose image in $\mathbb R^n$ is polar", and the theorem
    [`PLaplace.existsUnique_capacitaryDecomposition`](PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean#L29), which states existence and uniqueness of the triple.
    Reason: the definition speaks of *the* decomposition, so its well-definedness is stated with it. The
    theorem keeps the standing assumptions, although the decomposition does not need them (item 2).
15. **Energy measures and their pairing** (Section 1.3). *Reformulated.* Printed: "A finite signed measure
    $\lambda$ on $\mathcal M$ is called an energy measure if … $\lvert\int\phi\,d\lambda\rvert\le
    c\lVert\phi\rVert_{W^{1,p}}$ … In this case $\lambda$ extends to an element of $V'$." Lean:
    [`PLaplace.IsEnergyMeasure`](PLaplace/Frozen/Definitions.lean#L435) states the bound for the Sobolev class of each smooth test (and the
    integrability of the test, item 6); the tests are given by [`PLaplace.Problem.IsSmoothTest`](PLaplace/Frozen/Definitions.lean#L409). The
    extension is the predicate [`PLaplace.IsEnergyPairing`](PLaplace/Frozen/Definitions.lean#L447): each smooth test $\phi$ has a class in $V$ whose
    value is $\phi$ almost everywhere in $\Omega$, $\phi$ is integrable for $\lambda$, and $L$ takes the value
    $\int\phi\,d\lambda$ on that class. Existence and uniqueness of $L$ are the theorem
    [`PLaplace.existsUnique_energyPairing`](PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean#L28). Reason: the extension is unique because the smooth tests are dense
    in $V$, which in the Neumann problem uses the Lipschitz boundary; the density is item 36.
16. **Energy solutions** ((1.6)). *Reformulated.* Printed: "Given an energy measure $\lambda$ and a functional
    $\mathcal L\in V'$, an energy solution is a function $U\in W^{1,p}(\Omega)$ such that (1.6) holds for all
    $\phi\in V$, with $\operatorname{Tr}U=g$ in the Dirichlet problem." Lean:
    [`PLaplace.SatisfiesEnergyEquation`](PLaplace/Frozen/Definitions.lean#L578) says that some $L\in V'$ is the pairing of $\lambda$ (item 15) and
    $\int a(x,DU)\cdot D\phi=L(\phi)+\mathcal L(\phi)$ for all $\phi\in V$, with integrable integrands. The
    hypothesis "$\lambda$ is an energy measure" is thus replaced by the existence of its pairing, which
    implies it. [`PLaplace.IsEnergyDirichletSolution`](PLaplace/Frozen/Definitions.lean#L597) adds $\operatorname{Tr}U=g$ (item 10);
    [`PLaplace.IsEnergyNeumannSolution`](PLaplace/Frozen/Definitions.lean#L610) adds nothing. The normalization $\int_\Omega U=0$ and the balance
    condition ([`PLaplace.IsNeumannBalanced`](PLaplace/Frozen/Definitions.lean#L698)) are imposed where the paper uses them. Reason: the pairing is
    unique (item 15), so the existential does not choose.
17. **Absolute renormalized solutions** (Definition 3). *Reformulated.* Lean:
    [`PLaplace.SatisfiesAbsoluteRenormalizedConditions`](PLaplace/Frozen/Definitions.lean#L493) ((R1), (R2), (R4), (R5)),
    [`PLaplace.HasTruncatedTraces`](PLaplace/Frozen/Definitions.lean#L478) ((R3)), and the solution notions
    [`PLaplace.IsAbsoluteRenormalizedDirichletSolution`](PLaplace/Frozen/Definitions.lean#L551) and [`PLaplace.IsAbsoluteRenormalizedNeumannSolution`](PLaplace/Frozen/Definitions.lean#L566).
    Differences:
    - "A measurable function $u:\Omega\to\mathbb R$" is a function that is almost everywhere measurable on
      $\Omega$ with respect to Lebesgue measure, that is, Lebesgue measurable on $\Omega$.
    - (R1): the gradient $Du$ is a field $G$ that is a weak gradient of $u$ in $W^{1,s}(\Omega)$ for every
      $1\le s<s_*$; "in particular, $DT_ku=\mathbf 1_{\lbrace\lvert u\rvert<k\rbrace}Du$" is a consequence
      and is not repeated.
    - (R2): "a function $\tilde u$, defined and finite quasi everywhere on $\mathcal M$" is a real function,
      and "$\widetilde{T_ku}=T_k(\tilde u)$ quasi everywhere" says that $T_k\circ\tilde u$ is the quasi
      continuous representative on $\mathcal M$ (item 13) of every Sobolev element whose value is $T_ku$.
    - (R3): "$\operatorname{Tr}T_ku=T_kg$" says: for every $k>0$ and every $G$ with $\operatorname{Tr}G=g$
      there is $w\in W^{1,p}_0(\Omega)$ whose value is $T_ku-T_kG$ almost everywhere (item 10). Independence of
      the choice of $G$ is a theorem.
    - (R4): "every $\eta\in W^{1,p}(\Omega)\cap L^\infty(\Omega)$ such that $f(u)\eta\in V$" is: every such
      $\eta$, every element of $V$ whose value is $f(u)\eta$, and every quasi continuous representative
      $\tilde\eta$ of $\eta$ on $\mathcal M$; the conclusion includes the integrability noted after the
      definition and the $\lambda_d$-integrability of $f(\tilde u)\tilde\eta$.
    - (R5): the weak convergence of the band measures is stated against every bounded continuous function on
      $\mathcal M$, with $N\to\infty$ through the reals and with integrability of the band integrand for
      every $N>0$.
    - "Normalized" is not part of the notion; the main theorems add $\int_\Omega u=0$ where needed.

    Reason: transcription of Definition 3 under the conventions above; the capacitary decomposition used is
    the unique one (item 14).
18. **Lifted solutions** (Definition 4). *Reformulated.* Lean: [`PLaplace.IsLiftedSolution`](PLaplace/Frozen/Definitions.lean#L674) says that there
    is $u_0\in W^{1,p}(\Omega)$ with $\operatorname{Tr}u_0=g$ solving (1.10) such that $u-u_0$ is a
    renormalized solution for the shifted field $a_0$ (item 23). The paper's "let $u_0\in W^{1,p}(\Omega)$ be
    the unique energy solution with trace $g$" becomes an existential; uniqueness is the theorem
    [`PLaplace.existsUnique_liftEnergySolution`](PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean#L34), which is Lemma 2.12 (i) with $F=\mathcal L$, so the existential
    names the unique $u_0$. In the predicate and in the theorem, (1.10) includes the integrability of
    $a(x,Du_0)\cdot D\phi$ on $\Omega$ for every $\phi\in W^{1,p}_0(\Omega)$ (item 6). The predicate takes the
    Carathéodory property and (1.2) of $a$ as arguments that do not enter its formula. Reason: the existential
    does not choose, by that theorem.
19. **Strict energy approximation and selection** (Definitions 2 and 5, (1.11)). *Reformulated.* Lean:
    [`PLaplace.IsStrictEnergyApproximationDirichlet`](PLaplace/Frozen/Definitions.lean#L707), [`PLaplace.IsStrictEnergyApproximationNeumann`](PLaplace/Frozen/Definitions.lean#L724),
    [`PLaplace.Selects`](PLaplace/Frozen/Definitions.lean#L743), with strict convergence [`PLaplace.IsStrictlyConvergent`](PLaplace/Frozen/Definitions.lean#L462). "$U_j\to u$ strongly in
    $W^{1,s}(\Omega)$" is: $u\in W^{1,s}(\Omega)$ with weak gradient $G$, and the $L^s$ norms of $U_j-u$ and of
    $DU_j-G$ tend to 0; "$a(\cdot,DU_j)\to a(\cdot,Du)$ strongly in $L^q$" includes that every
    $a(\cdot,DU_j)$ and $a(\cdot,G)$ lie in $L^q$. Reason: transcription of (1.11); $G$ is determined almost
    everywhere by $u$.
20. **Translates of the normalized solution** (Theorem 2). *Strengthened (reading of the text).* Printed: "In
    this case there exists exactly one normalized solution, and all solutions are its translates by
    constants." Lean: [`PLaplace.absoluteRenormalized_neumann_wellPosed`](PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean#L48) states both inclusions: a function is
    a solution if and only if it equals $u+c$ almost everywhere for a constant $c$. Reason: the paper proves
    the converse inclusion in Lemma 8.1 (iii) ("for every constant $\tilde c$ the function $u+\tilde c$ is an
    absolute renormalized solution"), and states it in the proof of Theorem 2 in Section 9.3 ("conversely,
    all translates of $u^*$ are solutions").
21. **The limit of approximations** (Theorem 3). *Reformulated.* Printed: "Then $U_j$ converges, in the sense
    of (1.11), to the unique renormalized solution $u$ of the homogeneous Dirichlet problem with datum $\mu$
    given by Theorem 1." Lean: [`PLaplace.selects_of_sola_dirichlet`](PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean#L52) concludes that $U$ selects an absolute
    renormalized solution $u$ for $(a,\mu,0)$ with trace 0, and that every such solution equals $u$ almost
    everywhere. The hypotheses: $a(x,0)=0$ for almost every $x\in\Omega$; the $\mu_j$ are densities $f_j$
    that are essentially bounded on $\Omega$; $\sup_j\lVert\mu_j\rVert_{L^1}<\infty$ is written as a bound by
    one constant $M\ge0$; $\int_\Omega\phi f_j\,dx\to\int_\Omega\phi\,d\mu$ for every smooth $\phi$ with compact
    support in $\Omega$; the $U_j$ are energy solutions with trace 0 and load 0 for the signed measures
    $f_j\,dx$. The last sentence of the theorem ("In particular, the solution obtained as limit of
    approximations is unique and coincides with the renormalized solution, whatever approximation is used")
    is not a separate clause; it follows from the conclusion, which names one class, almost everywhere, that
    does not depend on the approximating sequence. Reason: by Theorem 1 and the remark after Theorem 2, when
    $a(x,0)=0$ this solution is the renormalized solution of Definition 7; stating the limit as the absolute
    renormalized solution identifies one class independent of the approximating sequence. The identification
    itself is proved in the library: [`PLaplace.Paper.thm1.homogeneous_dmop`](PLaplace/Paper/Intro/Thm1/HomogeneousDmop.lean#L91) is the remark after Theorem 2
    (for $a(x,0)=0$, $g=0$ and $\mathcal L=0$ the lifted, absolute renormalized and DMOP renormalized
    solutions coincide), and [`PLaplace.Paper.thm3.sola_identification`](PLaplace/Paper/Intro/Thm3/SolaIdentification.lean#L58) uses it to show that every SOLA
    equals this solution almost everywhere.
22. **Arbitrary approximations** (Theorems 4 and 5). *Reformulated.* Lean:
    [`PLaplace.selects_of_vague_dirichlet`](PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean#L42) and [`PLaplace.selects_of_weak_neumann`](PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean#L42). Differences:
    - "$\lambda_j\to\mu$ vaguely on $\Omega$" and "$\lambda_j\to\lambda$ weakly on $\overline\Omega$" are
      written out as the paper defines them after Theorem 5: $\int\phi\,d\lambda_j\to\int\phi\,d\mu$ for every
      continuous $\phi$ with compact support in $\Omega$, respectively for every continuous $\phi$ on
      $\overline\Omega$.
    - $\sup_j\lvert\lambda_j\rvert(\mathcal M)<\infty$ is a bound by one constant $M\ge0$.
    - "The unique absolute renormalized solution for $(a,\mu,\mathcal L)$ with trace $g$ given by Theorem 1"
      and "the normalized absolute renormalized solution for $(a,\lambda,\mathcal L)$ given by Theorem 2" are
      stated without reference to those theorems: the conclusion asserts that there is such a solution $u$
      (in the Neumann problem with $\int_\Omega u=0$), that every other such solution equals $u$ almost
      everywhere in $\Omega$, and that $U$ selects $u$. In Theorem 5 the balance condition
      $\lambda(\overline\Omega)+\mathcal L(1)=0$ is a conclusion, as printed.

    Reason: the limit is identified in the statement itself, as in Theorem 3 (item 21).
23. **Renormalized solutions** (Definition 7, recalled from the literature in Section 2.7; (2.26)). *Reformulated.* Lean: [`PLaplace.IsDMOPRenormalizedSolution`](PLaplace/Frozen/Definitions.lean#L622). Differences:
    - The structure conditions (2.26), which the definition assumes, are a conjunct of the predicate, so the
      predicate is false for a field outside that setting. The nonnegativity of $\kappa_0\in L^{p'}(\Omega)$
      is required almost everywhere in $\Omega$.
    - "A measurable function $v$" is a function that is almost everywhere measurable on $\Omega$, as in item 17.
    - "$Dv$ is the measurable vector field defined by $DT_kv=\mathbf 1_{\lbrace\lvert v\rvert<k\rbrace}Dv$ for
      all $k>0$" is a field $G$ for which this holds; that such a field exists is item 41. No separate
      measurability of $G$ is required: since $v$ is real valued, $G$ is the limit of the fields
      $\mathbf 1_{\lbrace\lvert v\rvert<k\rbrace}G$, which equal the gradients $DT_kv$ almost everywhere, and so it is
      almost everywhere measurable.
    - The functions $w^{\pm\infty}\in W^{1,r}(\Omega)\cap L^\infty(\Omega)$, $r>n$, enter through
      representatives that are continuous on $\Omega$ (the paper notes their continuity on $\overline\Omega$
      after the definition); since $\mu_c^\pm$ live on $\Omega$, only these values are integrated.
    - The identity of the definition is required for every admissible $(k,r,w^{+\infty},w^{-\infty})$ and
      every quasi continuous representative $\tilde w$ on $\Omega$, with integrability of each of the four
      integrands (item 6).

    Reason: the first point keeps the predicate inside the setting of the definition; the others are
    transcriptions under the conventions above.

**Definitions and theorems without a difference beyond the conventions.** [`PLaplace.dot`](PLaplace/Frozen/Definitions.lean#L53), [`PLaplace.len`](PLaplace/Frozen/Definitions.lean#L58),
[`PLaplace.Problem`](PLaplace/Frozen/Definitions.lean#L72), [`PLaplace.Problem.carrier`](PLaplace/Frozen/Definitions.lean#L78), [`PLaplace.trunc`](PLaplace/Frozen/Definitions.lean#L84), [`PLaplace.capacity`](PLaplace/Frozen/Definitions.lean#L357), [`PLaplace.IsPolar`](PLaplace/Frozen/Definitions.lean#L365),
[`PLaplace.QuasiEverywhereOn`](PLaplace/Frozen/Definitions.lean#L370), [`PLaplace.IsStrictlyConvergent`](PLaplace/Frozen/Definitions.lean#L462), [`PLaplace.Problem.IsSmoothTest`](PLaplace/Frozen/Definitions.lean#L409),
[`PLaplace.factOneLeOfReal`](PLaplace/Frozen/Definitions.lean#L156), [`PLaplace.HasWeakGradient`](PLaplace/Frozen/Definitions.lean#L135), [`PLaplace.MemSobolev`](PLaplace/Frozen/Definitions.lean#L148), [`PLaplace.oneSobolev`](PLaplace/Frozen/Definitions.lean#L289),
[`PLaplace.Problem.testSubmodule`](PLaplace/Frozen/Definitions.lean#L278), [`PLaplace.SobolevSpace`](PLaplace/Frozen/Definitions.lean#L236), [`PLaplace.sobolevSubmodule`](PLaplace/Frozen/Definitions.lean#L162),
[`PLaplace.SobolevSpace.grad`](PLaplace/Frozen/Definitions.lean#L253), [`PLaplace.SobolevSpace.value`](PLaplace/Frozen/Definitions.lean#L241), [`PLaplace.zeroTraceSubspace`](PLaplace/Frozen/Definitions.lean#L268),
[`PLaplace.zeroTraceSubspace_isClosed`](PLaplace/Frozen/Definitions.lean#L342), [`PLaplace.IsNeumannBalanced`](PLaplace/Frozen/Definitions.lean#L698), and
[`PLaplace.absoluteRenormalized_dirichlet_wellPosed`](PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean#L46) (Theorem 1: its four parts are the four sentences of the
theorem, the approximating densities being smooth with compact support in $\Omega$).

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
