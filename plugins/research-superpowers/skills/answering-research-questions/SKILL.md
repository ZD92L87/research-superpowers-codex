---
name: answering-research-questions
description: Orchestrate a systematic literature review when the user asks a research question about scientific literature — parse the query, search PubMed, screen and score papers, traverse citations, and synthesize findings into a research session folder. Use for requests like "find papers about...", "what is known about...", or data-heavy literature questions.
metadata:
  tags: [literature-review, orchestration, research]
  related_skills: [searching-literature, evaluating-paper-relevance, building-screening-rubrics, checking-chembl, finding-open-access-papers, traversing-citations, subagent-driven-review, cleaning-up-research-sessions]
---

# Answering Research Questions

Orchestrate the complete research workflow from query to findings.

**Core principle:** systematic, trackable, comprehensive. Search → Evaluate → Traverse → Synthesize.

Announce at the start: "I'm using the Answering Research Questions skill to find [specific data] about [topic]."

## Phase 1: Parse the Query

Extract from the user's request:
- **Keywords** — main concepts, synonyms, related terms
- **Data types needed** — specific measurements (IC50, KD, EC50), methods/protocols, structures/sequences, results
- **Constraints** — date ranges, compounds/targets, organisms/systems, publication types

Ask clarifying questions when needed, including: "What email address should I use for Unpaywall API requests?" (required for finding open-access papers).

## Phase 2: Initialize the Research Session

🔴 CHECKPOINT — present the proposed folder name and structure to the user; WAIT for confirmation before creating files or starting the search.

🔴 CHECKPOINT — if a session folder for the same query already exists, show the user its state and ask: continue it, start fresh, or review existing results only. Never auto-continue an existing session.

Propose and create the folder `research-sessions/YYYY-MM-DD-brief-description/` (e.g., `research-sessions/2025-10-11-btk-inhibitor-selectivity/`) with `papers/` and `citations/` subdirectories.

Initialize these files:

**`papers-reviewed.json`** — deduplication/tracking keyed by DOI (PMID fallback):
```json
{}
```

**`citations/citation-graph.json`**:
```json
{}
```

**`SUMMARY.md`** — starts with the research query, keywords, data types sought, scoring rubric summary, and empty sections for Highly Relevant (≥ 8), Relevant (7), Possibly Relevant (5-6), Search Progress, and Key Findings.

**CRITICAL: always use clickable markdown links for DOIs and PMIDs** — `[10.1234/example](https://doi.org/10.1234/example)`, `[12345678](https://pubmed.ncbi.nlm.nih.gov/12345678/)`.

For large searches (>100 papers), add auxiliary files (`README.md`, `TOP_PRIORITY_PAPERS.md`, `evaluated-papers.json`). For small searches (<50 papers), stick to the core files.

## Phase 3: Search Literature

Use `searching-literature`:
1. Construct a PubMed query from the keywords.
2. Execute the search (start with 100 results).
3. Save results to `initial-search-results.json`.
4. Report: "🔎 Found N papers matching query."

## Phase 4: Evaluate Papers

Use `evaluating-paper-relevance` for each paper:
1. Check `papers-reviewed.json` — skip if already processed.
2. Score the abstract (0-10).
3. If score ≥ 7: deep dive (full text, extraction).
4. Extract findings to `SUMMARY.md`; download PDFs/supplementary data.
5. **Add EVERY paper to `papers-reviewed.json`, regardless of score** — prevents re-review.
6. If score ≥ 7, traverse citations (Phase 5).

Report progress for EVERY paper:
```text
📄 [15/100] Screening: "Paper Title"
   Abstract score: 8 → Fetching full text...
   ✓ Found IC50 data for 8 compounds
   → Added to SUMMARY.md
```

Give a summary update every 10 papers.

## Phase 5: Traverse Citations

Use `traversing-citations` for papers scoring ≥ 7:
1. Fetch references (backward) and citations (forward) via Semantic Scholar.
2. Filter for relevance (score ≥ 5).
3. Add to the processing queue and evaluate (return to Phase 4).

## Phase 6: Checkpoint

Check after every 50 papers reviewed, every 5 minutes of processing, or when the queue is exhausted. Ask the user: continue, stop and finalize, or show a summary first.

## Phase 7: Synthesize Findings

When stopping:
1. Review `SUMMARY.md`, organize by relevance and topic.
2. Extract key findings grouped by data type (e.g., IC50 values by compound, selectivity patterns, methods, gaps identified).
3. Update search progress statistics.
4. For large sessions (>50 papers), consider a synthesis script that reads `evaluated-papers.json` and generates the summary consistently.

## Phase 8: Final Consolidation

**Always consolidate at the end:**

1. **Create `relevant-papers.json`** — filter `papers-reviewed.json` to score ≥ 7:
   ```json
   {
     "10.1234/example1.2023": {
       "pmid": "12345678",
       "title": "Paper title",
       "status": "highly_relevant",
       "score": 9,
       "source": "pubmed_search",
       "timestamp": "2025-10-11T16:00:00Z",
       "found_data": ["IC50 values", "synthesis methods"],
       "chembl_id": "CHEMBL1234567"
     }
   }
   ```
2. **Enhance `SUMMARY.md`** with a methodology section at the top: search strategy (keywords + PubMed query), screening methodology (rubric + threshold), results statistics (papers screened by tier, data extracted, citation traversal), key findings summary, file inventory, and reproducibility notes.
3. Report the final stats and file locations to the user; optionally offer `cleaning-up-research-sessions`.

## Workflow Checklist

Track these steps with the plan tool:
- [ ] Parse user query (keywords, data types, constraints)
- [ ] 🔴 Confirm research folder with user before creating
- [ ] Initialize tracking files
- [ ] Search PubMed with `searching-literature`
- [ ] Evaluate each paper with `evaluating-paper-relevance`
- [ ] Traverse citations with `traversing-citations` for relevant papers
- [ ] Report progress regularly; checkpoint every 50 papers / 5 minutes
- [ ] Synthesize findings and enhance `SUMMARY.md` with methodology
- [ ] Create `relevant-papers.json`
- [ ] Final report with stats and file locations

## Error Handling

- **No results:** broaden keywords, remove constraints, check spelling, add synonyms.
- **API rate limiting:** report "⏸️ Rate limited, waiting...", wait, resume automatically.
- **Full text unavailable:** note in `SUMMARY.md`, continue abstract-only, flag for manual retrieval if highly relevant.
- **Too many results (>500):** suggest narrowing; process the first 100 and ask whether to continue.

## User Communication (CRITICAL)

**Never work silently.** Report every paper briefly (`📄 [N/Total] Title... Score: X`), summarize every 5-10 papers, report findings immediately, and ask before changing direction. Be specific: "Found IC50 = 12 nM for compound 7 (Table 2)", not "Found data". Report blockers immediately (paywalls, rate limits).

## Success Criteria

- All relevant papers found and evaluated; no duplicate processing.
- Specific data extracted and organized; citations followed systematically.
- Clear `SUMMARY.md` with actionable findings; user questions answered with evidence.

## Next Steps

- User reviews `SUMMARY.md` and `relevant-papers.json`.
- Optionally run `cleaning-up-research-sessions`.
- May request deeper dives, follow-up searches, or archiving.


