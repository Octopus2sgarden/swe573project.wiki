# Project Management

## Tools

| Tool | Use |
|---|---|
| [GitHub Issues](https://github.com/Octopus2sgarden/swe573project/issues) | Tasks, requirements, bugs and documentation work |
| [Milestones](https://github.com/Octopus2sgarden/swe573project/milestones) | Group issues by project phase and deadline |
| [Project Board](https://github.com/users/Octopus2sgarden/projects/3) | Track the status of every issue |
| GitHub Wiki | Project documentation |

## Issue Structure

Work is organized in two levels:

- **Epics** (title starts with `EPIC:`) describe a large feature area with its scope and Definition of Done.
- **Task issues** are small, implementable pieces of work. Each task references its epic with `Part of #<epic number>`.

Each task issue contains:

- Title (imperative, e.g. "Implement login endpoint with JWT")
- Reference to its epic and, where relevant, to requirements (`FR-x.y`)
- Task checklist
- Acceptance criteria
- Assignee
- Labels
- Milestone

## Epics

| Epic | Milestone |
|---|---|
| #6 Project Foundation | M1 |
| #10 Authentication | M2 |
| #15 API | M2 (endpoints are built with each feature) |
| #11 Craft Management | M3 |
| #25 Frontend | M3 |
| #38 Location & Map | M4 |
| #12 Search & Discovery | M4 |
| #13 Community | M4 |
| #14 Administration | M5 |
| #16 Testing | M5 |
| #17 Deployment | M6 |

## Milestones

| Milestone | Due date | Goal |
|---|---|---|
| M1 – Project Foundation | 2026-10-09 | Requirements, design documents, project setup |
| M2 – Authentication | 2026-10-16 | Registration, login, Google login, roles |
| M3 – Craft Management | 2026-10-30 | Adding, viewing and editing crafts; ontology |
| M4 – Community & Interaction | 2026-11-13 | Locations and map, search, comparison, social features |
| M5 – Administration & Testing | 2026-11-27 | Admin dashboard, logging, automated tests |
| M6 – Deployment & Finalization | 2026-12-07 | Cloud deployment and API documentation |
| M7 – Final Buffer & Presentation | 2026-12-11 | Bug fixing, final report, presentation and demo |

## Labels

| Category | Labels | Meaning |
|---|---|---|
| Type | `type: requirements`, `type: feature`, `type: documentation`, `type: testing`, `type: bug` | Kind of work |
| Area | `area: backend`, `area: api`, `area: database`, `area: frontend` | Part of the system |
| Epic | `epic: project-foundation`, `epic: authentication`, `epic: craft-management`, `epic: location-map`, `epic: search-discovery`, `epic: community`, `epic: administration`, `epic: api`, `epic: frontend`, `epic: testing`, `epic: deployment`, `epic: presentation` | Feature area the issue belongs to |
| Priority | `priority: high`, `priority: medium`, `priority: low` | Order of work |
| Other | `wontfix` | Issue will not be worked on |

## Issue Lifecycle

Every issue moves through the columns of the project board:

**Todo → In Progress → Review → Done**

| Status | Meaning |
|---|---|
| Todo | Planned, not started |
| In Progress | Being worked on by the assignee |
| Review | Work is finished and being checked against the acceptance criteria |
| Done | Acceptance criteria are met; the issue is closed |

Commits reference their issue (e.g. `Add craft model (#31)`), and pull requests close issues with `Closes #31`.

## Responsibility

Each issue is assigned to a team member, who keeps its status on the board up to date and comments on progress or blockers.

## Customer Validation

Requirements and major decisions are validated with the customer (the course instructor). Open questions are listed in [[Requirements]], and answers are recorded in [[Requirements Elicitation]].
