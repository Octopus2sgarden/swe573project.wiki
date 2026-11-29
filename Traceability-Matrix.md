# Requirements Traceability Matrix

Links each requirement in [[Requirements]] to its implementation and automated tests.
Status: ✅ done · 🟡 partial · ⬜ planned (before 8 Dec) · ➖ out of scope (Future work) · ❓ to check

Last updated: 30 Nov 2026 (release `0.2.0-beta`, tag `milestone-2`, deployed). Requirement status for the MVP milestone with code/test/deploy links: [m2 report](https://github.com/Octopus2sgarden/swe573project/blob/milestone-2/reports/m2_gunes.md#3-requirement-status). Tests: 63 JUnit tests run by GitHub Actions on every push/PR.

## Functional requirements

| ID | Requirement (short) | Status | Implementation | Tests |
|---|---|---|---|---|
| FR-1.1 | Register | ✅ | `auth/RegistrationService` | RegistrationServiceTest |
| FR-1.2 | Email verification | ⬜ | #54 (undecided) | – |
| FR-1.3 | Login | ✅ | `auth/LoginService` (JWT) | LoginServiceTest |
| FR-1.4 | Google login | ⬜ | #53 (undecided) | – |
| FR-1.5 | Logout | ✅ | frontend (token removed) | – |
| FR-1.6 | Login required to view | 🟡 | **Changed (28 Nov):** guests may view, only logged-in users contribute → update Requirements | ❓ |
| FR-1.7 | Roles (user/admin) | ✅ | `security/CurrentUserConverter` (role from DB) | CurrentUserConverterTest |
| FR-2.1 | Profile (picture, bio, location) | 🟡 | `profile/ProfileService`, profile.html; picture #63 | ProfileServiceTest |
| FR-2.2 | Edit own profile | ✅ | PUT /api/me/profile | ProfileServiceTest |
| FR-2.3 | Contribution history on profile | ✅ | /api/users/{username}/crafts | ProfileServiceTest |
| FR-2.4 | View other profiles | ✅ | /api/users/{username}, profile.html?user= | ProfileServiceTest |
| FR-3.1 | Add craft | ✅ | `craft/CraftService.create`, add-craft page | CraftServiceTest |
| FR-3.2 | Published immediately | ✅ | no approval step | CraftServiceTest |
| FR-3.3–3.10 | Craft fields (categories, story, materials, steps, dyes, colors, dimensions) | ✅ | V3 schema, CraftService | CraftServiceTest (create_*) |
| FR-3.11 | Pictures | ✅ | `craft/CraftImageService` (JPEG/PNG/WebP, cover) | CraftImageServiceTest |
| FR-3.12 | Video links | ✅ | craft_video, YouTube/Vimeo embed (#56) | CraftServiceTest (update_savesVideoLinks…) |
| FR-3.13 | Field guidance | ❓ | form hints | – |
| FR-3.14 | Owner edits | ✅ | CraftService.update (#34) | CraftServiceTest (update_*) |
| FR-3.15 | Owner/admin deletes (soft) | ✅ | CraftService.remove (#34) | CraftServiceTest (remove_*) |
| FR-3.16 | Change history | ⬜ | #57 (Envers, V10) | – |
| FR-3.17 | Craft detail page | ✅ | craft detail page | CraftServiceTest (get_*) |
| FR-4.1–4.3 | Hierarchical ontology, select terms | ✅ | `ontology/*`, V3/V4; users add terms without approval | OntologyServiceTest |
| FR-4.4 | Wikidata link | ❓ | column in V3 (`OntologyTerm`) | – |
| FR-5.1–5.3 | Craft locations with roles | ✅ | V7 location + craft_location (PostGIS) (#39–#42) | CraftServiceTest (update_savesNewPlace…) |
| FR-5.4 | Choose location by search or map click | ✅ | places.js (Nominatim), add-craft map click | – |
| FR-5.5–5.7 | Detail map, map page, markers | ✅ | GET /api/crafts/map, Leaflet | CraftServiceTest (mapMarkers_…) |
| FR-6.1–6.4 | Search, filters, combine, narrower terms | ✅ | Specifications + unaccent (#43/#44) | CraftServiceTest (withDescendants…, specification…, escapeLike…) |
| FR-6.5 | Compare crafts | ✅ | compare.html (#62) | – |
| FR-6.6 | Search logging | ⬜ | #64 (V11) | – |
| FR-7.1–7.2 | Like / save | ✅ | Favorites = likes (#46) | FavoriteServiceTest |
| FR-7.3–7.4 | Comment, delete comment | ✅ | `comment/CommentService` (#45) | CommentServiceTest |
| FR-7.5–7.7 | Follow crafts/users, notifications | ➖ | Future work | – |
| FR-7.8 | Report content | ⬜ | not started | – |
| FR-8.1, 8.3 | Admin dashboard, counts | ✅ | /api/admin/stats, admin page (#65) | AdminServiceTest |
| FR-8.2, 8.4 | Crafts per period, search stats | ⬜ | needs #64 | – |
| FR-8.5 | Resolve reports | ⬜ | depends on FR-7.8 | – |
| FR-8.6 | Admin removes content | ✅ | remove + restore crafts, delete comments | AdminServiceTest, CommentServiceTest |
| FR-8.7 | Suspend user | ✅ | /api/admin/users/{id}/status; login refuses SUSPENDED | AdminServiceTest, CurrentUserConverterTest |
| FR-8.8 | Admin-only functions | ✅ | role checked from DB per request | CurrentUserConverterTest |

## Non-functional requirements

| ID | Requirement (short) | Status | Evidence |
|---|---|---|---|
| NFR-1.1–1.3 | Scalability, response times | 🟡 | stateless JWT API; not load-tested |
| NFR-1.4 | Pagination ≤ 20 | ❓ | check page size |
| NFR-2.1 | Salted password hashes | ✅ | Spring `PasswordEncoder` · RegistrationServiceTest |
| NFR-2.2 | Expiring JWT | ✅ | LoginServiceTest |
| NFR-2.3 | OAuth for 3rd-party login | ⬜ | with #53 |
| NFR-2.4 | Server-side validation | ✅ | service checks · *_isRejected tests |
| NFR-2.5 | Image types, 5 MB | ✅ | application.yml 5MB · CraftImageServiceTest |
| NFR-2.6 | HTTPS | ✅ | Caddy (Let's Encrypt), https://13-63-28-61.sslip.io |
| NFR-2.7 | Emails hidden | ✅ | ProfileServiceTest (public fields only) |
| NFR-3.x | Simple, responsive UI | ✅ | Pico CSS, follows mockups |
| NFR-4.1–4.2 | Own REST API | ✅ | /api/* |
| NFR-4.3 | OpenAPI/Swagger | ✅ | springdoc, /api/swagger-ui.html (PR #93) |
| NFR-5.1–5.2 | Activity/error logging | ⬜ | #64 |
| NFR-5.3 | DB backups | ⬜ | – |
| NFR-6.1–6.2 | Java backend, no Node/C# | ✅ | Spring Boot (Java 25); frontend plain JS |
| NFR-6.3 | Docker | ✅ | docker-compose.yml / .prod.yml |
| NFR-6.4 | Cloud deploy, shut down after | ✅ | AWS EC2 eu-north-1; #66 shut down after 8 Dec |
| NFR-6.5 | GitHub + issues | ✅ | this repo |
| NFR-6.6 | Automated tests | ✅ | 63 JUnit tests, `.github/workflows/ci.yml` |
| NFR-6.7 | AI use documented | ✅ | AI_USAGE.md + report |
| NFR-7.1 | Report/remove inaccurate content | 🟡 | admin removal ✅, user reports ⬜ |
| NFR-7.2 | Attribution | ✅ | creator on craft, comments, terms |
