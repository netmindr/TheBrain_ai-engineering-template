# Reusable Project Documentation Pattern

## Purpose

This pattern separates durable rules, active work, long-term direction, deferred work, and completed history. It is based on practices proven useful in `fisherpesttn/quickbooks_connector` and remains technology-neutral.

## Recommended structure

| Artifact | Level | Purpose |
|---|---|---|
| `README.md` | Required | Explain project purpose and how a human gets oriented. Include supported setup and verification commands when they exist. |
| `AGENTS.md` | Required when agents work in the repository | Preserve durable project context, conventions, safety boundaries, document routing, and working rules. |
| Active Feature or equivalent plan | Required for non-trivial active work | Preserve scope, status, decisions, open questions, completed work, and one next step. |
| `docs/Roadmap.md` | Conditional | Preserve long-term direction and ideas not yet active. |
| `docs/Backlog.md` | Conditional | Preserve known deferred work outside the active Feature. |
| `docs/archive/` | Conditional | Preserve completed Feature records when historical context remains useful. |
| Architecture or decision records | Conditional | Preserve durable technical rationale that future work must respect. |
| `SECURITY.md` | Conditional | Explain security reporting or project-specific security practices when exposure or sensitivity warrants it. |
| `CONTRIBUTING.md` | Conditional | Explain contribution workflow when contributors need it. |
| `.env.example` | Conditional | List non-secret configuration keys when environment configuration exists. |

## AGENTS.md pattern

A project-specific `AGENTS.md` should cover applicable items:

1. Project purpose and repository relationships
2. Scope and purpose of the instruction file
3. Document routing
4. Durable working principles
5. Implementation and verification behavior
6. Security, sensitive-data, and external-system boundaries
7. Established conventions
8. Important decisions not yet established

Do not use `AGENTS.md` as a live task list, progress report, or substitute for an active Feature document. Do not copy template-maintenance instructions into a generated project.

## Active Feature pattern

Recommended filename: `docs/Feature_<Name>.md`.

A Feature record should contain:

- title and status;
- purpose and intended outcome;
- confirmed scope and explicit non-goals;
- accepted decisions;
- open questions;
- current implementation state;
- completed work;
- verification state;
- blockers and dependencies;
- one concrete next step.

A Feature is a scoped body of work, not necessarily a user-visible product feature. Use another term if the project has an established equivalent.

## Roadmap pattern

The roadmap contains long-term product or platform direction. It may include sequence, desired capabilities, and integration ideas. It is not a commitment, active implementation status, or authorization to begin work.

## Backlog pattern

The backlog contains known deferred work outside the active Feature. Recording an item does not authorize addressing it during unrelated work. Keep Feature-specific follow-ups with the Feature until it is complete.

## Archive pattern

Move completed Feature records to `docs/archive/` when retaining them improves historical understanding. Mark the Feature complete before moving it. Do not archive durable decisions that remain applicable; preserve those in instructions, architecture records, or decision records as appropriate.

## Routing rule

Store information in the document whose purpose is to preserve it:

- durable working rule → `AGENTS.md`;
- current scoped state → active Feature;
- long-term idea → Roadmap;
- deferred unrelated work → Backlog;
- durable technical rationale → architecture or decision record;
- completed scoped history → archive.

If ownership remains unclear, ask rather than duplicating the information.

## Adoption

Use this pattern when creating a project or when meaningful work resumes. Improve only the documentation needed to support the scoped work. Existing repositories need not be rewritten merely for visual consistency.
