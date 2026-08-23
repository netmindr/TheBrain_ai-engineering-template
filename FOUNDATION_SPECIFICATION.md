# Foundation Specification

## 1. Vision

Provide a technology-neutral starting point for software repositories that preserves intent, decisions, safe working practices, and continuity across human and agent work.

## 2. Goals

- Make project purpose, current work, constraints, and next steps discoverable.
- Establish reusable documentation and agent-readiness standards.
- Separate durable rules from temporary project status.
- Reduce dependence on chat history or individual memory.
- Support incremental adoption without unnecessary process.

## 3. Non-goals

This foundation does not currently prescribe:

- a programming language, framework, runtime, or database;
- a cloud provider, hosting model, or infrastructure-as-code tool;
- a branching, release, or deployment strategy;
- a universal architecture or dependency pattern;
- a test framework, coverage target, or quality gate;
- a project-management system;
- a license.

These remain project decisions until explicitly accepted as reusable defaults.

## 4. Repository philosophy

- Committed code, configuration, and durable documents are the source of truth.
- Active work must be recoverable without relying on chat history.
- The smallest process that preserves safety and continuity is preferred.
- Roadmap and backlog items are information, not authorization.
- Standards must state whether they are required, recommended, or conditional.
- Business guidance and project implementation details remain in their authoritative repositories.

## 5. Project lifecycle

A project may be created, active, waiting, maintained, paused, or complete. Portfolio status is managed outside the project repository, while the project repository preserves its own current scoped work and technical state.

When work begins or resumes, assess repository readiness and repair only gaps needed for the scoped work.

## 6. Folder and document responsibilities

Use document purpose rather than filename alone:

- `AGENTS.md`: durable project context and working rules;
- active Feature or equivalent plan: current scope, decisions, state, and next step;
- Roadmap: long-term direction not yet authorized;
- Backlog: known deferred work;
- archive: completed Feature history;
- architecture and decision records: durable technical rationale when needed;
- reference: supporting material that is not active project state.

Not every project requires every document or folder.

## 7. Agent responsibilities

Agents should:

- inspect the repository before assuming implementation facts;
- distinguish requirements, decisions, assumptions, and proposals;
- keep changes within authorized scope;
- preserve accepted behavior and architecture;
- discover commands from committed files;
- verify changes proportionately and report what could not be run;
- protect secrets and sensitive data;
- update the durable record when work changes information it exists to preserve.

Tool-specific behavior belongs in project instructions only when it is durable and relevant to repository work.

## 8. Human responsibilities

Humans retain authority over:

- business intent and priorities;
- significant scope and architectural decisions;
- production access and consequential external actions;
- unresolved choices that materially change the project;
- acceptance of reusable standards.

Agents should ask when these decisions cannot be derived safely.

## 9. Documentation standard

The documentation pattern and repository-readiness standard are authoritative companion documents. Documentation must have a defined purpose, owner, and routing rule. Avoid duplication across business, portfolio, template, and project repositories.

## 10. Definition of ready

A repository is ready for agent-assisted work when a future contributor can discover:

- why the project exists;
- what scoped outcome is active;
- which instructions and sources are authoritative;
- what decisions and constraints apply;
- how supported checks are run;
- what the next action is;
- what must not be exposed or changed.

Readiness is not the same as completeness or absence of technical debt.

## 11. Definition of done

A reusable-standard change is done when:

- the recurring problem and intended outcome are clear;
- required, recommended, and conditional guidance is distinguished;
- affected documents agree;
- undecided choices remain explicitly undecided;
- examples do not masquerade as universal requirements;
- links and terminology have been checked.

Project-specific definitions of done belong in the relevant project.

## 12. Naming standards

No universal source-code naming standard is established. Document names should communicate their purpose. Feature records use a consistent repository-selected convention; `docs/Feature_<Name>.md` is the current recommended default.

## 13. Review process

Review reusable standards for clarity, conflicts, unintended technology commitments, and unnecessary process. Repository readiness may be assessed weekly for active high-priority projects, on activation, monthly at portfolio level, and quarterly for deeper consistency.

## 14. Future improvements

Potential future work includes:

- deciding which placeholder assets remain valuable;
- creating starter templates for common project types;
- establishing accepted CI, security, architecture, and delivery defaults;
- adding validation for required documentation fields;
- testing the template against real project creation and migration scenarios.

Listing an improvement does not authorize implementing it.
