# literature-review-engine

A local-first literature review system orchestrated by [Claude Code](https://docs.claude.com/en/docs/claude-code). Folders are topics, markdown holds the intelligence, and a single-file HTML dashboard is your command center.

Built around one idea: **a literature review is a timeline of epochs, not a pile of papers.** The system helps you build that timeline *before* you finish reading — then refines it as you go.

---

## Why this exists

Traditional literature reviews die in the tabs. Papers pile up, citations drift, and the synthesis gets written at the end when you're too deep to see the shape of the field. This system inverts that:

- **Pre-start synthesis** — sketch the epochs first, read to refine them
- **Human-in-the-loop** — Claude Code proposes, you approve
- **Plain-text durability** — everything in markdown and JSON, greppable forever
- **Citation-verified** — every DOI cross-checked against Crossref, no hallucinations

---

## How it works

```
you ──▶ slash command ──▶ Claude Code ──▶ Python scripts ──▶ OpenAlex / Crossref
                               │                                      │
                               ▼                                      ▼
                        topics/<slug>/                         paper stubs + metadata
                               │
                               ▼
                    build_dashboard.py ──▶ dashboard.html ──▶ you
```

Each topic is a folder. Each paper is a markdown file with YAML frontmatter. A dashboard aggregates status across all topics so you always know what needs your attention.

---

## Quick start

**Prerequisites:** Python 3.10+, [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.

```bash
git clone https://github.com/<your-username>/literature-review-engine.git
cd literature-review-engine
pip install -r requirements.txt
```

**First run (bootstrap):**

```bash
claude
```

Then tell Claude Code:

> Read CLAUDE.md, then execute initiation_plan.md.

It will scaffold the full project in phases, stopping for your review between each. Say *"run to completion"* if you want it to rip through everything unattended.

**Start your first review:**

```
/new-topic my-research-question
/scan-papers my-research-question "query terms"
/status-report
open dashboard.html
```

---

## Directory map

```
literature-review-engine/
├── CLAUDE.md                   # project brief (auto-loaded by Claude Code)
├── initiation_plan.md          # bootstrap script — run once
├── working_out_details.md      # post-bootstrap tuning checklist
├── dashboard.html              # single-file dashboard (generated)
├── .claude/commands/           # slash commands
│   ├── new-topic.md
│   ├── scan-papers.md
│   ├── update-timeline.md
│   ├── status-report.md
│   ├── triage.md
│   └── verify-citations.md
├── guidelines/                 # reusable review methodology
│   ├── review-protocol.md
│   ├── epoch-detection.md
│   ├── citation-criteria.md
│   ├── prompt-templates.md
│   └── source-priority.md
├── topics/
│   ├── _template/              # scaffold copied per new topic
│   └── <topic-slug>/
│       ├── README.md           # scope, research questions
│       ├── status.json         # machine-readable state
│       ├── papers/             # one .md per paper (YAML frontmatter)
│       ├── timeline.md         # chronological narrative
│       ├── epochs.md           # epoch definitions + transitions
│       ├── synthesis.md        # living review draft
│       ├── queue/
│       │   ├── to-read.md
│       │   ├── paywalled.md
│       │   └── manual-review.md
│       └── graph.json          # citation network
├── shared/
│   ├── bibliography.bib        # master BibTeX
│   └── cross-topic-links.md
├── scripts/
│   ├── fetch_metadata.py       # OpenAlex / Semantic Scholar / Crossref
│   ├── citation_graph.py       # builds graph.json
│   ├── status_aggregator.py    # recounts from paper files
│   └── build_dashboard.py      # bakes data into dashboard.html
├── requirements.txt
└── .gitignore
```

---

## Slash commands

| Command                          | What it does                                                   |
| -------------------------------- | -------------------------------------------------------------- |
| `/new-topic <name>`              | Scaffolds a new topic folder with scope prompts                |
| `/scan-papers <topic> <query>`   | Fetches metadata, creates paper stubs, flags paywalled items   |
| `/update-timeline <topic>`       | Re-reads papers, proposes epoch boundaries (diff before write) |
| `/status-report`                 | Aggregates state, regenerates dashboard                        |
| `/triage <topic>`                | Walks paywalled + manual-review queues with suggestions        |
| `/verify-citations <topic>`      | Cross-checks every DOI against Crossref                        |

---

## Paper file format

Every file in `topics/<slug>/papers/` starts with YAML frontmatter:

```yaml
---
title: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
authors: ["Lewis, Patrick", "Perez, Ethan", ...]
year: 2020
doi: "10.48550/arXiv.2005.11401"
venue: "NeurIPS"
citations: 4521
influential_citations: 312
epoch: "rag-emergence"
status: "read"
unverified: false
tags: ["rag", "retrieval", "seminal"]
---

## Key claims
- ...

## Methodology
- ...

## Connections
- Extends [Karpukhin 2020] on dense retrieval
- Cited by [Gao 2023] as the canonical RAG formulation
```

---

## Data sources (priority order)

1. **[OpenAlex](https://openalex.org)** — free, no API key required, most comprehensive
2. **[Semantic Scholar](https://www.semanticscholar.org/product/api)** — influential-citation metric
3. **[Crossref](https://www.crossref.org/services/metadata-delivery/rest-api/)** — DOI ground truth
4. **[Unpaywall](https://unpaywall.org/products/api)** — legal open-access versions
5. **[arXiv](https://arxiv.org/help/api)** — preprints
6. **Google Scholar** — last resort, no official API

Set `OPENALEX_EMAIL` env var for OpenAlex's polite-pool (higher rate limits).

---

## Dashboard

`dashboard.html` is a single self-contained file. No build step, no server required — open it in any browser.

**Panels:**
- **Overview** — all topics with progress bars and last-activity timestamps
- **Topic detail** — epoch timeline strip, paper counts, synthesis excerpt
- **Action queue** — aggregated manual-review + paywalled items, your daily worklist
- **Citation graph** — D3 force-directed, nodes sized by citation count, colored by epoch

Regenerate after any change:

```bash
python scripts/build_dashboard.py
```

---

## Design principles

- **Plain text > databases.** Everything is diff-able, grep-able, git-able.
- **Idempotent scripts.** Every script is safe to re-run; paper files are the source of truth.
- **Diff before destructive edits.** `synthesis.md`, `timeline.md`, `epochs.md`, and user-authored notes are never silently overwritten.
- **Append-only audit trail.** Every automated write logs to `topics/<slug>/.log`.
- **Verify, never fabricate.** Unverified DOIs are flagged, not guessed.

---

## Workflow example

You're starting a review on retrieval-augmented generation for scientific writing.

1. `/new-topic rag-scientific-writing` — Claude prompts for scope, creates folder
2. `/scan-papers rag-scientific-writing "retrieval augmented generation scientific writing"` — fetches ~40 papers, flags 12 paywalled
3. Open `dashboard.html` — see the new topic, review the paywalled queue
4. Handle institutional access, mark papers as retrieved
5. `/update-timeline rag-scientific-writing` — Claude proposes 3 epochs with transition triggers, you approve via diff
6. Read priority papers, update frontmatter `status: read`, add notes
7. `/status-report` — dashboard refreshes, synthesis fills in

---

## Roadmap

- [ ] PDF text extraction → auto-populate paper notes
- [ ] Embedding-based clustering within topics
- [ ] Cross-topic similarity detection
- [ ] Zotero sync (opt-in)
- [ ] Export `synthesis.md` → formatted Word/PDF
- [ ] Dashboard write-actions (mark-as-read from browser)

---

## Contributing

This is a personal research tool, but PRs are welcome for:
- New data source integrations
- Additional slash commands
- Dashboard improvements
- Better epoch-detection heuristics

Keep changes idempotent and plain-text. No databases. No build steps for the dashboard.

---

## License

MIT

---

## Acknowledgements

Built with [Claude Code](https://docs.claude.com/en/docs/claude-code). Metadata powered by [OpenAlex](https://openalex.org), [Semantic Scholar](https://www.semanticscholar.org), [Crossref](https://www.crossref.org), and [Unpaywall](https://unpaywall.org).