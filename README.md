# Stability of subextremal Kerr–Newman black holes

Three manuscripts on the Einstein–Maxwell equations. For the nonlinear exterior problem, start with [Paper III](L11_REGULAR_038/L11_REGULAR_038.pdf). Papers I and II treat physical modes and the linear initial value problem.

| Paper | Manuscript | Version | Pages | LaTeX |
| --- | --- | --- | ---: | --- |
| I | [Physical Mode Stability of Subextremal Kerr–Newman Black Holes](S7_REPAIRED/S7_REPAIRED.pdf) | S7 Repaired | 46 | [Source](S7_REPAIRED/) |
| II | [Linear Stability of the Subextremal Kerr–Newman Exterior for Finite-Regularity Cauchy Data](M14_RADIAL_003/M14_RADIAL_003.pdf) | M14 Radial 003 | 94 | [Source](M14_RADIAL_003/) |
| III | [The Exterior Einstein–Maxwell Problem on Regular Asymptotically Euclidean Kerr–Newman Slices](L11_REGULAR_038/L11_REGULAR_038.pdf) | L11 Regular 038 | 261 | [Source](L11_REGULAR_038/) |

## Declaration of generative AI use

OpenAI’s GPT-6.2 Astra generated the mathematical reconstruction and exposition of all three manuscripts. Each paper includes this disclosure before its references, on page 45 of Paper I, page 93 of Paper II and page 261 of Paper III.

## Scope

**I. Physical modes.** The paper classifies outgoing modes in the closed upper half-plane and identifies the stationary perturbations that remain after quotienting by gauge.

**II. Linear stability.** The paper treats constrained Cauchy data of finite regularity on strictly subextremal backgrounds with zero magnetic charge. It separates gauge and stationary parameter variations from the decaying part of a perturbation.

**III. Nonlinear exterior stability.** The paper treats perturbations on regular horizon-crossing slices, allowing both electric and magnetic charges. It distinguishes the geometry of the initial slice from the asymptotic expansion of the perturbation and studies convergence on compact sets and radiation at the null end.

## Building and verifying the papers

Each directory contains a standalone LaTeX project. With TeX Live, Latin Modern fonts and latexmk installed, run the following command inside the directory of the paper you want to build.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

The output is `main.pdf`. The versioned PDFs are the publication copies. From the repository root, run `sha256sum -c SHA256SUMS` to check the three PDFs and all 70 TeX files. Local builds can differ in metadata, line breaks and font embedding.

Papers I and II retain their archived PDFs and sources. Paper III was rebuilt from the Regular 038 source with the AI disclosure added immediately before the references. Its mathematical source is unchanged. The original 038 PDF had SHA-256 `89b94516a2ce1a63ebab58ab6cc5ce7d4bd86743fe9e2ce1a469832dd4e08c74`. The [checksum list](SHA256SUMS) records the published edition.
