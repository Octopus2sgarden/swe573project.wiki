# Project Overview

## Project Name

**Indigenous Crafts Platform** (SWE 573 Project)

## Purpose

Many Indigenous and traditional crafts are known only locally, and the knowledge of how they are made, what they mean and what makes them unique is at risk of being lost. The purpose of this project is to build a domain-specific, informative platform where users can document these crafts together with their stories, physical characteristics and locations, so that they can be discovered, understood and compared.

For example, the platform should make it possible to understand what makes *Kütahya çinisi* different from other çini, how a traditional scarf is woven and dyed, and where these crafts can be found.

## Customer

The course instructor acts as the customer of the project. Requirements are collected and validated with the customer as described in [[Requirements Elicitation]].

## Development Team

| Name | Responsibilities |
|---|---|
| Seda Güneş | Requirements analysis, system design, implementation, testing, documentation |

## Target Users

| User | Goal |
|---|---|
| Contributors (e.g. travelers, craftspeople) | Document crafts they know or have seen |
| Learners and researchers | Discover, search, compare and understand crafts |
| Administrators | Keep content respectful and monitor platform usage |

## Project Scope

**In scope**

- User registration and login (email/password and Google)
- User profiles with picture, description and contribution history
- Adding crafts with story, cultural relevance, materials, production technique, dye/paint making, colors, dimensions, pictures and videos
- Categories, materials and techniques organized as an ontology
- Origin and observation locations, and a map of crafts
- Search, filtering and comparison of crafts
- Likes, saved crafts, comments, following users and crafts, email notifications
- Reporting abusive content
- Administrator dashboard with platform and search statistics
- A REST API developed by the team, and deployment to the cloud for the demo

**Out of scope**

- Selling or buying crafts: the platform is not a marketplace
- A native mobile application

## Constraints

- The backend must be implemented in **Python or Java**.
- **Node.js and C# must not be used** anywhere in the project.
- The frontend technology is free to choose; functionality is more important than visual design.
- The team develops its own API.
- All components run with Docker.
- The system is deployed to a cloud provider for the demo and shut down afterwards.

## Related Pages

- [[Requirements]]
- [[User Stories]]
- [[Use Cases]]
- [[Roadmap]]
