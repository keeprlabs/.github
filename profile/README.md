<p align="center">
  <img src="https://raw.githubusercontent.com/keeprlabs/keepr/main/public/wordmark.png" width="160" alt="Keepr" />
</p>

<p align="center">
  <strong>Open-source AI memory layer for engineering leaders</strong>
</p>

<p align="center">
  <a href="https://github.com/keeprlabs/keepr/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://github.com/keeprlabs/keepr/releases/latest"><img src="https://img.shields.io/github/v/release/keeprlabs/keepr?include_prereleases&label=release" alt="Release" /></a>
  <a href="https://github.com/keeprlabs/keepr/discussions"><img src="https://img.shields.io/github/discussions/keeprlabs/keepr?label=discussions" alt="Discussions" /></a>
</p>

---

Keeprlabs builds open-source tools for engineering leaders who want to stay close to their team's work without drowning in tabs. Everything runs locally. No backend, no account, no telemetry.

### Keepr

Keepr is a desktop app that turns your team's Slack and GitHub exhaust into cited weekly briefs and 1:1 prep. Point it at your Slack workspace and GitHub repos, pick an LLM provider, and get an evidence-backed team pulse in about a minute.

- **Team pulse** .. weekly summary of what shipped, cited to the source
- **1:1 prep** .. context for your next 1:1, pulled from real activity
- **Evidence graph** .. interactive visualization of how work connects across sources
- **Follow-up tracker** .. action items extracted from briefs, kanban-style
- **Claude Code plugin** .. capture follow-ups and check status from your terminal
- **Local-first** .. SQLite + markdown files on your laptop. Your data stays yours.

**Install:**

```bash
brew install --cask keeprlabs/tap/keepr
```

### Community

This is an open-source community. We build in the open and welcome contributions.

- **Discussions** .. [github.com/keeprlabs/keepr/discussions](https://github.com/keeprlabs/keepr/discussions) for questions, ideas, and feedback
- **Issues** .. [github.com/keeprlabs/keepr/issues](https://github.com/keeprlabs/keepr/issues) to report bugs or request features
- **Contributing** .. read [CONTRIBUTING.md](https://github.com/keeprlabs/keepr/blob/main/CONTRIBUTING.md) to get started
- **Security** .. report vulnerabilities via [GitHub's private reporting](https://github.com/keeprlabs/keepr/security/advisories/new)

### Repositories

| Repo | What it is |
|------|-----------|
| [keepr](https://github.com/keeprlabs/keepr) | Tauri desktop app (React + Rust) with Claude Code plugin |
| [homebrew-tap](https://github.com/keeprlabs/homebrew-tap) | Homebrew cask for one-command install |

### Roadmap

Keepr ships in stages. Each stage is scoped from evidence, not intuition.

- **v0.2.2** (current) .. Claude Code plugin via marketplace, org rename to keeprlabs
- **v0.3** (next) .. BYO Slack app for higher rate limits, improved pipeline reliability
- **v0.4+** .. multi-workspace support, team sharing via git-synced memory

See the full [ROADMAP.md](https://github.com/keeprlabs/keepr/blob/main/ROADMAP.md).

---

<p align="center">
  MIT licensed. Built for engineering leaders who care about their team's work.
</p>
