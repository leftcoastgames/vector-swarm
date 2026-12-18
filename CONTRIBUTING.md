# Contributing to vector-swarm

The fleet contributor guide lives in the standards repo and applies here
unchanged:
[standards/templates/CONTRIBUTING.md](https://github.com/leftcoastgames/standards/blob/main/templates/CONTRIBUTING.md).

Short version: vector-swarm sits in **archive mode** — read-only plus
housekeeping; content changes need the human's go. Ride a feature
branch, use conventional commits, no secrets.

Repo specifics:

- **Class**: docs-only — the design suite lives in
  `docs/design-docs/` (`00-game-overview.md` …
  `15-development-roadmap.md`); no build, no tests; the gate is the
  leak scan and the conformance check (CI).