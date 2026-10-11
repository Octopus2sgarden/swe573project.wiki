# Use Cases – Indigenous Crafts Platform

Use cases are derived from the [[User Stories]] and the [[Requirements]].

## 1. Actors

| Actor | Type | Description |
|---|---|---|
| Guest | Primary | Unregistered visitor. Can register and log in. |
| Registered User | Primary | Logged-in user. Views, contributes and interacts with crafts. |
| Administrator | Primary | Inherits everything a Registered User can do; additionally moderates content and views statistics. |
| Google OAuth | Secondary (external system) | Authenticates users who sign in with Google. |
| Email Service | Secondary (external system) | Sends verification and notification emails. |
| Map Service | Secondary (external system) | Provides map tiles and place search (e.g. OpenStreetMap). |

## 2. Use Case Diagram

[[images/use-case-diagram.png|alt=Use case diagram]]

The diagram source is in [images/use-case-diagram.puml](https://github.com/Octopus2sgarden/swe573project/wiki/images/use-case-diagram.puml) (PlantUML).

## 3. Use Case List

| ID | Use Case | Primary Actor | User Stories |
|---|---|---|---|
| UC-01 | Register | Guest | US-01 |
| UC-02 | Log In | Guest | US-02, US-03 |
| UC-03 | Log Out | Registered User | US-02 |
| UC-04 | Manage Profile | Registered User | US-04 |
| UC-05 | View User Profile | Registered User | US-05 |
| UC-06 | Add Craft | Registered User | US-06 – US-10, US-14 – US-16 |
| UC-07 | Edit Craft | Registered User | US-11, US-12 |
| UC-08 | Delete Craft | Registered User, Administrator | US-11 |
| UC-09 | View Craft | Registered User | US-13 |
| UC-10 | Search and Filter Crafts | Registered User | US-18, US-19 |
| UC-11 | Explore Crafts on Map | Registered User | US-17 |
| UC-12 | Compare Crafts | Registered User | US-20 |
| UC-13 | Like / Save Craft | Registered User | US-21 |
| UC-14 | Comment on Craft | Registered User | US-22 |
| UC-15 | Follow User / Craft | Registered User | US-23, US-24 |
| UC-16 | Receive Notifications | Registered User | US-25 |
| UC-17 | Report Content | Registered User | US-26 |
| UC-18 | Handle Reports | Administrator | US-27 |
| UC-19 | Suspend User | Administrator | US-28 |
| UC-20 | View Statistics Dashboard | Administrator | US-29 |

## 4. Use Case Descriptions

### UC-01 – Register

| | |
|---|---|
| **Primary actor** | Guest |
| **Secondary actors** | Email Service |
| **Preconditions** | The guest is not logged in. |
| **Postconditions** | A new, verified user account exists. |

**Main flow**
1. The guest opens the registration page.
2. The guest enters a username, email address and password.
3. The system validates the input and checks that the username and email are not in use.
4. The system creates an inactive account and asks the Email Service to send a verification email.
5. The guest opens the verification link.
6. The system activates the account and shows a confirmation.

**Alternative flows**
- 3a. The email or username is already in use: the system shows an error; return to step 2.
- 3b. The password is shorter than 8 characters: the system shows an error; return to step 2.
- 2a. The guest chooses "Sign up with Google": continue with UC-02 (Google flow); the account is created as verified.
- 5a. The link has expired: the system offers to resend the verification email.

---

### UC-02 – Log In

| | |
|---|---|
| **Primary actor** | Guest |
| **Secondary actors** | Google OAuth |
| **Preconditions** | The guest has an active account, or a Google account. |
| **Postconditions** | The user is logged in and receives an access token. |

**Main flow**
1. The guest opens the login page.
2. The guest enters email and password.
3. The system verifies the credentials.
4. The system logs the user in and records the login in the activity log.
5. The system shows the home page.

**Alternative flows**
- 2a. The guest chooses "Sign in with Google": the system redirects to Google OAuth; after approval Google returns the user's identity; the system finds or creates the account; continue at step 4.
- 3a. Invalid credentials: the system shows "Invalid email or password"; return to step 2.
- 3b. The account is not verified: the system offers to resend the verification email.
- 3c. The account is suspended: the system shows a suspension message.

---

### UC-06 – Add Craft

| | |
|---|---|
| **Primary actor** | Registered User |
| **Secondary actors** | Map Service |
| **Preconditions** | The user is logged in and verified. |
| **Postconditions** | The craft is published and visible to all registered users. Followers of the user are notified. |

**Main flow**
1. The user selects "Add Craft".
2. The system shows the craft form with hints and examples for each field.
3. The user enters the name and description and selects one or more categories from the category hierarchy.
4. The user optionally enters the story (history and cultural relevance), distinctive features, materials, techniques, production steps, dye/paint making, colors and dimensions with a unit.
5. The user uploads one or more pictures and optionally adds video links.
6. The user adds origin locations and optionally an observation location by searching or clicking on the map.
7. The user submits the form.
8. The system validates the input, saves the craft, records it in the change history and the activity log, and publishes it immediately.
9. The system notifies the user's followers (UC-16) and shows the craft detail page.

**Alternative flows**
- 8a. A required field is missing or a picture is invalid (type or size above 5 MB): the system highlights the field with an error message; return to step 3.
- 7a. The user cancels: nothing is saved.

---

### UC-07 – Edit Craft

| | |
|---|---|
| **Primary actor** | Registered User (owner of the craft) |
| **Preconditions** | The user is logged in and is the owner of the craft. |
| **Postconditions** | The craft is updated and the change is recorded in its history. |

**Main flow**
1. The owner opens the craft and selects "Edit".
2. The system shows the craft form filled with the current values.
3. The owner changes fields and submits.
4. The system validates and saves the changes, and records who changed what and when.
5. The system notifies users who follow the craft.

**Alternative flows**
- 1a. The user is not the owner: the "Edit" option is not shown; a direct request is rejected.
- 4a. Validation fails: the system shows errors; return to step 3.

---

### UC-10 – Search and Filter Crafts

| | |
|---|---|
| **Primary actor** | Registered User |
| **Preconditions** | The user is logged in. |
| **Postconditions** | Matching crafts are shown; the search is logged. |

**Main flow**
1. The user enters a keyword in the search box.
2. The user optionally selects filters: category, region, material, technique, color.
3. The system finds crafts whose name, description or story match the keyword and that satisfy all filters; a category filter includes its narrower categories.
4. The system logs the query, filters and number of results.
5. The system shows the results as a paginated list (20 per page).
6. The user opens a craft (UC-09) or selects crafts to compare (UC-12).

**Alternative flows**
- 3a. No crafts match: the system shows "No crafts found" and suggests removing filters. The search is still logged with 0 results.

---

### UC-11 – Explore Crafts on Map

| | |
|---|---|
| **Primary actor** | Registered User |
| **Secondary actors** | Map Service |
| **Preconditions** | The user is logged in. |
| **Postconditions** | None. |

**Main flow**
1. The user opens the map page.
2. The system loads the map from the Map Service and shows a marker for each location with crafts; origin and observation locations have different markers.
3. The user zooms and moves the map, and selects a marker.
4. The system lists the crafts at that location.
5. The user opens a craft (UC-09).

**Alternative flows**
- 2a. Filters from UC-10 are active: only matching crafts are shown on the map.

---

### UC-12 – Compare Crafts

| | |
|---|---|
| **Primary actor** | Registered User |
| **Preconditions** | The user is logged in; at least two crafts exist. |
| **Postconditions** | None. |

**Main flow**
1. The user selects "Add to comparison" on two or more crafts (from search results or detail pages).
2. The user opens the comparison page.
3. The system shows the selected crafts side by side with categories, materials, techniques, colors, dimensions, locations and a picture in aligned rows.

**Alternative flows**
- 2a. Fewer than two crafts are selected: the system asks the user to select at least two.

---

### UC-17 – Report Content

| | |
|---|---|
| **Primary actor** | Registered User |
| **Preconditions** | The user is logged in. |
| **Postconditions** | A report is created and visible to administrators. |

**Main flow**
1. The user selects "Report" on a craft, comment or user profile.
2. The system asks for a reason (abusive, culturally inaccurate, spam, other) and an optional note.
3. The user submits the report.
4. The system saves the report with status "open" and confirms.

**Alternative flows**
- 3a. The user has already reported the same content: the system informs them that the report exists.

---

### UC-18 – Handle Reports

| | |
|---|---|
| **Primary actor** | Administrator |
| **Preconditions** | The administrator is logged in. |
| **Postconditions** | The report is resolved. |

**Main flow**
1. The administrator opens the report list.
2. The system shows open reports with the reported content, reason and reporter.
3. The administrator opens a report and reviews the content.
4. The administrator removes the content.
5. The system removes the content, marks the report as resolved and logs the action.

**Alternative flows**
- 4a. The content is acceptable: the administrator dismisses the report; it is marked resolved.
- 4b. The author repeatedly violates the rules: the administrator suspends the user (UC-19).

---

### UC-20 – View Statistics Dashboard

| | |
|---|---|
| **Primary actor** | Administrator |
| **Preconditions** | The administrator is logged in. |
| **Postconditions** | None. |

**Main flow**
1. The administrator opens the dashboard.
2. The administrator selects a time period (default: last 30 days).
3. The system shows the number of crafts added per day/week, total users, total contributions, number of open reports, the number of searches and the percentage of searches that returned at least one result.

**Alternative flows**
- 1a. A non-administrator tries to open the dashboard: the system denies access.
