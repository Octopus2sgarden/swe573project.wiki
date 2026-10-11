# Project Roadmap

The project is developed in the following phases. Each phase corresponds to one or more GitHub milestones; see [[Project Management]] for the full milestone list.

| Phase | Milestones | Due |
|---|---|---|
| 1. Requirements Elicitation and Analysis | M1 | 2026-10-09 |
| 2. System Design | M1 | 2026-10-09 |
| 3. Implementation | M2, M3, M4, M5 | 2026-10-16 – 2026-11-27 |
| 4. Testing | M5 | 2026-11-27 |
| 5. Deployment | M6 | 2026-12-07 |
| 6. Finalization | M7 | 2026-12-11 |

## Phase 1 — Requirements Elicitation and Analysis (M1)

- [x] Identify the customer
- [x] Prepare elicitation questions and conduct the session ([[Requirements Elicitation]])
- [x] Identify functional and non-functional requirements ([[Requirements]])
- [x] Write user stories with acceptance criteria ([[User Stories]])
- [x] Write use cases and the use case diagram ([[Use Cases]])
- [ ] Validate the requirements with the customer
- [ ] Resolve open questions

## Phase 2 — System Design (M1)

- [ ] Select the technology stack (#19)
- [ ] Design the system architecture (#20)
- [ ] Design the database schema and ER diagram (#21)
- [ ] Design the craft ontology (#52)
- [ ] Set up the backend, frontend and database projects (#22, #23, #24)

## Phase 3 — Implementation (M2 – M5)

| Milestone | Focus |
|---|---|
| M2 – Authentication | Registration, email verification, login, Google login, roles |
| M3 – Craft Management | Craft model and ontology, craft form, detail and list pages, pictures, videos, change history |
| M4 – Community & Interaction | Locations and map, search and filters, comparison, comments, likes, bookmarks, following, notifications, reporting |
| M5 – Administration | Activity and search logging, admin dashboard, report handling |

## Phase 4 — Testing (M5)

- Unit and API tests for the main flows
- Authentication and authorization tests
- Fix identified defects
- Validate the system against the acceptance criteria in [[User Stories]]

## Phase 5 — Deployment (M6)

- Deploy backend, frontend and database to the cloud (e.g. Azure)
- Publish the API documentation (Swagger)
- Test the production environment

## Phase 6 — Finalization (M7)

- Final bug fixing and code freeze
- Final report and documentation
- Presentation and demo
- Shut down the cloud deployment after the demo
