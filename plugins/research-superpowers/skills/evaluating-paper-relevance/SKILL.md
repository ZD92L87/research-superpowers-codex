---
name: evaluating-paper-relevance
description: Screen and evaluate papers from a search when the user needs to know which papers contain specific data, methods, or results. Two-stage process — abstract scoring (0-10) then deep-dive extraction from full text — with tracking in papers-reviewed.json.
metadata:
  tags: [screening, relevance, data-extraction]
  related_skills: [searching-literature, checking-chembl, finding-open-access-papers, traversing-citations, building-screening-rubrics, subagent-driven-review, answering-research-questions]
---

# Evaluating Paper Relevance

Two-stage screening: quick abstract scoring, then a deep dive into promising papers.

**Core principle:** precision over breadth — find papers that actually contain the specific data/methods the user needs, not just topically related papers.

## Choosing Your Approach

- **Small searches (<50 papers):** manual screening with per-paper progress reports; `papers-reviewed.json` + `SUMMARY.md` only.
- **Large searches (50-150 papers):** consider helper scripts (`screen_papers.py` + `deep_dive_papers.py`), `evaluated-papers.json`, `README.md`, `TOP_PRIORITY_PAPERS.md`; consider `subagent-driven-review` for parallel screening.
- **Very large searches (>150 papers):** definitely use the scripted, progressive-enhancement approach and `subagent-driven-review`.

## Stage 1: Abstract Screening (Fast)

**Score 0-10:**
- **Keywords match (0-3):** does the abstract mention key terms relevant to the query?
- **Data type match (0-4):** does it mention the specific information needed — measurements (IC50, expression levels, population sizes), protocols, datasets, structures, sequences, code?
- **Specificity (0-3):** specific to the user's question, or general background/review?

**Decision rules:**
- Score < 5: skip (not relevant)
- Score 5-6: note as "possibly relevant", skip deep dive for now
- Score ≥ 7: proceed to Stage 2

**Report every paper:**
```text
📄 [N/Total] Screening: "Paper Title"
   Abstract score: 8 → Fetching full text...
```

Never screen silently — the user needs to see progress.

## Stage 2: Deep Dive (Thorough)

### 1. Check ChEMBL (for medicinal chemistry papers)

Use `checking-chembl` — query by DOI (`https://www.ebi.ac.uk/chembl/api/data/document.json?doi=$doi`). If found, note the ChEMBL ID + activity count and prefer structured data over PDF parsing.

### 2. Fetch Full Text (try in order)

**A. PubMed Central:**
```bash
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pmc&term=PMID[PMID]&retmode=json"
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=PMCID&rettype=full&retmode=xml"
```

**B. DOI resolution:** `curl -L "https://doi.org/10.1234/example.2023"` — may hit a paywall.

**C. Unpaywall (MANDATORY if paywalled):** use `finding-open-access-papers`:
```bash
curl "https://api.unpaywall.org/v2/DOI?email=USER_EMAIL"
```
Ask the user for their real email if not provided — never use a placeholder. Do NOT skip this step; many paywalled papers have free versions.

**D. Preprints:** bioRxiv (`https://www.biorxiv.org/content/10.1101/{doi}`), arXiv for computational papers.

If still unavailable, note "⚠️ Full text behind paywall — no OA version found" in `SUMMARY.md` and continue abstract-only.

### 3. Scan for Relevant Content

Focus on Methods, Results, tables/figures, and supplementary information. Adapt the search terms to the domain:

```bash
grep -i "IC50\|Ki\|MIC" paper.xml          # medicinal chemistry
grep -i "expression\|FPKM\|RNA-seq" ...    # genomics
grep -i "algorithm\|github\|code" ...      # computational
```

Look for: the specific data requested, detailed methods, statistical analysis, data availability statements, code/data repositories.

### 4. Extract Findings

Create structured extraction (domain-adapted):
```json
{
  "doi": "10.1234/medchem.2023",
  "title": "Novel kinase inhibitors...",
  "relevance_score": 9,
  "findings": {
    "data_found": ["IC50 values for compounds 1-12 (Table 2)", "Selectivity data (Figure 3)"],
    "key_results": ["Compound 7: IC50 = 12 nM", "10-step synthesis, 34% yield"]
  }
}
```

### 5. Download Materials

```bash
curl -L -o "papers/$(echo $doi | tr '/' '_').pdf" "https://doi.org/$doi"
```
Also download supplementary data files when URLs are found.

### 6. Update Tracking Files

**CRITICAL: use ONLY `papers-reviewed.json` and `SUMMARY.md` — no custom tracking files.**

**Add EVERY paper to `papers-reviewed.json`, regardless of score:**
```json
{
  "10.1234/example.2023": {
    "pmid": "12345678",
    "status": "relevant",
    "score": 9,
    "source": "pubmed_search",
    "timestamp": "2025-10-11T10:30:00Z",
    "found_data": ["IC50 values"],
    "has_full_text": true,
    "chembl_id": "CHEMBL1234567"
  }
}
```

Add findings to `SUMMARY.md` with clickable DOI/PMID links and key findings per paper.

## Scoring Rubric

| Score | Meaning | Action |
|-------|---------|--------|
| 0-4 | Not relevant | Skip, brief note |
| 5-6 | Possibly relevant | Note for later, skip deep dive |
| 7-8 | Relevant | Deep dive, extract data, add to summary |
| 9-10 | Highly relevant | Deep dive, extract, follow citations, highlight |

## Helper Scripts (Optional, for >20 papers)

Create `screen_papers.py` and `deep_dive_papers.py` in the session folder:

**Progressive Enhancement Pattern (recommended for 50+ papers):**
- Script 1 (`screen_papers.py`): batch-fetch abstracts, score with the rubric, output `evaluated-papers.json`.
- Script 2 (`deep_dive_papers.py`): read Script 1's output, fetch full text for score ≥ 8, extract domain data, enhance the same JSON.

Benefits: run steps independently, resume after interruption, re-run deep dive without re-scoring abstracts, consistent scoring, fewer API calls. Include rate limiting (500ms between calls for a single script; longer when parallel). Keep scripts with the session for reproducibility.

Do NOT create helper scripts for <20 papers — manual screening is faster.

## Integration with Other Skills

- **Medicinal chemistry:** `checking-chembl` before parsing activity tables (~30-40% of such papers have ChEMBL data).
- **Paywalled full text:** `finding-open-access-papers` (Unpaywall) — mandatory step.
- **After a relevant paper:** `traversing-citations` to find related work.
- **Large sets:** `subagent-driven-review` for parallel screening.

## Common Mistakes

- Not tracking all papers — add EVERY paper to `papers-reviewed.json`.
- Skipping Unpaywall when hitting a paywall.
- Creating unnecessary files for small searches.
- Too strict / too lenient scoring — re-read abstracts carefully; focus on the specific data needed.
- Missing supplementary data — many papers hide key data there.
- Silent screening — report every paper; summarize every 5-10.
- Non-clickable DOIs/PMIDs.
- Re-reviewing papers — always check `papers-reviewed.json` first.

## Quick Reference

| Task | Action |
|------|--------|
| Check if reviewed | Look up DOI in `papers-reviewed.json` |
| Score abstract | Keywords (0-3) + Data type (0-4) + Specificity (0-3) |
| Get full text | PMC → DOI → Unpaywall → Preprints |
| Find data | grep for terms; focus on Methods/Results/Tables |
| Download PDF | `curl -L -o papers/FILE.pdf URL` |
| Update tracking | `papers-reviewed.json` + `SUMMARY.md` |

## Next Steps

- If score ≥ 7: use `traversing-citations`.
- Continue to the next paper; check whether you've hit 50 papers / 5 minutes and ask the user whether to continue.
