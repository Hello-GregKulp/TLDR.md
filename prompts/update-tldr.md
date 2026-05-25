# Update a TLDR.md

You are updating `TLDR.md` after a meaningful architecture, workflow, validation, deployment, data, or security change.

Goal: keep the repo-local orientation layer accurate without turning it into a full manual.

## Instructions

1. Inspect the current `TLDR.md`.
2. Inspect the change that triggered the update.
3. Update only the sections affected by the change.
4. Preserve concise wording and clear sequencing.
5. Add or update warnings if the change affects risky areas.
6. Add or update validation commands only when they are supported by repo evidence.
7. Link to deeper docs instead of duplicating long explanations.

## Constraints

- Do not invent facts.
- Do not include secrets, credentials, or private notes.
- Do not make TLDR.md tool-specific.
- Do not duplicate the README.
- Do not include stale command output.
- If uncertain, mark the uncertainty for maintainer review.

## Output

Provide:

1. The proposed `TLDR.md` changes.
2. A short explanation of why each section changed.
3. Any assumptions or maintainer verification needed.
