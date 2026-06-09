# How I drive AI agents

> One command turns your coding-agent sessions into a redacted, evidence-first portfolio of *how you work with the agent* — something you'd link in an application, and an honest mirror you open to get sharper.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
&nbsp;[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757.svg)](https://docs.claude.com/en/docs/claude-code)
&nbsp;[![Changelog](https://img.shields.io/badge/changelog-v0.1.0-brightgreen.svg)](CHANGELOG.md)

`/portfolio` reads your local Claude Code sessions and answers a different question than a recap does — not *what did I ship*, but *how do I drive the agent, and where could I be sharper*. It leads with **redacted, contrasted evidence** (your sharpest vs. vaguest openings, real drift-catches vs. cosmetic nits, the toolset you actually command) and demotes every number to a `provenance` block you read for honesty, not optimization.

- 🪞 **A mirror, not a dashboard.** Numbers are vanity at any realistic N and invite gaming, so they're parked under `provenance`. The artifact you read and share is the evidence.
- 🔒 **Redaction is the product.** Built on *work* sessions, it never emits a company / product / customer name, internal ID, URL, path, branch, or secret. The agentic *method* is the signal and is safe; the business *domain* is dissolved.
- 🧰 **Method over domain.** What you surface: how you specify problems, catch drift, and command MCP servers, skills, and workflows — none of which leaks anything about your employer.
- 🖥️ **Nothing leaves your machine.** Reads local transcripts, writes a redacted artifact. You copy and paste.

> **Status:** early. Extracted from [`wdist`](https://github.com/oksr/wdist), where it started as a prototype. Today it reads Claude Code transcripts; the design is harness-agnostic so other coding agents can be added as sources.

## Install

```
/plugin marketplace add oksr/agent-portfolio
/plugin install agent-portfolio@agent-portfolio
/reload-plugins
```

Restart Claude Code if the command doesn't show up immediately after `/reload-plugins`.

## Usage

```
/portfolio                       # all-time, vendor names generalized
/portfolio 2026-05-01            # a single day
/portfolio 2026-05-01 to 2026-05-31   # a range
/portfolio --show-vendors        # keep real tool/vendor names (still redacts domain)
```

## How it works

Same split as `wdist`: a **dumb extractor** plus a **smart prompt**.

- **`scripts/portfolio.py`** — a dependency-free (stdlib-only) Python 3 extractor. Walks your top-level Claude Code session JSONLs, sorts human-attributed signal into evidence buckets with heuristics only, redacts before emit, and prints JSON. No judgment happens here.
- **`commands/portfolio.md`** — the slash command. All editorial logic — what's strong vs. weak evidence, redaction rules, the read-as-a-mirror framing — lives in this prompt.

See [CONTRIBUTING / CLAUDE.md](CLAUDE.md) for the architecture and constraints.

## License

MIT © Ofek Seroussi
