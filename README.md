# Research Superpowers (for Codex)

Systematic literature searching and review skills for **OpenAI Codex**: search PubMed, screen papers for relevance, extract specific data, check ChEMBL for curated bioactivity data, find open-access versions of paywalled papers, traverse citation networks, and synthesize findings into a trackable research session.

No Claude Code and no Anthropic account are required — this version runs natively in Codex.

> This is a Codex-native adaptation of the [Research Superpowers](https://github.com/kthorn/research-superpower) plugin for Claude Code, originally created by [kthorn](https://github.com/kthorn). It is distributed under the same MIT license.

## What's new in v1.1.0

v1.1.0 is a robustness pass over the skill set (optimized with the Darwin skill 9-dimension rubric):

- **Explicit failure handling** — the root skill now encodes if-then fallbacks for common failures: no skill match, multi-skill requests, API rate limits, empty or overflowing results, and paywalled papers.
- **Explicit 🔴 checkpoints** — the workflow stops and asks for confirmation before starting a research session (folder creation), before screening 50+ papers, and every ~50 papers.
- **Existing-session guard** — if a research session folder for the same query already exists, the agent presents its state and asks the user to continue, start fresh, or review existing results only, instead of silently resuming it.
- **Actionable routing** — the root router is now a table with example queries (e.g., "Which papers cite DOI X?" → citation traversal), plus an explicit announce-then-read rule.
- **Anti-pattern list** — the root skill now lists explicit don'ts: never skip Unpaywall, never create custom tracking files, never skip papers silently, never bypass checkpoints.
- **Subagent degradation fallback** — `subagent-driven-review` detects a broken subagent channel (failed spawns, hung agents) and automatically degrades to sequential screening instead of stalling.
- **Trigger keywords** — frontmatter descriptions include concrete trigger phrases for better skill discovery.

Installation instructions and the skill structure are unchanged from v1.0.0.

## Why this fork exists

The original project is a Claude Code plugin: it depends on the Claude Code CLI and an Anthropic account, and its skills are stored in a nested `skills/research/` layout that agent skill discovery does not pick up automatically. This fork adapts it for OpenAI Codex and fixes those issues:

- **Runs in Codex, not Claude Code** — no Anthropic account, no Claude Code CLI needed.
- **All skills are auto-discovered** — skills were flattened into `skills/<skill-name>/SKILL.md` and each has Codex-style frontmatter (`name` + `description`) so Codex can route requests to the right workflow.
- **Claude-only machinery removed** — SessionStart hooks, Claude permission templates, and the `find-skills` helper script are gone; Codex equivalents (native skill discovery, plan tracking, subagents) replace them.
- **Proper Codex packaging** — added the official `.codex-plugin/plugin.json` manifest, a root router skill, and a marketplace manifest, so the plugin installs with standard `codex plugin` commands.
- **Fixed marketplace manifest location** — the original fork keeps `marketplace.json` at the repository root; Codex (like Claude Code) expects it inside `.agents/plugins/`, which this repository provides.

The workflows, API endpoints, scoring rubrics, rate limits, and research-session file formats are preserved from the original.

## Features

- **Literature search** — PubMed E-utilities integration with query optimization and metadata extraction
- **Smart paper screening** — abstract scoring (0-10) plus deep-dive extraction for relevant papers
- **Screening rubrics** — collaboratively build and validate relevance rubrics (test-driven, target ≥80% accuracy) before bulk screening
- **ChEMBL integration** — check whether medicinal chemistry papers have curated SAR data (~99k papers, queried by DOI)
- **Open-access finding** — Unpaywall API to find free versions of paywalled papers
- **Citation traversal** — intelligent backward/forward citation following via Semantic Scholar
- **Large-scale screening** — parallel subagent processing for 50+ papers
- **Research orchestration** — end-to-end workflow from query to synthesized findings, with deduplication and progress checkpoints

## Skill structure

```text
research-superpowers/
├── .codex-plugin/plugin.json          # Codex plugin manifest
├── .claude-plugin/plugin.json         # compatibility manifest for manual skills-directory installs
├── SKILL.md                           # root router: routes requests to the matching skill
└── skills/
    ├── getting-started/               # introduction and workflow overview
    ├── answering-research-questions/  # main orchestration (search → screen → extract → synthesize)
    ├── searching-literature/          # PubMed search and metadata extraction
    ├── building-screening-rubrics/    # collaborative, test-driven rubric design
    ├── evaluating-paper-relevance/    # two-stage screening + deep-dive extraction
    ├── checking-chembl/               # ChEMBL SAR-data lookup by DOI
    ├── finding-open-access-papers/    # Unpaywall integration
    ├── traversing-citations/          # Semantic Scholar citation network traversal
    ├── subagent-driven-review/        # parallel screening for 50+ papers
    └── cleaning-up-research-sessions/ # safe cleanup of intermediate files
```

| Skill | What it does |
|-------|--------------|
| `getting-started` | Overview of the skill set and how the workflow fits together |
| `answering-research-questions` | Orchestrates the full pipeline: parse query, create session, search, screen, traverse, synthesize, consolidate |
| `searching-literature` | Builds PubMed queries, calls E-utilities, parses results into paper objects |
| `building-screening-rubrics` | Co-designs relevance criteria with the user, validates on a test set, iterates to ≥80% accuracy, then screens at scale |
| `evaluating-paper-relevance` | Scores abstracts 0-10 (keywords + data type + specificity), then deep-dives promising papers for data extraction |
| `checking-chembl` | Checks whether a medicinal chemistry paper is in ChEMBL (by DOI only) and reports curated activity counts |
| `finding-open-access-papers` | Uses Unpaywall to find free full-text versions of paywalled papers |
| `traversing-citations` | Follows references and citing papers with relevance filtering and deduplication |
| `subagent-driven-review` | Splits 50+ papers into batches processed by parallel subagents, then consolidates |
| `cleaning-up-research-sessions` | Safely removes intermediate files while protecting findings, PDFs, and tracking files |

## Requirements / dependency environment

- **OpenAI Codex** — desktop app or CLI (the plugin exposes skills to Codex automatically once installed)
- **Internet access** — the workflows call four public APIs:
  - PubMed E-utilities (free, no key)
  - Semantic Scholar (free tier: 100 requests / 5 min; optional free API key raises this to 1000)
  - Unpaywall (free, 100k requests / day; requires your email address)
  - ChEMBL (free, no key)
- **`curl`** — used for API calls (bundled with Windows 10+, macOS, and virtually all Linux distributions)
- **Optional** — Python or `jq` if you create helper scripts for very large screenings (not required for the core workflow)
- **Not required** — Anthropic account, Claude Code CLI, npm, or any installed Python/Node runtime

## Installation

### Option 1: Install from the marketplace (recommended)

```bash
# Add the marketplace (owner/repo, HTTPS Git URL, SSH Git URL, or a local path)
codex plugin marketplace add ZD92L87/research-superpowers-codex

# Install the plugin
codex plugin add research-superpowers@research-superpowers-marketplace
```

If you cloned the repository locally, you can add it from the checkout instead:

```bash
git clone https://github.com/ZD92L87/research-superpowers-codex.git
cd research-superpowers-codex
codex plugin marketplace add .
codex plugin add research-superpowers@research-superpowers-marketplace
```

### Option 2: Manual copy

```bash
git clone https://github.com/ZD92L87/research-superpowers-codex.git
mkdir -p ~/.codex/skills
cp -r research-superpowers-codex/plugins/research-superpowers ~/.codex/skills/research-superpowers
```

On Windows (PowerShell):

```powershell
git clone https://github.com/ZD92L87/research-superpowers-codex.git
Copy-Item -Recurse research-superpowers-codex\plugins\research-superpowers "$env:USERPROFILE\.codex\skills\research-superpowers"
```

### Restart and verify

Restart Codex (or start a new session) so the skills are loaded. The installed skills appear under the `research-superpowers` namespace, for example `research-superpowers:searching-literature`. To verify, just ask a literature question — see below.

## Usage examples

Ask Codex any literature question. The root skill routes it to the right workflow automatically:

```text
Find papers on BTK inhibitor selectivity with IC50 data.
```

```text
What is known about MmpL3 inhibitors for tuberculosis?
```

```text
Review the literature on CRISPR gene editing in cardiomyocytes.
```

```text
Which papers cite this paper? DOI: 10.1038/nature12373
```

```text
Does this paper have curated SAR data in ChEMBL? DOI: 10.1021/jm401507s
```

```text
Screen these 120 PMIDs and find the papers with MIC data for bedaquiline.
```

For a large search, Codex will propose a research session folder, screen papers with visible per-paper progress, check in with you every ~50 papers, and finish with a synthesized `SUMMARY.md`.

You can also invoke a specific skill explicitly, e.g. `$research-superpowers:searching-literature`.

## What a research session looks like

Each query creates a folder that tracks everything for reproducibility:

```text
research-sessions/2025-10-11-btk-inhibitor-selectivity/
├── SUMMARY.md                   # main findings organized by relevance + methodology
├── papers-reviewed.json         # deduplication tracking (keyed by DOI, PMID fallback)
├── relevant-papers.json         # consolidated relevant papers (score ≥ 7)
├── papers/                      # downloaded PDFs and supplementary data
└── citations/
    └── citation-graph.json      # citation relationships
```

## API information

| Service | Use | Free tier |
|---------|-----|-----------|
| PubMed E-utilities | literature search and metadata | 3 requests/sec (10 with free API key) |
| Semantic Scholar | citation traversal | 100 requests / 5 min (1000 with free API key) |
| Unpaywall | open-access lookup | 100,000 requests / day (email required) |
| ChEMBL | curated SAR/bioactivity data | no key required |

The skills include built-in rate-limit handling, including delay formulas for parallel subagents sharing the PubMed budget.

## License

MIT — see [LICENSE](LICENSE). The original project by kthorn is also MIT licensed; this adaptation preserves the upstream license and attribution.

## Acknowledgments

- [Research Superpowers](https://github.com/kthorn/research-superpower) by kthorn — the original Claude Code plugin this project adapts
- [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent — the plugin pattern that inspired the original project
