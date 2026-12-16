# NovaPlatform Engineering Assessment

## Repository layout

```text
.
├── README.md
├── situation-read.md
├── delivery-risk-emails.md
├── engineering-metrics.md
├── ai-enabled-engineering.md
├── post-incident-leadership.md
├── design-review.md
├── hiring-role-brief.md
├── AI_WORKING_JOURNAL.md
├── appendix/
│   ├── situation-read-appendix.md
│   ├── engineering-metrics-appendix.md
│   └── ai-enabled-engineering-appendix.md
└── scripts/
    └── generate_ai_journal.py
```

### Assessment deliverables

1. [Situation Read](situation-read.md)
2. [Customer portal renewal delivery risk](delivery-risk-emails.md)
3. [Engineering health and delivery metrics](engineering-metrics.md)
4. [AI-enabled engineering](ai-enabled-engineering.md)
5. [Post-incident leadership plan](post-incident-leadership.md)
6. [Customer Portal Renewal Journey API design review](design-review.md)
7. [Backend developer hiring brief](hiring-role-brief.md)

### Supporting appendices

- [Situation Read](appendix/situation-read-appendix.md) covers the problem scorecard, roadmap ranking, and verification checks.
- [Engineering health and delivery metrics](appendix/engineering-metrics-appendix.md) covers the metric longlist, ranking, and instrumentation.
- [AI-enabled engineering](appendix/ai-enabled-engineering-appendix.md) covers pilot scope, metric definitions, and assumptions to verify.

## Working Journal

[`AI_WORKING_JOURNAL.md`](AI_WORKING_JOURNAL.md) was generated with [`scripts/generate_ai_journal.py`](scripts/generate_ai_journal.py). To regenerate it, run this from the device holding the conversation transcripts that we want to analyse:

```sh
python3 scripts/generate_ai_journal.py all
```

If the sessions ran from a different folder, add `--project /path/to/assessment`.

### Setup assumptions

- Python 3.9+ and the `codex` CLI are on your PATH. The CLI is signed in with a Codex subscription that can access the selected model.
- Codex stores the transcripts under `~/.codex`. The sessions ran from the project directory or one of its subdirectories.
