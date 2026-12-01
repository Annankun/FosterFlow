# Development Plan

_Last updated: 2026-12-01_
_Status: **Provisional** — will be revised after requirements are defined._

## Timeline Overview

| Week | Dates | Focus |
|---|---|---|
| 1 | Dec 1–7 | User research, requirements, system design, initial backend |
| 2 | Dec 8–14 | Backend implementation, testing, Docker, CI/CD, initial deployment |
| 3 | Dec 15–21 | AI agent (if justified), simple user interface |
| 4 | Dec 22–31 | Testing, AI evaluation, documentation, feedback, demo |

## Week 1 (Dec 1–7): Research and Design

- Initialize repository and documentation.
- Prepare interview guide and survey.
- Conduct interviews with rescue organizers / foster coordinators.
- Analyze findings and prioritize pain points.
- Define MVP requirements and user stories.
- Draft system architecture and data model (after requirements).
- Set up initial backend project skeleton (end of week).

**Exit criteria:** MVP scope agreed and documented in `requirements.md`.

## Week 2 (Dec 8–14): Core Backend

- Implement core data model and REST API for MVP features.
- Add authentication and authorization.
- Write automated tests.
- Containerize with Docker.
- Set up CI (tests on every push).
- Initial deployment to a free-tier cloud environment.

**Exit criteria:** Core API deployed and covered by automated tests.

## Week 3 (Dec 15–21): AI Features and UI

- Evaluate whether an AI feature solves a validated need better than traditional software.
- If justified: implement an AI agent with tool calling over the backend API.
- If not justified: document the decision and use the time for core features.
- Build a simple user interface for the MVP workflow.

**Exit criteria:** End-to-end MVP workflow usable through the UI.

## Week 4 (Dec 22–31): Quality and Delivery

- End-to-end and regression testing.
- AI evaluation (if an AI feature exists): test cases, metrics, and results.
- Collect feedback from research participants, if available.
- Finalize documentation.
- Prepare demo.

**Exit criteria:** MVP delivered by December 31, 2026.

## Risks

| Risk | Mitigation |
|---|---|
| Limited access to interview participants during December | Combine interviews with a short online survey; start outreach on Day 1 |
| Scope too large for four weeks | Limit MVP to one or two validated problems |
| AI feature not justified by research | Treat AI as optional; document the decision |
| Unexpected cloud costs | Use free tiers only; set billing alerts before deployment |

## Workflow

Tasks are tracked as GitHub Issues on a Kanban board: **Backlog → Ready → In Progress → In Review → Done**.
