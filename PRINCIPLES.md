# Principles

## 1. Orientation before action

A newcomer should understand the repository shape before making changes. TLDR.md gives the initial map: what to inspect, what matters, and what is risky.

## 2. Sequence matters

The order of inspection is part of the value. A good TLDR.md tells readers where to start and what to read next, instead of asking them to scan the whole repo.

## 3. Safety beats completeness

TLDR.md does not need to explain everything. It must make dangerous areas, validation paths, and core boundaries visible before work begins.

## 4. Local context beats global assumptions

Every repo has its own shape. TLDR.md should describe observed local facts, not generic advice that could apply anywhere.

## 5. Humans and agents share the same map

The same orientation should help a new developer, a maintainer returning after months away, and an AI coding agent. Avoid tool-specific language in the core file.

## 6. Keep it short enough to stay read

If TLDR.md is too long, people and agents will skip or skim the wrong parts. Prefer concise bullets, explicit paths, and links to deeper docs.

## 7. Maintain it with the code

Update TLDR.md when architecture, entry points, validation commands, generated files, or risky areas change. Stale orientation is worse than missing orientation.

## 8. Link out, do not duplicate everything

TLDR.md should point to the right docs, tests, and source files. It should not copy whole manuals, architecture docs, or runbooks.

## 9. Prefer observable validation over vibes

Tell readers how to know a change is safe: tests, typechecks, smoke checks, migrations, fixture updates, or manual review steps.

## 10. Do not store secrets or private memory

TLDR.md belongs in the repository. Do not include credentials, private personal notes, customer data, hidden operational details, or persistent memory content.
