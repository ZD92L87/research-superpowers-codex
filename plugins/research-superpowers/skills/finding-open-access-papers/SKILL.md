---
name: finding-open-access-papers
description: Find legally free full-text versions of paywalled papers via Unpaywall when DOI resolution hits a paywall or full text is unavailable. Use before giving up on full-text access.
metadata:
  tags: [unpaywall, open-access, full-text, paywall]
  related_skills: [evaluating-paper-relevance, answering-research-questions]
---

# Finding Open Access Papers

Use Unpaywall to find legally available open-access versions of papers that appear to be behind paywalls (preprints, author manuscripts, institutional repositories).

**Core principle:** use this BEFORE giving up on full-text access.

## Unpaywall API

```bash
curl "https://api.unpaywall.org/v2/DOI?email=USER_EMAIL"
```

- `DOI` — the paper's DOI (URL-encoded if needed)
- `email` — **required.** Ask the user for their real email at the start of the research session. Do NOT use placeholders.

### Response Format

```json
{
  "doi": "10.1038/nature12373",
  "is_oa": true,
  "best_oa_location": {
    "url": "https://europepmc.org/articles/pmc3858213",
    "url_for_pdf": "https://europepmc.org/articles/pmc3858213?pdf=render",
    "version": "publishedVersion",
    "host_type": "repository"
  },
  "oa_locations": [
    {"url": "https://europepmc.org/articles/pmc3858213", "version": "publishedVersion"},
    {"url": "https://arxiv.org/abs/1234.5678", "version": "submittedVersion"}
  ]
}
```

Key fields:
- `is_oa` — whether any free version exists.
- `best_oa_location` — Unpaywall's recommended source (published versions over preprints); may include `url_for_pdf`.
- `oa_locations` — all known locations, ordered by quality.
- `version` — `publishedVersion` (best) > `acceptedVersion` (author manuscript, good) > `submittedVersion` (preprint, useful).

## Workflow

1. Try DOI resolution first: `curl -L "https://doi.org/10.1234/example.2023"`.
2. On paywall (403, subscription wall): query Unpaywall with the DOI.
3. If `is_oa` is true, take `best_oa_location.url_for_pdf` (fallback to `url`) and download:
   ```bash
   curl -L -o "papers/paper.pdf" "$pdf_url"
   ```
4. If no OA version: report options (institutional access, contact authors, preprint search) and continue with abstract-only evaluation.

Full-text fetching order (used by `evaluating-paper-relevance`):

```text
A. PubMed Central (free full text)
B. DOI resolution → if paywall, C
C. Unpaywall lookup (mandatory before giving up)
D. Direct preprint check (bioRxiv, arXiv, medRxiv, ChemRxiv)
```

## Rate Limits and Best Practices

- Free tier: 100,000 requests/day; include email (required).
- Add ~100ms delay between requests; cache responses; only check papers you actually need (score ≥ 7, no PMC copy).

## Error Handling

- **DOI not found:** response has `"error": "true"` — check DOI format, try alternative identifiers.
- **Network errors:** retry with exponential backoff, max 3 attempts.
- **Malformed response:** fall back to `oa_locations` if `best_oa_location` is missing.

## Integration Points

- Called by `evaluating-paper-relevance` when full text is not in PMC.
- Updates `papers-reviewed.json` (note OA found) and `SUMMARY.md` (include OA source and version).

## Common Mistakes

- Using a placeholder email (ask the user for their real one).
- Omitting the email parameter — requests fail without it.
- Checking every paper — only check when needed (score ≥ 7, no PMC).
- Ignoring version type — published version beats preprint.
- Only looking at one source — check `oa_locations` for alternatives.

## Success Criteria

- Paywalled paper's OA version found and downloaded (or user told exactly why not).
- Version type recorded and source noted in `SUMMARY.md`.
- Fallback options provided when no OA is available.
