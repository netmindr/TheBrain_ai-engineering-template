# TheBrain Software Project Template

A reusable foundation for creating software repositories that are understandable, safe to change, and easy for humans and agents to resume.

The guiding question is: **How do we build software consistently without inventing process or technology before a project needs it?**

## Current scope

This repository currently establishes:

- durable agent-instruction principles;
- a recommended project-documentation pattern;
- repository-readiness criteria;
- separation of active work, roadmap direction, backlog, and completed history;
- responsibility boundaries among humans, agents, business sources, and project repositories.

It does **not** yet establish a universal language, framework, cloud platform, architecture, CI system, branching model, release process, or license.

## Authoritative guidance

- [Foundation specification](FOUNDATION_SPECIFICATION.md)
- [Repository readiness standard](docs/reference/REPOSITORY_READINESS_STANDARD.md)
- [Documentation pattern](docs/reference/DOCUMENTATION_PATTERN.md)
- [Instructions for maintaining this template](AGENTS.md)

## How to use this repository

When starting or modernizing a project:

1. Select only the assets relevant to the project.
2. Replace template-specific text with confirmed project context.
3. Create a project-specific `AGENTS.md`.
4. Create an active Feature document or equivalent scoped plan when work begins.
5. Add Roadmap, Backlog, archive, security, contribution, architecture, or deployment documents only when those information types exist.
6. Discover setup, build, test, lint, migration, and deployment commands from committed tooling; never invent them.
7. Record undecided choices explicitly and resolve them in scoped project work.

This repository is not a checklist requiring every placeholder file. Empty files and directories are candidates for future standards, not proof that every project needs them.

## Artifact levels

| Level | Meaning |
|---|---|
| Required | Needed for a repository to be safely understood or operated in its current state. |
| Recommended | Usually valuable, but may be omitted with a clear reason. |
| Conditional | Required only when the project has the corresponding concern, such as deployment, sensitive data, external APIs, or public contribution. |

See the documentation pattern for the current classification.

## Adoption principle

Adopt standards during project creation or when meaningful work resumes. Do not perform portfolio-wide documentation churn merely to make old repositories resemble the template.
