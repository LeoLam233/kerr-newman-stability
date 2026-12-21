# Stability of subextremal Kerr–Newman black holes

**Dehao Lin** · School of Physics, Sun Yat-sen University · [ORCID 0009-0001-4551-8490](https://orcid.org/0009-0001-4551-8490)

This repository collects five research manuscripts on the Einstein–Maxwell equations in the strictly subextremal Kerr–Newman family. The Roman numerals follow the order in which the manuscripts joined the collection. Each PDF has a single LaTeX source file with its bibliography included.

## Where to start

For nonlinear exterior stability, start with **[Paper V, §1.1, Theorem 1.1](https://github.com/LeoLam233/kerr-newman-stability/blob/3f1a05458b4b07a18b88f3b517323b05be2d3d2d/05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.tex#L174-L260)**. Paper V includes the required linear estimates, the initial extension and the geometry of future null infinity. Paper IV can be read independently for the linear Cauchy problem.

| Paper | Manuscript | Pages | Source |
| --- | --- | ---: | --- |
| **V** | [Nonlinear stability of strictly subextremal Kerr–Newman black holes in the Einstein–Maxwell theory](05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.pdf) | 110 | [TeX](05-nonlinear-stability-power-tails/Kerr_Newman_Nonlinear_Stability.tex) |
| **IV** | [Linear stability of strictly subextremal Kerr–Newman black holes for noncompact Cauchy data](04-linear-stability-noncompact/Kerr_Newman_Linear_Stability.pdf) | 45 | [TeX](04-linear-stability-noncompact/Kerr_Newman_Linear_Stability.tex) |

## Other formulations and physical modes

| Paper | Manuscript | Pages | Source |
| --- | --- | ---: | --- |
| I | [Physical Mode Stability of Subextremal Kerr–Newman Black Holes](01-physical-mode-stability/physical-mode-stability.pdf) | 49 | [TeX](01-physical-mode-stability/physical-mode-stability.tex) |
| II | [Linear Stability of the Subextremal Kerr–Newman Exterior for Finite-Regularity Cauchy Data](02-linear-stability/linear-stability.pdf) | 107 | [TeX](02-linear-stability/linear-stability.tex) |
| III | [Nonlinear Exterior Stability of Subextremal Kerr–Newman Black Holes](03-nonlinear-stability/nonlinear-stability.pdf) | 270 | [TeX](03-nonlinear-stability/nonlinear-stability.tex) |

## Choosing a formulation

**Physical modes.** Paper I treats outgoing modes in the closed upper half-plane and describes the stationary quotient by gauge.

**Linear stability.** Paper II treats finite Sobolev regularity on backgrounds with zero magnetic charge. Paper IV allows both background charges and treats smooth data with power decay after subtraction of the comparison fields. It gives a uniform energy estimate on ordinary spacelike slices. Proposition 10.1 identifies the threshold for square integrability of the translation profile in the prescribed gauge.

**Nonlinear stability.** Paper III allows a class of horizon-crossing slices that may be tilted at infinity. It prescribes a power–log expansion with a weighted remainder and obtains decay faster than inverse time squared on fixed compact sets in its late comparison coordinates. Paper V specifies an initial end and assumes weighted derivative bounds without requiring a discrete asymptotic expansion. Equation (1.2) gives its decay estimate on fixed compact spatial annuli. The different data classes, coordinates and norms matter when comparing the rates.

## Lean formalization

**Planned.** The proposed first target is Paper V, Theorem 1.1, including the horizon, null infinity and radiation conclusions. The [target and dependency guide](docs/lean-target.md) identifies the statement, conventions and intermediate results. Formalization has not yet begun.

## Versions and citation

- [Papers I–V](https://github.com/LeoLam233/kerr-newman-stability/releases/tag/papers-v2.0) (`papers-v2.0`) adds Papers IV and V and preserves Papers I–III unchanged.
- [Papers I–III](https://github.com/LeoLam233/kerr-newman-stability/releases/tag/papers-v1.0) (`papers-v1.0`) records the three manuscripts as of 15 December 2026.

Please cite the individual manuscript by author and full title, together with a link to the version used. For a specific result, include the paper number and the theorem or equation number. The numbering restarts in each manuscript.

## Related work

[Uniqueness and classification of smooth stationary Einstein–Maxwell black holes](https://github.com/LeoLam233/einstein-maxwell-black-holes) concerns stationary exteriors, including extremal Kerr–Newman solutions and Majumdar–Papapetrou solutions with multiple centers.

## Generative AI use

Papers I–III report the use of OpenAI’s GPT-6.2 Astra and GPT-6.3 Astra in research and writing. For Papers IV and V, the author used OpenAI models to develop and check mathematical arguments and to draft and revise the manuscripts. Google Gemini also assisted with the review of both manuscripts.
