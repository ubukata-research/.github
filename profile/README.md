# Ubukata Research

**Independent Research Archive in Mathematics, Theoretical Computer Science, Physics, Statistics, and Formal Philosophy**  
独立研究者・生形統也（Touya Ubukata, Kawasaki, Japan）の研究アーカイブ

- **Contact**: `touya18.u@gmail.com`
- **GitHub Organization**: https://github.com/ubukata-research
- **Archival Principle**: One paper = One dedicated repository + One dedicated Zenodo DOI

---

## Research Scope / 研究領域

This organization hosts self-contained manuscripts and reproducible computational / formal verification artifacts (Lean 4, Python, C++, Rust, GAP) across:

- **Combinatorics, Discrete Mathematics & Number Theory**: Elevating graphs, transfer systems on finite lattices, order polytopes, combinatorial designs, group testing, exact covering systems.
- **Equivariant Algebra & Finite Groups**: Linear isometries operads, incomplete Mackey functors, saturated transfer systems, subgroup-lattice invariants.
- **Quantum Information & Mathematical Physics**: Matrix product states, tensor networks, bond-dimension asymptotics, algebraic matrix pencils.
- **Theoretical Computer Science, Distributed Computing & Formal Logic**: Table reconstruction complexity, parameterized counting, proof labeling schemes, state synchronization, computability, finite model theory.
- **Probability, Statistics, Decision Theory & Survey Methodology**: Exchangeable mixtures, minimax estimation, psychometrics & knowledge spaces, random utility models, official statistics & ecological reserve auditing.
- **Formal Philosophy, Concept Formation & Mathematical Linguistics**: Arithmetic encodings of learning rules, affective freedom, formal semantics & pragmatics, phonological & musical structures.

---

## Repository & Publication Standards / 公開・再現性ポリシー

1. **One Paper, One Repository (`1論文1リポジトリ`)**  
   Each manuscript—whether a standalone paper or a consolidated multi-part study—is archived in its own dedicated repository with `CITATION.cff`, dual licensing (`MIT` for code / `CC BY 4.0` for manuscripts), and SHA-256 verified supplementary artifacts (`SHA256SUMS.txt`). Upon public release, each repository receives a permanent **Zenodo DOI** linked directly to its GitHub Release.
2. **Canonical English Edition + Non-Canonical Japanese Reference (`英語版正本・参考用日本語版`)**  
   Every paper repository provides:
   - `paper/en/` — **Canonical English version** (authoritative for all definitions, proofs, and citations).
   - `paper/ja/` — **Non-canonical Japanese reference translation**（理解補助用の参考日本語版；学術上の正本は英語版）.
3. **Double-Anonymous Review Integrity (`ダブルブラインド査読の保護`)**  
   Repositories for manuscripts undergoing double-blind peer review are kept **Private** until acceptance or permitted preprint release, and are omitted from public listings during review.
4. **Generative AI Transparency (`生成AI利用の透明性`)**  
   Initial research ideas, problem formulation, and mathematical direction are the author's own. Where generative AI tools (ChatGPT, OpenAI Codex, Gemini) assisted with mathematical refinement, proof organization/checking, verification script drafting, or copy-editing, the exact scope is transparently disclosed in each manuscript, and the author independently verifies and takes full responsibility for all contents.

---

## Public Works（公開リポジトリ）

| Status | Work | Focus | Repository & DOI |
| :--- | :--- | :--- | :--- |
| Author Preprint (Submitted Dec 2026) | *Maximum Cliques in Elevating Graphs of Boolean and Subspace Lattices* | Extremal combinatorics, Boolean & subspace lattices, transfer systems | [paper-maximum-cliques-elevating-graphs](https://github.com/ubukata-research/paper-maximum-cliques-elevating-graphs)<br>[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25685888.svg)](https://doi.org/10.5281/zenodo.25685888) |

Additional manuscripts and verification packages are made public incrementally upon preprint or publication release.

---

## Verification & Reproducibility Quickstart

Repositories containing computational or formal checks include a `SHA256SUMS.txt` integrity manifest alongside self-contained reproduction entry points (`verify.py` / `run_checks.py`, Lean 4 `.lean` sources, and `README.md`).
