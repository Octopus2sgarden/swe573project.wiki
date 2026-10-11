# User Stories – Indigenous Crafts Platform

Each story has an ID, a priority (High / Medium / Low), the related functional requirements from the [[Requirements]] page, and acceptance criteria.

**Personas used in the stories**

- **Ayşe**, a traveler who saw beautiful Kütahya çinisi on holiday and wants to document it.
- **Mehmet**, a craft researcher who wants to compare crafts across regions.
- **Elif**, a craftswoman who weaves traditional scarves and wants to share how they are made.
- **Admin**, the platform moderator.

---

## 1. Registration and Authentication

### US-01 – Register with email
**As a** visitor, **I want to** create an account with my email and a password, **so that** I can view and contribute crafts.
*Priority:* High · *Requirements:* FR-1.1, FR-1.2

**Acceptance criteria**
- Given I fill in a username, a valid email and a password of at least 8 characters, when I submit the form, then my account is created and a verification email is sent.
- Given the email or username is already used, when I submit, then I see an error and no account is created.
- Given I open the verification link, then my account becomes active.

### US-02 – Log in and log out
**As a** registered user, **I want to** log in and log out, **so that** my contributions are linked to me and my account stays secure.
*Priority:* High · *Requirements:* FR-1.3, FR-1.5

**Acceptance criteria**
- Given correct credentials, when I log in, then I am taken to the home page and see my username.
- Given wrong credentials, then I see "Invalid email or password".
- When I log out, then I can no longer access pages that require login.

### US-03 – Log in with Google
**As a** visitor, **I want to** sign up and log in with my Google account, **so that** I do not have to create another password.
*Priority:* Medium · *Requirements:* FR-1.4

**Acceptance criteria**
- When I click "Sign in with Google" and approve, then I am logged in.
- If no account exists for my Google email, one is created automatically.

---

## 2. User Profile

### US-04 – Set up my profile
**As** Elif, **I want to** add a profile picture, a short description and my location, **so that** others know who I am and trust my contributions.
*Priority:* Medium · *Requirements:* FR-2.1, FR-2.2

**Acceptance criteria**
- I can upload a JPEG/PNG/WebP picture up to 5 MB.
- I can edit my description and location and see the changes on my profile.
- My email address is not visible to other users.

### US-05 – See a contributor's history
**As** Mehmet, **I want to** see all crafts, pictures and comments a user has contributed, **so that** I can judge how reliable their information is.
*Priority:* Medium · *Requirements:* FR-2.3, FR-2.4

**Acceptance criteria**
- A user's profile lists their contributions, newest first.
- Each item links to the related craft.

---

## 3. Craft Contribution

### US-06 – Add a craft quickly
**As** Ayşe, **I want to** add a craft with only a name, category, description and a picture, **so that** I can contribute without spending a lot of time.
*Priority:* High · *Requirements:* FR-3.1, FR-3.2, FR-3.3, FR-3.11

**Acceptance criteria**
- Only name, at least one category and description are required.
- When I save, the craft is published immediately (no approval step) and I am taken to its detail page.
- A basic craft can be added in under 3 minutes.

### US-07 – Describe a craft in detail
**As** Elif, **I want to** describe the materials, production technique, how the dyes are made, colors and dimensions of my scarves, **so that** others understand what makes this craft special.
*Priority:* High · *Requirements:* FR-3.5 – FR-3.10

**Acceptance criteria**
- The form has optional fields for distinctive features, materials, technique, production steps, dye/paint making, colors and dimensions with a unit (cm, m, kg …).
- All filled fields appear on the craft detail page.

### US-08 – Tell the story of a craft
**As** Elif, **I want to** write the history and cultural relevance of a craft, **so that** its meaning is preserved together with its appearance.
*Priority:* High · *Requirements:* FR-3.4

**Acceptance criteria**
- The story field supports long text with paragraphs.
- The story is shown in its own section on the detail page.

### US-09 – Get help describing a craft
**As** Ayşe, who is not an expert, **I want to** see hints and examples for each field, **so that** I know how to describe a scarf or a piece of çini.
*Priority:* Medium · *Requirements:* FR-3.13

**Acceptance criteria**
- Every field of the craft form shows a short hint or example.

### US-10 – Add videos
**As** Elif, **I want to** add a video link showing how the craft is made, **so that** others can see the process.
*Priority:* Low · *Requirements:* FR-3.12

**Acceptance criteria**
- I can add one or more video URLs; YouTube videos are embedded on the detail page.

### US-11 – Edit or delete my craft
**As** a contributor, **I want to** edit or delete crafts I added, **so that** I can correct mistakes.
*Priority:* High · *Requirements:* FR-3.14, FR-3.15

**Acceptance criteria**
- Edit and delete buttons are shown only to the owner and administrators.
- Deleting asks for confirmation.

### US-12 – See the change history
**As** Mehmet, **I want to** see who changed a craft and when, **so that** I can trust the information.
*Priority:* Low · *Requirements:* FR-3.16

**Acceptance criteria**
- The detail page has a history section listing each change with the user and date.

### US-13 – View a craft
**As** a registered user, **I want to** open a craft page with all its details, pictures, videos and locations, **so that** I can learn about it.
*Priority:* High · *Requirements:* FR-3.17

**Acceptance criteria**
- The page shows name, categories, description, story, materials, technique, colors, dimensions, pictures, videos, map of locations and the contributor.

---

## 4. Categories and Ontology

### US-14 – Choose categories from a list
**As** Ayşe, **I want to** pick the category, materials and techniques from predefined lists, **so that** my craft is described consistently with others.
*Priority:* High · *Requirements:* FR-4.1 – FR-4.3

**Acceptance criteria**
- Categories are shown as a hierarchy (e.g. Ceramics > Çini > Kütahya çinisi).
- I can select more than one material and technique.

---

## 5. Locations and Map

### US-15 – Add where a craft comes from
**As** Elif, **I want to** add the regions where my craft is traditionally made, **so that** people know its origin.
*Priority:* High · *Requirements:* FR-5.1, FR-5.3, FR-5.4

**Acceptance criteria**
- I can search for a place or click on a map to choose it.
- I can add more than one origin location.

### US-16 – Add where I saw a craft
**As** Ayşe, **I want to** record where I saw the craft on my holiday, **so that** others can find it there too.
*Priority:* Medium · *Requirements:* FR-5.2

**Acceptance criteria**
- I can add one observation location, separate from the origin locations.
- On the map, origin and observation locations have different markers.

### US-17 – Explore crafts on a map
**As** Mehmet, **I want to** see all crafts on a map, **so that** I can discover crafts in a region.
*Priority:* High · *Requirements:* FR-5.5 – FR-5.7

**Acceptance criteria**
- The map shows a marker for each location that has crafts.
- Clicking a marker lists the crafts there with links to their pages.

---

## 6. Search, Discovery and Comparison

### US-18 – Search for crafts
**As** Mehmet, **I want to** search crafts by keyword, **so that** I can quickly find what I am looking for.
*Priority:* High · *Requirements:* FR-6.1, FR-6.4

**Acceptance criteria**
- The search matches name, description and story.
- Searching a broader category (e.g. "Çini") also returns crafts in narrower categories (e.g. "Kütahya çinisi").
- If nothing is found, I see "No crafts found" and suggestions to change the search.

### US-19 – Filter crafts
**As** Mehmet, **I want to** filter crafts by category, region, material, technique and color, **so that** I can narrow down results.
*Priority:* High · *Requirements:* FR-6.2, FR-6.3

**Acceptance criteria**
- Filters can be combined.
- Results update when a filter changes and the active filters are visible.

### US-20 – Compare crafts
**As** Mehmet, **I want to** compare Kütahya çinisi with İznik çinisi side by side, **so that** I can understand how they differ.
*Priority:* Medium · *Requirements:* FR-6.5

**Acceptance criteria**
- I can select two or more crafts and open a comparison page.
- The page shows categories, materials, techniques, colors, dimensions and locations in aligned rows.

---

## 7. Community and Interaction

### US-21 – Like and save crafts
**As** a registered user, **I want to** like crafts and save them to a list, **so that** I can show appreciation and find them later.
*Priority:* Medium · *Requirements:* FR-7.1, FR-7.2

**Acceptance criteria**
- I can like/unlike and save/unsave a craft; the like count updates.
- My saved crafts are listed on my profile.

### US-22 – Comment on a craft
**As** a registered user, **I want to** comment on a craft, **so that** I can add information or ask questions.
*Priority:* Medium · *Requirements:* FR-7.3, FR-7.4

**Acceptance criteria**
- Comments show the author and date, newest last.
- I can delete my own comments.

### US-23 – Follow users
**As** Mehmet, **I want to** follow contributors I find reliable, **so that** I see their new crafts.
*Priority:* Medium · *Requirements:* FR-7.6

**Acceptance criteria**
- I can follow/unfollow a user from their profile.
- My feed shows new crafts from users I follow.

### US-24 – Follow a craft
**As** Elif, **I want to** follow a craft, **so that** I know when someone comments on it or edits it.
*Priority:* Low · *Requirements:* FR-7.5

**Acceptance criteria**
- I am notified of new comments and edits on followed crafts.

### US-25 – Receive email notifications
**As** a registered user, **I want to** get emails about activity I follow, **so that** I do not miss anything, and turn them off if I want.
*Priority:* Low · *Requirements:* FR-7.7

**Acceptance criteria**
- Emails are sent for new activity on followed users and crafts.
- I can turn email notifications on or off in my profile settings.

### US-26 – Report abusive content
**As** a registered user, **I want to** report a craft, comment or user that is abusive or culturally inaccurate, **so that** the platform stays respectful.
*Priority:* High · *Requirements:* FR-7.8

**Acceptance criteria**
- I choose a reason and can add a note.
- The report appears in the admin's report list.

---

## 8. Administration

### US-27 – Handle reports
**As** an admin, **I want to** review reports and remove inappropriate content, **so that** the platform remains trustworthy.
*Priority:* High · *Requirements:* FR-8.5, FR-8.6

**Acceptance criteria**
- I see open reports with the reported content and reason.
- I can remove the content or dismiss the report; the report is marked resolved.

### US-28 – Suspend a user
**As** an admin, **I want to** suspend users who repeatedly post abusive content, **so that** they cannot continue.
*Priority:* Medium · *Requirements:* FR-8.7

**Acceptance criteria**
- A suspended user cannot log in and sees a message explaining why.

### US-29 – See platform statistics
**As** an admin, **I want to** see how many crafts were added, how many users there are, how many searches were made and how many found something, **so that** I can see whether the platform is useful.
*Priority:* High · *Requirements:* FR-8.1 – FR-8.4, FR-6.6

**Acceptance criteria**
- The dashboard shows crafts added per day/week/month for a selected period.
- It shows total users and contributions.
- It shows the number of searches and the percentage that returned at least one result.
- Only administrators can open the dashboard.
