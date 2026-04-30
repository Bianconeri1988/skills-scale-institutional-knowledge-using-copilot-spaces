# OctoAcme Project Management Docs

This folder collects OctoAcme's program and project management process documentation used across projects.

## Overview

OctoAcme's project management approach is designed to be lightweight, repeatable, and easy to onboard into. Work follows a clear lifecycle: **Initiation → Planning → Execution → Release → Close/Retrospective**. In Initiation, teams validate the business need and measurable outcomes, identify stakeholders, and produce a minimum set of deliverables — including a **Project One-pager** (problem, objective, success metrics), a high-level timeline, and an initial risk list. A decision gate ("go/no-go") confirms success metrics, stakeholder alignment, and team availability before moving into more detailed planning.

Roles and ownership are explicitly defined to avoid ambiguity. The **Project Manager (PM)** coordinates delivery, schedules, risks, and communications; the **Product Manager (PdM)** owns outcomes, prioritization, and measurement of success; **Developers** design and implement shippable increments with appropriate testing and documentation; **QA/Testing Engineers** validate quality and acceptance criteria; **Stakeholders** contribute inputs and approvals; **UX Designers** shape user experience through research and prototyping; **DevOps Engineers** manage CI/CD pipelines and deployment infrastructure; **Business Analysts** translate business needs into actionable requirements; and **Customer Support Liaisons** channel real-world user feedback into project priorities. See the [Roles & Personas](octoacme-roles-and-personas.md) doc for full descriptions and the [RACI Matrix](octoacme-raci-matrix.md) for a complete accountability reference. Planning converts approved initiatives into a prioritized backlog with acceptance criteria, estimates, dependencies, and a documented **Definition of Done**, plus an initial test/QA approach. Work items are broken into increments that can be delivered iteratively and tracked transparently.

Execution and tracking rely on a consistent team rhythm and visible workflow management. Teams use regular ceremonies — **daily standups**, **weekly delivery syncs**, and **end-of-sprint demos/reviews** — to surface blockers, show progress, and manage dependencies. Work is tracked on a project board with standard columns (e.g., **Backlog, Ready, In Progress, In Review, QA, Done**). Communication is structured around stakeholder needs, with a weekly status format covering progress, next steps, risks/blockers, and asks/decisions, alongside clear escalation paths. Risks are managed via a simple risk register (impact, likelihood, owner, mitigation, status) and revisited routinely.

Quality assurance is treated as a first-class part of delivery, reinforced through both PR practices and release discipline. OctoAcme emphasizes **small PRs**, linking PRs to issues and acceptance criteria, and running automated tests and linting in CI before review; merges require at least one approval per team policy. Testing expectations include **unit tests for new logic**, **integration tests where applicable**, and **end-to-end smoke tests for critical flows** before release, along with **security scanning in CI** and manual QA for acceptance. Releases follow standardized pre-release requirements and a deployment checklist (staging smoke tests, production deploy, post-deploy verification, stakeholder announcement). After milestones or incidents, retrospectives capture learnings and convert them into owned, time-bound action items that feed back into the backlog for continuous improvement.

## Quick Links

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](octoacme-roles-and-personas.md)
- [RACI Matrix](octoacme-raci-matrix.md)

---

> **Maintenance note:** Add new process docs to this README as they are created.
