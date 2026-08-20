---
name: research-superpowers
description: Systematic literature search & review in Codex. Routes "find papers", "literature review", "what is known about", PubMed, citation, and open-access requests to the matching research-superpowers skill.
metadata:
  tags: [literature, papers, pubmed, citations]
  related_skills: [getting-started, answering-research-questions, searching-literature, evaluating-paper-relevance, building-screening-rubrics, checking-chembl, finding-open-access-papers, traversing-citations, subagent-driven-review, cleaning-up-research-sessions]
---

# Research Superpowers for Codex

Literature search & review. Route to the narrowest matching skill under `skills/`; announce the chosen skill before reading it.

## Routing

| 请求类型 | 路由到 |
|---|---|
| "Find papers on X with IC50/data"; full multi-step review | `answering-research-questions` |
| Unsure / new to the workflow | `getting-started` |
| "Search PubMed for X" / build a paper list | `searching-literature` |
| "Does this paper contain data/method?" / screen & extract | `evaluating-paper-relevance` |
| Define relevance criteria before screening 50+ | `building-screening-rubrics` |
| "Is this med-chem paper in ChEMBL?" | `checking-chembl` |
| Paywalled full text → free version | `finding-open-access-papers` |
| "Which papers cite DOI X?" / related work | `traversing-citations` |
| 50+ papers, parallel screening | `subagent-driven-review` |
| "Clean up the research folder" | `cleaning-up-research-sessions` |

## Checkpoints

- 🔴 CHECKPOINT — before starting a research session, screening 50+ papers, or traversing citations: propose the session folder (`research-sessions/YYYY-MM-DD-topic/`) and confirm with the user.
- 🔴 CHECKPOINT — every ~50 papers: stop, report progress, ask whether to continue.

## Failure Handling

Never skip a failure silently.

- No skill matches → read `getting-started`; still unclear → ask the user.
- Multiple skills apply → `answering-research-questions`.
- API rate-limited (PubMed 429) → wait 5 s, double the delay; 3 failures → tell the user, fall back to web search.
- Empty / too many results → broaden / narrow per `searching-literature`.
- Paywalled paper → MUST run `finding-open-access-papers` before giving up.

## Don'ts

- Do NOT skip Unpaywall when full text is paywalled.
- Do NOT create custom tracking files — only `papers-reviewed.json`, `SUMMARY.md`, `citations/citation-graph.json`.
- Do NOT skip papers silently — every screened paper enters `papers-reviewed.json` regardless of score.
- Do NOT proceed past a 🔴 CHECKPOINT without user confirmation.
- Do NOT use these skills for experimental data analysis or study design — decline and redirect.
- Do NOT silently resume an existing research session — confirm with the user first.

## Core Principles

- **Precision over breadth** — find papers with the specific data needed.
- **Track everything** — `papers-reviewed.json` (DOI key, PMID fallback), `SUMMARY.md`, `citation-graph.json`.
- **Reproducible** — save queries, rubrics, and methodology with each session.


