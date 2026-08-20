---
name: building-screening-rubrics
description: Collaboratively build and validate paper screening rubrics before bulk screening 50+ papers — brainstorm relevance criteria with the user, test against user-judged papers, iterate to at least 80% accuracy, then apply at scale and re-screen when criteria change.
metadata:
  tags: [screening, rubric, test-driven, relevance]
  related_skills: [evaluating-paper-relevance, searching-literature, answering-research-questions]
---

# Building Paper Screening Rubrics

**Core principle:** build screening rubrics collaboratively through brainstorm → test → refine → automate → review → iterate. Good rubrics come from understanding edge cases upfront and testing on real papers before bulk screening.

## When to Use

- New literature search that will screen 50+ papers
- Current rubric misclassifies papers (false positives/negatives)
- Need to define "relevance" before automated screening
- Updating criteria and re-screening cached abstracts

**Do NOT use for:** small searches (<20 papers — manual screening is fine), one-off exploratory searches, or rubrics that already work well.

## Phase 1: Collaborative Rubric Design

### Step 1: Brainstorm Relevance Criteria

Ask domain-agnostic questions:
- **Core concepts:** key terms/concepts, synonyms, terms that should EXCLUDE papers
- **Data types:** quantitative measurements (IC50, expression levels, population sizes), protocols, dataset accessions (GEO, SRA, PDB), code/software, structures, sequences, models — and whether the data must actually appear in the paper
- **Paper types:** primary research vs reviews/meta-analyses vs methods vs clinical trials; preprints acceptable?
- **Relationships & context:** are homologs/analogs/related-disease papers relevant? Must the paper be ABOUT the topic or merely MENTION it?
- **Edge cases:** papers that look relevant but aren't; papers that don't look relevant but are

Document responses in `screening-criteria.json`.

### Step 2: Build the Initial Rubric

Propose scoring logic, e.g.:

```text
Scoring (0-10):
  Keywords Match (0-3): core term +1, core term/synonym +1, related term +1
  Data Type Match (0-4): measurement type +2, dataset/code +1, methods +1
  Specificity (0-3): primary research +3, methods paper +2, review +1
  Special rules: mention of exclusion term → score 0
Threshold: ≥7 relevant, 5-6 possibly relevant, <5 not relevant
```

Present it and ask: "Does this logic match your expectations?"

Save to `screening-criteria.json`:
```json
{
  "version": "1.0.0",
  "created": "2025-10-11T15:30:00Z",
  "keywords": {
    "core_terms": ["term1", "term2"],
    "synonyms": {"term1": ["alt1", "alt2"]},
    "related_terms": ["related1"],
    "exclusion_terms": ["exclude1"]
  },
  "data_types": {
    "measurements": ["IC50", "Ki", "MIC"],
    "datasets": ["GEO:", "SRA:", "PDB:"],
    "methods": ["protocol", "synthesis", "assay"]
  },
  "scoring": {
    "keywords_max": 3,
    "data_type_max": 4,
    "specificity_max": 3,
    "relevance_threshold": 7
  },
  "special_rules": [
    {
      "name": "scaffold_analogs",
      "condition": "mentions target scaffold AND (analog OR derivative)",
      "action": "add 3 points"
    }
  ]
}
```

## Phase 2: Test-Driven Refinement

### 1. Create a Test Set

Search PubMed for ~20 candidate papers, fetch abstracts for 10-15, and present them to the user one at a time for a relevant / not relevant / maybe judgment:

```bash
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=YOUR_QUERY&retmax=20&retmode=json"
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=PMID1,PMID2,...&retmode=xml&rettype=abstract"
```

Record judgments in `test-set.json` until you have 5-10 papers with clear judgments.

### 2. Score Test Papers with the Rubric

Apply the rubric, compare predicted vs user judgment, compute accuracy:

```text
RUBRIC TEST RESULTS (5 papers):
✗ PMID 23456789: Score 4 → not_relevant (user: relevant) ← FALSE NEGATIVE
✗ PMID 56789012: Score 7 → relevant (user: not_relevant) ← FALSE POSITIVE
Accuracy: 60% (3/5 correct) — target: ≥80%
```

For each error, show the score breakdown and hypothesize the fix (e.g., "paper discusses analogs but didn't trigger scaffold_analogs rule", "review paper scored too high on specificity").

### 3. Iterate

Ask the user how to adjust; update `screening-criteria.json` (and `rubric-changelog.md`); re-score the test set. Example fixes: strengthen special-rule triggers, lower review-paper points, add synonym terms.

**Stop iterating when accuracy ≥ 80%** on the test set. If it stays below, add more test papers or simplify the rubric — don't chase 95% forever.

### 4. Bulk Screening

Once validated:
1. Score the full PubMed result set with the rubric.
2. Save all abstracts to `abstracts-cache.json` (keyed by DOI) for re-screening:
   ```json
   {
     "10.1234/example": {
       "pmid": "12345678",
       "title": "Paper title",
       "abstract": "Full abstract text...",
       "fetched": "2025-10-11T16:00:00Z"
     }
   }
   ```
3. Save scores to `papers-reviewed.json` with `rubric_version`.
4. Generate a summary report (papers screened by tier).

### 5. Offline Review and Re-screening

When the user reports misclassifications:
1. Analyze why each occurred.
2. Propose rubric adjustments; update `rubric-changelog.md`.
3. Re-score ALL cached abstracts from `abstracts-cache.json` (no re-fetching).
4. Show a change report (status changes, score diffs, new tier counts).

## File Structure

```text
research-sessions/YYYY-MM-DD-topic/
├── screening-criteria.json      # Rubric definition (weights, rules, version)
├── test-set.json               # Ground truth papers with user judgments
├── abstracts-cache.json        # Full abstracts for all screened papers
├── papers-reviewed.json        # Tracking: DOI, score, status
└── rubric-changelog.md         # History of rubric changes and why
```

## Rubric Design Patterns

**Additive scoring (default):**
```text
score = keyword_matches(0-3) + data_type_matches(0-4) + specificity(0-3)
then apply special rules as bonuses
```

**Domain-specific special rules:**
- Medicinal chemistry: `scaffold_analogs` (+3 for scaffold + analog/derivative/series), `sar_data` (+2 for IC50/Ki/MIC + SAR)
- Genomics: `public_data` (+3 for GEO/SRA/ENA accessions), `differential_expression` (+2 for DEG + RNA-seq/microarray)
- Computational: `code_available` (+3 for github/gitlab/code), `benchmark` (+2 for benchmark/performance/accuracy)

## Common Mistakes

- Skipping test-driven validation — bulk screening without testing leads to mass misclassification.
- Not caching abstracts — re-screening then re-fetches from PubMed and hits rate limits.
- Too few test papers (2-3) — the rubric overfits.
- Over-complex rubrics (10+ boolean rules) — hard to debug and explain.
- Not documenting changes — can't reproduce or learn.
- Setting the threshold too high (95%) — diminishing returns.
- Not saving the rubric with the session.

## Success Criteria

- ≥80% accuracy on a 5-10 paper ground-truth test set.
- User is confident the rubric captures edge cases.
- Special rules documented; all files created; ready for bulk screening.

## Next Steps

- Use the validated rubric in `evaluating-paper-relevance`.
- Parameterize helper scripts with `screening-criteria.json`.
- Re-screen cached papers when criteria change.
