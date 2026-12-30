# SBC ATSAMA5

Start with the [roadmap](ROADMAP.md), [board specification](.scratch/board-bringup/spec.md) and [work map](.scratch/board-bringup/map.md). Read the ticket, its comments and the answers to its dependencies. Check `git status --short` before claiming work. No previous chat or private wiki is needed.

## Agent skills

### Issue tracker

Use local Markdown tickets under `.scratch/`. See [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).

### Triage labels

Use the five default roles in [docs/agents/triage-labels.md](docs/agents/triage-labels.md).

### Domain docs

Use one root glossary and `docs/adr/`. See [docs/agents/domain.md](docs/agents/domain.md).

## Working on the board

- Review the [KiCad checks](docs/agents/verification.md) first. Use the root project in KiCad 10. Preserve active editor locks, recovery files and other people's edits.
- Give independent audits to lower-cost agents. Assign one writer per schematic at a time. If two tickets touch a shared file, finish and verify the first before editing it again.
- Record the exact part, package, document revision and page for pin or voltage decisions. Escalate unresolved electrical conflicts to the integrator. Never guess a rail connection.
- Keep generated exports outside the repository. Review the diff for unexpected sheet rewrites. Commit only when requested, using Conventional Commits. Do not push or order parts without permission.
