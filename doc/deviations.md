# Differences between the formal statements and the paper

The paper is [arXiv:2612.27173](https://arxiv.org/abs/2612.27173); numbers of theorems, sections and displays
refer to it. The formalization was carried out on the authors' LaTeX source shortly before the paper was
posted. The statements of that source (its theorems, propositions, lemmas, corollaries and definitions) are
those of the posted version, word for word up to typesetting; the posted version expands parts of the
surrounding text. Comments in the Lean files cite the paper by the labels of the LaTeX source, listed in
[correspondence.md](correspondence.md); two lemmas have been relabeled since: Lemma 5.8 is `lem:bdry-E` in the
Lean comments, and Lemma 7.1 is `lem:poincare`.

This page lists every place where a Lean statement or proof departs from the paper, and why.

- An *erratum* would be a printed assertion that is false. **None was found.** Every point found in the
  text is a true step whose argument the Lean proof supplies (items 36–53), a phrase that admits more than
  one reading (items 24–30), an intermediate statement whose hypotheses can be weakened (items 31–35), or a
  correct argument which the Lean proof replaces by another one (items 54–61).
- A *deviation* is a deliberate difference between the Lean development and the paper that is not a defect
  of the paper: a convention (for example Lean's total functions), a reformulated, specialized or
  strengthened statement, the reading of an undetermined phrase, a supplied argument, or a different proof
  route. There are **61**: 10 conventions, 11 reformulated or specialized statements, 8 readings of
  undetermined text, 6 strengthened or generalized statements, 18 supplied arguments and 8 different proof
  routes. Editorial matters that affect no statement and no argument are not listed.

None of the deviations changes the mathematical content of a main theorem. Each of the eight main theorems
uses only Lean's three standard axioms `propext`, `Classical.choice` and `Quot.sound`.

Lean names are in the namespace shown; the definitions of the statements are in
[PLaplace/Frozen/Definitions.lean](../PLaplace/Frozen/Definitions.lean).

## Conventions used in every statement

These conventions are part of the statements of the definitions and of the eight main theorems. Items 1–7
are explained in the docstrings of [PLaplace/Frozen](../PLaplace/Frozen); items 8 and 9 can be read off the
statements.

1. **Coordinate space and Euclidean structure** (Section 1.2, (1.2)–(1.4)). Points and gradients are
   coordinate vectors `Fin n → ℝ`. Lean gives this type the supremum norm, so the paper's $z_1\cdot z_2$ and
   $\lvert z\rvert$ are written out as [`PLaplace.dot`](../PLaplace/Frozen/Definitions.lean#L53) and [`PLaplace.len`](../PLaplace/Frozen/Definitions.lean#L58). The structure conditions and all
   Sobolev norms use these Euclidean quantities. Two places use the supremum norm on $\mathbb R^n$ instead:
   the $L^s$ and $L^q$ norms of vector fields in [`PLaplace.MemSobolev`](../PLaplace/Frozen/Definitions.lean#L148) and [`PLaplace.Selects`](../PLaplace/Frozen/Definitions.lean#L743). The two
   norms are equivalent, so membership and convergence are the same.
2. **Standing assumptions as explicit hypotheses** (Section 1.2). The standing assumptions are hypotheses of
   each of the eight main theorems: `Ω` is an open set (`TopologicalSpace.Opens`) with `hΩb` (bounded), `hΩc`
   (connected) and `hΩL` (Lipschitz boundary), and `2 < p`, `p < n`, together with `0 < ν`, `ν < Λ` in the
   theorems that involve the vector field (all but `existsUnique_capacitaryDecomposition` and
   `existsUnique_energyPairing`). Connectedness is kept in all eight theorems, as the paper assumes it,
   although the proofs of the three supporting statements do not use it. Lean's $L^p$ spaces take an
   exponent in $[0,\infty]$, and their norm needs it to be at least 1, so every declaration that uses a
   Sobolev space at the exponent `p` carries the hypothesis `[Fact (1 ≤ p)]`; the instance
   [`PLaplace.factOneLeOfReal`](../PLaplace/Frozen/Definitions.lean#L156) turns it into the same inequality in $[0,\infty]$. Where `2 < p` is also
   assumed, `1 ≤ p` is redundant; both are stated.
3. **Total functions and representatives.** Lean functions are total. Solutions are functions
   $\mathbb R^n\to\mathbb R$ whose values outside $\Omega$ play no part; vector fields are functions
   $\mathbb R^n\to\mathbb R^n\to\mathbb R^n$ whose values for $x\notin\Omega$ play no part; the rate function
   $\omega$ is a function $\mathbb R\to\mathbb R$ of which only the values on $[1,\infty)$ enter. A function
   that the paper defines quasi everywhere (for example $\tilde u$ in (R2)) is a real-valued function defined
   everywhere, whose values on a polar set are never used; being real valued, it is finite everywhere. The
   truncation [`PLaplace.trunc`](../PLaplace/Frozen/Definitions.lean#L84) takes the hypothesis $k>0$ as an argument, so it is never applied at a height
   the paper excludes.
4. **Sobolev spaces** (Sections 1.2, 1.3). $W^{1,p}(\Omega)$ is [`PLaplace.SobolevSpace`](../PLaplace/Frozen/Definitions.lean#L236): the pairs $(u,G)$ in
   $L^p(\Omega)\times L^p(\Omega;\mathbb R^n)$ such that $G$ is a weak gradient of $u$
   ([`PLaplace.HasWeakGradient`](../PLaplace/Frozen/Definitions.lean#L135)), with the norm $(\lVert u\rVert_{L^p}^p+\lVert G\rVert_{L^p}^p)^{1/p}$, $G$
   measured with the Euclidean length. Section 1 uses $\lVert\cdot\rVert_{W^{1,p}}$ without writing it out;
   the paper writes this norm, for $W^{1,p}(\mathbb R^n)$, in the proof of Lemma 7.2. The capacity
   [`PLaplace.capacity`](../PLaplace/Frozen/Definitions.lean#L357) uses it; it takes values in $[0,\infty]$, and is $\infty$ when no admissible function
   exists. The value and the gradient of an element are $L^p$ classes (`SobolevSpace.value`,
   `SobolevSpace.grad`), used only in formulas that do not depend on the representative.
   $W^{1,p}_0(\Omega)$ is [`PLaplace.zeroTraceSubspace`](../PLaplace/Frozen/Definitions.lean#L268), the closure of the classes of $C^\infty_c(\Omega)$;
   membership $u\in W^{1,s}(\Omega)$ with gradient $G$ at a real exponent $s\ge1$ is the predicate
   [`PLaplace.MemSobolev`](../PLaplace/Frozen/Definitions.lean#L148); the constant function 1 of the Neumann balance condition is
   [`PLaplace.oneSobolev`](../PLaplace/Frozen/Definitions.lean#L289).
5. **Measures, carrier and test space** (Section 1.3, Definition 1). The two problems are the two values of
   [`PLaplace.Problem`](../PLaplace/Frozen/Definitions.lean#L72). The set $\mathcal M$ where the measure lives is [`PLaplace.Problem.carrier`](../PLaplace/Frozen/Definitions.lean#L78)
   ($\Omega$ or $\overline\Omega$), and the test space $V$ is [`PLaplace.Problem.testSubmodule`](../PLaplace/Frozen/Definitions.lean#L278)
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
   paper's notions. No definition assumes $\Omega$ connected. [`PLaplace.IsLipschitzDomain`](../PLaplace/Frozen/Definitions.lean#L63) is defined for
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
   Carathéodory and satisfies (1.2)–(1.4). By contrast, [`PLaplace.IsLiftedSolution`](../PLaplace/Frozen/Definitions.lean#L674) takes the Carathéodory
   property and (1.2) of `a` as arguments (item 18), and [`PLaplace.IsDMOPRenormalizedSolution`](../PLaplace/Frozen/Definitions.lean#L622) contains the
   structure conditions (2.26) as a conjunct (item 23).

## The definitions and the eight theorems compared with the paper

Every definition and main theorem is listed here, either in an item or in the list at the end of this
section. The reason given is the one recorded with the approved statement, in its docstring; where none is
recorded, the item says so.

10. **The trace space** (Section 1.2; used in every Dirichlet statement). *Reformulated.* Printed: "The space
    of the traces of functions in $W^{1,p}(\Omega)$ is endowed with the quotient norm
    $\lVert g\rVert:=\inf\lbrace\lVert G\rVert:\operatorname{Tr}G=g\rbrace$." Lean: [`PLaplace.TraceSpace`](../PLaplace/Frozen/Definitions.lean#L349) is the
    normed quotient $W^{1,p}(\Omega)/W^{1,p}_0(\Omega)$, and $\operatorname{Tr}G=g$ is written
    `Submodule.Quotient.mk G = g`. Boundary data are thus classes of Sobolev functions, not functions on
    $\partial\Omega$. Reason: the authors chose this realization. On a bounded Lipschitz domain the trace
    operator has kernel $W^{1,p}_0(\Omega)$, so the quotient is isometric to the printed space with its
    quotient norm; no formal statement uses that identification. Effect: Theorems 1 and 4, the energy
    solutions with prescribed trace, (R3) (item 17) and the lifted solutions are stated for traces in this
    sense.
11. **Lipschitz boundary** (Section 1.2; (2.2)). *Reading of undetermined text.* The paper assumes that
    $\Omega$ has Lipschitz boundary without defining the term, and uses the boundary charts (2.2) as a
    consequence. Lean: [`PLaplace.IsLipschitzDomain`](../PLaplace/Frozen/Definitions.lean#L63): at every boundary point there are a unit direction $e$,
    a cylinder and a Lipschitz function $\gamma$ on $e^\perp$ with $\gamma(0)=0$ such that, inside the cylinder,
    $\Omega$ is exactly the region above the graph of $\gamma$. This is the standard definition; the finite
    chart cover (2.2) is derived from it ([`PLaplace.Paper.eq_charts`](../PLaplace/Paper/Prelim/Charts.lean#L21)). No further reason is recorded.
12. **Structure conditions** ((1.2)–(1.4)). *Convention.* [`PLaplace.IsCaratheodory`](../PLaplace/Frozen/Definitions.lean#L90),
    [`PLaplace.SatisfiesGrowth`](../PLaplace/Frozen/Definitions.lean#L98), [`PLaplace.SatisfiesHomogeneity`](../PLaplace/Frozen/Definitions.lean#L109), [`PLaplace.SatisfiesRate`](../PLaplace/Frozen/Definitions.lean#L121). Measurability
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
    [`PLaplace.IsQuasiRepOn`](../PLaplace/Frozen/Definitions.lean#L393) is the predicate "$f$ is quasi continuous on $\mathcal M$, equals $w$ almost
    everywhere in $\Omega$, and agrees quasi everywhere on $\mathcal M$ with the quasi continuous
    representative of every extension $\hat w\in W^{1,p}(\mathbb R^n)$ of $w$". It is stated on the carrier
    $\mathcal M$ ($\Omega$ in the Dirichlet problem) rather than on $\overline\Omega$, and existence and
    uniqueness are theorems, not part of the predicate. No reason for the choice of $\mathcal M$ is recorded;
    (R2), (R4) and the identity of Definition 7 use the representative only on $\mathcal M$.
    [`PLaplace.IsQuasiContinuousRep`](../PLaplace/Frozen/Definitions.lean#L384) (Lemma 2.6 (i)) is the predicate "$f$ is quasi continuous on
    $\mathbb R^n$ and equals $w$ almost everywhere"; existence, uniqueness up to polar sets and (2.15) are
    theorems. [`PLaplace.IsQuasiContinuousOn`](../PLaplace/Frozen/Definitions.lean#L376) is defined on an arbitrary set, where the paper speaks of an
    open set or of $\overline\Omega$; the statements apply it only to $\mathbb R^n$ and to $\mathcal M$.
    [`PLaplace.QuasiEverywhereOn`](../PLaplace/Frozen/Definitions.lean#L370) differs from the print only as in item 3.
14. **Capacitary decomposition** (Definition 1, (1.5); Lemma 2.8). *Reformulated.* Printed:
    $\lambda=\lambda_d+\lambda_c^+-\lambda_c^-$, and "the decomposition in (1.5) exists and is unique, see
    Lemma 2.8". Lean: the predicate [`PLaplace.IsCapacitaryDecomposition`](../PLaplace/Frozen/Definitions.lean#L419) on the triple
    $(\lambda_d,\lambda_c^+,\lambda_c^-)$, with "carried by a polar Borel set" written as "vanishes off a
    measurable set whose image in $\mathbb R^n$ is polar", and the theorem
    [`PLaplace.existsUnique_capacitaryDecomposition`](../PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean#L29), which states existence and uniqueness of the triple.
    Reason: the definition speaks of *the* decomposition, so its well-definedness is stated with it. The
    theorem keeps the standing assumptions, although the decomposition does not need them (item 2).
15. **Energy measures and their pairing** (Section 1.3). *Reformulated.* Printed: "A finite signed measure
    $\lambda$ on $\mathcal M$ is called an energy measure if … $\lvert\int\phi\,d\lambda\rvert\le
    c\lVert\phi\rVert_{W^{1,p}}$ … In this case $\lambda$ extends to an element of $V'$." Lean:
    [`PLaplace.IsEnergyMeasure`](../PLaplace/Frozen/Definitions.lean#L435) states the bound for the Sobolev class of each smooth test (and the
    integrability of the test, item 6); the tests are given by [`PLaplace.Problem.IsSmoothTest`](../PLaplace/Frozen/Definitions.lean#L409). The
    extension is the predicate [`PLaplace.IsEnergyPairing`](../PLaplace/Frozen/Definitions.lean#L447): each smooth test $\phi$ has a class in $V$ whose
    value is $\phi$ almost everywhere in $\Omega$, $\phi$ is integrable for $\lambda$, and $L$ takes the value
    $\int\phi\,d\lambda$ on that class. Existence and uniqueness of $L$ are the theorem
    [`PLaplace.existsUnique_energyPairing`](../PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean#L28). Reason: the extension is unique because the smooth tests are dense
    in $V$, which in the Neumann problem uses the Lipschitz boundary; the density is item 36.
16. **Energy solutions** ((1.6)). *Reformulated.* Printed: "Given an energy measure $\lambda$ and a functional
    $\mathcal L\in V'$, an energy solution is a function $U\in W^{1,p}(\Omega)$ such that (1.6) holds for all
    $\phi\in V$, with $\operatorname{Tr}U=g$ in the Dirichlet problem." Lean:
    [`PLaplace.SatisfiesEnergyEquation`](../PLaplace/Frozen/Definitions.lean#L578) says that some $L\in V'$ is the pairing of $\lambda$ (item 15) and
    $\int a(x,DU)\cdot D\phi=L(\phi)+\mathcal L(\phi)$ for all $\phi\in V$, with integrable integrands. The
    hypothesis "$\lambda$ is an energy measure" is thus replaced by the existence of its pairing, which
    implies it. [`PLaplace.IsEnergyDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L597) adds $\operatorname{Tr}U=g$ (item 10);
    [`PLaplace.IsEnergyNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L610) adds nothing. The normalization $\int_\Omega U=0$ and the balance
    condition ([`PLaplace.IsNeumannBalanced`](../PLaplace/Frozen/Definitions.lean#L698)) are imposed where the paper uses them. Reason: the pairing is
    unique (item 15), so the existential does not choose.
17. **Absolute renormalized solutions** (Definition 3). *Reformulated.* Lean:
    [`PLaplace.SatisfiesAbsoluteRenormalizedConditions`](../PLaplace/Frozen/Definitions.lean#L493) ((R1), (R2), (R4), (R5)),
    [`PLaplace.HasTruncatedTraces`](../PLaplace/Frozen/Definitions.lean#L478) ((R3)), and the solution notions
    [`PLaplace.IsAbsoluteRenormalizedDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L551) and [`PLaplace.IsAbsoluteRenormalizedNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L566).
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
18. **Lifted solutions** (Definition 4). *Reformulated.* Lean: [`PLaplace.IsLiftedSolution`](../PLaplace/Frozen/Definitions.lean#L674) says that there
    is $u_0\in W^{1,p}(\Omega)$ with $\operatorname{Tr}u_0=g$ solving (1.10) such that $u-u_0$ is a
    renormalized solution for the shifted field $a_0$ (item 23). The paper's "let $u_0\in W^{1,p}(\Omega)$ be
    the unique energy solution with trace $g$" becomes an existential; uniqueness is the theorem
    [`PLaplace.existsUnique_liftEnergySolution`](../PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean#L34), which is Lemma 2.12 (i) with $F=\mathcal L$, so the existential
    names the unique $u_0$. In the predicate and in the theorem, (1.10) includes the integrability of
    $a(x,Du_0)\cdot D\phi$ on $\Omega$ for every $\phi\in W^{1,p}_0(\Omega)$ (item 6). The predicate takes the
    Carathéodory property and (1.2) of $a$ as arguments that do not enter its formula. Reason: the existential
    does not choose, by that theorem.
19. **Strict energy approximation and selection** (Definitions 2 and 5, (1.11)). *Reformulated.* Lean:
    [`PLaplace.IsStrictEnergyApproximationDirichlet`](../PLaplace/Frozen/Definitions.lean#L707), [`PLaplace.IsStrictEnergyApproximationNeumann`](../PLaplace/Frozen/Definitions.lean#L724),
    [`PLaplace.Selects`](../PLaplace/Frozen/Definitions.lean#L743), with strict convergence [`PLaplace.IsStrictlyConvergent`](../PLaplace/Frozen/Definitions.lean#L462). "$U_j\to u$ strongly in
    $W^{1,s}(\Omega)$" is: $u\in W^{1,s}(\Omega)$ with weak gradient $G$, and the $L^s$ norms of $U_j-u$ and of
    $DU_j-G$ tend to 0; "$a(\cdot,DU_j)\to a(\cdot,Du)$ strongly in $L^q$" includes that every
    $a(\cdot,DU_j)$ and $a(\cdot,G)$ lie in $L^q$. Reason: transcription of (1.11); $G$ is determined almost
    everywhere by $u$.
20. **Translates of the normalized solution** (Theorem 2). *Strengthened (reading of the text).* Printed: "In
    this case there exists exactly one normalized solution, and all solutions are its translates by
    constants." Lean: [`PLaplace.absoluteRenormalized_neumann_wellPosed`](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean#L48) states both inclusions: a function is
    a solution if and only if it equals $u+c$ almost everywhere for a constant $c$. Reason: the paper proves
    the converse inclusion in Lemma 8.1 (iii) ("for every constant $\tilde c$ the function $u+\tilde c$ is an
    absolute renormalized solution"), and states it in the proof of Theorem 2 in Section 9.3 ("conversely,
    all translates of $u^*$ are solutions").
21. **The limit of approximations** (Theorem 3). *Reformulated.* Printed: "Then $U_j$ converges, in the sense
    of (1.11), to the unique renormalized solution $u$ of the homogeneous Dirichlet problem with datum $\mu$
    given by Theorem 1." Lean: [`PLaplace.selects_of_sola_dirichlet`](../PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean#L52) concludes that $U$ selects an absolute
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
    itself is proved in the library: [`PLaplace.Paper.thm1.homogeneous_dmop`](../PLaplace/Paper/Intro/Thm1/HomogeneousDmop.lean#L91) is the remark after Theorem 2
    (for $a(x,0)=0$, $g=0$ and $\mathcal L=0$ the lifted, absolute renormalized and DMOP renormalized
    solutions coincide), and [`PLaplace.Paper.thm3.sola_identification`](../PLaplace/Paper/Intro/Thm3/SolaIdentification.lean#L58) uses it to show that every SOLA
    equals this solution almost everywhere.
22. **Arbitrary approximations** (Theorems 4 and 5). *Reformulated.* Lean:
    [`PLaplace.selects_of_vague_dirichlet`](../PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean#L42) and [`PLaplace.selects_of_weak_neumann`](../PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean#L42). Differences:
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
23. **Renormalized solutions** (Definition 7, recalled from the literature in Section 2.7; (2.26)). *Reformulated.* Lean: [`PLaplace.IsDMOPRenormalizedSolution`](../PLaplace/Frozen/Definitions.lean#L622). Differences:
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

**Definitions and theorems without a difference beyond the conventions.** [`PLaplace.dot`](../PLaplace/Frozen/Definitions.lean#L53), [`PLaplace.len`](../PLaplace/Frozen/Definitions.lean#L58),
[`PLaplace.Problem`](../PLaplace/Frozen/Definitions.lean#L72), [`PLaplace.Problem.carrier`](../PLaplace/Frozen/Definitions.lean#L78), [`PLaplace.trunc`](../PLaplace/Frozen/Definitions.lean#L84), [`PLaplace.capacity`](../PLaplace/Frozen/Definitions.lean#L357), [`PLaplace.IsPolar`](../PLaplace/Frozen/Definitions.lean#L365),
[`PLaplace.QuasiEverywhereOn`](../PLaplace/Frozen/Definitions.lean#L370), [`PLaplace.IsStrictlyConvergent`](../PLaplace/Frozen/Definitions.lean#L462), [`PLaplace.Problem.IsSmoothTest`](../PLaplace/Frozen/Definitions.lean#L409),
[`PLaplace.factOneLeOfReal`](../PLaplace/Frozen/Definitions.lean#L156), [`PLaplace.HasWeakGradient`](../PLaplace/Frozen/Definitions.lean#L135), [`PLaplace.MemSobolev`](../PLaplace/Frozen/Definitions.lean#L148), [`PLaplace.oneSobolev`](../PLaplace/Frozen/Definitions.lean#L289),
[`PLaplace.Problem.testSubmodule`](../PLaplace/Frozen/Definitions.lean#L278), [`PLaplace.SobolevSpace`](../PLaplace/Frozen/Definitions.lean#L236), [`PLaplace.sobolevSubmodule`](../PLaplace/Frozen/Definitions.lean#L162),
[`PLaplace.SobolevSpace.grad`](../PLaplace/Frozen/Definitions.lean#L253), [`PLaplace.SobolevSpace.value`](../PLaplace/Frozen/Definitions.lean#L241), [`PLaplace.zeroTraceSubspace`](../PLaplace/Frozen/Definitions.lean#L268),
[`PLaplace.zeroTraceSubspace_isClosed`](../PLaplace/Frozen/Definitions.lean#L342), [`PLaplace.IsNeumannBalanced`](../PLaplace/Frozen/Definitions.lean#L698), and
[`PLaplace.absoluteRenormalized_dirichlet_wellPosed`](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean#L46) (Theorem 1: its four parts are the four sentences of the
theorem, the approximating densities being smooth with compact support in $\Omega$).

## Readings of undetermined text

24. **Lemma 2.6 (ii), (iv), local versions.** Printed: "The same holds locally: every
    $w\in W^{1,p}_{\mathrm{loc}}(Q)$ … has a quasi continuous representative" and "The analogous statements
    hold in $W^{1,p}_{\mathrm{loc}}(Q)$". The text does not say whether the local product rule needs
    $w,v\in L^\infty(Q)$ or only local boundedness, nor whether the local representative is unique. Lean
    ([`PLaplace.Paper.lem_qc.identities`](../PLaplace/Paper/Prelim/Qc/Identities.lean#L152), [`PLaplace.Paper.lem_qc.closure_representative`](../PLaplace/Paper/Prelim/Qc/ClosureRepresentative.lean#L160)): the product rule
    assumes $w$ and $v$ bounded on every open set with compact closure in $Q$; the bound
    $\lvert\tilde w\rvert\le\lVert w\rVert_{L^\infty(Q)}$ assumes $w\in L^\infty(Q)$; uniqueness quasi
    everywhere of the local representative is included. The local-boundedness reading is the weaker
    hypothesis, and it is the one of Lemma 2.4 (iv).
25. **Proposition 2.1 (d).** Printed: "if $u$ is $b$-superharmonic and nonnegative in $B_{3r}(x_0)\subset Q$,
    then $\frac1{c_W}W^\mu(x_0,r)\le u(x_0)\le\dots$"; the measure $\mu$ is not introduced in (d). Lean
    ([`PLaplace.Paper.thm_potential.wolff`](../PLaplace/Paper/Prelim/Potential/Wolff.lean#L125)): $u$ is superharmonic and nonnegative in the ball $B_{3r}(x_0)$
    and $\mu$ is its Riesz measure there, as in the result the paper cites. Since the proposition is stated
    for an arbitrary open set $Q$, this is equivalent to reading $u$ as superharmonic in $Q$ and restricting
    its Riesz measure to the ball. All three applications (in the proofs of Lemma 3.4, Proposition 4.1 and
    Lemma 7.3) name the ball and the measure.
26. **The opening of Section 5, (5.1).** Printed: "In this section we consider energy solutions to (5.1)
    $\int_\Omega b(x,DU)\cdot D\phi\,dx=\langle\lambda,\phi\rangle$ for all $\phi\in V$", with $b$ not
    specified in the paragraph, which goes on to define energy solutions for a general Carathéodory field $B$
    satisfying (1.2). Lean ([`PLaplace.Paper.IsPureEnergySolution`](../PLaplace/Paper/Pure/PureEq.lean#L46)): $b$ is a centered field
    ([`PLaplace.Paper.IsCenteredField`](../PLaplace/Paper/Prelim/Centered.lean#L30), Definition 6), the class of Lemmas 5.5 and 5.8. Section 5.6, where (5.1)
    is solved in Lemma 5.10 and Proposition 5.1, and Proposition 5.2 assume a centered field with recession
    rate, which is in particular centered. Lemmas 5.1 and 5.2 are stated for a general field $B$, and do not
    use (5.1).
27. **Lemma 5.2 (iii).** Printed: "The same bounds hold for every limit $u$ as in (ii). If $B(\cdot)$ is
    centered and $\mathcal L_j=0$, then $C_K(1+k)$ can be replaced by $C_Kk$, and in the Neumann problem
    $\nu\int_\Omega\lvert DT_kU_j\rvert^pdx\le k\lVert\lambda_j\rVert_{TV}$." The sentence about limits precedes
    the centered refinement, and the Neumann bound involves $\lambda_j$. Lean
    ([`PLaplace.Paper.lem_compact`](../PLaplace/Paper/Pure/Compact.lean#L46), [`PLaplace.Paper.lem_compact.truncation`](../PLaplace/Paper/Pure/Compact/Truncation.lean#L569)): all the bounds, including the
    centered ones, pass to every limit $u$ (by Fatou's lemma), the Neumann bound in the form
    $\nu\int_\Omega\lvert DT_ku\rvert^p\le k\liminf_j\lVert\lambda_j\rVert_{TV}$ along the subsequence. This is
    what the last sentence of the proof gives and what Proposition 5.2 (iii) uses.
28. **Lemma 5.8.** *Reading (added hypothesis).* Printed: "Assume in addition that $g_j\to g$ in the trace
    space and that $\hat U_j\to\hat u$ and $D\hat U_j\to D\hat u$ almost everywhere in $\Omega$." The notation
    $D\hat u$ presupposes a weak gradient of $\hat u$. Lean ([`PLaplace.Paper.lem_bdry_E`](../PLaplace/Paper/Pure/BdryE.lean#L54)): the weak gradient
    of $\hat u$ on $\Omega$ is an explicit hypothesis. It holds in the application (Step 3 of the proof of
    Proposition 5.1, where $\hat u\in W^{1,s}$), and it also follows from the lemma's other hypotheses, by
    Lemma 5.2 (i) and Vitali's theorem.
29. **Lemma 7.5.** Printed: "Assume that there exist constants $c_*\in(0,c_\circ]$ and $C_1$ such that …"; no
    sign is given for $C_1$, while the passage to (7.18) in the proof uses $C_1\ge0$ (the notation of
    Section 2.1 reads such constants as positive). Lean ([`PLaplace.Paper.locexlem`](../PLaplace/Paper/Excess/Locexlem.lean#L51)): any real $C_1$ is
    allowed, and the proof works with $\max\lbrace C_1,0\rbrace$, which satisfies the hypotheses (a), (b) whenever
    $C_1$ does, since the bracket in (a) is nonnegative. The conclusions do not involve $C_1$.
30. **After (7.30).** Printed: "In view of (7.26), $s_\ell^+$ dominates all sinks of the functions
    $Y_{\ell,k}$, $k>\ell$, while $\beta_k^+$ is one of their sources." Lean ([`PLaplace.Paper.eq_sinks`](../PLaplace/Paper/Excess/Sinks.lean#L106)):
    with $\mathcal T_k$ the measure on the right of (7.26) and $k>\ell$, the two inequalities
    $\mathcal T_k^-\le s_\ell^+$ and $\beta_k^+\le\mathcal T_k+s_\ell^+$ between measures. The proof of
    Proposition 7.1 uses the equivalent decomposition $\varpi^+-\varpi^-$ with $\beta_k^+\le\varpi^+$ and
    $\varpi^-\le s_\ell^+$.

None of these readings affects a main theorem.

## Intermediate statements proved in a more general form

These Lean statements drop a hypothesis of the printed one, or sharpen its conclusion. Each still implies the
printed statement, so every use in the paper is covered.

31. **Lemma 2.6 (iv).** *Strengthened.* Printed: "If moreover $w,v\in L^\infty(\Omega)$, then
    $\widetilde{wv}=\tilde w\tilde v$, $\lvert\tilde w\rvert\le\lVert w\rVert_{L^\infty(\Omega)}$ hold quasi
    everywhere on $\overline\Omega$, and if $w=0$ almost everywhere on $\lbrace v>0\rbrace$, then $\tilde w=0$ quasi
    everywhere on $\lbrace\tilde v>0\rbrace$." Lean ([`PLaplace.Paper.lem_qc.identities`](../PLaplace/Paper/Prelim/Qc/Identities.lean#L152)): only the product rule
    assumes both functions bounded; the bound assumes only $w$ bounded; the last clause holds for all
    $w,v\in W^{1,p}(\Omega)$, by the bounded case applied to bounded truncations. The paper uses the last
    clause only for bounded functions (in the proof of Proposition 8.2).
32. **Lemma 2.7, local part.** *Strengthened.* Printed: "if … $u\in L^1_{\mathrm{loc}}(Q)$,
    $T_ku\in W^{1,p}_{\mathrm{loc}}(Q)$ and $\int_K\lvert DT_ku\rvert^pdx\le C_K(1+k)$ … then $\tilde u$ is
    defined and finite quasi everywhere in $Q$." Lean ([`PLaplace.Paper.lem_finite.local`](../PLaplace/Paper/Prelim/Finite/Local.lean#L205)): the existence of
    $\tilde u$ with $\widetilde{T_ku}=T_k(\tilde u)$ quasi everywhere is stated without the growth bound,
    which is assumed only for finiteness. This matches the split in the global part of the lemma.
33. **Lemma 2.9 (i)–(iii).** *Generalized.* Printed for measures on $\mathcal M$, under the standing
    assumptions. Lean ([`PLaplace.Paper.lem_strict`](../PLaplace/Paper/Prelim/Strict.lean#L24), [`PLaplace.Paper.lem_strict.lower_semicontinuity`](../PLaplace/Paper/Prelim/Strict/LowerSemicontinuity.lean#L37),
    [`PLaplace.Paper.lem_strict.positive_tightness`](../PLaplace/Paper/Prelim/Strict/PositiveTightness.lean#L31), [`PLaplace.Paper.lem_strict.sign_limits`](../PLaplace/Paper/Prelim/Strict/SignLimits.lean#L203)): parts (i) and
    (iii) hold on $\mathcal M$ for any bounded open set $\Omega$, and part (ii) on any open set, without
    connectedness or boundary regularity. The proofs (Appendix A.3) use neither.
34. **Lemma 4.4, (4.12).** *Strengthened.* Printed: "Moreover, almost everywhere in $Q'$, it holds that
    $e_b\ge\dots$, $\lvert J_{t_0}\rvert\le\dots$", in a lemma that assumes that $m$ is carried by a polar set.
    Lean ([`PLaplace.Paper.lem_ratio_id.pointwise`](../PLaplace/Paper/Ratio/RatioId/Pointwise.lean#L38)): the pointwise bounds are stated without that assumption,
    which the proof uses only for the identity (4.11), and they hold off one null set that serves every
    $t_0\in[0,1]$ at once. They are still stated in the setting of Section 4.2, which provides $0<t<1$.
35. **Lemma 9.1.** *Generalized.* Printed for $u\in W^{1,1}(\Omega)$ on the domain $\Omega$. Lean
    ([`PLaplace.Paper.lem_slicing`](../PLaplace/Paper/Uniqueness/Slicing.lean#L58)): stated on an arbitrary open set, without boundedness or Lipschitz
    boundary, which neither the statement nor the proof uses.

## Arguments supplied by the formal proof

Each item is a true step that the paper states without a complete argument; the Lean proof supplies the
argument described.

36. **Energy measures** (Section 1.3). Printed: "In this case $\lambda$ extends to an element of $V'$". This
    uses that the smooth tests are dense in $V$: $C^\infty_c(\Omega)$ in $W^{1,p}_0(\Omega)$, and
    restrictions of $C^\infty(\mathbb R^n)$ in $W^{1,p}(\Omega)$ on a Lipschitz domain; density also makes
    the extension unique. Lean: both densities are proved ([`PLaplace.Paper.ssol.smooth_test_density`](../PLaplace/Paper/Intro/Ssol/SmoothTestDensity.lean#L23)), and
    existence and uniqueness of the extension follow ([`PLaplace.Paper.ssol.extend_pairing`](../PLaplace/Paper/Intro/Ssol/ExtendPairing.lean#L111)).
37. **(2.3).** Printed: "A consequence of (2.2) is the measure density property". Lean
    ([`PLaplace.Paper.eq_density`](../PLaplace/Paper/Prelim/Density.lean#L18)): one Lipschitz bound for the finitely many charts gives an interior box of
    uniform size at each boundary point; for a general point of $\overline\Omega$, one distinguishes whether a
    boundary point lies within half the radius.
38. **Lemma 2.10, local part** (Step 3 of its proof in Appendix A.3). Printed: "A bounded function
    $w\in W^{1,p}(Q)$ with compact support in $Q$ is a finite sum of such functions, by a partition of unity,
    and its pairing with $m$ is defined accordingly." That the value does not depend on the partition is not
    shown. It holds because, by Step 2, each piece gives $\int\widetilde{\psi_lw}\,dm$, and these
    representatives add up to $\tilde w$ quasi everywhere, hence $\lvert m\rvert$-almost everywhere. Lean
    ([`PLaplace.Paper.energylem_measure.local_gluing`](../PLaplace/Paper/Prelim/EnergylemMeasure/LocalGluing.lean#L74), [`PLaplace.Paper.energylem_measure.step3`](../PLaplace/Paper/Prelim/EnergylemMeasure/Step3.lean#L462)): the local
    pairing is characterized as the limit of $\int\phi_i\,dm$ for smooth $\phi_i$ supported in one fixed
    compact set with $\phi_i\to w$ in $W^{1,p}$, and shown to equal $\int_Q\tilde w\,dm$.
39. **Lemma 2.14 (ii), (2.23).** Printed: the oscillation and gradient estimates with $L^1$ means on the
    right, cited from the De Giorgi–Nash–Moser theory. Lean ([`PLaplace.Paper.lem_local_reg.osc_from_mean`](../PLaplace/Paper/Prelim/LocalReg/OscFromMean.lean#L95),
    [`PLaplace.Paper.lem_local_reg.gradient_from_mean`](../PLaplace/Paper/Prelim/LocalReg/GradientFromMean.lean#L130)): both are derived from (i), applied to $h-h_0$ (a
    solution for $b$) and to $h_0-h$ (a solution for $b^-(x,z)=-b(x,-z)$). For the oscillation estimate, (i)
    on the single ball $B_{r/4}(x_0)$ bounds $\operatorname{ess\,sup}_{B_{r/4}}\lvert h-h_0\rvert$ by
    $c\fint_{B_r}\lvert h-h_0\rvert$, and this bound is inserted into the oscillation decay from $B_{r/4}$ to
    $B_{\sigma r}$. For the gradient estimate, (i) on the balls $B_{r/16}(z)$, $\lvert z-x_0\rvert\le 3r/4$,
    and a finite cover bound $\operatorname{ess\,sup}_{B_{3r/4}}\lvert h-h_0\rvert$ in the same way; this bound
    is inserted into Caccioppoli's inequality for $(h-h_0)_+$ and $(h_0-h)_+$.
40. **Proposition 2.1 (c), (e); Lemma 2.8.** Printed: "If $\mu=\mu_d+\mu_c$ is the capacitary decomposition
    of the Riesz measure of $u$". Lemma 2.8 is stated for finite measures on $\mathcal M$, while the Riesz
    measure is a locally finite measure on an open set $Q$; the same decomposition is used in Lemma 3.1 (iv)
    and Lemma 4.1. Lean ([`PLaplace.Paper.cap_dec.local`](../PLaplace/Paper/Prelim/CapDec/Local.lean#L32)): the decomposition is built directly for the Riesz
    measure $\mu$ on $Q$, of which only local finiteness is used, and only its existence is stated. Since
    $\mu$ is σ-finite, there is a countable union $N$ of polar Borel sets that contains every polar Borel set
    up to a $\mu$-null set, and $\mu_d=\mu\llcorner(Q\setminus N)$, $\mu_c=\mu\llcorner N$. Uniqueness is not
    needed: Proposition 2.1 (c), (e) ([`PLaplace.Paper.thm_potential`](../PLaplace/Paper/Prelim/Potential.lean#L59)) is stated for every decomposition with
    these two properties.
41. **Definition 7.** Printed: "Here $Dv$ is the measurable vector field defined by
    $DT_kv=\mathbf 1_{\lbrace\lvert v\rvert<k\rbrace}Dv$ for all $k>0$." That such a field exists is taken for
    granted. Lean ([`PLaplace.Paper.def_DMOP.gradient`](../PLaplace/Paper/Prelim/DefDMOP/Gradient.lean#L75)): $Dv$ is built from the integer truncations, using at
    each point the gradient of $T_jv$ for an integer $j>\lvert v(x)\rvert$; consistency follows from
    $T_kT_jv=T_kv$, the chain rule and uniqueness of weak gradients, and the identity is proved for every real
    $k$.
42. **Lemma 3.1 (iii)** (Step 3 of the proof). Printed: "Since $v$ is locally bounded from below by (i), this
    means that $u=\tilde v$ holds quasi everywhere in $Q$". Here $\tilde v$ comes from the symmetric
    truncations $T_kv$ (Lemma 2.7), while Proposition 2.1 (b) concerns $\min\lbrace v,k\rbrace$. Lean
    ([`PLaplace.Paper.lem_super.full_representative`](../PLaplace/Paper/Flux/Super/FullRepresentative.lean#L59)): on each open set $D\Subset Q$ with $v\ge-C_D$, the
    functions $\min\lbrace v,k\rbrace$ and $T_kv$ agree almost everywhere for $k>C_D$, so their quasi continuous
    representatives agree quasi everywhere in $D$; countably many heights and a countable exhaustion of $Q$
    give $u=\tilde v$ quasi everywhere.
43. **(4.16)** (Step 1 of the proof of Proposition 4.1). Printed: "we define the positive Radon measure
    $\Pi_N$ on $Q'\times[0,1]$ by …". Nonnegativity and local integrability of the integrand are shown only in
    Step 1. Lean ([`PLaplace.Paper.eq_PiN.radon`](../PLaplace/Paper/Ratio/PiN/Radon.lean#L72)): $\Pi_N$ is constructed as the image of
    $\frac1N\mathbf 1_{D_N}A(x,DS)\cdot DS\,dx$ under $x\mapsto(x,t(x))$; its local finiteness follows from the
    band-energy bound (4.5).
44. **Lemma 5.2 (i)** (its proof). Printed: "By Lemma 2.12 (iii) the functions $H_j$ are bounded in
    $W^{1,p}$". In the Dirichlet problem the cited bound controls $\lVert DH_j\rVert_{L^p}$, and the stability
    estimate (2.20) does not apply because the traces $g_j$ vary. Lean
    ([`PLaplace.Paper.lem_compact.reference_norm`](../PLaplace/Paper/Pure/Compact/ReferenceNorm.lean#L39)): the full norm is bounded by Poincaré's inequality (2.5)
    applied to $H_j-G_j\in W^{1,p}_0(\Omega)$, with $\operatorname{Tr}G_j=g_j$ and
    $\lVert G_j\rVert\le2\lVert g_j\rVert$, and in the Neumann problem to the zero-mean $H_j$.
45. **Lemma 5.2 (ii)** (its proof). Printed: "Vitali's theorem gives the strong convergence of $DU_j$ in
    $L^s(\Omega;\mathbb R^n)$; the limit is $Du$. This proves the first convergence in (5.3)". Two steps are
    not written. Lean ([`PLaplace.Paper.lem_compact.strong_values`](../PLaplace/Paper/Pure/Compact/StrongValues.lean#L24), [`PLaplace.Paper.lem_compact.strong`](../PLaplace/Paper/Pure/Compact/Strong.lean#L246)):
    the values converge in $L^s$, by Vitali's theorem, since $\lbrace U_j\rbrace$ is bounded in $W^{1,s'}$ for some
    $s<s'<s_*$; and the limit of $DU_j$ is the weak gradient of $u$, since the weak gradient has a closed
    graph.
46. **Lemma 5.6 (ii)(b).** Printed: "$\sigma_i\hat f_j\ge0$ holds on $\mathcal N^i$ for all $i$ and $j$" and,
    in the proof, "the finitely many indices $j<j_{l_0}$ are discarded". Lean
    ([`PLaplace.Paper.lem_separation.initial_indices`](../PLaplace/Paper/Pure/Separation/InitialIndices.lean#L18)): $\hat f_j:=0$ for those indices; (a), (b), the Neumann
    balance and the limits in (c) hold for every index.
47. **Lemma 5.10** (its proof, boundary patches). Printed: "the convergence of the measures from Lemma 5.7
    (vi)". That lemma assumes that $\hat f_j\,dx\to\hat\lambda$ weakly on $C(\overline\Omega)$, which is not
    among the conditions (S1)–(S3) of an adapted sequence in Section 5.6. Lean
    ([`PLaplace.Paper.lem_patch.whole_weak`](../PLaplace/Paper/Pure/Patch/WholeWeak.lean#L68)): this convergence is proved for every adapted sequence. By (S2),
    for large $j$ the $\hat f_j$ vanish outside the pairwise disjoint sets $\mathcal N^i$, and summing (S3)
    over $i$ gives the weak convergence. The paper argues this for the retained densities of Lemma 5.6 (ii)(c),
    which are the ones used later.
48. **Borel representatives** (proofs of Lemmas 7.2 and 7.5; Section 7.2). Printed: "here and below we use
    Borel representatives, defined outside polar Borel sets"; "We may assume that $\tilde w$ is a Borel
    function on $Q\setminus N$"; "Sets such as $\lbrace\tilde{\bar u}>\ell\rbrace$ are defined up to polar sets;
    this is immaterial for measures which do not charge polar sets". That a quasi continuous function agrees
    with a Borel function outside a polar Borel set is not shown. Lean
    ([`PLaplace.Paper.energylem_pieces.borel_representative`](../PLaplace/Paper/Excess/EnergylemPieces/BorelRepresentative.lean#L44), [`PLaplace.Paper.locexlem.borel_representative`](../PLaplace/Paper/Excess/Locexlem/BorelRepresentative.lean#L139),
    and the proof of [`PLaplace.Paper.eq_T_eq`](../PLaplace/Paper/Excess/TEq.lean#L400)): Borel versions and polar Borel exceptional sets are
    constructed explicitly. A quasi continuous $f$ is continuous on $S\setminus G_j$ for open $G_j$ with
    capacity below $1/j$, so it is Borel off the polar Borel set $\bigcap_jG_j$, which does not depend on any
    measure. For $\tilde{\bar u}$, the limit superior over integer heights of Borel versions of the
    representatives of $T_k\bar u$ serves, off the countable union of their exceptional sets, which lies in a
    polar Borel set.
49. **Lemma 7.3** (Step 4 of its proof). Printed: "the constant sequences $v_{1,j}:=v_m$,
    $m_{1,j}:=\varkappa_m^+$ satisfy the assumptions (L) of Section 3 in $Q\equiv B_r$". Condition (L1) asks
    that the restriction of $\varkappa_m^+$ to every ball $B\Subset B_r$ lie in the dual of $W^{1,p}_0(B)$. Lean
    ([`PLaplace.Paper.sosilem.constant_local_data`](../PLaplace/Paper/Excess/Sosilem/ConstantLocalData.lean#L163)): this follows from Step 1, since extending a test by zero
    preserves its norm; (L2) and (L3) are immediate for constant sequences.
50. **Lemma 7.6 (i)** (its proof). Printed: "Since $T_k\bar u\to\bar u$ in $L^1(\Omega)$ and
    $DT_k\bar u\to\mathsf Z$ in $L^s(\Omega;\mathbb R^n)$ as $k\to\infty$, the function $\bar u$ belongs to
    $W^{1,s}(\Omega)$ with $D\bar u=\mathsf Z$, and to $W^{1,s}_0(\Omega)$ in the Dirichlet problem". The two
    convergences give $\bar u\in W^{1,1}$ with $D\bar u\in L^s$; $\bar u\in L^s$, and $\bar u\in W^{1,s}_0$ in the
    Dirichlet problem, need one more step. Lean ([`PLaplace.Paper.lem_trunc.sobolev_value_limit`](../PLaplace/Paper/Excess/Trunc/SobolevValueLimit.lean#L135)): as in the
    remark after Definition 7, Poincaré's inequality (zero trace, or $L^1$ control of the means) makes
    $\lbrace T_k\bar u\rbrace$ a Cauchy sequence in $W^{1,s}$, and $W^{1,s}_0$ is closed; this covers $s=1$.
51. **Lemma 7.8 (i).** Printed: "$W_j\to W$ in $W^{1,s}(\Omega)$ for every $1\le s<s_*$". The proof shows
    $W_j\to W$ in $L^1$ and almost everywhere, and $DW_j\to DW$ in $L^s$. Lean
    ([`PLaplace.Paper.lem_zero_limits.strong_values`](../PLaplace/Paper/Excess/ZeroLimits/StrongValues.lean#L21)): the values converge in $L^s$ on the same subsequence
    by Vitali's theorem, since $\lbrace W_j\rbrace$ is bounded in $W^{1,r}$ for $s<r<s_*$.
52. **Proposition 8.1** (Step 1 of its proof). Printed: "By Lemma 5.3 and Proposition 5.2, as $h\to0$ the
    zero-mean energy solutions for $(b,J_h\lambda\,dx,0)$ converge to $u$", where $u$ is the selection of
    Proposition 6.1. That the two limits coincide is left implicit. Lean
    ([`PLaplace.Paper.prop_neumann.pure_selection_agreement`](../PLaplace/Paper/Existence/Neumann/PureSelectionAgreement.lean#L22), used in [`PLaplace.Paper.prop_neumann.step1`](../PLaplace/Paper/Existence/Neumann/Step1.lean#L110)):
    they agree almost everywhere, as limits of the same sequence (Proposition 6.1 (ii) with load 0). The same
    identification serves Step 2.
53. **Lemma 2.9 (iii)** (its proof in Appendix A.3). Printed: "$\vartheta(\Omega)\le\liminf_j
    \lvert\lambda_j\rvert(\Omega)=\lvert\lambda\rvert(\Omega)$ by (i)", where (i) is stated for finite measures
    and the vague limit $\vartheta$ is not yet known to be finite. Lean
    ([`PLaplace.Radon.open_le_liminf_of_vague`](../PLaplace/Library/Measure/SignedRadon/Vague.lean#L175), used in the proof of
    [`PLaplace.Paper.lem_strict.sign_limits`](../PLaplace/Paper/Prelim/Strict/SignLimits.lean#L203)): lower semicontinuity on open sets for vague limits of
    nonnegative measures gives the inequality, and finiteness with it.

## Different proof routes

Each item replaces a correct printed argument by another one; the statement is unchanged.

54. **Lemma 2.12** (its proof). Printed: "By (1.2), Lemma 2.1 and (2.5), this is a bounded, continuous,
    strictly monotone and coercive operator". Lean ([`PLaplace.Paper.energylem.dirichlet`](../PLaplace/Paper/Prelim/Energylem/Dirichlet.lean#L268)): coercivity from
    strong monotonicity against $\mathcal A(0)$, $\langle\mathcal A(w)-\mathcal A(0),w\rangle\ge
    \nu\lVert Dw\rVert_p^p$, and Poincaré's inequality on $W^{1,p}_0(\Omega)$; continuity from the continuity of
    the flux; then the Browder–Minty theorem.
55. **Lemma 5.2 (iii)** (its proof). Printed: "testing the equation of $U_j$ with $\eta T_k(U_j)$ and using
    (2.6) we get, in the same way, …". Lean ([`PLaplace.Paper.lem_compact.truncation`](../PLaplace/Paper/Pure/Compact/Truncation.lean#L569)): the difference
    estimate of (ii) applied to $U_j$ and 0, which solves the equation with load
    $\phi\mapsto\int B(x,0)\cdot D\phi$; this load vanishes for a centered field, which gives the centered
    refinement directly.
56. **Lemma 5.8 (i), reused in (iii)** (its proof). Printed: "therefore $\langle\hat\alpha_j,w_j\rangle=0$; for
    bounded $w_j$ this follows from (2.19), and in general by applying it to the truncations". Lean
    ([`PLaplace.Paper.lem_bdry_E.energy`](../PLaplace/Paper/Pure/BdryE/Energy.lean#L418)): smooth $\phi_k\to w_j$ in $W^{1,p}$, multiplied by a smooth cutoff
    that vanishes near the compact set carrying $\lvert\hat\alpha_j\rvert$ and equals one where $w_j$ may be
    nonzero, have zero pairing; continuity of the pairing gives $\langle\hat\alpha_j,w_j\rangle=0$, without
    (2.19) or truncations.
57. **Lemma 7.2, (7.5)** (its proof). Printed: the left-hand side "converges to
    $\int_{\mathbb R^n}(\lvert Dv_s\rvert^{p-2}Dv_s\cdot D\phi+\lvert v_s\rvert^{p-2}v_s\phi)\,dx$, which does not
    exceed $\lVert v_s\rVert_W^{p-1}\lVert\phi\rVert_W$ by Hölder's inequality", and "by mollification this
    extends to nonnegative Lipschitz functions". Lean ([`PLaplace.Paper.energylem_pieces.variation`](../PLaplace/Paper/Excess/EnergylemPieces/Variation.lean#L190)):
    $\lVert v_s+t\psi\rVert_W\le\lVert v_s\rVert_W+t\lVert\psi\rVert_W$ and the derivative of
    $t\mapsto(\lVert v_s\rVert_W+t\lVert\psi\rVert_W)^p/p$ at 0 give the coefficient directly, for every
    nonnegative continuous $\psi$ with compact support that belongs to $W$; $\lvert\phi\rvert$ is handled as a
    Lipschitz composition with $\lVert\lvert\phi\rvert\rVert_W\le\lVert\phi\rVert_W$, which is all that is used
    (the paper notes the equality), without mollification.
58. **Lemma 7.6 (iii)** (its proof). Printed: "let $\delta>0$ and $w:=\phi\,\mathcal B_{k,\delta}(T_{k+\delta}\bar u)$
    … we conclude that $\beta_k^+(\lbrace\tilde{\bar u}\ge k+\delta\rbrace)=0$ for every $\delta>0$". Lean
    ([`PLaplace.Paper.lem_trunc.source_support`](../PLaplace/Paper/Excess/Trunc/SourceSupport.lean#L538)): the single ramp $\mathcal B_{k,1}$, which is positive on all of
    $\lbrace\tilde{\bar u}>k\rbrace$, gives $\beta_k^+(\lbrace\tilde{\bar u}>k\rbrace)=0$ at once.
59. **Lemma 8.1 (iii)** (its proof). Printed: "apply (8.2) with $h(s):=\sigma\mathcal B_{N,N}(\sigma(s+\tilde c))$
    … since $C^1(\overline\Omega)$ is dense in $C(\overline\Omega)$, they converge to $\lambda_c^\sigma$ weakly
    on $C(\overline\Omega)$." Lean ([`PLaplace.Paper.lem_tail.translation`](../PLaplace/Paper/Existence/Tail/Translation.lean#L346)): with $e=B(x,Du)\cdot Du$ as in the
    lemma, $F(t):=\int_{\lbrace0<\sigma u<t\rbrace}\phi e\,dx$ is finite and bounded on bounded intervals by the
    second bound in (8.1) and (1.2); since $e=0$ almost everywhere on the level sets of $u$, differences of $F$
    are the band integrals of $u$. Summing the band limits (R5) of $u$ over dyadic bands gives
    $F(N)=N\int\phi\,d\lambda_c^\sigma+o(N)$ for every $\phi\in C(\overline\Omega)$, and for
    $N>\max\lbrace\sigma\tilde c,0\rbrace$ the band integral of $u+\tilde c$ is
    $F(2N-\sigma\tilde c)-F(N-\sigma\tilde c)$. This avoids (8.2), the bounds on negative parts and total
    variations, and the density step.
60. **Lemma 9.2** (Step 5 of its proof). Printed: "the fluxes converge by Lemma 2.1 (ii)". Lean
    ([`PLaplace.Paper.lem_sharp.step5`](../PLaplace/Paper/Uniqueness/Sharp/Step5.lean#L348)): since
    $B(x,DT_ku)=\mathbf 1_{\lbrace\lvert u\rvert<k\rbrace}B(x,Du)+\mathbf 1_{\lbrace\lvert u\rvert\ge k\rbrace}B(x,0)$,
    dominated convergence with $\lvert B(\cdot,Du)\rvert+\lvert B(\cdot,0)\rvert\in L^q$ gives the convergence
    directly.
61. **Lemma 9.3** (its proof). Printed: "By Lemma 8.1 (i), applied to that field, it is
    $\int_{\lbrace N<\lvert u\rvert<2N\rbrace}\lvert Du\rvert^pdx\le C_uN$" followed by a Hölder estimate. Lean
    ([`PLaplace.Paper.transferlem`](../PLaplace/Paper/Uniqueness/Transferlem.lean#L235)): since $Du\in L^1(\Omega)$ by (R1), the band measures of the two fields
    differ by a measure of total variation at most $\lVert P\rVert_\infty\lVert Du\rVert_{L^1}/N\to0$; Lemma 8.1 (i)
    and Hölder's inequality are not needed.

## How the formal proof differs from the paper's proof

The Lean proof follows the paper's argument. Its declarations in [PLaplace/Paper](../PLaplace/Paper) carry
the paper's labels: for example `PLaplace.Paper.lem_compact` is Lemma 5.2, and
`PLaplace.Paper.lem_compact.truncation` is the part of its proof that gives (iii). The differences are items
24–61: in a few places a hypothesis is read in a precise way, an intermediate statement is proved in more
generality, a missing argument is supplied, or a correct printed argument is replaced by a shorter one. The
main difference in route is that the results the paper cites from the literature are proved in Lean, in
[PLaplace/Library](../PLaplace/Library), in the form the proof uses, rather than assumed; see the last
section. One cited fact is avoided rather than proved: because the trace space is realized as a quotient
(item 10), no property of the trace operator on $\partial\Omega$ is used.

## Not formalized

- Corollaries 2 and 3 are not formal statements.
- The identification of the trace space with $W^{1-1/p,p}(\partial\Omega)$ (item 10) is not used by any formal
  statement.
- The remark on conormal data after Theorem 2 is explanatory and is not a formal statement.

The comparison with the renormalized solutions of Dal Maso, Murat, Orsina and Prignet, in the remark after
Theorem 2, is formalized, although it is not one of the eight comparator statements: see item 21.

## Results the paper cites

The paper cites results from the literature (nonlinear potential theory, Sobolev spaces, Radon measures, and
the theory of renormalized solutions recalled in Section 2.7). The Lean proof states each of them in the form
it needs and proves it in [PLaplace/Library](../PLaplace/Library). The table lists them by content, with the
main Lean declarations, all in the namespace `PLaplace`.

| Cited result | Lean declarations |
|---|---|
| Sobolev and Poincaré inequalities on balls; Morrey's estimate | `norm_le_grad_of_memW10_boundedOpen`, `poincare_ball_mean` |
| Representation of bounded functionals on test functions by finite signed Radon measures | `smooth_test_extension_variation`, `Radon.tv_le_liminf` |
| Outer regularity, monotonicity and subadditivity of the capacity; polar Borel hulls; condenser capacities | `Capacity.wholeCap_mono`, `Capacity.wholeCap_eq_iInf_open`, `Capacity.volume_le_wholeCap`, `Capacity.wholeCap_iUnion_le`, `Capacity.exists_polar_borel_superset`, `Capacity.condenser_eq_zeroTraceCap`, `Capacity.condenser_eq_zero_iff` |
| Bi-Lipschitz charts of a Lipschitz domain: pull-back, reflection, extension, density, ambient smooth approximation | `jacobian_inverse_ae`, `integral_chart`, `exists_pullbackEquiv`, `exists_evenReflection`, `exists_boundary_charts`, `exists_inward_shifts`, `exists_density_radius`, `exists_reflection_extension`, `exists_ambient_smooth_approx` |
| Slices of Sobolev functions along a coordinate | `weak_first_curry_test`, `exists_unique_continuous_slice`, `tested_slice_representation`, `tendsto_smooth_tested_slices` |
| Existence of renormalized solutions (Section 2.7) | `DMOP.exists_isTail` |
| Level measures of renormalized solutions (Section 2.7) | `DMOP.isLevel_of_isTail_or_isProduct`, `DMOP.levelDatum_in_dual` |
| Equivalent definitions of renormalized solutions (Section 2.7) | `DMOP.exists_truncationRep`, `DMOP.IsTail`, `DMOP.IsLevel`, `DMOP.energy_and_qe_finite_of_isTail` |
| Compactness, Sobolev and Poincaré inequalities on the domain | `poincare_zero_mean_domain`, `sobolev_sub_mean` |
| Hölder continuous representative for exponents above $n$ | `exists_holder_rep` |
| Dominated subsequences | `exists_dominated_subsubsequence` |
| Representation of the dual of $W^{1,p}$ ((8.17)) | `exists_gradient_density_norm_eq`, `exists_value_gradient_density_norm_eq` |
| Energy measures do not charge polar sets and act by the quasi continuous representative | `Capacity.ae_of_qe_of_diffuse`, `Capacity.integral_eq_of_qe`, `Capacity.tendsto_integral_of_bounded_qe`, `Capacity.exists_smooth_approx_zero`, `Capacity.existsUnique_energyExtension`, `Capacity.diffuse_of_testBound`, `Capacity.energyExtension_apply` |
| Differentiation of measures with respect to the height | `Radon.exists_heightDensity`, `Radon.height_interval_mass`, `Radon.common_right_height_limits` |
| Hölder decay of solutions (De Giorgi–Nash–Moser) | `Positive.exists_holderRep_osc_le` |
| Local testing of superharmonic functions (Section 2.6) | `Testing.truncationRep_of_superharmonic`, `Testing.integral_split_of_ae_eq`, `Testing.integral_test_of_superharmonic` |
| Vague compactness of measures with bounded mass | `Radon.isCompact_mass_le`, `Radon.exists_subseq_vague` |
| Surjectivity of monotone hemicontinuous operators (Browder–Minty) | `exists_zero_of_outward_pairing`, `surjective_of_monotone_hemicontinuous`, `existsUnique_of_strict_monotone_hemicontinuous` |
| The concentrated part of a Riesz measure lives where $u=\infty$ | `exists_finite_wolffEnergy_restrict_compact`, `concentrated_measure_finite_value_eq_zero` |
| Polar sets are $\mathcal H^{n-1}$-null | `Capacity.hausdorff_zero_of_polar`, `Capacity.exists_fine_cover_of_hausdorff_zero` |
| Quasi continuous (precise) representatives | `Capacity.exists_preciseRep`, `Capacity.qe_eq_of_ae_eq`, `Capacity.exists_subseq_qe_tendsto`, `Capacity.condenser_le_of_qe_one` |
| Differentiation of Radon measures | `Radon.ratio_zero_of_singular`, `Radon.exists_density_ratio_of_le` |
| Minimizers of convex functionals on reflexive spaces | `exists_finite_min_of_reflexive` |
| Separation in reflexive duals | `mem_dual_closure_iff_eval_le_iSup`, `dense_dual_submodule_iff_annihilator`, `dense_smooth_density_loads` |
| Chain rule for scalar Lipschitz functions; truncations | `grad_zero_on_null_preimage`, `lipschitz_comp_locJet`, `trunc_locJet` |
| Signed Radon measures; vague and narrow convergence, tightness | `Radon.compact_limsup_of_vague`, `Radon.tight_of_vague_mass`, `Radon.narrow_of_vague_mass` |
| Smooth approximation of measures and loads | `exists_bounded_smooth_approx`, `exists_smooth_density_of_measure_load` |
| Product rule in Sobolev spaces | `bounded_mul_locJet` |
| Local boundedness of subsolutions | `Positive.essSup_posPart_le_mean`, `Positive.upperLevel_energy_le`, `Positive.tendsto_zero_of_level_recurrence` |
| Regularity and Riesz measure of superharmonic functions | `Positive.finiteAE_locLp_of_bSuper`, `Positive.exists_weakGradient_upperCaps`, `Positive.existsUnique_rieszMeasure`, `Positive.measure_ext_of_smoothTests` |
| Superharmonic representatives of supersolutions | `Positive.tendsto_ballInf_lowerRep`, `Positive.lowerRep_of_upperCaps`, `Positive.eq_lowerRep_of_bSuper`, `Positive.super_upperCap_of_bSuper`, `Positive.upperCap_precise` |
| Chain rule for vector-valued compositions | `contDiffOn_comp_locJet` |
| Vitali's convergence theorem | `memLp_of_ui_convergence`, `tendsto_eLpNorm_of_vitali`, `vec_vitali_of_power_tails`, `vec_vitali_below_exponent`, `vec_weak_limit_at_exponent` |
| Weak Harnack inequality | `Positive.weakHarnack` |
| Reflexivity and weak compactness in Sobolev spaces | `reflexive_w1p`, `exists_weakly_convergent_subseq` |
| Lower Wolff bound (Proposition 2.1 (d)) | `exists_wolff_le_value` |
| Upper Wolff bound (Proposition 2.1 (d)) | `tendsto_iInf_of_monotone_on_compact`, `exists_value_le_inf_add_wolff` |

## This copy of the library

The definitions of the main theorems are kept in one module,
[PLaplace/Frozen/Definitions.lean](../PLaplace/Frozen/Definitions.lean), whose text is identical to the
definitions part of the comparator challenge [Comparator/SOLA/Challenge.lean](../Comparator/SOLA/Challenge.lean),
so that Lean generates the same auxiliary declarations on both sides; each of the 46 one-definition files in
`PLaplace/Frozen/Basic`, `Capacity`, `Measure`, `Sobolev`, `Solution` and `Structure` re-exports it. Every
library file therefore sees all the Mathlib imports of the Challenge. One proof had to change for this
reason, compared with the authors' working project: in
[PLaplace/Library/Classical/DominatedSubsequence.lean](../PLaplace/Library/Classical/DominatedSubsequence.lean),
the call `simp [hx]` became `simp only [hx, zero_le_one, le_refl]`. The statement is unchanged, and Lean checks
the new proof.
