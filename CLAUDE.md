# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code plugin (`agent-portfolio`) that ships a single slash command, `/portfolio`, which generates a redacted, evidence-first portfolio of *how the user drives an AI coding agent* — something they'd link in an application, and an honest self-improvement mirror. It was extracted from the [`wdist`](https://github.com/oksr/wdist) repo, where it started as a prototype on the `experiment-portfolio` branch, and it reuses wdist's transcript-walking machinery pointed at a different question.

The directory layout follows Claude Code's plugin spec — `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` are the entry points, `commands/*.md` are slash commands, `scripts/` holds anything those commands shell out to.

## Architecture: dumb extractor + smart prompt

Two pieces that must stay decoupled:

- **`scripts/portfolio.py`** — a dependency-free Python 3 extractor. Walks `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` (Claude Code's per-session transcripts), sorts *human-attributed* signal into evidence buckets using heuristics only, **redacts before emit**, and prints a compact JSON document to stdout. **No judgment happens here** — it does not decide what's good or bad, only sorts raw evidence and demotes counts into a `provenance` block.

- **`commands/portfolio.md`** — the slash command. **All editorial logic lives here** — what counts as strong vs. weak evidence, the contrast pairs (sharpest vs. vaguest opening, real drift-catch vs. cosmetic nit), the read-it-as-a-mirror framing, and the redaction rules the prompt enforces on top of the extractor's. If you're tempted to add judgment to the Python script, push it into the prompt instead.

## Design stance (don't regress these)

These were decided after pressure-testing the metrics — preserve them:

- **Evidence over gauge.** Numbers are vanity/artifact at any realistic N and invite Goodhart (keyword-stuffing prompts to move a ratio). Lead with redacted, contrasted *evidence*; keep every number under `provenance`, read for honesty, never optimized.
- **Human-attributed only.** Surface what the person typed/chose. Model-dominated signal (tool errors, verify behavior) is parked, unscored, under `provenance` — it measures the agent, not the person, and drifts with the harness version.
- **Privacy is the product.** Built on *work* sessions. Never emit a company / product / customer / internal-service name, domain jargon, internal ID, URL, file path, branch, ticket, or secret. The agentic-*method* layer is the signal and is safe; the business-*domain* layer is pure risk. Keep the method, dissolve the domain. When unsure, generalize — a leak is a product-ending failure.

## Working on the extractor

Run it directly to iterate without going through the slash command:

```bash
python3 scripts/portfolio.py                       # all time
python3 scripts/portfolio.py 2026-05-01            # a single day
python3 scripts/portfolio.py 2026-05-01 2026-05-31 # an inclusive range
python3 scripts/portfolio.py | jq '.provenance'
```

Constraints to preserve (carried over from wdist):

- **No `pip install`.** Standard library only. Users install the plugin and it must run on whatever Python 3 they have.
- **Top-level session JSONLs only.** The glob doesn't recurse into subdirectories (those hold subagent transcripts and would double-count).
- **`is_meta_user` filter.** Wrapped non-prompt user records (system reminders, slash-command invocations, interrupt notices) must not count as user turns.
- **Redact before emit.** Any new field that surfaces transcript content must pass through the redaction path first. Never widen what reaches stdout without checking it can't carry a domain/secret leak.

## Harness-agnostic direction

Today the extractor reads Claude Code transcripts. The design is meant to generalize to other coding agents/harnesses as additional sources — keep harness-specific assumptions (the `~/.claude/projects` path shape, Claude Code's record schema) isolated behind the walk/parse layer rather than spread through the bucketing logic, so a second source can be added without touching the evidence model.

## Releasing

The trigger that delivers new code to users is `version` in `.claude-plugin/plugin.json`. From a clean tree:

```bash
scripts/release.sh <new-version>     # e.g. 0.2.0
```

It validates the version shape, bumps `version` in both `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (kept in sync), and prepends a `CHANGELOG.md` stub. It does not commit, tag, or push — review the diff, fill in the changelog body, then:

1. `git add -A && git commit -m "release: v<new-version>"`
2. `git tag v<new-version> && git push && git push --tags`

### Semver rules

- **PATCH** — bug fixes, docs, internal refactors with no behavior change.
- **MINOR** — new evidence buckets, new fields in the JSON, new `/portfolio` flags, prompt changes that visibly shift the output, a new harness source.
- **MAJOR** — breaking CLI changes, removed flags, changes to output paths users may depend on.
