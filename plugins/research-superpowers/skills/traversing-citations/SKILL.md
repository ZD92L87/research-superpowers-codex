---
name: traversing-citations
description: Follow citation networks backward (references) and forward (citing papers) via Semantic Scholar when the user wants related work or asks what cites a paper. Applies relevance filtering and deduplication to avoid exponential growth.
metadata:
  tags: [citations, semantic-scholar, related-work]
  related_skills: [evaluating-paper-relevance, answering-research-questions, subagent-driven-review]
---

# Traversing Citation Networks

Intelligently follow citations backward (references) and forward (citing papers) using the Semantic Scholar API.

**Core principle:** only follow citations relevant to the user's query — filter before traversing to avoid exponential explosion.

## When to Use

- Paper scored ≥ 7 in relevance evaluation
- User asks for related work or "what papers cite this?"
- Building a comprehensive understanding of a topic

**Do NOT traverse:** papers scoring < 7, when already at ~50 papers (check with user first), or when citations look off-topic.

## API Calls

### 1. Get Paper ID by DOI

```bash
curl "https://api.semanticscholar.org/graph/v1/paper/DOI:10.1234/example.2023?fields=paperId,title,year"
```

Save `paperId` — it is required for the references/citations endpoints.

### 2. Backward Traversal (References)

```bash
curl "https://api.semanticscholar.org/graph/v1/paper/abc123def456/references?fields=contexts,intents,title,year,abstract,externalIds&limit=100"
```

Each item has `citedPaper` (with `externalIds` containing DOI/PubMed) plus citation `contexts` and `intents` (e.g., "methodology", "background").

**Relevance scoring for references:**
- Context keywords match the query: +3
- Title keywords match: +2
- Intent is methodology/result: +2
- Recent (< 5 years): +1

Add to queue only if score ≥ 5.

### 3. Forward Traversal (Citations)

```bash
curl "https://api.semanticscholar.org/graph/v1/paper/abc123def456/citations?fields=title,year,abstract,externalIds&limit=100"
```

**Relevance scoring for citing papers:**
- Title keywords match: +3
- Abstract keywords match: +2
- Recent (< 2 years): +2; moderate (2-5 years): +1

Add to queue only if score ≥ 5.

## Deduplication (CRITICAL)

- Check `papers-reviewed.json` before adding any citation to the queue; skip if already processed.
- **Add EVERY evaluated paper to `papers-reviewed.json`, regardless of score** — prevents re-processing from multiple sources.
- Track relationships ONLY in `citations/citation-graph.json`:
  ```json
  {
    "10.1234/example.2023": {
      "references": ["10.5678/ref1.2020"],
      "cited_by": ["10.9012/cite1.2024"]
    }
  }
  ```
  Do not create custom tracking files.

## Queue Processing

```json
{
  "doi": "10.5678/referenced.2020",
  "title": "Referenced Paper",
  "relevance_score": 7,
  "source": "backward_from:10.1234/example.2023",
  "context": "Method citation - describes IC50 measurement protocol"
}
```

Then evaluate with `evaluating-paper-relevance`; if highly relevant (≥ 9), traverse its citations too.

## Smart Traversal Limits

- Only traverse papers scoring ≥ 7; only follow citations scoring ≥ 5.
- Limit traversal depth to 2 levels.
- Check with the user after every 50 papers total.
- Breadth-first: get references + citations for the current paper, filter/score, add high-scoring ones to the queue, repeat.

## Progress Reporting

```text
🔗 Analyzing citations for: "Original Paper Title"
   → Found 45 references, 12 look relevant
   → Found 23 citing papers, 8 look relevant
   → Adding 20 papers to queue
```

## Rate Limiting

- Free tier: 100 requests per 5 minutes; with API key: 1000 per 5 minutes.
- Request multiple fields in one call (`fields=title,abstract,externalIds,year`), use `limit=100`, cache responses.
- On rate limit: wait 5 minutes and tell the user; consider a free API key for higher limits.

## Common Mistakes

- Only adding relevant papers to `papers-reviewed.json` — add EVERY evaluated paper.
- Creating custom analysis files — use only `citation-graph.json` and `SUMMARY.md`.
- Following all citations — filter before adding to the queue.
- Ignoring citation contexts — a citation may be tangential.
- Traversing too deep — limit to 2 levels.
- Only checking references — use both backward and forward traversal.

## Example

```text
1. User asks: "Find selectivity data for BTK inhibitors"
2. Search finds Paper A (score 9, has IC50 data)
3. Traverse Paper A: 12 relevant references + 8 relevant citing papers → queue of 20
4. Evaluate queued papers; extract data; traverse the highly relevant ones
5. Continue until queue empty or user says stop
```
