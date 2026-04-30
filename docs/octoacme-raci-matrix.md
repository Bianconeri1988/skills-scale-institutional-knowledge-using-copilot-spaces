# OctoAcme — RACI Matrix

## Purpose
Provide a clear, single-source reference for role accountability across all key project activities. Use this matrix to remove ambiguity about who does what at each stage of the project lifecycle.

## Key

| Letter | Meaning |
|---|---|
| **R** | **Responsible** — does the work |
| **A** | **Accountable** — owns the outcome; approves decisions |
| **C** | **Consulted** — provides input before or during the work |
| **I** | **Informed** — kept up to date on progress and decisions |

> Each activity should have exactly **one A** (accountable owner). Multiple R, C, and I entries are fine.

---

## Abbreviations

| Abbreviation | Role |
|---|---|
| PM | Project Manager |
| PdM | Product Manager |
| Dev | Developers |
| QA | QA/Testing Engineer |
| UX | UX Designer |
| DevOps | DevOps Engineer |
| BA | Business Analyst |
| CSL | Customer Support Liaison |
| STK | Stakeholders |

---

## RACI by Project Phase

### 1. Initiation

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Define problem statement and business case | C | A | I | I | C | I | R | C | C |
| Identify stakeholders and communication needs | A | R | I | I | I | I | C | C | C |
| Draft and approve Project Charter / One-pager | R | A | C | I | C | I | C | I | A |
| Establish high-level timeline and milestones | A | R | C | I | I | C | C | I | C |
| Confirm project sponsorship and resources | A | C | I | I | I | I | I | I | A |

---

### 2. Planning

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Facilitate kickoff meeting | A/R | R | C | C | C | C | C | I | C |
| Gather and document requirements | C | A | C | C | C | I | R | C | C |
| Define acceptance criteria per feature | C | A | C | R | C | I | R | I | C |
| Create and prioritize backlog | C | A | C | C | C | I | R | C | I |
| Estimate effort and capacity planning | A | C | R | C | C | C | C | I | I |
| Define Definition of Done (DoD) | A | R | R | R | C | C | C | I | I |
| Draft initial test and QA strategy | C | C | C | A/R | C | C | C | I | I |
| Create wireframes and UX prototypes | I | A | C | I | R | I | C | I | C |
| Identify risks and populate Risk Register | A | C | C | C | C | C | R | C | I |
| Define release plan and milestone map | A | R | C | C | I | C | C | I | C |
| Plan CI/CD pipeline and environment needs | C | I | R | C | I | A/R | I | I | I |

---

### 3. Execution

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Daily standup facilitation | A/R | I | R | R | R | I | I | I | I |
| Implement features to acceptance criteria | I | C | A/R | C | C | I | C | I | I |
| Design review and handoff | I | A | C | I | R | I | C | I | I |
| Code review and merge | I | I | A/R | C | I | C | I | I | I |
| Write and run automated tests | I | I | R | A/R | I | C | I | I | I |
| Maintain and update project board | A/R | C | R | R | R | R | R | I | I |
| Update and review Risk Register | A | C | C | C | I | C | C | I | I |
| Clarify requirements ambiguities | C | A | C | C | C | I | R | C | I |
| Weekly delivery sync facilitation | A/R | R | R | R | C | C | C | I | I |
| Blocker escalation | A | R | C | C | I | C | I | I | I |
| Stakeholder status updates | A/R | C | I | I | I | I | I | I | I |

---

### 4. Release & Deployment

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Pre-release QA sign-off | C | C | R | A/R | C | C | C | I | I |
| Draft release notes | C | A | R | R | C | I | C | R | I |
| Schedule and communicate deployment window | A | C | I | I | I | R | I | R | I |
| Deploy to staging and run smoke tests | I | I | R | R | I | A/R | I | I | I |
| Deploy to production | I | I | C | C | I | A/R | I | I | I |
| Post-deploy verification | C | I | R | R | I | R | I | I | I |
| Announce release to stakeholders and users | A | R | I | I | I | I | I | R | I |
| Update customer-facing documentation/FAQs | I | A | I | I | C | I | C | R | I |

---

### 5. Incident Response

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Triage and severity assessment | A | C | R | R | I | R | I | C | I |
| Execute rollback or hotfix | I | I | R | C | I | A/R | I | I | I |
| User-facing incident communication | A | C | I | I | I | R | I | R | C |
| Root cause analysis (RCA) | C | C | R | R | I | A/R | I | I | I |
| Post-incident retrospective | A/R | C | R | R | I | R | I | C | I |
| Action item tracking and follow-up | A | C | R | R | I | R | C | I | I |

---

### 6. Retrospective & Continuous Improvement

| Activity | PM | PdM | Dev | QA | UX | DevOps | BA | CSL | STK |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Facilitate retrospective | A/R | C | R | R | R | R | C | C | I |
| Capture and prioritize action items | A/R | C | R | R | R | R | C | C | I |
| Track action item completion | A | C | R | R | R | R | C | C | I |
| Share learnings with wider organization | A | R | C | C | C | C | C | C | C |

---

## Notes on Using This Matrix

- **Review this matrix at project kickoff** to ensure all roles are assigned and no gaps exist.
- **Update the matrix** if the project team composition changes or new responsibilities emerge.
- For projects where a role is not present (e.g., no dedicated UX Designer), the Product Manager or Business Analyst typically absorbs those responsibilities.
- This matrix is a guide, not a rigid rule set — adapt it to your team structure and project complexity.

---

## Related Documents
- [Roles & Personas](octoacme-roles-and-personas.md)
- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
