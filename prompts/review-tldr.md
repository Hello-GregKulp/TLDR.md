# Review a TLDR.md

You are reviewing an existing `TLDR.md` for usefulness, safety, and maintainability.

Goal: determine whether it still gives humans and AI coding agents the fastest safe path to competence in this repository.

## Review checklist

Check for:

- stale architecture claims
- stale commands
- missing entry points
- missing validation guidance
- missing warnings about risky areas
- unclear or inefficient reading sequence
- excessive length or bloat
- duplicated README content
- hidden warnings buried in long prose
- tool-specific framing that should live in an adapter instead
- secrets, credentials, private notes, or sensitive operational details
- generated files or public contracts that are not identified
- important docs that are missing or over-linked

## Instructions

1. Inspect `TLDR.md`.
2. Compare it against the current repo structure, scripts, docs, tests, and configuration.
3. Do not invent facts.
4. Mark uncertainty clearly.
5. Recommend the smallest useful set of edits.

## Output

Provide:

1. Findings ordered by severity.
2. Suggested edits or a patched draft.
3. Claims that require maintainer verification.
4. A short verdict: keep, update, or rewrite.
