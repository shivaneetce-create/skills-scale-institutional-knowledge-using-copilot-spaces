# OctoAcme Project Management Docs

Welcome to the OctoAcme project management process documentation. This README provides a concise overview of OctoAcme's project management approach and links to detailed process guides for each phase of project delivery.

## OctoAcme Project Management Overview

OctoAcme follows a structured, iterative approach to project delivery grounded in clear ownership, data-driven decisions, and psychological safety. Our process is designed to deliver customer value in small, testable increments while maintaining transparency and alignment across teams.

### Core Principles
- **Customer-first**: Prioritize customer value and usability in all decisions
- **Iterative delivery**: Deliver small, testable increments rather than monolithic releases
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback, learning, and continuous improvement

### Key Roles
- **Project Manager (PM)**: Coordinates delivery, schedules, risks, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes the backlog, and measures success
- **Developers**: Implement features, collaborate on design, and ensure code quality
- **QA/Testing**: Validates quality and acceptance criteria
- **Stakeholders**: Provide inputs, feedback, and approvals

## Project Lifecycle

OctoAcme projects follow a consistent five-phase lifecycle:

### 1. **Initiation**
Validate the business need, align stakeholders, and create a lightweight plan to decide whether to proceed.

**Key activities:**
- Confirm business need and measurable outcomes
- Identify stakeholders and champions
- Define success criteria and initial timeline
- Create a Project One-pager
- **Decision gate:** Approve to move into planning

**Read more:** [Project Initiation Guide](./octoacme-project-initiation.md)

### 2. **Planning**
Turn an approved initiative into an actionable plan and backlog for delivery.

**Key activities:**
- Break work into shippable increments
- Create a prioritized backlog with acceptance criteria
- Estimate scope using T-shirt sizing or story points
- Define Definition of Done (DoD)
- Identify dependencies and integration points
- Map release plan and milestones

**Read more:** [Project Planning Guide](./octoacme-project-planning.md)

### 3. **Execution & Tracking**
Manage day-to-day execution, track progress toward milestones, and maintain team rhythm.

**Key activities:**
- Use project board with standard columns (Backlog, Ready, In Progress, In Review, QA, Done)
- Follow PR workflow with automated testing and code review requirements
- Hold daily standups (15 min) and weekly delivery syncs
- Track velocity, burndown, and key success metrics
- Escalate blockers through defined levels

**Read more:** [Execution & Tracking Guide](./octoacme-execution-and-tracking.md)

### 4. **Release & Deployment**
Standardize how features are released to production to reduce risk and improve observability.

**Key activities:**
- Verify all acceptance criteria are met
- Run pre-release checks (CI, security scans, smoke tests)
- Document rollback and mitigation plans
- Deploy to production via automated pipeline
- Run post-deploy verifications
- Announce release to stakeholders

**Read more:** [Release & Deployment Guide](./octoacme-release-and-deployment.md)

### 5. **Retrospective & Continuous Improvement**
Capture learnings and convert them into actionable improvements.

**Key activities:**
- Conduct retrospectives after sprints, releases, or milestones
- Identify what went well and what could improve
- Create actionable improvement items with clear owners
- Track and measure the impact of improvements
- Share learnings across the team

**Read more:** [Retrospective & Continuous Improvement Guide](./octoacme-retrospective-and-continuous-improvement.md)

## Cross-Cutting Concerns

### Risk Management & Communication

Throughout all phases, OctoAcme maintains a risk register and follows defined communication cadences to keep stakeholders informed and ensure timely escalation.

**Key practices:**
- Maintain a risk register with ID, description, impact, likelihood, owner, and mitigation plan
- Provide weekly status updates to stakeholders
- Follow defined escalation paths (Team → PM → Product Lead → Sponsor)
- Communicate incidents with clarity and urgency

**Read more:** [Risk Management & Communication Guide](./octoacme-risks-and-communication.md)

## Roles & Personas

For detailed descriptions of typical roles and responsibilities in OctoAcme projects, see:

**Read more:** [Roles & Personas](./octoacme-roles-and-personas.md)

## Quick Links to All Process Documents

| Document | Purpose |
|----------|---------|
| [Project Management Overview](./octoacme-project-management-overview.md) | Concise introduction to OctoAcme's approach, roles, and key artifacts |
| [Project Initiation Guide](./octoacme-project-initiation.md) | Steps to validate and authorize work, align stakeholders, and create a lightweight plan |
| [Project Planning Guide](./octoacme-project-planning.md) | How to turn an approved initiative into an actionable plan and backlog |
| [Execution & Tracking Guide](./octoacme-execution-and-tracking.md) | Guidance for managing day-to-day execution and tracking progress |
| [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Standardized approach to releasing features to production safely |
| [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | How to capture learnings and improve processes iteratively |
| [Risk Management & Communication](./octoacme-risks-and-communication.md) | How to identify, manage, and communicate risks and dependencies |
| [Roles & Personas](./octoacme-roles-and-personas.md) | Definitions of typical roles and responsibilities in OctoAcme projects |

## How to Use These Docs

- **New team members:** Start with this README and the [Project Management Overview](./octoacme-project-management-overview.md) to understand OctoAcme's approach.
- **Starting a new project:** Follow the [Project Initiation Guide](./octoacme-project-initiation.md) to get approval and create a One-pager.
- **Planning a project:** Use the [Project Planning Guide](./octoacme-project-planning.md) to structure your backlog and timeline.
- **During execution:** Reference the [Execution & Tracking Guide](./octoacme-execution-and-tracking.md) and hold regular standups and syncs.
- **Preparing for release:** Consult the [Release & Deployment Guide](./octoacme-release-and-deployment.md) for pre-release checks and rollback plans.
- **After a milestone:** Run a retrospective using the [Retrospective & Continuous Improvement Guide](./octoacme-retrospective-and-continuous-improvement.md).
- **Managing risks:** Use the [Risk Management & Communication Guide](./octoacme-risks-and-communication.md) to maintain a risk register and keep stakeholders informed.

## Contributing to These Docs

To propose updates or additions to these process documents, use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template.

---

**Last Updated:** June 2026
