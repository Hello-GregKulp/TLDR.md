# TLDR.md

<!--
Purpose: give humans and AI coding agents the fastest safe path to competence in this repo.
Keep this file short, concrete, and current. Delete guidance comments as you fill it in.
-->

## What this repo is

<!--
Explain the repo in 2-5 sentences.
Include what it builds or operates, primary language/framework, and production relevance.
-->

This repo is ...

## Fastest safe path

<!--
List the first things to inspect, in order. Sequence matters.
Prefer concrete paths.
-->

1. Read `README.md` for project overview.
2. Inspect `...` for the main entry point.
3. Inspect `...` for core domain logic.
4. Inspect `...` for tests and fixtures.
5. Read `...` before changing deployment, data, or security-sensitive behavior.

## What matters most

<!--
List the core invariants, boundaries, or design ideas that prevent wrong edits.
-->

- ...
- ...
- ...

## Safe entry points

<!--
Where should a newcomer start for common changes?
-->

- App entry point: `...`
- API entry point: `...`
- Core logic: `...`
- Tests: `...`
- Local setup: `...`

## Do not touch casually

<!--
Make risky areas obvious. Include why they are risky and what to read first.
-->

- `...`: ...
- `...`: ...
- `...`: ...

## How to validate changes

<!--
Commands should be current and runnable. Include manual checks when needed.
-->

```sh
...
```

Before opening a PR:

- ...
- ...
- ...

## Where deeper docs live

<!--
Link selectively. This is not a docs index.
-->

- Architecture: `...`
- Development setup: `...`
- Testing: `...`
- Deployment: `...`
- Security or data handling: `...`

## Common tasks

<!-- Optional. Keep only tasks that happen often. -->

Add a ...

1. ...
2. ...
3. Validate with `...`.

Update a ...

1. ...
2. ...
3. Validate with `...`.

## Known traps

<!-- Optional. List recurring mistakes or misleading files. -->

- ...
- ...

## Agent notes

<!-- Optional. Keep AI-agnostic. Tool-specific instructions belong in AGENTS.md, CLAUDE.md, CODEX.md, Cursor rules, etc. -->

- TLDR.md is the orientation layer. Agent behavior rules belong in `AGENTS.md` or equivalent adapter files.
- If this file conflicts with current user instructions, surface the conflict.
- If this file appears stale, say what looks stale and propose an update.
