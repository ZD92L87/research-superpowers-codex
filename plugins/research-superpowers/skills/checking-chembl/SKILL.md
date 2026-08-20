---
name: checking-chembl
description: Check whether a medicinal chemistry paper has curated bioactivity data in ChEMBL when it describes SAR, compound series, or IC50/MIC/Ki measurements. Queries ChEMBL by DOI and extracts structured activity data instead of parsing PDF tables.
metadata:
  tags: [chembl, medicinal-chemistry, sar, bioactivity]
  related_skills: [evaluating-paper-relevance, answering-research-questions]
---

# Checking ChEMBL for Structured SAR Data

ChEMBL is a manually curated database of ~99,000 medicinal chemistry papers with extracted, standardized bioactivity data. If a paper is in ChEMBL, you can access structured data without parsing PDFs.

**Core principle:** check ChEMBL first for medicinal chemistry papers — curated data is more reliable than table parsing.

## When to Use

- Paper describes medicinal chemistry / drug discovery
- Abstract mentions compound series, SAR, or activity data (IC50, MIC, Ki, EC50, Kd)
- Paper scored ≥ 7 in relevance evaluation, before parsing tables/figures

**When NOT to use:** non-medicinal chemistry papers, reviews without primary data, or papers younger than ~6 months (curation lag).

## API Basics

Base URL: `https://www.ebi.ac.uk/chembl/api/data/` — no authentication required.

**CRITICAL: ChEMBL can ONLY be queried by DOI, not by PMID.** The API returns PMIDs in results but does not accept them as query parameters — PMID queries return 0 results even when the paper is in ChEMBL. If you only have a PMID, fetch the DOI from PubMed first.

## Step 1: Check if Paper Is in ChEMBL

```bash
curl -s "https://www.ebi.ac.uk/chembl/api/data/document.json?doi=10.1021/jm401507s"
```

Response:
```json
{
  "documents": [
    {
      "document_chembl_id": "CHEMBL3120156",
      "doi": "10.1021/jm401507s",
      "title": "Discovery and development of simeprevir (TMC435)...",
      "pubmed_id": 24446688,
      "journal": "J Med Chem",
      "year": 2014,
      "doc_type": "PUBLICATION"
    }
  ],
  "page_meta": {"total_count": 1}
}
```

- `document_chembl_id` — used for the activity query.
- `total_count` = 0 → paper not in ChEMBL.

## Step 2: Get Activity Data Count

```bash
curl -s "https://www.ebi.ac.uk/chembl/api/data/activity.json?document_chembl_id=CHEMBL3120156&limit=1"
```

Read `page_meta.total_count` to report how many bioactivity data points exist. For rich datasets (>20 activities), optionally extract all values:

```bash
curl -s "https://www.ebi.ac.uk/chembl/api/data/activity.json?document_chembl_id=CHEMBL3120156&standard_type=IC50&limit=100"
```

## Step 3: Report and Update Summary

Report the ChEMBL status for every relevant medicinal chemistry paper immediately:

```text
📄 [15/127] Screening: "Discovery and development of simeprevir"
   Abstract score: 9 → Fetching full text...
   ✓ ChEMBL: CHEMBL3120156 (101 activity data points)
```

Add to `SUMMARY.md`: the ChEMBL ID with a link (`https://www.ebi.ac.uk/chembl/document_report_card/CHEMBL3120156/`), the data-point count, and a note about what data is available. If not found, note "Not in ChEMBL" — still valuable information.

Update `papers-reviewed.json`:
```json
{
  "10.1021/jm401507s": {
    "pmid": "24446688",
    "status": "relevant",
    "score": 9,
    "chembl_id": "CHEMBL3120156",
    "chembl_activities": 101,
    "has_structured_data": true
  }
}
```

## Advantages of ChEMBL Data vs PDF Parsing

- Structures already extracted (SMILES), units standardized, values curated and validated
- Machine-readable JSON, queryable by activity type/range
- Linked to assay protocols; no OCR errors

Still fetch full text for context: experimental procedures, synthesis routes, and interpretation.

## Integration with evaluating-paper-relevance

```text
Stage 2: Deep Dive
├─ 1. Fetch Full Text (PMC → DOI → Unpaywall)
├─ 1.5. Check ChEMBL   ← for medicinal chemistry papers
├─ 2. Scan for Relevant Content
└─ 3. Extract Findings
```

If found in ChEMBL, extract structured activity data (faster and more reliable than PDF parsing); if not, proceed with normal evaluation.

## Common Activity Types

| Type | Meaning | Typical units |
|------|---------|---------------|
| IC50 | Half-maximal inhibitory concentration | nM, µM |
| MIC | Minimum inhibitory concentration | µg/mL, nM |
| Ki | Inhibition constant | nM, µM |
| EC50 | Half-maximal effective concentration | nM, µM |
| Kd | Dissociation constant | nM, µM |

Filter with `standard_type=` (e.g., `standard_type=MIC`).

## Coverage

- Well represented: medicinal chemistry papers, SAR studies, lead optimization, major journals (J Med Chem, Bioorg Med Chem, Eur J Med Chem).
- Poorly represented: papers under ~6-12 months old, papers without extractable structures/activities, non-drug-discovery research.
- Typical hit rate: ~30-40% of medicinal chemistry papers; higher for SAR-focused journals.

## Common Mistakes

- **Querying by PMID** — always returns 0 results; use DOI only.
- **Skipping the ChEMBL check** for medicinal chemistry papers — misses structured data that is already extracted.
- **Checking non-medchem papers** — wastes time.
- **Not reporting status** — the user should see ChEMBL results as they happen.
- **Parsing PDFs when the paper is in ChEMBL** — introduces errors and wastes time.

## Quick Reference

| Task | Command |
|------|---------|
| Check if DOI in ChEMBL | `curl "https://www.ebi.ac.uk/chembl/api/data/document.json?doi=DOI"` |
| Get activity count | `curl "https://www.ebi.ac.uk/chembl/api/data/activity.json?document_chembl_id=ID&limit=1"` |
| Get all activities | `curl "https://www.ebi.ac.uk/chembl/api/data/activity.json?document_chembl_id=ID&limit=1000"` |
| Filter by type | `curl "...activity.json?document_chembl_id=ID&standard_type=MIC"` |

ChEMBL API docs: https://chembl.gitbook.io/chembl-interface-documentation/
