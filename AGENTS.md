# Software Project Template — Agent Instructions

## Project purpose

This repository defines reusable engineering approaches, project-documentation patterns, agent-readiness standards, and a starter structure for future software projects. It is an authoritative cross-project source for how projects should be organized and made safe to resume.

This repository is a template and standards source, not a product implementation. Do not select a technology stack, cloud platform, architecture, test framework, deployment process, or licensing model unless the user has explicitly established it as a reusable default.

## Scope of these instructions

These instructions govern maintenance of `netmindr/TheBrain_SoftwareProjectTemplate`. A project created from this template must replace template-specific context with its own purpose, constraints, authoritative sources, supported commands, and active work records. Do not leave a generated project claiming that it maintains the template.

## Authoritative documents

| Document | Purpose |
|---|---|
| `README.md` | Explains what the template provides and how to adopt it. |
| `FOUNDATION_SPECIFICATION.md` | Records established principles, responsibilities, lifecycle expectations, and undecided areas. |
| `docs/reference/REPOSITORY_READINESS_STANDARD.md` | Defines the reusable readiness standard used to assess agent-assisted projects. |
| `docs/reference/DOCUMENTATION_PATTERN.md` | Defines the recommended AGENTS, Feature, Roadmap, Backlog, and archive pattern. |
| Other files and directories | Optional starter assets whose contents must be justified before adoption. Empty placeholders are not established standards. |

## Working principles

- Distinguish established reusable standards from proposals and undecided choices.
- Prefer technology-neutral guidance unless a concrete reusable default has been accepted.
- Keep durable working rules separate from active implementation status.
- Make required, recommended, and conditional artifacts explicit.
- Do not require a document merely because a placeholder exists in this repository.
- Treat committed files and configuration as the source of truth for supported commands.
- Do not copy business-specific guidance into this repository. Company strategy belongs in `netmindr/TheBrain_BusinessStrategy`; Fisher Pest Solutions context belongs in `fisherpesttn/Documentation`.
- Project-specific architecture and implementation decisions belong in each project repository.
- Preserve the smallest useful standard. Add process only when it improves safety, continuity, quality, or decision clarity.
- When Codex creates a commit, prepend `Codex:` to the commit subject.

## Changing the standard

When changing reusable guidance:

1. Identify the recurring problem the change solves.
2. State whether the change is required, recommended, or conditional.
3. Check for conflicts with existing foundation principles and documentation routing.
4. Avoid silently imposing a technology or organization-specific choice.
5. Update all affected templates and explanatory documents together.
6. Record unresolved choices as undecided rather than filling them with assumptions.

## Verification

Documentation changes must be checked for working links, consistent terminology, clear ownership, and contradictions. Code, scripts, workflows, or configuration added later must use discoverable verification commands supported by committed files.
