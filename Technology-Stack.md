<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Technology Stack</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This page records the technology decision for the Indigenous Crafts Platform (<a href="https://github.com/Octopus2sgarden/swe573project/issues/19">#19</a>), the reasons behind it, and the risks it brings.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Decision date:</strong><span class="Apple-converted-space"> </span>12 October 2026<span class="Apple-converted-space"> </span><strong>Status:</strong><span class="Apple-converted-space"> </span>Accepted</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Constraints</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The customer set the following constraints during [[Requirements Elicitation]]:</p>
Constraint | Requirement
-- | --
Backend must be written in Python or Java; the frontend is free to choose | NFR-6.1
Node.js and C# must not be used anywhere (this also rules out npm-based frontend tooling) | NFR-6.2
We build our own REST API, used by the web frontend | NFR-4.1
Database: PostgreSQL or MongoDB | NFR-6.3
All components run with Docker | NFR-6.3
Deployed to a cloud provider for the demo, then shut down | NFR-6.4
Mono repo or multiple repos are both allowed | NFR-6.5

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Project Structure</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>swe573project/
├── backend/             # Spring Boot application (Maven)
│   └── src/main/java/...  controller / service / repository / model / security
├── frontend/            # Static HTML, CSS and JavaScript served by Nginx
├── docker-compose.yml   # postgres (PostGIS), backend, frontend (nginx)
└── README.md
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Related Issues</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="https://github.com/Octopus2sgarden/swe573project/issues/19">#19 Select technology stack</a></li><li><a href="https://github.com/Octopus2sgarden/swe573project/issues/20">#20 Design system architecture</a></li><li><a href="https://github.com/Octopus2sgarden/swe573project/issues/22">#22 Set up backend project</a></li><li><a href="https://github.com/Octopus2sgarden/swe573project/issues/23">#23 Set up database and local environment</a></li><li><a href="https://github.com/Octopus2sgarden/swe573project/issues/24">#24 Set up frontend project</a></li></ul># Technology Stack

This page records the technology decision for the Indigenous Crafts Platform ([[#19](https://github.com/Octopus2sgarden/swe573project/issues/19)](https://github.com/Octopus2sgarden/swe573project/issues/19)), the reasons behind it, and the risks it brings.

**Decision date:** 12 October 2026
**Status:** Accepted

## Constraints

The customer set the following constraints during [[Requirements Elicitation]]:

| Constraint | Requirement |
|---|---|
| Backend must be written in Python or Java; the frontend is free to choose | NFR-6.1 |
| Node.js and C# must not be used anywhere (this also rules out npm-based frontend tooling) | NFR-6.2 |
| We build our own REST API, used by the web frontend | NFR-4.1 |
| Database: PostgreSQL or MongoDB | NFR-6.3 |
| All components run with Docker | NFR-6.3 |
| Deployed to a cloud provider for the demo, then shut down | NFR-6.4 |
| Mono repo or multiple repos are both allowed | NFR-6.5 |

## Decision

| Layer | Choice |
|---|---|
| Language | **Java 25** (LTS) |
| Backend framework | **Spring Boot 4.1** (Spring Web, Spring Data JPA, Spring Security, Bean Validation) |
| Build tool | Maven |
| Database | **PostgreSQL** with the **PostGIS** extension |
| Database migrations | Flyway |
| Authentication | Spring Security with JWT (stateless); Google login with Spring Security OAuth2 Client |
| Change history | Hibernate Envers |
| API documentation | springdoc-openapi (Swagger UI) |
| Frontend | Static HTML pages with **Alpine.js** for interactivity, **Leaflet** with OpenStreetMap for maps, and a classless CSS framework (Pico CSS). All loaded from a CDN, no build step and no Node.js. |
| Web server for the frontend | Nginx, which also proxies `/api` to the backend |
| Testing | JUnit 5, Mockito, Spring Boot Test, Testcontainers (real PostgreSQL in tests) |
| Containers | Docker and Docker Compose |
| Repository | Mono repo: `backend/`, `frontend/`, `docker-compose.yml` |
| Cloud | Microsoft Azure (details decided in M6) |

## Why This Stack

### 1. It satisfies every constraint

Java is one of the two allowed backend languages. The frontend uses plain HTML, Alpine.js and Leaflet from a CDN, so there is no npm, no bundler and no Node.js anywhere in the project (NFR-6.2). The frontend talks to the backend only through the REST API, so the API is the real interface of the system and not an afterthought (NFR-4.1).

### 2. It fits the requirements technically

| Need | How the stack covers it |
|---|---|
| Registration, login, JWT tokens (NFR-2.1, NFR-2.2) | Spring Security with BCrypt password hashing and JWT |
| Google login (NFR-2.3, #53) | Spring Security OAuth2 Client (OpenID Connect) |
| Role-based authorization (#29) | Spring Security method and URL rules (`USER`, `ADMIN`) |
| Server-side validation (NFR-2.4) | Bean Validation (`@NotBlank`, `@Size`, ...) on request DTOs |
| Craft change history (#57) | Hibernate Envers keeps a revision for every change |
| Map and locations (#39 – #42, NFR-1.3) | PostGIS geometry columns and spatial queries, displayed with Leaflet |
| Search and filters (#43) | JPA Specifications and PostgreSQL full-text search |
| API documentation (NFR-4.3) | springdoc-openapi generates the OpenAPI spec and Swagger UI from the code |
| Automated tests (NFR-6.6) | JUnit 5, Mockito and Testcontainers |
| Logging (NFR-5.1, NFR-5.2) | SLF4J and Logback, plus an activity log table |

### 3. It supports the scalability goal

NFR-1.1 asks the architecture to be designed for one million concurrently logged-in users. The backend is **stateless**: authentication uses JWT, so no session is stored on the server, and any number of backend containers can run behind a load balancer. Static frontend files are served by Nginx and can be cached or put on a CDN. PostgreSQL can later be extended with read replicas and caching. The prototype will run as a single instance, but nothing in the design prevents horizontal scaling.

### 4. It leads to a clear architecture

Spring Boot encourages a layered structure (controller → service → repository) with strong typing. This makes the design easy to show in the architecture diagram (#20), easy to test layer by layer, and easy to explain in the final report.

### 5. It is a learning opportunity

Choosing Spring Boot is also a deliberate learning opportunity: it is widely used in industry, and building a full application with it gives hands-on experience with layered architecture, Spring Security, JPA and testing with real databases.

## Alternatives Considered

| Option | Why it was not chosen |
|---|---|
| Python with Django | Faster to start (built-in admin panel and authentication), and equally familiar. Not chosen because Spring Boot better matches the learning goals of the course and gives a more explicit, layered architecture. |
| Python with FastAPI | Lightweight, but authentication, admin, migrations and many other parts would need to be assembled by hand. |
| MongoDB | Allowed, but the data is strongly relational (crafts, categories, materials, users, comments, follows) and PostGIS gives mature spatial queries. |
| React / Vue / Angular | Excluded: their standard tooling needs Node.js (NFR-6.2). |
| Server-rendered pages (Thymeleaf) | Would work without Node.js, but the pages would not use the REST API, and server sessions conflict with the stateless JWT design. |
| Multiple repositories | More overhead for a one-person team. A mono repo keeps issues, code and Docker setup in one place. |

## Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Spring Boot needs more code than Django (no built-in admin panel, email verification written by hand) | Extra time is planned for M2 (Authentication) and M5 (Administration). If M4 gets tight, low-priority issues (e.g. #60 following crafts, #61 email notifications) can be reduced in scope. |
| Spring Security configuration is complex | Start with a minimal JWT setup in M2 and add Google login only after basic login works. |
| No frontend build tools | Keep the frontend simple (NFR-3.1); share code between pages with small plain JavaScript modules. |
| Cloud costs | Deploy only for the demo and shut it down afterwards (#66). |

## Project Structure

```
swe573project/
├── backend/             # Spring Boot application (Maven)
│   └── src/main/java/...  controller / service / repository / model / security
├── frontend/            # Static HTML, CSS and JavaScript served by Nginx
├── docker-compose.yml   # postgres (PostGIS), backend, frontend (nginx)
└── README.md
```

## Related Issues

- [[#19 Select technology stack](https://github.com/Octopus2sgarden/swe573project/issues/19)](https://github.com/Octopus2sgarden/swe573project/issues/19)
- [[#20 Design system architecture](https://github.com/Octopus2sgarden/swe573project/issues/20)](https://github.com/Octopus2sgarden/swe573project/issues/20)
- [[#22 Set up backend project](https://github.com/Octopus2sgarden/swe573project/issues/22)](https://github.com/Octopus2sgarden/swe573project/issues/22)
- [[#23 Set up database and local environment](https://github.com/Octopus2sgarden/swe573project/issues/23)](https://github.com/Octopus2sgarden/swe573project/issues/23)
- [[#24 Set up frontend project](https://github.com/Octopus2sgarden/swe573project/issues/24)](https://github.com/Octopus2sgarden/swe573project/issues/24)