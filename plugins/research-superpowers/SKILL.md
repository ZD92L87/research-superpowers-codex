---
name: research-superpowers
description: Systematic literature search and review in Codex. Routes literature requests to the right workflow — searching PubMed, screening and scoring papers, extracting data, traversing citations, checking ChEMBL, finding open-access papers, or cleaning up research sessions.
metadata:
  tags: [literature, papers, pubmed, citations, research]
  related_skills: [getting-started, answering-research-questions, searching-literature, evaluating-paper-relevance, building-screening-rubrics, checking-chembl, finding-open-access-papers, traversing-citations, subagent-driven-review, cleaning-up-research-sessions]
---

# Research Superpowers for Codex

This is the root entry for the Research Superpowers skill set: systematic workflows for **literature searching and review** — finding papers, screening them for relevance, extracting specific data, traversing citation networks, and synthesizing findings.

Use the narrowest matching skill:

- Any literature research question, from query to synthesized findings:
  read `skills/answering-research-questions/SKILL.md`.
- New to the skill set, or unsure which workflow applies:
  read `skills/getting-started/SKILL.md`.
- Searching PubMed / finding candidate papers:
  read `skills/searching-literature/SKILL.md`.
- Scoring papers and extracting data from promising ones:
  read `skills/evaluating-paper-relevance/SKILL.md`.
- Defining and validating relevance criteria before screening 50+ papers:
  read `skills/building-screening-rubrics/SKILL.md`.
- Checking if a medicinal chemistry paper has curated SAR data:
  read `skills/checking-chembl/SKILL.md`.
- Finding free versions of paywalled papers:
  read `skills/finding-open-access-papers/SKILL.md`.
- Following references and citing papers:
  read `skills/traversing-citations/SKILL.md`.
- Parallel screening of large paper sets with subagents:
  read `skills/subagent-driven-review/SKILL.md`.
- Tidying a completed research session:
  read `skills/cleaning-up-research-sessions/SKILL.md`.

## Core Principles

- **Precision over breadth** — find papers with the specific data the user needs, not just topically related papers.
- **Track everything** — maintain a research session folder with `papers-reviewed.json` (deduplication, keyed by DOI with PMID fallback), `SUMMARY.md`, and `citations/citation-graph.json`.
- **Check in regularly** — report progress every few papers, checkpoint with the user every ~50 papers.
- **Reproducible** — save queries, rubrics, and methodology with each research session.
- **Scope** — these skills find and review published literature; they do not analyze experimental data or design experiments.

All research workflows share the same session folder structure under `research-sessions/YYYY-MM-DD-brief-description/`.
