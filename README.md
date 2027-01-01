# Optimal three-action count matrices for Goto and Sano’s all-rebel game on four equal parts of size at least four

**Authors:** Haobo Ma, Wenlin Zhang

For Goto and Sano’s all-rebel game (arXiv:2612.25267v1, §4, p. 11), the degree bounds of Lo, Treglown and Zhao (6 July 2021, arXiv:2107.02370v1, Propositions 4.1 and 5.1) give three-action utility 3s − 2⌈3s/4⌉ on four equal parts of size s ≥ 1. We show that a uniform defect bound below all four part sizes forces two pairs of parts and a common action, even for unequal sizes. For equal sizes we count the labeled part-by-action matrices meeting any such bound. At the optimum for s ≥ 4 the counts are 18, 90, 270 and 648 for s congruent to 0, 1, 2 and 3 modulo four, respectively.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25852034](https://doi.org/10.5281/zenodo.25852034)
- Concept DOI: [https://doi.org/10.5281/zenodo.25852033](https://doi.org/10.5281/zenodo.25852033)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [goto-sano-four-part-all-rebel](https://mathesis-omega-research.apps.chrono-ai.fun/papers/goto-sano-four-part-all-rebel?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Optimal three-action count matrices for Goto and Sano’s all-rebel game on four equal parts of size at least four. Mathesis, version 1. https://doi.org/10.5281/zenodo.25852034

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/c2486bed77d3cf411c743e0a4b0cb3eb5abad0d3/D5/S3/Combinatorics/Graph/Coloring/GotoSanoFourPartThreshold.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/c2486bed77d3cf411c743e0a4b0cb3eb5abad0d3/D5/S3/Combinatorics/Graph/Coloring/GotoSanoFourPartThreshold.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/c2486bed77d3cf411c743e0a4b0cb3eb5abad0d3/D5/S3/Combinatorics/Graph/Coloring/GotoSanoFourPartThreshold.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/c2486bed77d3cf411c743e0a4b0cb3eb5abad0d3/D5/S3/Combinatorics/Graph/Coloring/GotoSanoFourPartThreshold.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/c2486bed77d3cf411c743e0a4b0cb3eb5abad0d3/D5/S3/Combinatorics/Graph/Coloring/GotoSanoFourPartThreshold.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
