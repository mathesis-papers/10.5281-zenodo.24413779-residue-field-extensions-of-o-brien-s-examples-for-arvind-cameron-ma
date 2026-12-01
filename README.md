# Residue-field extensions of O'Brien's examples for Arvind–Cameron–Ma–Maslova's commuting-graph question

**Authors:** Haobo Ma, Wenlin Zhang

For Arvind–Cameron–Ma–Maslova's Question 4, second sentence, in Section 9, p. 40 of arXiv:2305.07301v5 (27 July 2025), we extend the examples attributed there to Eamonn O'Brien to non-isoclinic groups of order q^6 with isomorphic full commuting graphs for every prime power q = p^f, including characteristic two, using residue-field coordinate charts for Heisenberg groups over two rings of order q^2. Their derived groups are (C_(p^2))^f and (C_p)^(2f). The common graph is chordal and perfect but neither a cograph, a split graph nor a threshold graph; its clique structure and degree distribution are explicit. The case f = 1 answers the posed all-prime question, and abelian factors give examples of every order p^n with n >= 6.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24413780](https://doi.org/10.5281/zenodo.24413780)
- Concept DOI: [https://doi.org/10.5281/zenodo.24413779](https://doi.org/10.5281/zenodo.24413779)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [arvind-commuting-graph-prime-sixth-order](https://mathesis-omega-research.apps.chrono-ai.fun/papers/arvind-commuting-graph-prime-sixth-order?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Residue-field extensions of O'Brien's examples for Arvind–Cameron–Ma–Maslova's commuting-graph question. Mathesis, version 2. https://doi.org/10.5281/zenodo.24413780

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a5ab754b3968a7da271b36fb2b1d878697d70892/D5/S3/FiniteGroups/Heisenberg/CommutingGraphQ4.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a5ab754b3968a7da271b36fb2b1d878697d70892/D5/S3/FiniteGroups/Heisenberg/CommutingGraphQ4.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a5ab754b3968a7da271b36fb2b1d878697d70892/D5/S3/FiniteGroups/Heisenberg/CommutingGraphQ4.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a5ab754b3968a7da271b36fb2b1d878697d70892/D5/S3/FiniteGroups/Heisenberg/CommutingGraphQ4.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
