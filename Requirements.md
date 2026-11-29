# Requirements – Indigenous Crafts Platform

## 1. Introduction

The Indigenous Crafts Platform is an informative, domain-specific web application for documenting Indigenous and traditional crafts. Registered users contribute crafts with pictures, stories and detailed descriptions of what makes each craft unique (for example, what distinguishes Kütahya çinisi from other çini). Each craft is linked to the places where it originates and where contributors encountered it, so users can explore crafts on a map, search and compare them, and follow other contributors.

The platform is informative only: it is **not** a marketplace and no crafts are sold.

## 2. Actors

| Actor | Description |
|---|---|
| Guest | Unregistered visitor. Can view the landing page, register and log in. |
| Registered User | A real, logged-in user. Can view all content, contribute crafts and interact with crafts and other users. |
| Administrator | Moderates reported content, manages users and views platform statistics on a dashboard. |

## 3. Glossary

| Term | Meaning |
|---|---|
| Craft | A documented Indigenous or traditional craft (e.g. Kütahya çinisi, a woven scarf, a carving). |
| Category | A class of crafts (e.g. ceramics, textiles, weaving, woodwork), organized in a hierarchy. |
| Ontology | A controlled, structured vocabulary of categories, materials and techniques used to describe crafts consistently. |
| Origin Location | A region or place where a craft originates or is traditionally practiced. |
| Observation Location | The place where the contributor saw or encountered the craft (e.g. during a holiday). |
| Story | The narrative of a craft: its history, cultural relevance and meaning. |
| Contribution | Any content a user adds: a craft, a picture, a video, a comment. |

## 4. Functional Requirements

### 4.1 Registration and Authentication

| ID | Requirement |
|---|---|
| FR-1.1 | The system shall allow a guest to register with a username, email address and password. |
| FR-1.2 | The system shall send a verification email after registration, and the account shall be activated when the email is verified. |
| FR-1.3 | The system shall allow a user to log in with email and password. |
| FR-1.4 | The system shall allow a user to register and log in with a third-party provider (e.g. Google). |
| FR-1.5 | The system shall allow a logged-in user to log out. |
| FR-1.6 | The system shall allow guests to view crafts, but require users to be logged in to contribute content (add crafts, terms, comments, likes). *(Changed 28 Nov 2026: viewing was opened to guests.)* |
| FR-1.7 | The system shall assign each user one role: Registered User or Administrator, and restrict actions according to the role. |

### 4.2 User Profile

| ID | Requirement |
|---|---|
| FR-2.1 | The system shall provide a profile for each user with a profile picture, a description (bio) and the user's location. |
| FR-2.2 | The system shall allow a user to edit their own profile. |
| FR-2.3 | The system shall show a user's contribution history (crafts, pictures, comments) on their profile. |
| FR-2.4 | The system shall allow a user to view other users' profiles and contributions. |

### 4.3 Craft Contribution

| ID | Requirement |
|---|---|
| FR-3.1 | The system shall allow a registered user to add a new craft. |
| FR-3.2 | A craft shall be published immediately; there is no approval step before publishing. |
| FR-3.3 | A craft shall have a name, one or more categories and a description. |
| FR-3.4 | A craft shall optionally have a story covering its history and cultural relevance. |
| FR-3.5 | A craft shall optionally describe what makes it distinctive compared to similar crafts. |
| FR-3.6 | A craft shall optionally have one or more materials. |
| FR-3.7 | A craft shall optionally describe how it is produced (techniques and steps). |
| FR-3.8 | A craft shall optionally describe how its dyes or paints are made. |
| FR-3.9 | A craft shall optionally have one or more colors. |
| FR-3.10 | A craft shall optionally have dimensions (width, height, depth, weight) with a unit of measurement. |
| FR-3.11 | The system shall allow a user to upload one or more pictures for a craft. |
| FR-3.12 | The system shall allow a user to add video links for a craft. |
| FR-3.13 | The system shall guide users with field descriptions and examples, since describing a craft can be difficult. |
| FR-3.14 | The system shall allow the owner of a craft to edit it. |
| FR-3.15 | The system shall allow the owner of a craft or an administrator to delete it. |
| FR-3.16 | The system shall record the history of changes to a craft (who changed what and when). |
| FR-3.17 | The system shall display a craft detail page with all its information, pictures, videos, locations and contributor. |

### 4.4 Categories and Ontology

| ID | Requirement |
|---|---|
| FR-4.1 | The system shall organize crafts into a hierarchy of categories (e.g. Ceramics → Çini → Kütahya çinisi). |
| FR-4.2 | The system shall provide controlled vocabularies (ontology) for categories, materials and production techniques. |
| FR-4.3 | The system shall let users select categories, materials and techniques from the ontology when adding a craft, and let logged-in users add new terms without admin approval. *(Changed 28 Nov 2026.)* |
| FR-4.4 | The system shall optionally link ontology terms to an external knowledge base (e.g. Wikidata). |

### 4.5 Locations and Map

| ID | Requirement |
|---|---|
| FR-5.1 | The system shall allow a user to associate one or more origin locations with a craft. |
| FR-5.2 | The system shall allow a user to record the observation location where they encountered the craft. |
| FR-5.3 | A location shall have a name, country, region, latitude and longitude. |
| FR-5.4 | The system shall allow a user to choose a location by searching or by selecting a point on a map. |
| FR-5.5 | The system shall show the locations of a craft on a map on its detail page. |
| FR-5.6 | The system shall provide a map page that shows markers for all crafts by location. |
| FR-5.7 | The system shall list the crafts at a location when the user selects its marker. |

### 4.6 Search, Discovery and Comparison

| ID | Requirement |
|---|---|
| FR-6.1 | The system shall allow users to search crafts by name, description and story. |
| FR-6.2 | The system shall allow users to filter crafts by category, location/region, material, technique and color. |
| FR-6.3 | The system shall allow combining multiple filters. |
| FR-6.4 | The system shall include crafts in narrower categories when a broader category is searched (e.g. "Çini" also returns "Kütahya çinisi"). |
| FR-6.5 | The system shall allow a user to compare two or more crafts side by side. |
| FR-6.6 | The system shall log each search with its query and the number of results. |

### 4.7 Community and Interaction

| ID | Requirement |
|---|---|
| FR-7.1 | The system shall allow a registered user to like a craft. *(29 Nov 2026: like and save are one "favorite" action; the count is shown as likes.)* |
| FR-7.2 | The system shall allow a registered user to save (bookmark) a craft and view saved crafts. |
| FR-7.3 | The system shall allow a registered user to comment on a craft. |
| FR-7.4 | The system shall allow the author of a comment or an administrator to delete it. |
| FR-7.5 | The system shall allow a registered user to follow a craft and be notified of new comments and changes. |
| FR-7.6 | The system shall allow a registered user to follow other users and see their new contributions in a feed. |
| FR-7.7 | The system shall send email notifications for followed activity, which the user can turn on or off. |
| FR-7.8 | The system shall allow a registered user to report a craft, comment or user for abusive or inaccurate content. |

### 4.8 Administration

| ID | Requirement |
|---|---|
| FR-8.1 | The system shall provide an administrator dashboard. |
| FR-8.2 | The dashboard shall show how many crafts were added over a selected time period. |
| FR-8.3 | The dashboard shall show the number of users and contributions. |
| FR-8.4 | The dashboard shall show how many searches were made and how many of them returned results. |
| FR-8.5 | The system shall allow an administrator to view and resolve reports. |
| FR-8.6 | The system shall allow an administrator to remove any craft, picture or comment. |
| FR-8.7 | The system shall allow an administrator to suspend a user account. |
| FR-8.8 | The system shall restrict all administration functions to administrators. |

## 5. Non-Functional Requirements

### 5.1 Performance and Scalability

| ID | Requirement |
|---|---|
| NFR-1.1 | The system architecture shall be designed to scale to 1 million concurrently logged-in users (stateless API, horizontal scaling, caching). |
| NFR-1.2 | API requests for listing and viewing crafts shall respond within 1 second under normal load. |
| NFR-1.3 | The map page shall load and display markers within 3 seconds. |
| NFR-1.4 | Craft lists shall be paginated with at most 20 items per page. |

### 5.2 Security and Privacy

| ID | Requirement |
|---|---|
| NFR-2.1 | Passwords shall be stored only as salted hashes (e.g. bcrypt). |
| NFR-2.2 | Authenticated requests shall use tokens (JWT) that expire after a limited time. |
| NFR-2.3 | Third-party login shall use the OAuth 2.0 / OpenID Connect standard. |
| NFR-2.4 | All user input shall be validated on the server side. |
| NFR-2.5 | Uploaded pictures shall be limited to image types (JPEG, PNG, WebP) and a maximum size of 5 MB. |
| NFR-2.6 | The deployed system shall be served over HTTPS. |
| NFR-2.7 | Email addresses shall not be shown to other users. |

### 5.3 Usability

| ID | Requirement |
|---|---|
| NFR-3.1 | The interface shall prioritize functionality over visual design; it shall be simple and consistent. |
| NFR-3.2 | The interface shall be usable on desktop and mobile screen widths. |
| NFR-3.3 | Contributing a craft shall be simple: a logged-in user shall be able to add a basic craft (name, category, description, picture) in under 3 minutes. |
| NFR-3.4 | Forms shall show clear validation messages next to the related field. |

### 5.4 API Quality

| ID | Requirement |
|---|---|
| NFR-4.1 | The platform shall provide its own REST API, used by the web frontend. |
| NFR-4.2 | The API shall follow consistent resource naming, HTTP status codes and error responses. |
| NFR-4.3 | The API shall be documented with OpenAPI (Swagger). |

### 5.5 Reliability and Logging

| ID | Requirement |
|---|---|
| NFR-5.1 | The system shall log user activity (logins, contributions, searches) for statistics and auditing. |
| NFR-5.2 | The system shall log errors with enough detail to diagnose problems. |
| NFR-5.3 | The database shall be backed up regularly in the deployed environment. |

### 5.6 Maintainability and Deployment

| ID | Requirement |
|---|---|
| NFR-6.1 | The backend shall be implemented in Python or Java; the frontend technology is free to choose. |
| NFR-6.2 | Node.js and C# shall not be used anywhere in the project. |
| NFR-6.3 | All components (backend, frontend, database) shall run with Docker. |
| NFR-6.4 | The system shall be deployed to a cloud provider (e.g. Azure) for the demo, and the deployment shall be shut down afterwards to stop costs. |
| NFR-6.5 | The source code shall be version-controlled on GitHub (mono repo or multiple repos), with work tracked in issues. |
| NFR-6.6 | Core backend functionality shall be covered by automated tests. |
| NFR-6.7 | Any use of AI tools during development shall be documented. |

### 5.7 Ethical and Cultural Considerations

| ID | Requirement |
|---|---|
| NFR-7.1 | Content shall respect the cultural relevance of each craft; abusive or inaccurate content can be reported and removed. |
| NFR-7.2 | Each contribution shall be attributed to its contributor. |

## 6. Requirements Traceability

Each user story is traced to its functional requirements, use cases and the GitHub issues that implement it. See [[User Stories]] and [[Use Cases]].

| User Story | Functional Requirements | Use Case | Issues |
|---|---|---|---|
| US-01 Register with email | FR-1.1, FR-1.2 | UC-01 | #27, #54 |
| US-02 Log in and log out | FR-1.3, FR-1.5 | UC-02, UC-03 | #28, #30 |
| US-03 Log in with Google | FR-1.4 | UC-02 | #53 |
| US-04 Set up my profile | FR-2.1, FR-2.2 | UC-04 | #63 |
| US-05 See a contributor's history | FR-2.3, FR-2.4 | UC-05 | #47, #63 |
| US-06 Add a craft quickly | FR-3.1 – FR-3.3, FR-3.11 | UC-06 | #31, #32, #35, #36 |
| US-07 Describe a craft in detail | FR-3.5 – FR-3.10 | UC-06 | #31, #36 |
| US-08 Tell the story of a craft | FR-3.4 | UC-06 | #31, #36 |
| US-09 Get help describing a craft | FR-3.13 | UC-06 | #58 |
| US-10 Add videos | FR-3.12 | UC-06 | #56 |
| US-11 Edit or delete my craft | FR-3.14, FR-3.15 | UC-07, UC-08 | #34 |
| US-12 See the change history | FR-3.16 | UC-07 | #57 |
| US-13 View a craft | FR-3.17 | UC-09 | #33, #37 |
| US-14 Choose categories from a list | FR-4.1 – FR-4.4 | UC-06 | #52, #55 |
| US-15 Add where a craft comes from | FR-5.1, FR-5.3, FR-5.4 | UC-06 | #39, #40, #41 |
| US-16 Add where I saw a craft | FR-5.2 | UC-06 | #39, #41 |
| US-17 Explore crafts on a map | FR-5.5 – FR-5.7 | UC-11 | #40, #42 |
| US-18 Search for crafts | FR-6.1, FR-6.4 | UC-10 | #43, #44 |
| US-19 Filter crafts | FR-6.2, FR-6.3 | UC-10 | #43, #44 |
| US-20 Compare crafts | FR-6.5 | UC-12 | #62 |
| US-21 Like and save crafts | FR-7.1, FR-7.2 | UC-13 | #46 |
| US-22 Comment on a craft | FR-7.3, FR-7.4 | UC-14 | #45 |
| US-23 Follow users | FR-7.6 | UC-15 | #59 |
| US-24 Follow a craft | FR-7.5 | UC-15 | #60 |
| US-25 Receive email notifications | FR-7.7 | UC-16 | #61 |
| US-26 Report abusive content | FR-7.8 | UC-17 | #48 |
| US-27 Handle reports | FR-8.5, FR-8.6 | UC-18 | #14 |
| US-28 Suspend a user | FR-8.7 | UC-19 | #14 |
| US-29 See platform statistics | FR-6.6, FR-8.1 – FR-8.4 | UC-20 | #64, #65 |

Cross-cutting requirements: FR-1.6 and FR-1.7 (access control) are implemented in #29; non-functional requirements are covered by the epics #15 (API), #16 (Testing) and #17 (Deployment).

## Changelog

| Date | Requirement | Change | Reason |
|---|---|---|---|
| 28 Nov 2026 | FR-1.6 | Guests can view crafts; login is required only to contribute | A documentation platform is more useful when anyone can read it (answers open question 1) |
| 28 Nov 2026 | FR-4.3 | Logged-in users add ontology terms without approval | Simpler for the MVP; each term stores who added it, admins can remove content |
| 29 Nov 2026 | FR-7.1, FR-7.2 | Like and save merged into one "favorite" action | One action is simpler; the count is shown as likes |
| 29 Nov 2026 | FR-7.5–FR-7.7 | Following and notifications moved to future work | Not needed for the core workflow |
| 29 Nov 2026 | NFR-6.4 | Demo deployment on AWS EC2 (instead of Azure), HTTPS with Caddy | See [[System Architecture]] |

## 7. Open Questions

1. Can guests (not logged in) view crafts, or is all content visible only to registered users?
2. Should email verification be required before a user can contribute?
3. Is the 1 million concurrent users requirement a design goal, or must it be demonstrated?
4. Which ontology or external knowledge base (if any) is expected?
