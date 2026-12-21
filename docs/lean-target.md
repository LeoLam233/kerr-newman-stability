# Proposed Lean target for Kerr–Newman stability

**Planned.** The proposed target is Theorem 1.1 of [Paper V](../05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.pdf), with its hypotheses in §1.1. Its [LaTeX source](../05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.tex) supplies the labels below. The following identifiers pin the manuscript of 21 December 2026 for the proposed formalization.

- [Manuscript commit](https://github.com/LeoLam233/kerr-newman-stability/commit/3f1a05458b4b07a18b88f3b517323b05be2d3d2d) `3f1a05458b4b07a18b88f3b517323b05be2d3d2d`
- [Data, hypotheses and Theorem 1.1 at this commit](https://github.com/LeoLam233/kerr-newman-stability/blob/3f1a05458b4b07a18b88f3b517323b05be2d3d2d/05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.tex#L174-L260)
- LaTeX SHA-256 `9c12df89c0b5e1aa02e8ee372d46239fdfe549e6d530068f9e87f53d3adabb6f`
- PDF SHA-256 `eaa6f93e0d17cb7cb3e2465f445e0ebdd225170823c17842090d588b4021102e`

## Statement to preserve

Read the hypotheses preceding the theorem together with its three conclusions and its final paragraph. Equation (1.2) alone captures only one part of the target.

| Part of Paper V | What the formal statement must record |
| --- | --- |
| §1.1 and (1.1) | Fix a strictly subextremal reference and a tail exponent $0<\epsilon<1$. Choose the neighborhood, one finite order $N$ and a smallness threshold before quantifying over admissible nearby members and data. Require smooth constrained data with bounds at all orders, with smallness at the specified order. |
| Exterior stability | Include the specified end, a collar across the horizon, the final frame, coordinate and potential gauge choices, the final parameters and conservation of both charges. Preserve the annulus and derivative quantifiers in (1.2) and the end and energy estimates cited in the theorem. |
| Horizon and null infinity | Distinguish affine completeness of the physical horizon generators, completeness of the generators of the conformal boundary in the specified gauge, and infinite physical affine length for null geodesics reaching finite cuts. |
| Radiation and mass | Include all four translation moments, their flux law (19.6), their limits at both ends, and the two energy tail estimates. |
| Final paragraph | Retain local uniformity at controlled data orders, the dependence on higher norms, and the domain of dependence and compatible inward completion clauses. |

## Conventions

Paper V takes $k=+\tfrac12\mathcal L_n\gamma$ for the future unit normal. [Paper III](../03-nonlinear-stability/nonlinear-stability.tex) takes the opposite sign. It also uses $\mathbf a$ with $\mathbf J=M\mathbf a$ and a different representation of the electromagnetic data. A result imported from Paper III needs an explicit translation of its hypotheses, field conventions and conclusion.

Use a paper identifier together with the LaTeX label. For example, `V/theorem:1.1` and `IV/theorem:1.1` are different targets. So are `V/lemma:15.1` and `V/theorem:15.1`. Record the correspondence to a Lean declaration independently of page numbers.

## Initial dependency map

These are starting points for breaking the proof into statements. Each row can require many lemmas, including results used within proofs and cited from other papers.

| Paper V | Principal task |
| --- | --- |
| §§2–5 | Background, gauge identities, stationary estimates, mode classification and inversion near zero frequency. Compare §§2–5 of Paper IV where useful. |
| §§6–7 | Propagation of the physical constraints, null quadratic terms and the initial extension in Proposition 7.1. |
| §§8–10 | Function spaces, stationary observations and the forward inverse of Proposition 10.1. |
| §§11–15 | Parameters, full differential, observation equation, trace in Lemma 15.1 and right inverse in Theorem 15.1. |
| §§16–17 | Iteration, recovery of the physical equations and ordinary slice estimates. |
| §§18–19 | Conformal end, completeness and the four balance laws. |
| §20 | Null graph, identification with the event horizon and future affine completeness. |

Paper IV is a companion. Its main theorem and the sharp translation threshold in Proposition 10.1 need not be completed as preliminary milestones for Paper V.

## A first verifiable result

Start with the sign calculation in (3.4). Given $M>0$, $d_0>0$, $r_+=M+d_0$ and $r_c>r_+$, prove positivity of the displayed expressions for $\mathcal R''(r_c)$ and $P_+$. Then derive the expressions from the double-root hypotheses, keeping track of each allowed division. Separate these scalar results from the geometric identification of trapped orbits. A second candidate is differentiation of (6.5) at constrained data to obtain (6.7).

## Recording progress

For each mathematical statement record the paper label, the Lean declaration, the dependencies still assumed and the last successful build commit. Distinguish a statement written in Lean, a conditional proof with explicit hypotheses, and a proof whose remaining assumptions have been checked against the paper. Inspect both the declaration type and its axiom dependencies. Keep a separate list of imported mathematical results awaiting proofs.

When development begins, pin the Lean toolchain and library dependencies. See the Lean reference on [Lake workspaces](https://lean-lang.org/doc/reference/latest/Build-Tools-and-Distribution/Lake/) and [axiom inspection](https://lean-lang.org/doc/reference/latest/Axioms/).
