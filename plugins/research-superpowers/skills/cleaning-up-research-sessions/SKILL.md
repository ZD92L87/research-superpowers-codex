---
name: cleaning-up-research-sessions
description: Safely clean up intermediate files from a completed research session while preserving findings, PDFs, and tracking files. Use when the user asks to tidy, archive, or share a research folder.
metadata:
  tags: [cleanup, file-management, research-sessions]
  related_skills: [answering-research-questions]
---

# Cleaning Up Research Sessions

Remove intermediate files created during a research workflow while preserving all important data.

**Core principle:** conservative cleanup with user confirmation. Never delete anything important.

## When to Use

- Research session is complete and consolidated
- Preparing to archive or share the folder
- User explicitly asks to clean up

**Do NOT use when:** research is in progress, the user hasn't reviewed final outputs, or you're unsure what is safe to delete.

## Files That Are ALWAYS KEPT (protected)

**Core outputs (never delete):**
- `SUMMARY.md` — findings with methodology
- `relevant-papers.json` — filtered relevant papers
- `papers-reviewed.json` — complete screening history (the deduplication database)
- `papers/` — all PDFs and supplementary files
- `citations/citation-graph.json` — citation relationships

**Methodology (keep by default):**
- `screening-criteria.json`, `test-set.json`, `abstracts-cache.json`, `rubric-changelog.md`

**Auxiliary documentation (keep by default):**
- `README.md`, `TOP_PRIORITY_PAPERS.md`, `evaluated-papers.json`

**Reproducibility:**
- Helper scripts (`*.py` etc.) created during research — keep for reproducibility

## Files That MAY Be Cleaned Up (with confirmation)

- `initial-search-results.json` — raw PubMed results; safe to delete because the data is preserved in `papers-reviewed.json`
- Temporary files: `*.tmp`, `*.swp`, `.DS_Store`, `__pycache__/`, `*.pyc`
- Log files: `*.log`, `debug-*.txt`

## Cleanup Workflow

### 1. Analyze the Session

```bash
cd research-sessions/YYYY-MM-DD-description/
find . -type f -exec ls -lh {} \; | sort -rh
```

Classify each file: core outputs (keep), methodology (keep), intermediate (candidate), temporary (safe).

### 2. Present a Cleanup Plan (dry run)

Show the user exactly what will be deleted and why, plus space recovered:

```text
🧹 Cleanup Analysis for: research-sessions/2025-10-11-btk-selectivity/

Files to KEEP (protected):
  ✅ SUMMARY.md (45 KB)
  ✅ papers-reviewed.json (28 KB)
  ✅ papers/ (14 PDFs, 32 MB)

Files that CAN be removed (intermediate):
  🗑️  initial-search-results.json (8 KB) - raw PubMed results, preserved in papers-reviewed.json

Total space to recover: 8 KB
Proceed? (y/n/review)
```

### 3. Confirm Deletions

Before deleting anything:
1. Verify it is not in the protected list.
2. Check it isn't referenced in `SUMMARY.md`.
3. Get explicit final confirmation from the user.

### 4. Perform Cleanup

Prefer recoverable operations (move to trash) when practical; on Windows use the Recycle Bin via the shell, on macOS `~/.Trash/`, on Linux `~/.local/share/Trash/files/`. Only use irreversible deletion (`rm`/`Remove-Item`) after explicit user confirmation.

### 5. Verify Integrity

```bash
test -f SUMMARY.md && echo "OK SUMMARY.md"
test -f relevant-papers.json && echo "OK relevant-papers.json"
test -f papers-reviewed.json && echo "OK papers-reviewed.json"
test -d papers && echo "OK papers/"
```

Validate JSON files (e.g., `python -m json.tool file.json > /dev/null` or `jq empty file.json`) and report that all core files remain intact.

## Special Cases

**Large `abstracts-cache.json` (>100 MB):** offer keep / compress (gzip) / delete — keep is recommended if the rubric might be refined.

**Multiple sessions:** list `research-sessions/*/` and let the user choose which to clean (all / none / select).

**Helper scripts:** recommend keeping for reproducibility; reference them in `SUMMARY.md`.

## Common Mistakes

- Deleting `papers-reviewed.json` or `abstracts-cache.json` — needed for dedup and re-screening.
- Deleting helper scripts — important for reproducibility.
- Not showing a dry run or not getting final confirmation.
- Not verifying integrity after cleanup.

## Success Criteria

- All protected files still exist and are valid.
- Only user-confirmed intermediate files were removed.
- The user knows what was deleted and why.
- The research session remains fully functional.
