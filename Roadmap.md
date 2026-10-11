# Project Roadmap

The project is developed in the following phases. Each phase corresponds to one or more GitHub milestones; see [[Project Management]] for the full milestone list.

The final presentation is on **9 December 2026**, the last day of the course. Everything must be finished by 8 December.

| Dates | Milestone | Focus |
|---|---|---|
| until 13 Oct | M1 | Requirements, user stories and use cases delivered; technology decision |
| 14 – 18 Oct | M1 – Project Foundation | Architecture, ER diagram, ontology, project setup |
| 19 – 25 Oct | M2 – Authentication | Registration, email verification, login, Google login, roles |
| 26 Oct – 8 Nov | M3 – Craft Management | Craft model and ontology, craft pages, pictures, change history |
| 9 – 22 Nov | M4 – Community & Interaction | Week 1: locations, map, search. Week 2: comments, likes, profiles, following, reports, comparison |
| 23 – 29 Nov | M5 – Administration & Testing | Logging, admin dashboard, automated tests |
| 30 Nov – 4 Dec | M6 – Deployment & Finalization | Cloud deployment, API documentation, production testing |
| 5 – 8 Dec | M7 – Final Buffer & Presentation | Bug fixing, final report, presentation and demo rehearsal |
| **9 Dec** | **Final** | **Final presentation and demo**; shut down the deployment afterwards |

If time runs short, `priority: low` issues (videos, email notifications, following crafts) are dropped first.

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

## Phase 3 — Implementation (M2 – M5, 19 Oct – 29 Nov)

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

## Phase 6 — Finalization (M7, 5 – 9 Dec)

- Final bug fixing and code freeze
- Final report and documentation
- Presentation and demo
- Shut down the cloud deployment after the demo
