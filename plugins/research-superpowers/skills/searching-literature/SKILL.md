---
name: searching-literature
description: Search PubMed and fetch paper metadata when the user wants to find scientific papers, publications, or studies, or when starting a literature review. Covers query construction, E-utilities endpoints, result parsing, and rate-limit handling.
metadata:
  tags: [pubmed, literature-search, papers]
  related_skills: [evaluating-paper-relevance, answering-research-questions]
---

# Searching Scientific Literature

Search PubMed using optimized queries, extract metadata, and prepare papers for relevance evaluation.

**Core principle:** cast a wide enough net to find relevant papers, but use targeted keywords to keep results manageable.

## Search Strategy

### 1. Parse the User Query

Extract:
- **Keywords** — main concepts (e.g., "BTK inhibitor", "selectivity", "kinase")
- **Data types** — what the user needs (IC50 values, methods, structures, results)
- **Constraints** — date ranges, journals, authors
- **Synonyms** — alternative terms (e.g., "Bruton's tyrosine kinase" = "BTK")

### 2. Construct the PubMed Query

- `AND` — narrow (must have both terms)
- `OR` — broaden (either term)
- `NOT` — exclude

Field tags: `[Title/Abstract]`, `[Title]`, `[Author]`, `[Journal]`, `[Date]`.

Examples:
```text
"BTK inhibitor"[Title/Abstract] AND selectivity[Title/Abstract]
("kinase inhibitor" OR "protein kinase") AND (selectivity OR "off-target")
```

### 3. Execute the Search

```bash
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=BTK+inhibitor+selectivity&retmax=100&retmode=json&sort=relevance"
```

Parameters: `db=pubmed`, `term=` (URL-encode spaces as `+`), `retmax=100` (start with 100), `retmode=json`, `sort=relevance` (or `pub_date` for newest).

Response contains `esearchresult.idlist` (PMIDs) and `count`.

### 4. Fetch Paper Metadata

```bash
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=12345678,87654321&retmode=json"
```

Extract title, authors, journal, publication date, PMID, and DOI (from `articleids` where `idtype` is `doi`). If DOI is missing, use PMID as the fallback identifier.

Use `efetch.fcgi?db=pubmed&rettype=abstract&retmode=xml` when you need full abstract text (esummary abstracts can be truncated).

## Output Format

Save results to `initial-search-results.json` as paper objects:

```json
[
  {
    "pmid": "12345678",
    "doi": "10.1234/example.2023",
    "title": "Selective BTK inhibitors for autoimmune diseases",
    "authors": ["Smith J", "Doe A"],
    "journal": "Nature Chemical Biology",
    "year": "2023",
    "abstract": "We developed a series of...",
    "source": "pubmed_search"
  }
]
```

## Error Handling

**Rate limits (CRITICAL — shared across all processes/subagents):**
- No API key: 3 requests/second; with key: 10 requests/second.
- Single agent: use 500ms delays between requests (350ms causes ~20% HTTP 429s in practice).
- Parallel subagents must share the limit: 2 parallel → 1s each; 3 → 1.5s; 5 → 2.5s. Formula: `delay = (num_parallel / rate_limit) + safety_margin`.
- On HTTP 429: wait 5 seconds, then resume with doubled delays.

**Empty results:** broaden terms, remove field tags, check spelling, add synonyms with OR.

**Too many results (>500):** add specific terms, use field tags, add date constraints, or split into sub-queries.

## Integration

1. Save results to `initial-search-results.json`.
2. Evaluate each paper with `evaluating-paper-relevance`.
3. Track every paper in `papers-reviewed.json` (DOI key, PMID fallback).

## Quick Reference

| Task | Command |
|------|---------|
| Search PubMed | `curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=QUERY&retmax=100&retmode=json"` |
| Get metadata | `curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=PMID1,PMID2&retmode=json"` |
| Get abstracts | `curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=PMID&rettype=abstract&retmode=xml"` |

## Common Mistakes

- **Too narrow:** only 5 results → use OR, remove constraints.
- **Too broad:** 5000 results → add AND terms, use field tags.
- **Missing abstracts:** use efetch, not esummary, for full abstract text.
- **DOI not found:** older papers often lack DOIs — use PMID as fallback.
- **Rate limiting:** add delays; parallel work must divide the shared budget.

After searching, announce "Found N papers matching query" and begin evaluation with `evaluating-paper-relevance`.
