_Created: 13-06-2026 · Last updated: 28-12-2026_

# Changelog

All notable changes to AMAR are documented here.

This repository does not currently publish versioned release notes. Entries use
dated maintenance snapshots; keep upcoming work under [Unreleased] until it is
ready for a dated entry.

## [Unreleased]

### Added
- Added `scripts/amar_graph.py` + committed outputs (`analysis/amar_syngraph_metrics.json`,
  `amar_syngraph_nodes.tsv`, `amar_syngraph_edges.tsv.gz`): the Amarakośa as a synonymy
  graph (H6057) — 9,027 lemma nodes, 28,391 edges, giant component 55%, exact diameter 23
  (iFUB), MW headword coverage 91.6%, transitivity 0.880 vs 0.0060 degree-preserving null
  (146× thesaurusness lift). Report: `docs/AMAR_SYNONYM_GRAPH.md`.

### Fixed
- Corrected the license record from `CC-BY-SA-4.0` to GNU General Public License
  v2.0 (GPL-2.0) in `README.md`, `CLAUDE.md`, `CITATION.cff`, and `index.html`,
  matching the repository `LICENSE` (GPL v2, present since the initial commit
  `7d064f3`, 30-01-2024) — issue #8 / H9322.

## [1.0.0] - 2026-06-13

### Added
- Added this changelog so repository-level changes have a stable home.
- Recorded the current repository purpose: The AMAR repository converts the Amarakośa (Nāmaliṅgānuśāsana) of Amarasiṃha from its OCR Devanagari source into the Cologne Digital Sanskrit Lexicon (CDSL) plain-text format.

### Recent Git History
- 2026-05-29 docs: initial README and CLAUDE.md; full issue triage (labels, milestones, projects)
- 2026-05-16 docs(cff): enrich with publication-year + author from inventory (n/a, Amarasiṃha (anc.))
- 2026-05-15 Add CLAUDE.md with codebase guidance for Claude Code
- 2024-01-30 gender info listed
- 2024-01-30 readme update

_Dr. Mārcis Gasūns_
