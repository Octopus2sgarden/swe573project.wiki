# Requirements Elicitation

## Customer

The course instructor acts as the customer of the project.

## Objective

The objective of requirements elicitation is to understand the customer's expectations, needs, constraints and desired system functionality for the Indigenous Crafts Platform.

## Elicitation Methods

- Interviews with the customer during class sessions
- Structured questions prepared in advance
- Discussions and note taking
- Customer feedback on documented requirements

## Elicitation Process

1. Prepare questions for the customer.
2. Conduct a requirements discussion with the customer.
3. Record the customer's answers.
4. Analyze the collected information.
5. Identify functional and non-functional requirements (see [[Requirements]]).
6. Write user stories and use cases (see [[User Stories]] and [[Use Cases]]).
7. Validate the requirements with the customer.
8. Convert confirmed requirements into GitHub Issues.

## Elicitation Questions and Answers

The following questions were discussed with the customer. Answers are summarized from the session notes.

### Domain and content

| Question | Customer's answer | Requirements |
|---|---|---|
| What is the platform about? | An informative, domain-specific platform about Indigenous crafts. It should explain what makes a craft that craft and how crafts differ (e.g. Kütahya çinisi compared to other çini). | Overview |
| What information should a craft have? | Pictures, stories and narratives, cultural relevance, materials, how it is produced, how its dye/paint is made, its history, categories, dimensions with units and a description. Videos may also be added. | FR-3.3 – FR-3.12 |
| Is it easy to describe a craft? | Not always. Users may not know how to describe a scarf or a piece of çini, so the platform should help them. | FR-3.13 |
| How should crafts be categorized? | There will be categories. The use of ontologies was mentioned. | FR-4.1 – FR-4.4 |
| Will crafts be sold? | No. It is not a product; there are no sales. | Scope |

### Users and contribution

| Question | Customer's answer | Requirements |
|---|---|---|
| Who will use the platform and what can they do? | Registered users can add content (user-generated contribution), search for crafts and compare crafts. Registered users can see each other's content. | FR-1.6, FR-3.1, FR-6.1, FR-6.5 |
| Is there an approval process before publishing? | No, there is no approval process before publishing. | FR-3.2 |
| Must users log in to contribute? | Yes. Contribution should be simple, but it requires login. | FR-1.6, NFR-3.3 |
| What about locations? | Location matters, including where the reporter saw the craft (e.g. "I went on holiday and saw it"). | FR-5.1 – FR-5.7 |
| Can users save or like crafts? | Yes. | FR-7.1, FR-7.2 |
| Can users comment and follow? | Yes. Users can comment, follow crafts and follow other users. | FR-7.3 – FR-7.6 |
| Can users report content? | Yes, users can report abusive usage. | FR-7.8 |
| What should a user profile contain? | Real users with a profile, history, picture and description. | FR-2.1 – FR-2.4 |
| How should users register and log in? | Email-based registration and login, third-party authentication, and email notifications. | FR-1.1 – FR-1.4, FR-7.7 |

### Administration

| Question | Customer's answer | Requirements |
|---|---|---|
| What does the administrator need? | A dashboard that reports how many crafts were added. | FR-8.1 – FR-8.3 |
| Which usage statistics matter? | How many searches are made and whether users find something. | FR-6.6, FR-8.4 |
| Should activity be logged? | Yes, logging is expected; contributions should be logged. | NFR-5.1 |

### Technical constraints

| Question | Customer's answer | Requirements |
|---|---|---|
| Which technologies can be used? | Backend in Python or Java; frontend is free. Node.js and C# must never be used. | NFR-6.1, NFR-6.2 |
| Should we use an existing API? | No, we build our own API, and it should be of good quality. | NFR-4.1 – NFR-4.3 |
| What should the system consist of? | A prototype with a database, backend, web page and API, using Docker. PostgreSQL or MongoDB can be used. | NFR-6.3 |
| How should it look? | It does not have to be beautiful; functionality is what matters. | NFR-3.1 |
| What about scale? | One million users should be able to be logged in at the same time. | NFR-1.1 |
| Where should it be deployed? | Our choice (e.g. Azure). Deploy, show it, then pull it back to stop the costs. | NFR-6.4 |
| How should the code be organized? | More than one repository or a mono repo are both allowed. | NFR-6.5 |
| Can AI tools be used? | AI usage is allowed. | NFR-6.7 |

### Process expectations

- Keep opening issues for all work: implementation tasks and bugs.
- Requirements, user stories and use cases are to be prepared for the next session.

## Customer Feedback

| Date | Feedback | Action |
|---|---|---|
| | | |

Open questions for the next session are listed at the end of [[Requirements]].
