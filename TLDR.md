# TLDR.md

## What this repo is

This repository defines and promotes `TLDR.md`: a repo-local orientation file that gives humans and AI coding agents the fastest safe path to competence in a codebase.

This is a documentation-only v0. There is no CLI, package manager, validator, schema package, or build step. The project is intentionally simple: core docs, templates, examples, prompts, and adapters.

## Fastest safe path

1. Read `README.md` to understand the positioning and installation guidance.
2. Read `SPEC.md` to understand the expected TLDR.md format.
3. Read `templates/TLDR.template.md` to see the canonical starter.
4. Read one example in `examples/` that resembles your repo.
5. Read `adapters/AGENTS.md` and the relevant tool-specific adapter if you want agents to use TLDR.md automatically.
6. Use `prompts/generate-tldr.md` to draft a TLDR.md for another repo.

## What matters most

- TLDR.md is an orientation layer, not persistent memory.
- TLDR.md is not a README replacement, docs replacement, test replacement, or agent rules file.
- AGENTS.md is the behavior layer for agents; TLDR.md is the repo map those agents should read.
- TLDR.md must stay AI-agnostic and useful for humans.
- The root TLDR.md in a target repo should stay short enough to read quickly.
- Warnings should be visible and concrete, not hidden in long prose.
- Examples should be practical and generic, without vendor lock-in.

## Core files

- `README.md`: main project explanation, install instructions, and positioning.
- `SPEC.md`: normative guidance for required and optional sections.
- `PRINCIPLES.md`: design principles for keeping the format useful.
- `EXAMPLES.md`: explanation of the included example files.
- `templates/`: starter TLDR.md files for common repository shapes.
- `examples/`: realistic sample TLDR.md files.
- `adapters/`: snippets for agent/editor systems.
- `prompts/`: reusable prompts for generating, reviewing, and updating TLDR.md.
- `CONTRIBUTING.md`: contribution philosophy and checklist.

## Do not confuse this with

- A command-line tool. There is none in v0.
- A formal schema. The spec is Markdown guidance.
- Persistent memory. TLDR.md is committed local context.
- Agent-specific rules. Adapters may point agents to TLDR.md, but TLDR.md itself is tool-neutral.
- A docs index. It should link to important docs, not list every doc.

## Common tasks

Create a TLDR.md for another repo:

1. Copy `templates/TLDR.template.md` into that repo as `TLDR.md`.
2. Fill in the sections from observed repo facts.
3. Add an adapter note from `adapters/`.
4. Review for stale assumptions, invented facts, and hidden warnings.

Improve an example:

1. Keep it generic and realistic.
2. Make the reading sequence clear.
3. Include validation commands.
4. Include practical "do not touch casually" warnings.

Add an adapter:

1. Keep it short.
2. Tell the tool to read `TLDR.md` before non-trivial work.
3. Tell the tool to surface conflicts or staleness.
4. Avoid making TLDR.md specific to that tool.

## Validation

There is no automated validation in v0. Before committing changes:

- Read changed Markdown files directly.
- Check that links and paths are plausible.
- Confirm examples do not imply a package manager, CLI, or validator exists.
- Confirm language avoids benchmarked token-saving claims.
- Confirm no secrets, credentials, or private repository details are included.

Optional local check:

```sh
find . -type f | sort
```

## Maintainer notes

Keep the project small. The first release should be a clear convention with good examples, not an implementation platform. Future tooling can exist later if real adoption shows a need, but v0 should prove that a plain repo-local file is enough to create a better orientation path.
