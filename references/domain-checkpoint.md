# Domain Checkpoint

Use this checkpoint when the workflow touches business or product language.

`CONTEXT.md` conventions (glossary-only, entry format) and the ADR decision test are owned by the `$domain-modeling` skill — apply that skill for glossary updates and for deciding whether a decision deserves an ADR. This file only defines the term-status table used during PRD work.

## Term Table

| Term | Status | Meaning | Source | Conflicts |
| --- | --- | --- | --- | --- |
| `<term>` | approved / candidate / conflict | `<definition>` | user / CONTEXT.md / code / ADR / assumption | `<conflict or none>` |

## Rules

- Approved terms can be used in the PRD and issue titles.
- Candidate terms must be labeled as assumptions.
- Conflicts must block PRD approval unless they are explicitly out of scope.
