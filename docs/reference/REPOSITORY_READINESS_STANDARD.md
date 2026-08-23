# Repository Readiness Standard

## Purpose

This standard defines whether a software repository is sufficiently understandable and durable for safe human- and agent-assisted work. Readiness is an operability assessment, not a claim that the product is complete or free of technical debt.

## Assessment values

| Value | Meaning |
|---|---|
| `Ready` | A future contributor can safely discover the current work, authoritative instructions, constraints, supported commands, and next step. |
| `Needs Attention` | A specific gap could materially impede or misdirect work. |
| `Not Assessed` | No current conclusion has been made. |

For `Needs Attention`, record the significant gap and a remediation trigger. Do not turn assessment into unbounded cleanup.

## Minimum readiness

A repository is ready for active work when the following applicable information is discoverable.

### Purpose and authority

- The project purpose and intended outcome are stated.
- Business, engineering, and project-specific sources of authority are distinguishable.
- Conflicting or ambiguous ownership is surfaced for human resolution.

### Current work

- The active scoped outcome is recorded outside chat history.
- Accepted decisions, open questions, completed work, and the next action are preserved.
- Roadmap ideas and backlog items are not presented as authorized active work.

### Agent instructions

- `AGENTS.md` exists when durable agent guidance is needed.
- Instructions contain durable project context and rules, not a temporary status report.
- Instructions route active work to the appropriate project records.
- Requirements, decisions, assumptions, and proposals are distinguishable.
- Safety and external-system boundaries are documented where applicable.
- Cross-project standards are referenced rather than duplicated.

### Engineering operability

- Setup, build, test, lint, migration, and deployment commands are discoverable from committed files when they exist.
- Agents are told to inspect committed implementation and configuration rather than invent details.
- Verification expectations are proportional to the change.
- Unsupported or unavailable checks can be reported clearly.

### Security and data

When applicable:

- secrets and sensitive data are prohibited from source control and logs;
- production access requires explicit authorization and verified targets;
- authentication, authorization, privacy, retention, and external-integration risks are discoverable;
- test or sandbox environments are preferred for consequential integrations.

### Continuity

- A contributor can identify the next action without reconstructing old conversations.
- Important decisions are stored in the document created to preserve them.
- Completed work can be distinguished from planned or deferred work.

## Artifact classification

- **Required:** necessary for the repository's present purpose and risk.
- **Recommended:** normally valuable but may be omitted with a reason.
- **Conditional:** required only when the corresponding concern exists.

A file is not required merely because the template contains a placeholder for it.

## Assessment cadence

- On project creation or activation
- Weekly for active high-priority projects when portfolio review calls for it
- Monthly as a lightweight portfolio scan
- Quarterly as a deeper consistency audit
- After material changes to project structure, delivery process, security boundaries, or authoritative instructions

## Assessment output

Record:

- readiness value;
- assessment date;
- significant gap, if any;
- remediation trigger;
- link to the authoritative active-work record.

Assessment does not authorize repository modification. Remediation must be scoped with the project work or separately approved.
