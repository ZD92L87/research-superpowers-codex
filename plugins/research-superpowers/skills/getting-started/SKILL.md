---
name: getting-started
description: Introduction to the Research Superpowers skills for systematic literature searching and review in Codex — how the workflow fits together, which skill to use for a literature request, and the shared research session structure.
metadata:
  tags: [literature, papers, overview]
  related_skills: [answering-research-questions, searching-literature, evaluating-paper-relevance, building-screening-rubrics, checking-chembl, finding-open-access-papers, traversing-citations, subagent-driven-review, cleaning-up-research-sessions]
---

# Getting Started with Research Superpowers

Research Superpowers gives Codex systematic workflows for **literature searching and review**: finding, screening, and extracting data from published papers. It is NOT for analyzing experimental data or designing experiments.

## Available Skills

- **answering-research-questions** — main orchestration workflow (search → screen → extract → synthesize)
- **searching-literature** — PubMed search with keyword optimization and metadata extraction
- **building-screening-rubrics** — collaborative rubric design with test-driven refinement
- **evaluating-paper-relevance** — two-stage screening (abstract score, then deep dive) and data extraction
- **checking-chembl** — check if medicinal chemistry papers have curated SAR data in ChEMBL
- **finding-open-access-papers** — Unpaywall lookup for free versions of paywalled papers
- **traversing-citations** — Semantic Scholar backward/forward citation traversal
- **subagent-driven-review** — parallel screening for large searches (50+ papers)
- **cleaning-up-research-sessions** — safe cleanup of intermediate files after research completes

## Basic Workflow

When the user asks a **literature search question**:

1. Announce you are using the `answering-research-questions` skill.
2. Parse the query — keywords, data types needed, constraints.
3. Propose a research folder and initialize tracking files.
4. For large searches (50+ papers), consider building a screening rubric first.
5. Search → screen → extract → traverse, reporting progress as you go.
6. Synthesize findings into `SUMMARY.md`.

## Research Session Folders

Each query creates a folder `research-sessions/YYYY-MM-DD-brief-description/` containing:

```text
research-sessions/YYYY-MM-DD-query-description/
├── SUMMARY.md              # Main findings
├── papers-reviewed.json    # Deduplication tracking (DOI → status)
├── papers/                 # Downloaded PDFs and supplementary data
└── citations/              # Citation graph tracking
```

## API Information

- **PubMed E-utilities** — free, no key required; 3 requests/sec without key, 10 with key.
- **Semantic Scholar** — free tier 100 requests per 5 minutes; free API key raises this to 1000.
- **Unpaywall** — free, 100k requests/day; requires the user's real email.
- **ChEMBL** — free, no key required; queried by DOI only.

## Core Principles

- **Precision over breadth** — find papers with specific data, not just topical matches.
- **Test-driven screening** — validate rubrics before bulk processing.
- **Smart traversal** — only follow relevant citations to avoid exponential explosion.
- **Deduplicate aggressively** — track ALL reviewed papers by DOI (even non-relevant ones).
- **Check in regularly** — update the user every few papers, checkpoint every ~50.
- **Reproducible** — save rubrics, queries, and methodology with every research session.

Use the skill whose name best matches the current step of the workflow; the skills are auto-discovered and can be invoked by name.
