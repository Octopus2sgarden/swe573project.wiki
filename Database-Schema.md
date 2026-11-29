# Database Schema

This page defines the database schema and ER diagram of the Indigenous Crafts Platform ([#21](https://github.com/Octopus2sgarden/swe573project/issues/21)). It covers every entity needed for milestones M2 – M5 and follows the [[Requirements]], the [[Craft Ontology]] and the *Add a craft* mockup (`docs/mockups/add-craft.png`).

**Status:** Draft — 22 October 2026
**Database:** PostgreSQL with PostGIS, migrations with Flyway (see [[Technology Stack]])

## Overview

The schema has six parts:

| Part | Tables | Used in |
|---|---|---|
| **Users** | `app_user`, `email_verification_token` | M2 |
| **Crafts** | `craft`, `craft_dimension`, `production_step`, `craft_image`, `craft_video`, `craft_source` | M3 |
| **Vocabulary** | `ontology_term`, `craft_term`, `tag`, `craft_tag` | M3 |
| **Places** | `location`, `craft_location` | M4 |
| **Community** | `comment`, `craft_like`, `bookmark`, `craft_follow`, `user_follow`, `notification`, `report` | M4 |
| **Logging** | `activity_log`, `search_log`, plus the Envers audit tables | M3, M5 |

The diagram is split in two so it stays readable. Both diagrams share `APP_USER` and `CRAFT`.

## Diagram 1: Crafts and Their Description

```mermaid
erDiagram
    APP_USER ||--o{ CRAFT : "contributes"
    CRAFT |o--o{ CRAFT : "kind of"
    CRAFT ||--o{ CRAFT_DIMENSION : "has size"
    CRAFT ||--o{ PRODUCTION_STEP : "is made in"
    CRAFT ||--o{ CRAFT_IMAGE : "is shown in"
    CRAFT_IMAGE |o--o{ PRODUCTION_STEP : "illustrates"
    CRAFT ||--o{ CRAFT_VIDEO : "is shown in"
    CRAFT ||--o{ CRAFT_SOURCE : "is backed by"
    CRAFT ||--o{ CRAFT_TERM : "is described by"
    ONTOLOGY_TERM ||--o{ CRAFT_TERM : "describes"
    ONTOLOGY_TERM |o--o{ ONTOLOGY_TERM : "parent of"
    CRAFT ||--o{ CRAFT_TAG : "is tagged"
    TAG ||--o{ CRAFT_TAG : "tags"
    CRAFT ||--o{ CRAFT_LOCATION : "is found at"
    LOCATION ||--o{ CRAFT_LOCATION : "has"

    CRAFT {
        bigint id PK
        bigint created_by FK "APP_USER"
        bigint parent_craft_id FK "optional: variant of another craft"
        varchar name "required"
        varchar local_name "e.g. Ebru"
        text alt_names "other names, for search"
        text description "required"
        text cultural_relevance
        text history
        varchar heritage_recognition "e.g. UNESCO list, 2014"
        text distinctive_features
        text transmission "e.g. master-apprentice"
        text dye_making "how dyes or paints are made"
        varchar shape "FLAT or OBJECT_3D"
        varchar length_unit "MM, CM, M, IN"
        varchar weight_unit "G, KG, LB"
        varchar size_note
        varchar status "DRAFT, PUBLISHED, REMOVED"
        timestamptz created_at
        timestamptz updated_at
    }
    CRAFT_DIMENSION {
        bigint craft_id PK,FK
        varchar dimension PK "WIDTH, HEIGHT, DEPTH, DIAMETER, WEIGHT"
        numeric value_from
        numeric value_to "optional: a range"
    }
    PRODUCTION_STEP {
        bigint id PK
        bigint craft_id FK
        int step_no
        text text
        bigint image_id FK "optional"
    }
    CRAFT_IMAGE {
        bigint id PK
        bigint craft_id FK
        bigint uploaded_by FK "APP_USER"
        varchar file_key "path in file storage"
        varchar content_type "JPEG, PNG, WebP"
        int size_bytes "max 5 MB"
        varchar caption
        varchar credit
        boolean is_cover
        int sort_order
        timestamptz created_at
    }
    CRAFT_VIDEO {
        bigint id PK
        bigint craft_id FK
        varchar url
        varchar title
        int sort_order
    }
    CRAFT_SOURCE {
        bigint id PK
        bigint craft_id FK
        varchar title
        varchar url "optional"
    }
    ONTOLOGY_TERM {
        bigint id PK
        varchar vocabulary "CATEGORY, MATERIAL, TECHNIQUE, TOOL, COLOR, REGION, PERIOD"
        varchar slug UK
        varchar label
        varchar local_name
        bigint parent_id FK
        varchar wikidata_id
        varchar color_hex
    }
    CRAFT_TERM {
        bigint craft_id PK,FK
        bigint term_id PK,FK
        varchar role "only for REGION: ORIGIN, PRACTICED, SPREAD"
    }
    TAG {
        bigint id PK
        varchar name UK "lowercase, e.g. paper-art"
    }
    CRAFT_TAG {
        bigint craft_id PK,FK
        bigint tag_id PK,FK
    }
    LOCATION {
        bigint id PK
        varchar name "e.g. Istanbul workshop"
        varchar country
        varchar region
        geography point "PostGIS Point, lat/long"
        bigint created_by FK "APP_USER"
    }
    CRAFT_LOCATION {
        bigint craft_id PK,FK
        bigint location_id PK,FK
        varchar role PK "PRACTICED, SEEN, BOUGHT, LEARNED, EXHIBITED"
        varchar note
        bigint added_by FK "APP_USER"
    }
```

`ONTOLOGY_TERM` is shown with its key columns only; the full definition is on the [[Craft Ontology]] page.

## Diagram 2: Users, Community and Administration

```mermaid
erDiagram
    APP_USER ||--o{ EMAIL_VERIFICATION_TOKEN : "verifies with"
    APP_USER ||--o{ COMMENT : "writes"
    CRAFT ||--o{ COMMENT : "receives"
    APP_USER ||--o{ CRAFT_LIKE : "likes"
    CRAFT ||--o{ CRAFT_LIKE : "is liked"
    APP_USER ||--o{ BOOKMARK : "saves"
    CRAFT ||--o{ BOOKMARK : "is saved"
    APP_USER ||--o{ CRAFT_FOLLOW : "follows"
    CRAFT ||--o{ CRAFT_FOLLOW : "is followed"
    APP_USER ||--o{ USER_FOLLOW : "follows"
    APP_USER ||--o{ USER_FOLLOW : "is followed"
    APP_USER ||--o{ NOTIFICATION : "receives"
    APP_USER ||--o{ REPORT : "files"
    APP_USER |o--o{ ACTIVITY_LOG : "does"
    APP_USER |o--o{ SEARCH_LOG : "searches"

    APP_USER {
        bigint id PK
        varchar username UK
        varchar email UK "never shown to others"
        varchar password_hash "BCrypt; null for Google-only accounts"
        varchar auth_provider "LOCAL or GOOGLE"
        varchar provider_subject "Google account id"
        varchar role "USER or ADMIN"
        varchar status "PENDING, ACTIVE, SUSPENDED"
        varchar display_name
        text bio
        varchar profile_picture_key
        varchar location_text "e.g. Istanbul, Türkiye"
        boolean email_notifications
        timestamptz created_at
        timestamptz updated_at
    }
    EMAIL_VERIFICATION_TOKEN {
        bigint id PK
        bigint user_id FK
        varchar token_hash UK
        timestamptz expires_at
        timestamptz used_at
    }
    COMMENT {
        bigint id PK
        bigint craft_id FK
        bigint author_id FK
        text body
        timestamptz created_at
        timestamptz deleted_at "soft delete"
    }
    CRAFT_LIKE {
        bigint user_id PK,FK
        bigint craft_id PK,FK
        timestamptz created_at
    }
    BOOKMARK {
        bigint user_id PK,FK
        bigint craft_id PK,FK
        timestamptz created_at
    }
    CRAFT_FOLLOW {
        bigint user_id PK,FK
        bigint craft_id PK,FK
        timestamptz created_at
    }
    USER_FOLLOW {
        bigint follower_id PK,FK
        bigint followed_id PK,FK
        timestamptz created_at
    }
    NOTIFICATION {
        bigint id PK
        bigint recipient_id FK
        bigint actor_id FK
        varchar type "NEW_COMMENT, CRAFT_CHANGED, NEW_CONTRIBUTION"
        varchar target_type "CRAFT, COMMENT"
        bigint target_id
        timestamptz created_at
        timestamptz read_at
        timestamptz emailed_at
    }
    REPORT {
        bigint id PK
        bigint reporter_id FK
        varchar target_type "CRAFT, COMMENT, IMAGE, USER"
        bigint target_id
        varchar reason "ABUSIVE, INACCURATE, SPAM, OTHER"
        text details
        varchar status "OPEN, RESOLVED, DISMISSED"
        bigint resolved_by FK "APP_USER, admin"
        timestamptz resolved_at
        timestamptz created_at
    }
    ACTIVITY_LOG {
        bigint id PK
        bigint user_id FK
        varchar action "LOGIN, CRAFT_CREATED, COMMENT_ADDED"
        varchar target_type
        bigint target_id
        timestamptz created_at
    }
    SEARCH_LOG {
        bigint id PK
        bigint user_id FK
        varchar query
        jsonb filters
        int result_count
        timestamptz created_at
    }
```

## Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| User table name | `app_user`, not `user` | `user` is a reserved word in PostgreSQL |
| Roles | One `role` column (`USER`, `ADMIN`) | FR-1.7 gives each user exactly one role; a separate role table adds nothing |
| Email verification | `status = PENDING` until the token is used; tokens are stored **hashed** | FR-1.2; a leaked database does not reveal usable links |
| Google login | Same `app_user` table; `auth_provider` and `provider_subject` identify the Google account, `password_hash` is empty | FR-1.4; one user model for both login types |
| Craft type | No separate *CraftType* table; a type is a **category term** | Decided in [[Craft Ontology]] |
| Kind of | `craft.parent_craft_id` points to another craft (e.g. Hatip ebrusu → Ebru) | Mockup field *Kind of*; a variant is a craft of its own with its own photos and story |
| Tools | New `TOOL` vocabulary in `ontology_term` | Mockup field *Tools*; tools can be searched and compared like materials |
| Tags | Free keywords in `tag` / `craft_tag`, created by users | Mockup field *Tags*; unlike ontology terms, tags belong to no vocabulary and have no hierarchy, so they are quick informal keywords |
| Dimensions | One row per dimension with `value_from` / `value_to`; shape and units on the craft | Mockup shows ranges, a 2D/3D shape and units; rows avoid ten mostly empty columns |
| Production steps | Ordered rows, each optionally with a photo | Mockup *Production* section; FR-3.7 |
| Images | Only the **file key** is stored; the file itself lives in file storage (a Docker volume locally, cloud storage in M6) | Keeps the database small and backups fast |
| Region vs. location | Regions are ontology terms (where a craft is a tradition); a **location** is a map point with a **role** (practiced, seen, bought, learned, exhibited) | FR-5.1, FR-5.2; decided in [[Craft Ontology]] |
| Coordinates | PostGIS `geography(Point, 4326)` with a spatial index | Fast map queries (NFR-1.3); distances in metres |
| Draft and removed crafts | `craft.status`; a craft is visible to others only when `PUBLISHED` | Mockup *Save draft*; FR-3.2 still holds because *Publish* makes it visible at once. Admin removal keeps the row for reports and history |
| Comments | Soft delete with `deleted_at` | Reports on a deleted comment still have something to point to |
| Reports | One table with `target_type` + `target_id` | One admin queue for crafts, comments, images and users (FR-7.8, FR-8.5). This target is not a real foreign key, so the backend checks that it exists |
| Activity feed | No feed table; the feed is a query on `activity_log` for the users someone follows | FR-7.6 without storing the same data twice |
| Change history | **Hibernate Envers** creates `craft_aud`, related `_aud` tables and `revinfo` (with the user who made the change) automatically | FR-3.16, #57; not drawn above because the tables mirror `craft` |
| Keys | `bigint` identity primary keys; join tables use composite keys | Simple, fast, and the same pattern everywhere |
| Timestamps | `timestamptz` (stored in UTC) | Users in different time zones see correct times |

## Indexes

| Table | Index | Why |
|---|---|---|
| `craft` | Full-text index on name, local name, alt names, description and history | Search (FR-6.1) |
| `craft` | `status`, `created_at` | Listing published crafts and the admin statistics (FR-8.2) |
| `craft_term` | `term_id` | Filters by category, material, technique and color (FR-6.2) |
| `location` | GiST index on `point` | Map markers (FR-5.6) |
| `comment`, `craft_image` | `craft_id` | Craft detail page |
| `notification` | `recipient_id, read_at` | Unread notifications |
| `search_log`, `activity_log` | `created_at` | Dashboard statistics (FR-8.4) |

## Implementation

Each part is created by its own Flyway migration in the issue that first needs it, so the database grows together with the code. Status on 30 Nov 2026 (release `0.2.0-beta`): V1–V9 are implemented and deployed; V10 and V11 are planned.

| Migration | Tables | Issue |
|---|---|---|
| `V1__enable_postgis` | PostGIS extension | [#21](https://github.com/Octopus2sgarden/swe573project/issues/21) |
| `V2__users` | `app_user`, `email_verification_token` | [#26](https://github.com/Octopus2sgarden/swe573project/issues/26), [#54](https://github.com/Octopus2sgarden/swe573project/issues/54) |
| `V3__crafts_and_ontology` | `craft`, `craft_dimension`, `production_step`, `ontology_term`, `craft_term`, `tag`, `craft_tag` | [#31](https://github.com/Octopus2sgarden/swe573project/issues/31) |
| `V4__seed_ontology_terms` | data: 268 terms in `ontology_term` | [#55](https://github.com/Octopus2sgarden/swe573project/issues/55) |
| `V5__ontology_term_created_by` | `ontology_term.created_by` (who added a term) | [#55](https://github.com/Octopus2sgarden/swe573project/issues/55) |
| `V6__media` | `craft_image`, `craft_video`, `craft_source` | [#35](https://github.com/Octopus2sgarden/swe573project/issues/35), [#56](https://github.com/Octopus2sgarden/swe573project/issues/56) |
| `V7__locations` | `location` (PostGIS geography point, GiST index), `craft_location` (role) | [#39](https://github.com/Octopus2sgarden/swe573project/issues/39) |
| `V8__search` | `unaccent` extension for accent-insensitive search | [#43](https://github.com/Octopus2sgarden/swe573project/issues/43) |
| `V9__community` | `comment`, `bookmark` (favorites) | [#45](https://github.com/Octopus2sgarden/swe573project/issues/45), [#46](https://github.com/Octopus2sgarden/swe573project/issues/46) |
| `V10__audit` *(planned)* | Envers tables (change history) | [#57](https://github.com/Octopus2sgarden/swe573project/issues/57) |
| `V11__logging` *(planned)* | `activity_log`, `search_log` | [#64](https://github.com/Octopus2sgarden/swe573project/issues/64) |

Not implemented (future work): `craft_follow`, `user_follow`, `notification`, `report`.

## Open Points

- Confirm the location roles (practiced, seen, bought, learned, exhibited) with the customer.
- Decide whether drafts are needed in the first version or can be added later.
- Open question 1 in [[Requirements]] (can guests view crafts?) does not change the schema, only the access rules.
