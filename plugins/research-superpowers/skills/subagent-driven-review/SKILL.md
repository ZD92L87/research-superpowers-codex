---
name: subagent-driven-review
description: Parallelize large literature reviews (50+ papers) with subagents for screening, deep-dive extraction, and citation exploration, then consolidate results centrally. Use when paper sets are large, work is parallelizable, or the main context is getting full.
metadata:
  tags: [subagents, parallel, large-scale-screening]
  related_skills: [evaluating-paper-relevance, traversing-citations, finding-open-access-papers, checking-chembl, answering-research-questions]
---

# Subagent-Driven Literature Review

**Core principle:** a fresh subagent per batch + consolidation between batches = fast parallel screening with quality control. If subagents are unavailable, degrade to sequential processing rather than stalling.

## Environment Degradation (Fallback)

Before spawning subagents, verify the channel works. Degrade to sequential processing if any of these occurs:

- The spawn call fails, or a spawned agent reports it received no task (e.g., "no task payload").
- A spawned agent hangs without output and cannot be interrupted.
- Two consecutive spawn attempts fail to produce usable results.

Degraded mode still completes the review, just slower:

- **Screening:** process papers sequentially in batches — fetch abstracts, score with the rubric, write `papers-reviewed.json` after each batch; keep 500ms delays between PubMed calls.
- **Deep dives:** process papers one at a time, appending findings to `SUMMARY.md` as you go.
- **Citation exploration:** run forward and backward traversal in the main agent, one direction at a time.
- The main agent remains the single writer of `papers-reviewed.json` and `SUMMARY.md` in both modes.

Report the degradation to the user: "Subagent channel unavailable — falling back to sequential screening."

## When to Use

- **Large searches:** 50+ papers to screen
- **Parallelizable work:** papers are independent and can be screened separately
- **Deep dives:** multiple papers need detailed extraction (tables, methods, datasets)
- **Citation exploration:** following citation networks recursively
- **Context management:** main context is getting full

**Do NOT use when:** small searches (<20 papers), real-time visibility into every paper is required, papers need cross-comparison during screening, the task is simple, or the subagent channel is known to be broken (see Environment Degradation).

## Use Cases

### 1. Parallel Paper Screening (Most Common)

```text
Main agent:
1. Splits 100 papers into 5 batches of 20
2. Spawns 5 subagents in parallel (within available concurrency)
3. Each subagent:
   - Fetches abstracts for its batch
   - Scores using the rubric
   - Returns JSON results only (does NOT write shared files)
4. Main agent consolidates into papers-reviewed.json
```

Subagent prompt template:
```text
I need you to screen papers 1-20 from this PMID list for relevance to [QUERY].

PMIDs: [list]

Use the evaluating-paper-relevance workflow to:
1. Fetch the abstract for each PMID
2. Score 0-10 based on keywords [list] and data types [list]
3. Return JSON:
{
  "screened_papers": [
    {"pmid": "12345", "score": 8, "status": "relevant", "reason": "..."}
  ],
  "stats": {"highly_relevant": 3, "relevant": 5, "not_relevant": 12}
}

Do NOT update papers-reviewed.json — return results only.

Rate limiting (CRITICAL — PubMed limits are SHARED across parallel subagents):
- If you are the ONLY subagent running: 500ms delays (2 req/sec)
- If 1 of 2 parallel: 1 second delays; 1 of 3: 1.5s; 1 of 5: 2.5s
- On HTTP 429: wait 5 seconds, then use 5-second delays
```

### 2. Deep Dive on Priority Papers

Spawn one subagent per highly relevant paper (score ≥ 8) to fetch full text (PMC → Unpaywall), extract domain data, and return structured findings. The main agent consolidates into `SUMMARY.md` and updates `papers-reviewed.json`. Dispatch in parallel batches of ~5 or sequentially, consolidating between batches.

### 3. Citation Network Exploration

For each seed paper, spawn two subagents in parallel — one for forward citations, one for backward citations (using `traversing-citations`). Each returns promising PMIDs with scores (≥ 7); the main agent merges, deduplicates, and adds to the screening queue.

## Workflow: Parallel Screening

1. **Plan and split:** load the PMID list, choose batch size (15-25 papers per subagent), track batches with the plan tool.
2. **Dispatch:** spawn all subagents in parallel, one per batch, up to the available concurrency.
3. **Collect:** wait for completion; validate that all PMIDs were screened and JSON is well-formed.
4. **Consolidate:** merge results, remove duplicates, sort by score, add ALL papers to `papers-reviewed.json` with `"screened_by": "subagent"` and a source/batch tag.
5. **Quality review:** check scoring consistency across batches (a batch with a wildly different hit rate may indicate inconsistent rubric application); re-screen problematic batches.
6. **Generate summary:** build `SUMMARY.md` from consolidated results with statistics.
7. **Optional deep dive:** for score ≥ 8 papers, dispatch deep-dive subagents (sequential or batched).

## Consolidation Patterns

- **JSON aggregation:** subagents return structured JSON; the main agent merges, sorts by score, and writes tracking files.
- **Progressive consolidation:** dispatch → wait → consolidate, one subagent at a time (incremental progress, slower).
- **Batch consolidation:** dispatch N subagents in parallel, wait for all, consolidate, repeat (balance of speed and manageability).

**Rule: subagents NEVER write shared tracking files** — they return results only; the main agent is the single writer. This avoids conflicts.

## Common Mistakes

- Spawning subagents sequentially when parallel is possible.
- Continuing to spawn after repeated failures — degrade to sequential after 2 failed attempts.
- Subagents updating tracking files directly — causes conflicts.
- Inconsistent scoring — provide the full rubric in every prompt.
- No quality review of consolidated results.
- Too many parallel subagents — keep to 5-10 max (or the environment's concurrency limit).
- Forgetting shared API rate limits — include delay guidance in prompts.
- No source tracking — add batch/source fields so provenance is clear.
- Overlapping batches — split PMID lists with no overlap.

## Cost Considerations

- Screening 20 papers: ~10-15K tokens per subagent; deep dive: ~5-10K; citation exploration: ~8-12K.
- Parallel screening is faster but more expensive; use it for time-sensitive or large work.
- Cost-saving strategies: subagents only for 50+ papers; sequential deep dives so findings can be reviewed progressively.

## Decision Tree

```text
Literature review task?
├─ <20 papers → screen manually (no subagents)
├─ 20-50 papers → subagents only if time-sensitive (2-3 batches)
└─ 50+ papers → parallel subagents if the channel works; otherwise sequential batches (see Environment Degradation)
```

## Stopping Criteria for Citation Exploration

- Max depth (e.g., 3 levels), max total papers (e.g., 200), diminishing returns, or a time/cost budget.

## Next Steps

1. Review consolidated results for quality and consistency.
2. Identify gaps — any expected papers missing?
3. Deep dive on highly relevant papers.
4. Generate the final summary with statistics and key findings.
