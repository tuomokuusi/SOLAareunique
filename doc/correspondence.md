# Correspondence between the paper and the Lean library

Numbers are those of the paper, [arXiv:2612.27173](https://arxiv.org/abs/2612.27173). Every declaration below
is in the namespace `PLaplace` or one of its sub-namespaces, and each is proved without `sorry`.

The table associates each printed statement with the declarations which formalize it. It was read off the
LaTeX labels that the Lean files carry, which are listed in the second column. The association is not a claim
that the two statements are identical word for word: the deliberate differences are in
[deviations.md](deviations.md). What Lean checks is that each declaration is proved as it is stated in Lean.

Two lemmas carry an older label in the Lean comments: Lemma 5.8 is `lem:bdry-E` and Lemma 7.1 is
`lem:poincare`. A label followed by `#…` in a Lean comment names a part or a step of the statement or of its
proof.

## Section 1: definitions and main results

| Paper | Label | Lean | Remarks |
|---|---|---|---|
| Standing assumptions, Section 1.2 | `assec` | [`PLaplace.IsLipschitzDomain`](../PLaplace/Frozen/Definitions.lean#L63), [`PLaplace.SobolevSpace`](../PLaplace/Frozen/Definitions.lean#L236), [`PLaplace.zeroTraceSubspace`](../PLaplace/Frozen/Definitions.lean#L268), [`PLaplace.TraceSpace`](../PLaplace/Frozen/Definitions.lean#L349), [`PLaplace.Paper.sStar_spec`](../PLaplace/Paper/Intro/Assec/Exponents/Spec.lean#L25) | The trace space is the quotient of $W^{1,p}(\Omega)$ by $W^{1,p}_0(\Omega)$ (deviation 10). |
| (1.2), (1.3), (1.4) | `growth`, `hom`, `rate` | [`PLaplace.IsCaratheodory`](../PLaplace/Frozen/Definitions.lean#L90), [`PLaplace.SatisfiesGrowth`](../PLaplace/Frozen/Definitions.lean#L98), [`PLaplace.SatisfiesHomogeneity`](../PLaplace/Frozen/Definitions.lean#L109), [`PLaplace.SatisfiesRate`](../PLaplace/Frozen/Definitions.lean#L121) | |
| $\mathcal M$, $V$, capacity and quasi continuity, Section 1.3 | `datasol` | [`PLaplace.Problem`](../PLaplace/Frozen/Definitions.lean#L72), [`PLaplace.Problem.carrier`](../PLaplace/Frozen/Definitions.lean#L78), [`PLaplace.Problem.testSubmodule`](../PLaplace/Frozen/Definitions.lean#L278), [`PLaplace.capacity`](../PLaplace/Frozen/Definitions.lean#L357), [`PLaplace.IsPolar`](../PLaplace/Frozen/Definitions.lean#L365), [`PLaplace.QuasiEverywhereOn`](../PLaplace/Frozen/Definitions.lean#L370), [`PLaplace.IsQuasiContinuousOn`](../PLaplace/Frozen/Definitions.lean#L376), [`PLaplace.IsQuasiContinuousRep`](../PLaplace/Frozen/Definitions.lean#L384), [`PLaplace.IsQuasiRepOn`](../PLaplace/Frozen/Definitions.lean#L393) | |
| Definition 1, (1.5) | `defdata`, `decdec` | [`PLaplace.IsCapacitaryDecomposition`](../PLaplace/Frozen/Definitions.lean#L419), [`PLaplace.existsUnique_capacitaryDecomposition`](../PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean#L29) | The theorem is the sentence after Definition 1. |
| Definition 2 | `defconv` | [`PLaplace.IsStrictlyConvergent`](../PLaplace/Frozen/Definitions.lean#L462) | |
| Energy measures and their pairing, Section 1.3 | `ssol` | [`PLaplace.trunc`](../PLaplace/Frozen/Definitions.lean#L84), [`PLaplace.IsEnergyMeasure`](../PLaplace/Frozen/Definitions.lean#L435), [`PLaplace.Problem.IsSmoothTest`](../PLaplace/Frozen/Definitions.lean#L409), [`PLaplace.IsEnergyPairing`](../PLaplace/Frozen/Definitions.lean#L447), [`PLaplace.existsUnique_energyPairing`](../PLaplace/Frozen/WellDefined/ExistsUniqueEnergyPairing.lean#L28) | |
| (1.6), the balance condition | `energy-sol` | [`PLaplace.SatisfiesEnergyEquation`](../PLaplace/Frozen/Definitions.lean#L578), [`PLaplace.IsEnergyDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L597), [`PLaplace.IsEnergyNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L610), [`PLaplace.IsNeumannBalanced`](../PLaplace/Frozen/Definitions.lean#L698), [`PLaplace.oneSobolev`](../PLaplace/Frozen/Definitions.lean#L289) | |
| Definition 3 | `defsol` | [`PLaplace.SatisfiesAbsoluteRenormalizedConditions`](../PLaplace/Frozen/Definitions.lean#L493), [`PLaplace.HasTruncatedTraces`](../PLaplace/Frozen/Definitions.lean#L478), [`PLaplace.IsAbsoluteRenormalizedDirichletSolution`](../PLaplace/Frozen/Definitions.lean#L551), [`PLaplace.IsAbsoluteRenormalizedNeumannSolution`](../PLaplace/Frozen/Definitions.lean#L566), [`PLaplace.Paper.IsNormalizedAbsoluteRenormalizedNeumannSolution`](../PLaplace/Paper/Intro/Defsol/NeumannNormalized.lean#L32) | (R3) is `HasTruncatedTraces`; the others are `SatisfiesAbsoluteRenormalizedConditions`. |
| Definition 4, (1.10) | `liftdef`, `lift` | [`PLaplace.IsLiftedSolution`](../PLaplace/Frozen/Definitions.lean#L674), [`PLaplace.existsUnique_liftEnergySolution`](../PLaplace/Frozen/WellDefined/ExistsUniqueLiftEnergySolution.lean#L34) | The theorem states that the function $u_0$ of the definition exists and is unique. |
| Definition 5, (1.11) | `strictdef`, `select` | [`PLaplace.IsStrictEnergyApproximationDirichlet`](../PLaplace/Frozen/Definitions.lean#L707), [`PLaplace.IsStrictEnergyApproximationNeumann`](../PLaplace/Frozen/Definitions.lean#L724), [`PLaplace.Selects`](../PLaplace/Frozen/Definitions.lean#L743) | |
| Theorem 1 | `thm1` | [`PLaplace.absoluteRenormalized_dirichlet_wellPosed`](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedDirichletWellPosed.lean#L46) | |
| Theorem 2 | `thm2` | [`PLaplace.absoluteRenormalized_neumann_wellPosed`](../PLaplace/Frozen/Theorem/AbsoluteRenormalizedNeumannWellPosed.lean#L48) | The solutions are the translates of the normalized one, with both inclusions (deviation 20). |
| Theorem 3 | `thm3` | [`PLaplace.selects_of_sola_dirichlet`](../PLaplace/Frozen/Theorem/SelectsOfSolaDirichlet.lean#L52) | The limit is identified in the statement (deviation 21). |
| Remark after Theorem 2; Theorem 3, the limit is the renormalized solution of Definition 7 | `thm1#homogeneous-dmop`, `thm3#sola-identification` | [`PLaplace.Paper.thm1.homogeneous_dmop`](../PLaplace/Paper/Intro/Thm1/HomogeneousDmop.lean#L91), [`PLaplace.Paper.thm3.sola_identification`](../PLaplace/Paper/Intro/Thm3/SolaIdentification.lean#L58) | Not comparator statements (deviation 21). |
| Theorem 4 | `thm3.d` | [`PLaplace.selects_of_vague_dirichlet`](../PLaplace/Frozen/Theorem/SelectsOfVagueDirichlet.lean#L42) | |
| Theorem 5 | `thm3.n` | [`PLaplace.selects_of_weak_neumann`](../PLaplace/Frozen/Theorem/SelectsOfWeakNeumann.lean#L42) | |

## Sections 2–10 and Appendix A

| Paper | Label | Lean | Remarks |
|---|---|---|---|
| (2.2), (2.3), (2.5) | `eq:charts`, `eq:density`, `eq:poincare` | [`PLaplace.Paper.eq_charts`](../PLaplace/Paper/Prelim/Charts.lean#L21), [`PLaplace.Paper.eq_density`](../PLaplace/Paper/Prelim/Density.lean#L18), [`PLaplace.Paper.eq_poincare`](../PLaplace/Paper/Prelim/Poincare.lean#L32) | |
| Lemma 2.1 | `lem:coercive` | [`PLaplace.Paper.lem_coercive`](../PLaplace/Paper/Prelim/Coercive.lean#L19) | |
| Definition 6 | `def:centered` | [`PLaplace.Paper.SatisfiesCenteredStructure`](../PLaplace/Paper/Prelim/Centered.lean#L20), [`PLaplace.Paper.IsCenteredField`](../PLaplace/Paper/Prelim/Centered.lean#L30), [`PLaplace.Paper.IsCenteredFieldWithRecessionRate`](../PLaplace/Paper/Prelim/Centered.lean#L40) | |
| Lemma 2.2 | `fieldlem` | [`PLaplace.Paper.fieldlem`](../PLaplace/Paper/Prelim/Fieldlem.lean#L117) | |
| Lemma 2.3 | `centerlem` | [`PLaplace.Paper.centerlem`](../PLaplace/Paper/Prelim/Centerlem.lean#L39) | |
| Lemma 2.4 | `lem:chain` | [`PLaplace.Paper.lem_chain`](../PLaplace/Paper/Prelim/Chain.lean#L37) | |
| Lemma 2.5 | `lem:cap-equiv` | [`PLaplace.Paper.lem_cap_equiv`](../PLaplace/Paper/Prelim/CapEquiv.lean#L46) | |
| Lemma 2.6 | `lem:qc` | [`PLaplace.Paper.lem_qc`](../PLaplace/Paper/Prelim/Qc.lean#L47) | Deviations 13, 24, 31. |
| Lemma 2.7 | `lem:finite` | [`PLaplace.Paper.lem_finite`](../PLaplace/Paper/Prelim/Finite.lean#L47) | Deviation 32. |
| Lemma 2.8 | `cap-dec` | [`PLaplace.existsUnique_capacitaryDecomposition`](../PLaplace/Frozen/WellDefined/ExistsUniqueCapacitaryDecomposition.lean#L29), [`PLaplace.Paper.cap_dec.construction`](../PLaplace/Paper/Prelim/CapDec/Construction.lean#L45), [`PLaplace.Paper.cap_dec.carriers`](../PLaplace/Paper/Prelim/CapDec/Carriers.lean#L126), [`PLaplace.Paper.cap_dec.local`](../PLaplace/Paper/Prelim/CapDec/Local.lean#L32) | The last is the form used for Riesz measures (deviation 40). |
| Lemma 2.9 | `lem:strict` | [`PLaplace.Paper.lem_strict`](../PLaplace/Paper/Prelim/Strict.lean#L24) | Deviation 33. |
| Lemma 2.10 | `energylem-measure` | [`PLaplace.Paper.energylem_measure`](../PLaplace/Paper/Prelim/EnergylemMeasure.lean#L54) | |
| Lemma 2.11 | `lem:diff` | [`PLaplace.Paper.lem_diff`](../PLaplace/Paper/Prelim/Diff.lean#L30) | |
| Lemma 2.12 | `energylem` | [`PLaplace.Paper.energylem`](../PLaplace/Paper/Prelim/Energylem.lean#L124) | |
| Lemma 2.13 | `lem:weak` | [`PLaplace.Paper.lem_weak`](../PLaplace/Paper/Prelim/Weak.lean#L35) | |
| Lemma 2.14 | `lem:local-reg` | [`PLaplace.Paper.lem_local_reg`](../PLaplace/Paper/Prelim/LocalReg.lean#L76) | |
| Proposition 2.1 | `thm:potential` | [`PLaplace.Paper.thm_potential`](../PLaplace/Paper/Prelim/Potential.lean#L59) | Deviation 25. |
| Definition 7, (2.26) | `def:DMOP`, `eq:DMOP-structure` | [`PLaplace.IsDMOPRenormalizedSolution`](../PLaplace/Frozen/Definitions.lean#L622), [`PLaplace.Paper.SatisfiesDMOPStructure`](../PLaplace/Paper/Prelim/DMOPStructure.lean#L39) | Deviation 23. |
| Proposition 2.2 | `thm:DMOP` | [`PLaplace.Paper.thm_DMOP`](../PLaplace/Paper/Prelim/ThmDMOP.lean#L130) | |
| Lemma 3.1 | `lem:super` | [`PLaplace.Paper.lem_super`](../PLaplace/Paper/Flux/Super.lean#L54) | |
| Lemma 3.2 | `lem:comp` | [`PLaplace.Paper.lem_comp`](../PLaplace/Paper/Flux/Comp.lean#L133) | |
| Lemma 3.3 | `lem:decay` | [`PLaplace.Paper.lem_decay`](../PLaplace/Paper/Flux/Decay.lean#L119) | |
| Lemma 3.4 | `radilem` | [`PLaplace.Paper.radilem`](../PLaplace/Paper/Flux/Radilem.lean#L50) | |
| Lemma 4.1 | `lem:cv-local` | [`PLaplace.Paper.lem_cv_local`](../PLaplace/Paper/Ratio/CvLocal.lean#L98) | |
| Lemma 4.2 | `lem:setup` | [`PLaplace.Paper.lem_setup`](../PLaplace/Paper/Ratio/Setup.lean#L51) | |
| Lemma 4.3 | `lem:jc` | [`PLaplace.Paper.lem_jc`](../PLaplace/Paper/Ratio/Jc.lean#L160) | |
| Lemma 4.4 | `lem:ratio-id` | [`PLaplace.Paper.lem_ratio_id`](../PLaplace/Paper/Ratio/RatioId.lean#L51) | Deviation 34. |
| Lemma 4.5 | `lem:integr` | [`PLaplace.Paper.lem_integr`](../PLaplace/Paper/Ratio/Integr.lean#L45) | |
| Proposition 4.1 | `ratiop` | [`PLaplace.Paper.ratiop`](../PLaplace/Paper/Ratio/Ratiop.lean#L48) | |
| Proposition 4.2 | `localprop` | [`PLaplace.Paper.localprop`](../PLaplace/Paper/Ratio/Localprop.lean#L154) | |
| (5.1) | `eq:pure-eq` | [`PLaplace.Paper.IsPureEnergySolution`](../PLaplace/Paper/Pure/PureEq.lean#L46) | Deviation 26. |
| Lemma 5.1 | `stablem` | [`PLaplace.Paper.stablem`](../PLaplace/Paper/Pure/Stablem.lean#L257) | |
| Lemma 5.2 | `lem:compact` | [`PLaplace.Paper.lem_compact`](../PLaplace/Paper/Pure/Compact.lean#L46) | Deviation 27. |
| Lemma 5.3 | `lem:Jh` | [`PLaplace.Paper.lem_Jh`](../PLaplace/Paper/Pure/LemJh.lean#L451) | |
| Lemma 5.4 | `lem:dual-approx` | [`PLaplace.Paper.lem_dual_approx`](../PLaplace/Paper/Pure/DualApprox.lean#L88) | |
| Lemma 5.5 | `lem:reduction` | [`PLaplace.Paper.lem_reduction`](../PLaplace/Paper/Pure/Reduction.lean#L252) | |
| Lemma 5.6 | `lem:separation` | [`PLaplace.Paper.lem_separation`](../PLaplace/Paper/Pure/Separation.lean#L41) | |
| Lemma 5.7 | `foldlem` | [`PLaplace.Paper.foldlem`](../PLaplace/Paper/Pure/Foldlem.lean#L77) | |
| Lemma 5.8 | `lem:bdry-E` | [`PLaplace.Paper.lem_bdry_E`](../PLaplace/Paper/Pure/BdryE.lean#L54) | Deviation 28. |
| Lemma 5.9 | `lem:cover` | [`PLaplace.Paper.lem_cover`](../PLaplace/Paper/Pure/Cover.lean#L81) | |
| Lemma 5.10 | `lem:patch` | [`PLaplace.Paper.lem_patch`](../PLaplace/Paper/Pure/Patch.lean#L71) | |
| Proposition 5.1 | `prop:separated` | [`PLaplace.Paper.prop_separated`](../PLaplace/Paper/Pure/Separated.lean#L70) | |
| Proposition 5.2 | `pureprop` | [`PLaplace.Paper.pureprop`](../PLaplace/Paper/Pure/Pureprop.lean#L58) | |
| Lemma 6.1 | `lem:slices` | [`PLaplace.Paper.lem_slices`](../PLaplace/Paper/Loads/Slices.lean#L58) | |
| Proposition 6.1 | `prop:loads` | [`PLaplace.Paper.prop_loads`](../PLaplace/Paper/Loads/Loads.lean#L100) | |
| (7.1) | `eq:a0` | [`PLaplace.Paper.ExcessSectionSetting`](../PLaplace/Paper/Excess/A0.lean#L22) | The standing setting of Section 7. |
| Lemma 7.1 | `lem:poincare` | [`PLaplace.Paper.lem_poincare`](../PLaplace/Paper/Excess/Poincare.lean#L36) | |
| Lemma 7.2 | `energylem-pieces` | [`PLaplace.Paper.energylem_pieces`](../PLaplace/Paper/Excess/EnergylemPieces.lean#L37) | |
| Lemma 7.3 | `sosilem` | [`PLaplace.Paper.sosilem`](../PLaplace/Paper/Excess/Sosilem.lean#L49) | |
| Lemma 7.4 | `lem:good-radii` | [`PLaplace.Paper.lem_good_radii`](../PLaplace/Paper/Excess/GoodRadii.lean#L36) | |
| Lemma 7.5 | `locexlem` | [`PLaplace.Paper.locexlem`](../PLaplace/Paper/Excess/Locexlem.lean#L51) | Deviation 29. |
| (7.22) | `eq:T-hyp` | [`PLaplace.Paper.HasUniformTruncationFluxBound`](../PLaplace/Paper/Excess/THyp.lean#L26) | Assumption (T). |
| Lemma 7.6 | `lem:trunc` | [`PLaplace.Paper.lem_trunc`](../PLaplace/Paper/Excess/Trunc.lean#L74) | |
| Lemma 7.7 | `lem:level` | [`PLaplace.Paper.lem_level`](../PLaplace/Paper/Excess/Level.lean#L129) | |
| Proposition 7.1 | `no-excessp` | [`PLaplace.Paper.no_excessp`](../PLaplace/Paper/Excess/NoExcessp.lean#L59) | |
| Corollary 1 | `Tcor` | [`PLaplace.Paper.Tcor`](../PLaplace/Paper/Excess/Tcor.lean#L42) | |
| Lemma 7.8 | `lem:zero-limits` | [`PLaplace.Paper.lem_zero_limits`](../PLaplace/Paper/Excess/ZeroLimits.lean#L276) | |
| Lemma 8.1 | `lem:tail` | [`PLaplace.Paper.lem_tail`](../PLaplace/Paper/Existence/Tail.lean#L72) | |
| Lemma 8.2 | `lem:trunc-stab` | [`PLaplace.Paper.lem_trunc_stab`](../PLaplace/Paper/Existence/TruncStab.lean#L185) | |
| Proposition 8.1 | `prop:neumann` | [`PLaplace.Paper.prop_neumann`](../PLaplace/Paper/Existence/Neumann.lean#L65) | |
| Lemma 8.3 | `lem:shifted` | [`PLaplace.Paper.lem_shifted`](../PLaplace/Paper/Existence/Shifted.lean#L64) | |
| Lemma 8.4 | `lem:bdry` | [`PLaplace.Paper.lem_bdry`](../PLaplace/Paper/Existence/Bdry.lean#L39) | |
| Proposition 8.2 | `prop:lift` | [`PLaplace.Paper.prop_lift`](../PLaplace/Paper/Existence/Lift.lean#L161) | |
| Lemma 9.1 | `lem:slicing` | [`PLaplace.Paper.lem_slicing`](../PLaplace/Paper/Uniqueness/Slicing.lean#L58) | Deviation 35. |
| Lemma 9.2 | `lem:sharp` | [`PLaplace.Paper.lem_sharp`](../PLaplace/Paper/Uniqueness/Sharp.lean#L304) | |
| Proposition 9.1 | `mainprop` | [`PLaplace.Paper.mainprop`](../PLaplace/Paper/Uniqueness/Mainprop.lean#L57) | |
| Lemma 9.3 | `transferlem` | [`PLaplace.Paper.transferlem`](../PLaplace/Paper/Uniqueness/Transferlem.lean#L235) | |
| Definition 8 | `def:lsa` | [`PLaplace.Paper.IsSolaApproximation`](../PLaplace/Paper/Approximations/Lsa/ApproxData.lean#L55), [`PLaplace.Paper.IsSolaApproximateSolutions`](../PLaplace/Paper/Approximations/Lsa/ApproxData.lean#L73), [`PLaplace.Paper.IsSola`](../PLaplace/Paper/Approximations/Lsa/Sola.lean#L38) | |
| (10.2) | `eq:sc-R` | [`PLaplace.Paper.remainderAction`](../PLaplace/Paper/Approximations/ScR.lean#L61) | |
| Lemma A.1 | `lem:zero-ext` | [`PLaplace.Paper.lem_zero_ext`](../PLaplace/Paper/Appendix/ZeroExt.lean#L69) | |

Corollaries 2 and 3 have no formal counterpart.

## Where the proofs are

- The proofs of the eight main theorems are assembled in [PLaplace/Provider](../PLaplace/Provider), from the
  statements above.
- The statements and proofs of the paper are in [PLaplace/Paper](../PLaplace/Paper), one folder per section:
  `Intro` (Section 1), `Prelim` (Section 2), `Flux` (Section 3), `Ratio` (Section 4), `Pure` (Section 5),
  `Loads` (Section 6), `Excess` (Section 7), `Existence` (Section 8), `Uniqueness` (Section 9),
  `Approximations` (Section 10) and `Appendix` (Appendix A). Files named after a label contain the statement
  with that label, and their subfolders the steps of its proof. A few statements in `Conditional` are proved
  from library results taken as hypotheses, and the files outside it then supply those hypotheses.
- The results the paper cites from the literature are proved in [PLaplace/Library](../PLaplace/Library); see
  the last section of [deviations.md](deviations.md).
