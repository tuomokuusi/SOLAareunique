# The main theorems in Lean

The statements below are copied from [PLaplace/Frozen](../PLaplace/Frozen), where each theorem is in its
own file: the five theorems of the paper in [Theorem/](../PLaplace/Frozen/Theorem), and the three statements on
which the definitions rest in [WellDefined/](../PLaplace/Frozen/WellDefined). The 46 definitions they use are in
one module, [PLaplace/Frozen/Definitions.lean](../PLaplace/Frozen/Definitions.lean), whose text is the same as the definitions part of the comparator challenge
[Comparator/SOLA/Challenge.lean](../Comparator/SOLA/Challenge.lean). Numbers refer to the paper,
[arXiv:2612.27173](https://arxiv.org/abs/2612.27173). The differences from the printed statements are listed in
[deviations.md](deviations.md).

- [The setting](#the-setting)
- [Data and solutions](#data-and-solutions)
- [The three supporting statements](#the-three-supporting-statements)
- [Theorem 1](#theorem-1-the-signed-dirichlet-problem)
- [Theorem 2](#theorem-2-the-signed-neumann-problem)
- [Theorem 3](#theorem-3-solutions-obtained-as-limits-of-approximations)
- [Theorem 4](#theorem-4-arbitrary-approximations-traces-and-loads)
- [Theorem 5](#theorem-5-arbitrary-approximations-the-neumann-problem)

## The setting

Points and gradients are coordinate vectors `Fin n → ℝ`. Lean gives this type the supremum norm, so the
Euclidean product and length are written out as [`dot`](../PLaplace/Frozen/Definitions.lean#L53) and [`len`](../PLaplace/Frozen/Definitions.lean#L58).

| Paper | Lean | In words |
|---|---|---|
| bounded domain with Lipschitz boundary, Section 1.2 | `Ω : TopologicalSpace.Opens (Fin n → ℝ)` with `hΩb`, `hΩc`, `hΩL` | `Ω` is open, bounded, connected, and [`IsLipschitzDomain`](../PLaplace/Frozen/Definitions.lean#L63): near each boundary point it is the region above the graph of a Lipschitz function |
| $2<p<n$ | `hp : 2 < p`, `hpn : p < n` | `[Fact (1 ≤ p)]` is also assumed, because Lean's $L^p$ spaces need it; it follows from `2 < p` |
| Carathéodory field | [`IsCaratheodory`](../PLaplace/Frozen/Definitions.lean#L90) | measurable in $x$ for each $z$, continuous in $z$ for almost every $x$ |
| (1.2) | [`SatisfiesGrowth`](../PLaplace/Frozen/Definitions.lean#L98) | $\lvert a(x,z)\rvert\le\Lambda(1+\lvert z\rvert^{p-1})$ and strong monotonicity with constant $\nu$ |
| (1.3) | [`SatisfiesHomogeneity`](../PLaplace/Frozen/Definitions.lean#L109) | the principal field $A$ is strongly monotone, $(p-1)$-homogeneous, and $\lvert A(x,z_1)-A(x,z_2)\rvert\le\Lambda(\lvert z_1\rvert+\lvert z_2\rvert)^{p-2}\lvert z_1-z_2\rvert$ |
| (1.4) | [`SatisfiesRate`](../PLaplace/Frozen/Definitions.lean#L121) | $\lvert a-A\rvert\le\Lambda+\lvert z\rvert^{p-1}\omega(\lvert z\rvert)$ for $\lvert z\rvert\ge1$, with $\omega$ bounded, nonincreasing and $\int_1^\infty\omega^{p'}\,dr/r<\infty$ |
| $W^{1,p}(\Omega)$ | [`SobolevSpace`](../PLaplace/Frozen/Definitions.lean#L236) | pairs $(u,Du)$ in $L^p(\Omega)\times L^p(\Omega;\mathbb R^n)$ with $Du$ the weak gradient of $u$ ([`HasWeakGradient`](../PLaplace/Frozen/Definitions.lean#L135)) |
| $W^{1,p}_0(\Omega)$ | [`zeroTraceSubspace`](../PLaplace/Frozen/Definitions.lean#L268) | the closure of the smooth functions with compact support in $\Omega$ |
| the trace space $W^{1-1/p,p}(\partial\Omega)$ | [`TraceSpace`](../PLaplace/Frozen/Definitions.lean#L349) | the quotient $W^{1,p}(\Omega)/W^{1,p}_0(\Omega)$ with its quotient norm; `Tr G = g` is written `Submodule.Quotient.mk G = g` |
| $\mathcal M$ and $V$, Section 1.3 | [`Problem`](../PLaplace/Frozen/Definitions.lean#L72), [`Problem.carrier`](../PLaplace/Frozen/Definitions.lean#L78), [`Problem.testSubmodule`](../PLaplace/Frozen/Definitions.lean#L278) | the measure lives on $\Omega$ (Dirichlet) or $\overline\Omega$ (Neumann); the test space is $W^{1,p}_0(\Omega)$ or $W^{1,p}(\Omega)$ |
| capacity, polar sets, quasi continuity | [`capacity`](../PLaplace/Frozen/Definitions.lean#L357), [`IsPolar`](../PLaplace/Frozen/Definitions.lean#L365), [`IsQuasiRepOn`](../PLaplace/Frozen/Definitions.lean#L393) | the Sobolev $p$-capacity, its null sets, and the quasi continuous representative of a Sobolev function on $\mathcal M$ |

A finite signed measure on $\mathcal M$ is a `SignedMeasure` on the subtype `↥(P.carrier Ω)`. A load is a
continuous linear functional `ℒ` on the test space.

## Data and solutions

| Paper | Lean | In words |
|---|---|---|
| (1.5), Definition 1 | [`IsCapacitaryDecomposition`](../PLaplace/Frozen/Definitions.lean#L419) | $\mu=\mu_d+\mu_c^+-\mu_c^-$, with $\mu_d$ charging no polar set and $\mu_c^\pm$ mutually singular finite measures carried by polar sets |
| Definition 2 | [`IsStrictlyConvergent`](../PLaplace/Frozen/Definitions.lean#L462) | convergence against $C_c(\Omega)$ (Dirichlet) or $C(\overline\Omega)$ (Neumann), and convergence of the total variations |
| energy measure, Section 1.3 | [`IsEnergyMeasure`](../PLaplace/Frozen/Definitions.lean#L435), [`IsEnergyPairing`](../PLaplace/Frozen/Definitions.lean#L447) | $\lvert\int\varphi\,d\mu\rvert\le c\lVert\varphi\rVert_{W^{1,p}}$ on smooth tests ([`Problem.IsSmoothTest`](../PLaplace/Frozen/Definitions.lean#L409)); the pairing $\langle\mu,\cdot\rangle$ is the continuous extension to the test space |
| (1.6) | [`SatisfiesEnergyEquation`](../PLaplace/Frozen/Definitions.lean#L578), [`IsEnergyDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L597), [`IsEnergyNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L610) | $\int_\Omega a(x,DU)\cdot D\varphi\,dx=\langle\mu,\varphi\rangle+\mathcal L(\varphi)$ for all $\varphi$ in the test space, with trace $g$ in the Dirichlet problem |
| balance condition | [`IsNeumannBalanced`](../PLaplace/Frozen/Definitions.lean#L698) | $\mu(\overline\Omega)+\mathcal L(1)=0$, with $1$ the constant function [`oneSobolev`](../PLaplace/Frozen/Definitions.lean#L289) |
| Definition 3, (R1), (R2), (R4), (R5) | [`SatisfiesAbsoluteRenormalizedConditions`](../PLaplace/Frozen/Definitions.lean#L493) | the conditions common to both problems: Sobolev regularity below $s_*=n(p-1)/(n-1)$, quasi continuous truncations, the compact-value identity (1.7) and the band limits (1.8) |
| Definition 3, (R3) | [`HasTruncatedTraces`](../PLaplace/Frozen/Definitions.lean#L478) | $\operatorname{Tr}T_ku=T_kg$ for every $k>0$, with [`trunc`](../PLaplace/Frozen/Definitions.lean#L84) the truncation |
| absolute renormalized solution | [`IsAbsoluteRenormalizedDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L551), [`IsAbsoluteRenormalizedNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L566) | (R1)–(R5) in the Dirichlet problem, (R1), (R2), (R4), (R5) in the Neumann problem |
| Definition 7 | [`IsDMOPRenormalizedSolution`](../PLaplace/Frozen/Definitions.lean#L622) | the renormalized solution of the homogeneous Dirichlet problem that the paper recalls in Section 2.7 |
| Definition 4 | [`IsLiftedSolution`](../PLaplace/Frozen/Definitions.lean#L674) | $u=u_0+v$, with $u_0$ the energy lift (1.10) and $v$ a solution in the sense of Definition 7 for the shifted field $a_0(x,z)=a(x,Du_0+z)-a(x,Du_0)$ |
| Definition 5 | [`IsStrictEnergyApproximationDirichlet`](../PLaplace/Frozen/Definitions.lean#L707), [`IsStrictEnergyApproximationNeumann`](../PLaplace/Frozen/Definitions.lean#L724) | energy measures converging strictly, loads converging in norm, traces converging (Dirichlet), balanced data and zero-mean solutions (Neumann), with their energy solutions |
| (1.11) | [`Selects`](../PLaplace/Frozen/Definitions.lean#L743) | $U_j\to u$ in $W^{1,s}(\Omega)$ for every $1\le s<s_*$, and $a(\cdot,DU_j)\to a(\cdot,Du)$ in $L^q$ for every $1\le q<n/(n-1)$ |

Each solution notion is a predicate on a function `u : (Fin n → ℝ) → ℝ`; uniqueness means uniqueness almost
everywhere in $\Omega$.

## The three supporting statements

Definition 1 speaks of *the* capacitary decomposition, Section 1.3 of *the* pairing of an energy measure,
and Definition 4 of *the* energy lift. The three theorems below state that each of these objects exists and
is unique, under the standing assumptions of the paper.

### The capacitary decomposition (Definition 1 and Lemma 2.8)

[PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean](../PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean#L29)

```lean
theorem existsUnique_capacitaryDecomposition {n : ℕ} (P : Problem)
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (μ : SignedMeasure ↥(P.carrier Ω)) :
    ∃! d : SignedMeasure ↥(P.carrier Ω) × FiniteMeasure ↥(P.carrier Ω) ×
        FiniteMeasure ↥(P.carrier Ω),
      IsCapacitaryDecomposition p P Ω hΩb μ d.1 d.2.1 d.2.2
```

In words: for the Dirichlet problem (`P = .dirichlet`, measures on $\Omega$) and the Neumann problem
(`P = .neumann`, measures on $\overline\Omega$), every finite signed measure `μ` has exactly one triple
$(\mu_d,\mu_c^+,\mu_c^-)$ as in (1.5).

### The pairing of an energy measure (Section 1.3)

[PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean](../PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean#L28)

```lean
theorem existsUnique_energyPairing {n : ℕ} (P : Problem) (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (μ : SignedMeasure ↥(P.carrier Ω)) (hμ : IsEnergyMeasure P Ω hΩb p μ) :
    ∃! L : ↥(P.testSubmodule Ω p) →L[ℝ] ℝ, IsEnergyPairing P Ω hΩb hΩL p μ L
```

In words: an energy measure `μ` extends in exactly one way to a continuous linear functional `L` on the test
space, which agrees with $\varphi\mapsto\int\varphi\,d\mu$ on the smooth tests. This is the pairing
$\langle\mu,\cdot\rangle$ of the energy equation (1.6).

### The energy lift (Definition 4, (1.10))

[PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean](../PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean#L34)

```lean
theorem existsUnique_liftEnergySolution {n : ℕ} (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ)) (ha : IsCaratheodory Ω a)
    (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (g : TraceSpace Ω hΩb hΩL p) (ℒ : ↥(Problem.dirichlet.testSubmodule Ω p) →L[ℝ] ℝ) :
    ∃! u₀ : SobolevSpace Ω p, Submodule.Quotient.mk u₀ = g ∧
      ∀ φ : ↥(Problem.dirichlet.testSubmodule Ω p),
        Integrable (fun x => dot (a x (WithLp.ofLp (u₀.grad x)))
            (WithLp.ofLp ((φ : SobolevSpace Ω p).grad x)))
          (volume.restrict (Ω : Set (Fin n → ℝ))) ∧
        ∫ x in (Ω : Set (Fin n → ℝ)),
            dot (a x (WithLp.ofLp (u₀.grad x))) (WithLp.ofLp ((φ : SobolevSpace Ω p).grad x)) =
          ℒ φ
```

In words: for a Carathéodory field `a` satisfying (1.2), a trace `g` and a load $\mathcal L\in W^{-1,p'}(\Omega)$
there is exactly one $u_0\in W^{1,p}(\Omega)$ with trace `g` such that
$\int_\Omega a(x,Du_0)\cdot D\varphi\,dx=\mathcal L(\varphi)$ for every $\varphi\in W^{1,p}_0(\Omega)$, the
integrand being integrable.

## Theorem 1: the signed Dirichlet problem

[PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean#L46)

```lean
theorem absoluteRenormalized_dirichlet_wellPosed {n : ℕ}
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a A : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ))
    (ha : IsCaratheodory Ω a) (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (hA : IsCaratheodory Ω A) (hhom : SatisfiesHomogeneity Ω p hp hpn ν Λ hν hνΛ A)
    (hrate : SatisfiesRate Ω p hp hpn ν Λ hν hνΛ a A)
    (μ : SignedMeasure ↥(Problem.dirichlet.carrier Ω)) (g : TraceSpace Ω hΩb hΩL p)
    (ℒ : ↥(Problem.dirichlet.testSubmodule Ω p) →L[ℝ] ℝ) :
    ∃ u : (Fin n → ℝ) → ℝ,
      IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ ℒ g u ∧
      (∀ v : (Fin n → ℝ) → ℝ,
        IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ ℒ g v →
        v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] u) ∧
      (∀ v : (Fin n → ℝ) → ℝ,
        IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ ℒ g v ↔
        IsLiftedSolution Ω hΩb hΩL p hp hpn ν Λ hν hνΛ a ha hgrowth g ℒ μ v) ∧
      (∀ (μs : ℕ → SignedMeasure ↥(Problem.dirichlet.carrier Ω))
        (ℒs : ℕ → ↥(Problem.dirichlet.testSubmodule Ω p) →L[ℝ] ℝ)
        (gs : ℕ → TraceSpace Ω hΩb hΩL p) (U : ℕ → SobolevSpace Ω p),
        IsStrictEnergyApproximationDirichlet Ω hΩb hΩL p a μ ℒ g μs ℒs gs U →
        Selects Ω hΩb p hp hpn a U u) ∧
      ∃ (f : ℕ → (Fin n → ℝ) → ℝ) (U : ℕ → SobolevSpace Ω p),
        (∀ j, ContDiff ℝ ∞ (f j) ∧ HasCompactSupport (f j) ∧
          tsupport (f j) ⊆ (Ω : Set (Fin n → ℝ))) ∧
        IsStrictEnergyApproximationDirichlet Ω hΩb hΩL p a μ ℒ g
          (fun j => (volume.comap
            (Subtype.val : ↥(Problem.dirichlet.carrier Ω) → (Fin n → ℝ))).withDensityᵥ
              (fun x => f j x))
          (fun _ => ℒ) (fun _ => g) U
```

In words, for every finite signed measure `μ` on $\Omega$, every trace `g` and every load
$\mathcal L\in W^{-1,p'}(\Omega)$, there is a function `u` such that:

- `u` is an absolute renormalized solution for $(a,\mu,\mathcal L)$ with trace `g`, and every other one equals
  `u` almost everywhere in $\Omega$;
- a function is an absolute renormalized solution for these data if and only if it is a lifted solution;
- every strict energy approximation of the data selects `u`;
- such approximations exist: smooth densities `f j` with compact support in $\Omega$, whose measures
  $f_j\,dx$ converge strictly to `μ`, with `ℒ` and `g` fixed, together with their energy solutions `U j`.

## Theorem 2: the signed Neumann problem

[PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean#L48)

```lean
theorem absoluteRenormalized_neumann_wellPosed {n : ℕ}
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a A : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ))
    (ha : IsCaratheodory Ω a) (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (hA : IsCaratheodory Ω A) (hhom : SatisfiesHomogeneity Ω p hp hpn ν Λ hν hνΛ A)
    (hrate : SatisfiesRate Ω p hp hpn ν Λ hν hνΛ a A)
    (μ : SignedMeasure ↥(Problem.neumann.carrier Ω))
    (ℒ : ↥(Problem.neumann.testSubmodule Ω p) →L[ℝ] ℝ) :
    ((∃ u : (Fin n → ℝ) → ℝ,
        IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ u) ↔
        IsNeumannBalanced Ω hΩb p μ ℒ) ∧
      (IsNeumannBalanced Ω hΩb p μ ℒ →
        ∃ u : (Fin n → ℝ) → ℝ,
          (IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ u ∧
            ∫ x in (Ω : Set (Fin n → ℝ)), u x = 0) ∧
          (∀ v : (Fin n → ℝ) → ℝ,
            IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ v ∧
              ∫ x in (Ω : Set (Fin n → ℝ)), v x = 0 →
            v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] u) ∧
          (∀ v : (Fin n → ℝ) → ℝ,
            IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ v ↔
            ∃ c : ℝ, v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] fun x => u x + c) ∧
          (∀ (μs : ℕ → SignedMeasure ↥(Problem.neumann.carrier Ω))
            (ℒs : ℕ → ↥(Problem.neumann.testSubmodule Ω p) →L[ℝ] ℝ)
            (U : ℕ → SobolevSpace Ω p),
            IsStrictEnergyApproximationNeumann Ω hΩb hΩL p a μ ℒ μs ℒs U →
            Selects Ω hΩb p hp hpn a U u) ∧
          ∃ (f : ℕ → (Fin n → ℝ) → ℝ) (U : ℕ → SobolevSpace Ω p),
            (∀ j, ContDiff ℝ ∞ (f j) ∧ HasCompactSupport (f j) ∧
              tsupport (f j) ⊆ (Ω : Set (Fin n → ℝ))) ∧
            IsStrictEnergyApproximationNeumann Ω hΩb hΩL p a μ ℒ
              (fun j => (volume.comap
                (Subtype.val : ↥(Problem.neumann.carrier Ω) → (Fin n → ℝ))).withDensityᵥ
                  (fun x => f j x))
              (fun _ => ℒ) U)
```

In words, for a finite signed measure `μ` on $\overline\Omega$ and a load `ℒ` on $W^{1,p}(\Omega)$:

- an absolute renormalized solution exists if and only if $\mu(\overline\Omega)+\mathcal L(1)=0$;
- in that case there is a normalized solution `u` ($\int_\Omega u\,dx=0$), every other normalized solution
  equals it almost everywhere, and the solutions are exactly the functions equal to $u+c$ almost everywhere,
  for a constant $c$;
- every strict energy approximation selects `u`, and such approximations exist, with smooth densities
  compactly supported in $\Omega$ and `ℒ` fixed.

## Theorem 3: solutions obtained as limits of approximations

[PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean](../PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean#L52)

```lean
theorem selects_of_sola_dirichlet {n : ℕ}
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a A : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ))
    (ha : IsCaratheodory Ω a) (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (hA : IsCaratheodory Ω A) (hhom : SatisfiesHomogeneity Ω p hp hpn ν Λ hν hνΛ A)
    (hrate : SatisfiesRate Ω p hp hpn ν Λ hν hνΛ a A)
    (ha0 : ∀ᵐ x ∂(volume.restrict (Ω : Set (Fin n → ℝ))), a x 0 = 0)
    (μ : SignedMeasure ↥(Problem.dirichlet.carrier Ω))
    (f : ℕ → (Fin n → ℝ) → ℝ)
    (hf : ∀ j, MemLp (f j) ⊤ (volume.restrict (Ω : Set (Fin n → ℝ))))
    (hfbd : ∃ M : NNReal, ∀ j,
      eLpNorm (f j) 1 (volume.restrict (Ω : Set (Fin n → ℝ))) ≤ (M : ENNReal))
    (hfconv : ∀ φ : (Fin n → ℝ) → ℝ, ContDiff ℝ ∞ φ → HasCompactSupport φ →
      tsupport φ ⊆ (Ω : Set (Fin n → ℝ)) →
      Tendsto (fun j => ∫ x in (Ω : Set (Fin n → ℝ)), φ x * f j x) atTop
        (𝓝 (∫ᵛ x, φ (x : Fin n → ℝ) ∂<•μ)))
    (U : ℕ → SobolevSpace Ω p)
    (hU : ∀ j, IsEnergyDirichletSolution Ω hΩb hΩL p a
      ((volume.comap (Subtype.val :
        ↥(Problem.dirichlet.carrier Ω) → (Fin n → ℝ))).withDensityᵥ
          (fun x => f j (x : Fin n → ℝ))) 0 0 (U j)) :
    ∃ u : (Fin n → ℝ) → ℝ,
      IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ 0 0 u ∧
      (∀ v : (Fin n → ℝ) → ℝ,
        IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ 0 0 v →
        v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] u) ∧
      Selects Ω hΩb p hp hpn a U u
```

In words: let `a` also satisfy $a(x,0)=0$ for almost every $x\in\Omega$. Let `f j` be essentially bounded
functions on $\Omega$ whose $L^1$ norms are bounded by one constant `M`, such that
$\int_\Omega\varphi f_j\,dx\to\int\varphi\,d\mu$ for every smooth $\varphi$ with compact support in
$\Omega$, and let `U j` be the energy solutions with datum $f_j\,dx$, zero load and zero trace. Then there is
an absolute renormalized solution `u` for $(a,\mu,0)$ with zero trace, every other one equals `u` almost
everywhere, and `U` selects `u`.

The limit is identified in the statement itself, and does not depend on the approximating sequence: this is
the uniqueness of SOLA. By Theorem 1 and the remark after Theorem 2 in the paper, when $a(x,0)=0$ this `u` is
the renormalized solution of Definition 7. The library proves this identification, in
[`PLaplace.Paper.thm1.homogeneous_dmop`](../PLaplace/Paper/Intro/Thm1/HomogeneousDmop.lean#L91) and
[`PLaplace.Paper.thm3.sola_identification`](../PLaplace/Paper/Intro/Thm3/SolaIdentification.lean#L58).

## Theorem 4: arbitrary approximations, traces and loads

[PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean](../PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean#L42)

```lean
theorem selects_of_vague_dirichlet {n : ℕ}
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a A : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ))
    (ha : IsCaratheodory Ω a) (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (hA : IsCaratheodory Ω A) (hhom : SatisfiesHomogeneity Ω p hp hpn ν Λ hν hνΛ A)
    (hrate : SatisfiesRate Ω p hp hpn ν Λ hν hνΛ a A)
    (μ : SignedMeasure ↥(Problem.dirichlet.carrier Ω))
    (ℒ : ↥(Problem.dirichlet.testSubmodule Ω p) →L[ℝ] ℝ) (g : TraceSpace Ω hΩb hΩL p)
    (μs : ℕ → SignedMeasure ↥(Problem.dirichlet.carrier Ω))
    (hμs : ∀ j, IsEnergyMeasure Problem.dirichlet Ω hΩb p (μs j))
    (ℒs : ℕ → ↥(Problem.dirichlet.testSubmodule Ω p) →L[ℝ] ℝ)
    (gs : ℕ → TraceSpace Ω hΩb hΩL p)
    (hμbd : ∃ M : NNReal, ∀ j, (μs j).totalVariation Set.univ ≤ (M : ENNReal))
    (hμconv : ∀ φ : C_c(↥(Problem.dirichlet.carrier Ω), ℝ),
      Tendsto (fun j => ∫ᵛ x, φ x ∂<•(μs j)) atTop (𝓝 (∫ᵛ x, φ x ∂<•μ)))
    (hℒ : Tendsto ℒs atTop (𝓝 ℒ)) (hg : Tendsto gs atTop (𝓝 g))
    (U : ℕ → SobolevSpace Ω p)
    (hU : ∀ j, IsEnergyDirichletSolution Ω hΩb hΩL p a (μs j) (ℒs j) (gs j) (U j)) :
    ∃ u : (Fin n → ℝ) → ℝ,
      IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ ℒ g u ∧
      (∀ v : (Fin n → ℝ) → ℝ,
        IsAbsoluteRenormalizedDirichletSolution Ω hΩb hΩL p hp hpn a μ ℒ g v →
        v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] u) ∧
      Selects Ω hΩb p hp hpn a U u
```

In words: let `μs j` be energy measures on $\Omega$ with total variations bounded by one constant `M`,
converging to `μ` against every continuous function with compact support in $\Omega$; let `ℒs j → ℒ` in
$W^{-1,p'}(\Omega)$ and `gs j → g` in the trace space; and let `U j` be the energy solutions for
$(a,\mu_j,\mathcal L_j)$ with trace $g_j$. Then there is an absolute renormalized solution `u` for
$(a,\mu,\mathcal L)$ with trace `g`, every other one equals `u` almost everywhere, and `U` selects `u`.
Positive and negative parts of the `μs j` may cancel in the limit, and mass may escape to the boundary.

## Theorem 5: arbitrary approximations, the Neumann problem

[PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean](../PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean#L42)

```lean
theorem selects_of_weak_neumann {n : ℕ}
    (Ω : TopologicalSpace.Opens (Fin n → ℝ))
    (hΩb : Bornology.IsBounded (Ω : Set (Fin n → ℝ)))
    (hΩc : IsConnected (Ω : Set (Fin n → ℝ)))
    (hΩL : IsLipschitzDomain (Ω : Set (Fin n → ℝ)))
    (p : ℝ) [Fact (1 ≤ p)] (hp : 2 < p) (hpn : p < n)
    (ν Λ : ℝ) (hν : 0 < ν) (hνΛ : ν < Λ)
    (a A : (Fin n → ℝ) → (Fin n → ℝ) → (Fin n → ℝ))
    (ha : IsCaratheodory Ω a) (hgrowth : SatisfiesGrowth Ω p hp hpn ν Λ hν hνΛ a)
    (hA : IsCaratheodory Ω A) (hhom : SatisfiesHomogeneity Ω p hp hpn ν Λ hν hνΛ A)
    (hrate : SatisfiesRate Ω p hp hpn ν Λ hν hνΛ a A)
    (μ : SignedMeasure ↥(Problem.neumann.carrier Ω))
    (ℒ : ↥(Problem.neumann.testSubmodule Ω p) →L[ℝ] ℝ)
    (μs : ℕ → SignedMeasure ↥(Problem.neumann.carrier Ω))
    (hμs : ∀ j, IsEnergyMeasure Problem.neumann Ω hΩb p (μs j))
    (ℒs : ℕ → ↥(Problem.neumann.testSubmodule Ω p) →L[ℝ] ℝ)
    (hμbd : ∃ M : NNReal, ∀ j, (μs j).totalVariation Set.univ ≤ (M : ENNReal))
    (hμconv : ∀ φ : C(↥(Problem.neumann.carrier Ω), ℝ),
      Tendsto (fun j => ∫ᵛ x, φ x ∂<•(μs j)) atTop (𝓝 (∫ᵛ x, φ x ∂<•μ)))
    (hℒ : Tendsto ℒs atTop (𝓝 ℒ))
    (hbal : ∀ j, IsNeumannBalanced Ω hΩb p (μs j) (ℒs j))
    (U : ℕ → SobolevSpace Ω p)
    (hU : ∀ j, IsEnergyNeumannSolution Ω hΩb hΩL p a (μs j) (ℒs j) (U j))
    (hUmean : ∀ j, ∫ x in (Ω : Set (Fin n → ℝ)), (U j).value x = 0) :
    IsNeumannBalanced Ω hΩb p μ ℒ ∧
      ∃ u : (Fin n → ℝ) → ℝ,
        (IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ u ∧
          ∫ x in (Ω : Set (Fin n → ℝ)), u x = 0) ∧
        (∀ v : (Fin n → ℝ) → ℝ,
          IsAbsoluteRenormalizedNeumannSolution Ω hΩb hΩL p hp hpn a μ ℒ v ∧
            ∫ x in (Ω : Set (Fin n → ℝ)), v x = 0 →
          v =ᵐ[volume.restrict (Ω : Set (Fin n → ℝ))] u) ∧
        Selects Ω hΩb p hp hpn a U u
```

In words: let `μs j` be energy measures on $\overline\Omega$ with bounded total variations, converging to
`μ` against every continuous function on $\overline\Omega$; let `ℒs j → ℒ` in norm, with balanced data
$\mu_j(\overline\Omega)+\mathcal L_j(1)=0$; and let `U j` be the energy solutions with zero mean. Then the
limit data are balanced, there is a normalized absolute renormalized solution `u` for $(a,\mu,\mathcal L)$,
every other normalized one equals `u` almost everywhere, and `U` selects `u`.
