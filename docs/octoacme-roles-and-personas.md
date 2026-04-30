# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Each persona includes a summary, responsibilities, goals, typical communication patterns, and how they interact with other roles.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

### Interactions with Other Roles
- **Project Manager**: Provides task estimates, reports blockers, updates ticket status
- **Product Manager**: Clarifies acceptance criteria and scope trade-offs
- **QA/Testing Engineer**: Coordinates on testability, bug triage, and acceptance sign-off
- **DevOps Engineer**: Collaborates on CI/CD pipeline setup, deployment readiness, and environment issues
- **UX Designer**: Translates design specs and prototypes into working features
- **Business Analyst**: Receives detailed requirements and clarifies ambiguities

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

### Interactions with Other Roles
- **Project Manager**: Aligns on scope, timeline, and prioritization; resolves scope conflicts
- **Developers**: Provides feature specs and acceptance criteria; unblocks technical decisions
- **UX Designer**: Reviews research findings and design proposals; validates user needs
- **Business Analyst**: Receives refined requirements; reviews business rules and data models
- **Stakeholders**: Presents roadmap updates, gathers input, and manages expectations
- **Customer Support Liaison**: Incorporates user pain points and recurring feedback into backlog priorities

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

### Interactions with Other Roles
- **Product Manager**: Aligns on priorities, scope changes, and milestone commitments
- **Developers**: Tracks progress, removes blockers, and coordinates dependency resolution
- **QA/Testing Engineer**: Monitors test progress and quality gates; tracks defect trends
- **DevOps Engineer**: Coordinates deployment windows and ensures release readiness
- **Stakeholders**: Provides status updates, manages escalations, and facilitates decisions
- **Business Analyst**: Ensures requirements are captured and signed off before development begins

---

## QA/Testing Engineer

### Role Summary
QA/Testing Engineers validate that delivered features meet quality standards and acceptance criteria. They design test strategies, execute test cases, and ensure releases are production-ready.

### Responsibilities
- Define and maintain the test strategy and test plans
- Write and execute manual and automated test cases
- Validate acceptance criteria against delivered features
- Report, triage, and track defects to resolution
- Conduct regression testing before each release
- Participate in sprint reviews and definition of done discussions

### Goals
- Prevent defects from reaching production
- Improve test coverage and automation over time
- Ensure consistent and repeatable quality gates

### Typical Communication
- Sprint review demos and sign-off
- Defect reports and bug triage sessions
- Test summary reports before release

### Interactions with Other Roles
- **Developers**: Collaborates on testability, clarifies bug reproduction steps, verifies fixes
- **Product Manager**: Validates acceptance criteria alignment; raises ambiguity before development begins
- **Project Manager**: Reports test status, defect trends, and release readiness signals
- **DevOps Engineer**: Coordinates test environments, pipeline integration, and pre-production smoke tests
- **Business Analyst**: Reviews acceptance criteria and edge cases to ensure test coverage

---

## Stakeholders

### Role Summary
Stakeholders are individuals or groups with a vested interest in the project's outcomes. They provide strategic direction, requirements input, and formal approvals at key milestones.

### Responsibilities
- Define high-level business goals and success criteria
- Review and approve project charters and major scope changes
- Participate in milestone reviews and decision gates
- Provide timely input on trade-offs and priorities
- Champion the project within their sphere of influence

### Goals
- Ensure project outcomes align with business strategy
- Stay informed on progress, risks, and changes
- Make timely decisions to keep projects unblocked

### Typical Communication
- Monthly stakeholder updates or milestone reviews
- Ad-hoc escalation conversations
- Formal approvals via sign-off documents or email confirmation

### Interactions with Other Roles
- **Product Manager**: Provides business context and priority input; reviews roadmap proposals
- **Project Manager**: Receives status reports, risk escalations, and decision requests
- **Business Analyst**: Participates in requirements workshops and validates business rules
- **Customer Support Liaison**: Provides awareness of customer-impacting issues and post-release feedback

---

## UX Designer

### Role Summary
UX Designers shape the user experience through research, design, and prototyping. They ensure that features are usable, accessible, and aligned with user needs and business goals.

### Responsibilities
- Conduct user research, usability tests, and competitor analysis
- Create wireframes, mockups, and interactive prototypes
- Define user flows and interaction patterns
- Collaborate with Developers on design implementation fidelity
- Maintain a design system or component library
- Iterate designs based on feedback and usability findings

### Goals
- Deliver intuitive, accessible, and delightful user experiences
- Reduce usability issues discovered in QA or post-launch
- Ensure design decisions are grounded in user evidence

### Typical Communication
- Design review sessions with Product Manager and Developers
- Handoff documentation (annotated specs, prototypes)
- Usability test reports and research summaries

### Interactions with Other Roles
- **Product Manager**: Aligns designs with user needs and product strategy; validates prototypes
- **Developers**: Provides design specs and assets; reviews implementation for fidelity
- **QA/Testing Engineer**: Shares design intent to support UI/UX acceptance testing
- **Business Analyst**: Incorporates business rules and workflow constraints into designs
- **Stakeholders**: Presents design concepts for feedback and strategic alignment

---

## DevOps Engineer

### Role Summary
DevOps Engineers manage the infrastructure, CI/CD pipelines, and deployment processes that enable fast, reliable software delivery. They bridge development and operations to improve system stability and release velocity.

### Responsibilities
- Design and maintain CI/CD pipelines and build automation
- Manage infrastructure provisioning and configuration (IaC)
- Monitor production systems and respond to infrastructure incidents
- Automate deployments and rollback procedures
- Enforce security and compliance in the deployment pipeline
- Support Developer onboarding to tooling and environments

### Goals
- Minimize deployment risk and mean time to recovery (MTTR)
- Increase deployment frequency and pipeline reliability
- Maintain secure, observable, and cost-efficient infrastructure

### Typical Communication
- Deployment window coordination with Project Manager
- Pipeline status and environment updates during delivery syncs
- Post-incident reviews and runbook updates

### Interactions with Other Roles
- **Developers**: Provides CI/CD tooling, reviews infrastructure-related code, resolves environment issues
- **Project Manager**: Confirms deployment readiness, communicates downtime windows, escalates infrastructure risks
- **QA/Testing Engineer**: Provisions and maintains test and staging environments; supports pipeline-integrated testing
- **Product Manager**: Advises on feasibility of deployment strategies (feature flags, gradual rollouts)
- **Customer Support Liaison**: Coordinates communication around planned maintenance or deployment windows that affect users

---

## Business Analyst

### Role Summary
Business Analysts bridge business needs and technical solutions by gathering, documenting, and validating requirements. They ensure that what is built solves the right problem in the right way.

### Responsibilities
- Facilitate requirements workshops and stakeholder interviews
- Document business processes, user stories, and acceptance criteria
- Translate business goals into clear, actionable feature requirements
- Identify and resolve requirements ambiguities before development begins
- Support QA/Testing by defining edge cases and business rules
- Validate delivered features against documented requirements

### Goals
- Ensure requirements are complete, unambiguous, and agreed upon before development
- Reduce rework caused by misunderstood or missing requirements
- Improve traceability from business goals to delivered features

### Typical Communication
- Requirements documentation and user story maps
- Sign-off meetings with stakeholders and Product Manager
- Clarification sessions with Developers during sprint execution

### Interactions with Other Roles
- **Product Manager**: Collaborates on translating vision into detailed requirements; supports backlog refinement
- **Stakeholders**: Conducts discovery sessions to elicit and validate business needs
- **Developers**: Provides detailed requirements and clarifies ambiguities during implementation
- **QA/Testing Engineer**: Defines acceptance criteria and edge cases for test coverage
- **Project Manager**: Ensures requirements are baselined and change-controlled within the project plan

---

## Customer Support Liaison

### Role Summary
Customer Support Liaisons act as the voice of the customer within project teams. They channel real-world user feedback, surface recurring pain points, and communicate product changes back to users and support teams.

### Responsibilities
- Gather and synthesize user feedback and support ticket trends
- Translate customer pain points into backlog input for the Product Manager
- Communicate upcoming releases, known issues, and workarounds to support teams
- Coordinate with Developers on user-reported bugs and incidents
- Maintain the customer-facing release notes and FAQ updates

### Goals
- Ensure customer needs and frustrations are represented in prioritization decisions
- Reduce support ticket volume through proactive communication and fixes
- Improve customer satisfaction and retention through timely, clear communication

### Typical Communication
- Periodic feedback summaries shared with Product Manager and Project Manager
- Pre-release briefings for support teams
- Post-release follow-up on user adoption and emerging issues

### Interactions with Other Roles
- **Product Manager**: Provides customer feedback and usage insights to inform prioritization
- **Project Manager**: Flags customer-impacting risks and coordinates release communication plans
- **Developers**: Reports user-facing bugs and validates fixes resolve customer issues
- **DevOps Engineer**: Coordinates user-visible maintenance windows and status page updates
- **Stakeholders**: Surfaces escalated customer concerns that require strategic attention

---

## Role Interaction Summary

The following table provides a quick reference for how roles interact across the project lifecycle:

| Role | Primary Collaborators | Key Handoffs |
|---|---|---|
| **Project Manager** | Product Manager, Developers, Stakeholders | Status reports → Stakeholders; Risk escalations → PM/Sponsor |
| **Product Manager** | Project Manager, Developers, Stakeholders | Feature specs → Developers; Roadmap → Stakeholders |
| **Developers** | QA/Testing, DevOps, UX Designer | Code → QA/Testing for validation; Deployable artifact → DevOps |
| **QA/Testing Engineer** | Developers, Project Manager, DevOps | Test results → Project Manager; Release sign-off → DevOps |
| **Stakeholders** | Product Manager, Project Manager | Approvals → PM; Strategic input → Product Manager |
| **UX Designer** | Product Manager, Developers, QA/Testing | Design specs → Developers; Research → Product Manager |
| **DevOps Engineer** | Developers, QA/Testing, Project Manager | Deployment status → Project Manager; Environments → QA |
| **Business Analyst** | Product Manager, Stakeholders, Developers | Requirements → Developers; Acceptance criteria → QA |
| **Customer Support Liaison** | Product Manager, Project Manager, DevOps | Feedback summaries → Product Manager; Release comms → Users |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Reference the [RACI Matrix](octoacme-raci-matrix.md) to understand which roles are responsible, accountable, consulted, and informed for key project activities.

