# System Architecture

This page describes the architecture of the Indigenous Crafts Platform ([#20](https://github.com/Octopus2sgarden/swe573project/issues/20)): the parts of the system, how they talk to each other, and how the backend is organised inside. It follows the decisions in [[Technology Stack]] and the tables in [[Database Schema]].

**Status:** Updated 30 November 2026 (release `0.2.0-beta`) — matches the implemented system

## High-Level Architecture

The system has three containers, started together with `docker compose up`: a web server for the frontend, the backend REST API and the database. Uploaded photos are stored as files, not in the database.

```mermaid
flowchart LR
    user(["User's browser"])

    subgraph docker ["Docker Compose"]
        nginx["<b>frontend</b><br/>Nginx<br/>HTML · Alpine.js · Leaflet"]
        api["<b>backend</b><br/>Spring Boot REST API<br/>Java 25"]
        db[("<b>db</b><br/>PostgreSQL + PostGIS")]
        files[("<b>file storage</b><br/>craft photos")]
    end

    google["Google<br/>(sign-in)"]
    mail["Email service<br/>(SMTP)"]
    osm["OpenStreetMap<br/>(map tiles)"]

    user -- "pages: /" --> nginx
    user -- "API: /api/..." --> nginx
    nginx -- "proxies /api" --> api
    api -- "SQL (JPA)" --> db
    api -- "read / write files" --> files
    api -- "OAuth2 / OpenID Connect" --> google
    api -- "verification and notification emails" --> mail
    user -. "map tiles" .-> osm
```

| Part | Technology | Responsibility | Port (local) |
|---|---|---|---|
| **frontend** | Nginx serving static HTML, CSS and JavaScript | Delivers the pages; forwards every `/api/...` request to the backend | 8000 |
| **backend** | Spring Boot | The REST API: business rules, validation, authentication, authorization | 8080 |
| **db** | PostgreSQL 17 with PostGIS | All data; spatial queries for the map | 5432 |
| **file storage** | A Docker volume (locally and on the server) | Craft photos and production step photos. The database stores only the file key | — |
| Google | External | "Sign in with Google" (#53) | — |
| Email service | External SMTP server | Verification emails (#54) and notifications (#61) | — |
| OpenStreetMap | External | Map tiles, loaded by Leaflet directly in the browser | — |

### Why the frontend goes through Nginx

The browser talks to **one address only**. Nginx serves the pages and forwards `/api/...` to the backend inside the Docker network. Because of this:

- The pages and the API have the same origin, so no CORS setup is needed.
- The backend is not exposed separately in production; only Nginx is public.
- The frontend has no build step and no Node.js (NFR-6.2): Nginx serves the files as they are.

### Wikidata

Wikidata is **not** called while the platform runs. Wikidata IDs are looked up once, when the ontology terms are seeded (#55), and stored in `ontology_term.wikidata_id`. The platform works even if Wikidata is offline (see [[Craft Ontology]]).

## Backend Layers

Every request passes through the same layers. Each layer has one job and only talks to the layer below it.

```mermaid
flowchart TB
    req(["HTTP request<br/>e.g. POST /api/crafts"])
    sec["<b>Security filter</b><br/>reads the JWT, finds the user and role"]
    ctrl["<b>Controller</b> (routes)<br/>maps the URL, validates the request DTO,<br/>returns JSON and the status code"]
    svc["<b>Service</b><br/>business rules and transactions<br/>e.g. only the owner can edit a craft"]
    repo["<b>Repository</b> (data access)<br/>Spring Data JPA: queries, filters, PostGIS"]
    ent["<b>Entities</b><br/>Java classes mapped to tables"]
    db[("PostgreSQL")]
    err["<b>Error handler</b><br/>turns exceptions into clear JSON errors<br/>(400, 401, 403, 404)"]

    req --> sec --> ctrl --> svc --> repo --> ent --> db
    ctrl -. "exceptions" .-> err
    svc -. "exceptions" .-> err
```

| Layer | Spring building block | Does | Does **not** |
|---|---|---|---|
| Security filter | Spring Security filter chain | Checks the JWT, rejects unauthenticated requests to protected URLs (401) | Contain business rules |
| Controller | `@RestController` | Defines the endpoint, checks input with Bean Validation (`@NotBlank`, `@Size`), converts between DTOs and JSON | Talk to the database |
| Service | `@Service`, `@Transactional` | Applies the rules of the requirements, combines several repositories in one transaction, checks ownership and roles (403) | Know about HTTP |
| Repository | `JpaRepository` interfaces | Reads and writes entities; search and filters with JPA Specifications | Contain rules |
| Entity | `@Entity` classes | Mirror the tables in [[Database Schema]] | Leave the backend (the API returns DTOs, never entities) |
| Error handler | `@RestControllerAdvice` | Returns one consistent error format for the whole API | — |

**DTOs** (data transfer objects) are the request and response shapes of the API. Keeping them separate from entities means the database can change without breaking the API, and fields such as `password_hash` can never leak into a response by accident.

**Database changes** are made only by Flyway migrations (`V2__users.sql`, `V3__...`). Hibernate is set to `ddl-auto: validate`: it checks that the entities match the tables but never changes the database by itself.

### Example: adding a craft

1. The *Add a craft* page sends `POST /api/crafts` with the form data as JSON. The browser sends the JWT automatically in the HttpOnly `access_token` cookie (an `Authorization: Bearer` header also works, e.g. for curl).
2. Nginx forwards the request to the backend.
3. The **security filter** checks the token and finds the logged-in user.
4. The **controller** validates the request (a name is present, at least one category is chosen) and calls the service.
5. The **service** checks that each chosen term exists and belongs to the right vocabulary (a color cannot be sent as a category), creates the craft with status `PUBLISHED` (no approval, FR-3.2; drafts are not used for now), and links its terms, tags, dimensions and steps in one transaction. If a rule fails, nothing is saved and the API answers `400` with the field name.
6. The **repositories** save the rows.
7. The controller returns `201 Created` with the new craft's address in the `Location` header (`/api/crafts/{id}`) and its id in the body; the page then opens the craft's detail page.

## Package Structure

The backend is organised **by feature**, with the layers inside each feature. Everything about crafts lives together, so a change to crafts usually touches one folder. The existing `health` package already follows this pattern.

```
backend/src/main/java/org/indigenouscrafts/platform/
├── PlatformApplication.java
├── health/        HealthController                         (done, #22)
├── user/          controller · service · repository · entity · dto   (M2)
├── auth/          login, JWT, Google login, email verification       (M2)
├── craft/         crafts, dimensions, production steps, images       (M3)
├── ontology/      terms and tags                                     (M3)
├── location/      locations and the map                              (M4)
├── community/     comments, likes, bookmarks, follows, notifications (M4)
├── admin/         reports, statistics, logs                          (M5)
└── common/        security config, error handler, file storage
```

## Scalability

NFR-1.1 asks for a design that could serve one million logged-in users. The prototype runs as one instance of each container, but the design does not prevent scaling:

- The backend is **stateless**: logins use JWT, so no session is kept on the server and more backend containers can run behind a load balancer.
- Static pages can be cached or served from a CDN.
- Photos live in file storage, not in the database, so the database stays small.
- PostgreSQL can later get read replicas; the map uses a spatial index (NFR-1.3).

## Deployment

| Environment | How it runs |
|---|---|
| Local development | `docker compose up` on the developer's computer (see the README) |
| Demo (MVP, final) | AWS EC2 t3.small (eu-north-1, Ubuntu 24.04), `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`. A fourth container, **Caddy**, terminates HTTPS (automatic Let's Encrypt certificate for `13-63-28-61.sslip.io`) and forwards to Nginx. Only ports 80/443 are public; photos stay in a Docker volume on the server. The server is stopped when not in use and shut down after the final demo (#66) |

```mermaid
flowchart LR
    user(["Browser"]) -- "HTTPS :443" --> caddy["<b>caddy</b><br/>TLS (Let's Encrypt)"]
    subgraph ec2 ["AWS EC2 · Docker Compose"]
        caddy --> nginx["<b>frontend</b><br/>Nginx"]
        nginx -- "/api/*" --> api["<b>backend</b><br/>Spring Boot"]
        api --> db[("<b>db</b><br/>PostGIS")]
        api --> up[("uploads volume")]
    end
```

Changed from the October draft: AWS instead of Azure (the cloud provider changed during implementation), photos in a Docker volume instead of cloud storage (enough for the demo), Caddy added for HTTPS. Google sign-in and the email service are not implemented yet (#53, #54).

## Related

- [[Technology Stack]] — why these technologies were chosen
- [[Database Schema]] — the tables behind the entities
- [[Craft Ontology]] — the vocabularies used by crafts
