# Generate a TLDR.md

You are helping create the first `TLDR.md` for this repository.

Goal: draft a repo-local orientation file that gives humans and AI coding agents the fastest safe path to competence in this codebase.

## Instructions

1. Inspect the repository before drafting.
2. Identify what the repo is, what it builds or operates, and which languages/frameworks matter.
3. Identify the safest first files and directories to inspect. Put them in a clear sequence.
4. Identify the main entry points for the app, library, service, tests, and local development workflow.
5. Identify risky areas that should not be touched casually, such as migrations, generated files, public API contracts, security boundaries, data deletion paths, deployment config, billing logic, or compliance-sensitive files.
6. Identify practical validation commands from the repo's own scripts, docs, CI, or tool configuration.
7. Identify the most important deeper docs. Link selectively.
8. Draft `TLDR.md` in clear Markdown.

## Constraints

- Do not invent facts.
- Do not infer commands unless the repo provides evidence.
- If uncertain, write `Unconfirmed:` and explain what needs maintainer verification.
- Do not include secrets, credentials, tokens, private user notes, or sensitive operational details.
- Do not make the file specific to one AI tool.
- Do not turn it into a README replacement or full manual.
- Prefer concrete paths and short bullets.

## Suggested structure

```md
# TLDR.md

## What this repo is

## Fastest safe path

## What matters most

## Safe entry points

## Do not touch casually

## How to validate changes

## Where deeper docs live

## Common tasks

## Known traps

## Agent notes
```

## Output

Provide:

1. A draft `TLDR.md`.
2. A short list of claims that need maintainer verification.
3. Any missing docs, commands, or ownership information that would make the TLDR.md safer.
