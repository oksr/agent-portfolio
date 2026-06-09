# Changelog

All notable changes to `agent-portfolio` are documented here. This project follows [Semantic Versioning](https://semver.org/) and the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## [0.1.0] - 2026-06-09

### Added
- Initial extraction from the `wdist` repo, where it began as a prototype on the `experiment-portfolio` branch. Ships the `/portfolio` slash command (`commands/portfolio.md`) and a dependency-free extractor (`scripts/portfolio.py`).
- **Evidence-first portfolio of how you drive AI coding agents.** Reads your local Claude Code session transcripts and surfaces redacted, contrasted evidence — your sharpest vs. vaguest prompt openings, real drift-catches vs. cosmetic nits, the toolset you actually command — demoting every metric to a `provenance` block you read for honesty rather than optimize.
- **Redaction baked in.** The artifact is built on *work* sessions, so the extractor strips company/product/customer names, internal IDs, URLs, paths, branches, and secrets before emit. The agentic-*method* layer is kept; the business-*domain* layer is dissolved.
