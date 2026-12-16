# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

---

## QA / Test Engineers

### Role Summary
QA / Test Engineers validate quality and acceptance criteria, and act as the quality gate before release.

### Responsibilities
- Define test plans and QA approach during planning
- Validate features against acceptance criteria and the Definition of Done
- Run integration, end-to-end, and smoke tests for critical flows
- Report defects and quality status
- Sign off on release readiness

### Goals
- Catch defects before they reach production
- Keep acceptance criteria testable and unambiguous
- Provide clear, timely quality signals

### Interactions with Existing Roles
- **Developers:** collaborate on testability, defect triage, and automated tests
- **Product Managers:** confirm acceptance criteria and feature behavior
- **Project Managers:** report quality status, risks, and release readiness

### Typical Communication
- Daily standups and defect triage
- Test plans and QA status in weekly syncs
- Release readiness sign-off

---

## Product Lead

### Role Summary
The Product Lead owns product direction and is accountable for the product outcomes of a project. Each project has a named Product Lead.

### Responsibilities
- Review one-pagers and approve the go/no-go decision at the initiation gate
- Set product priorities across projects
- Serve as the Level 2 escalation point for blockers
- Align Product Managers and Sponsors on scope and trade-offs

### Goals
- Ensure projects deliver measurable business outcomes
- Resolve priority conflicts quickly
- Keep product strategy consistent across teams

### Interactions with Existing Roles
- **Product Managers:** oversees and coaches; reviews roadmap and priorities
- **Project Managers:** receives escalations and decision requests
- **Developers:** provides product context and direction through Product Managers

### Typical Communication
- Weekly alignment with Product Managers and Project Managers
- Escalation reviews and decision gates
- Updates to Sponsors

---

## Executive Sponsor

### Role Summary
The Executive Sponsor provides funding, priority, and organizational support, and is the final escalation point for business-impacting issues.

### Responsibilities
- Approve project priority and resourcing
- Act as the Level 3 escalation point
- Approve major scope, budget, or timeline changes
- Remove organizational obstacles

### Goals
- Ensure projects align with business strategy
- Receive timely, transparent visibility into progress and risk
- Make fast decisions on business-impacting issues

### Interactions with Existing Roles
- **Project Managers:** receive milestone updates, risks, and escalations
- **Product Lead / Product Managers:** align on priorities and outcomes

### Typical Communication
- Monthly stakeholder updates
- Milestone and decision-gate reviews
- Ad-hoc escalations

---

## Stakeholders (Sales, Support, and Customer-facing Teams)

### Role Summary
Stakeholders are the teams and individuals affected by or interested in a project's outcome. They provide input, feedback, and approvals.

### Responsibilities
- Provide requirements, context, and customer feedback
- Participate in demos and reviews
- Prepare their teams for launches and changes
- Raise concerns and dependencies early

### Goals
- Have their needs reflected in the roadmap
- Be informed of changes and release timing
- Be ready to sell, support, and communicate new features

### Interactions with Existing Roles
- **Product Managers:** inputs are prioritized into the backlog
- **Project Managers:** receive status updates and release announcements
- **Developers:** provide feedback in demos and reviews

### Typical Communication
- Weekly or milestone-based status updates
- Demos and release announcements
- Feedback sessions

---

## Release / DevOps Engineers

### Role Summary
Release / DevOps Engineers own the pipelines and processes that build, deploy, and operate releases safely.

### Responsibilities
- Maintain CI/CD pipelines and environments
- Execute deployments and post-deploy verifications
- Maintain rollback and mitigation plans
- Monitor releases using dashboards and alerts

### Goals
- Make releases repeatable, automated, and low risk
- Reduce time to deploy and to recover
- Provide strong observability

### Interactions with Existing Roles
- **Developers:** support CI configuration and deployment troubleshooting
- **QA / Test Engineers:** coordinate staging validation and smoke tests
- **Project Managers:** agree on deployment windows and communicate release status

### Typical Communication
- Release planning and readiness reviews
- Deployment announcements
- Incident and post-incident channels

---

## Security & On-call Engineers

### Role Summary
Security & On-call Engineers protect the product and respond to production incidents and security events.

### Responsibilities
- Define and review security scanning and requirements
- Triage and remediate vulnerabilities with the team
- Own the security incident runbook and respond when on call
- Participate in blameless post-incident retrospectives

### Goals
- Prevent security issues from reaching production
- Respond to incidents quickly and transparently
- Turn incidents into lasting improvements

### Interactions with Existing Roles
- **Developers:** advise on remediation and secure design
- **Project Managers:** are notified of security incidents and coordinate communication
- **Release / DevOps Engineers:** coordinate rollbacks and mitigations

### Typical Communication
- Security review findings
- Incident channels and status updates
- Post-incident retrospectives

---

## Technical Lead / Architect

### Role Summary
The Technical Lead / Architect guides technical design and quality, and helps the team manage technical risk.

### Responsibilities
- Define and review architecture and technical designs
- Identify technical risks and dependencies
- Mentor Developers and guide code review standards
- Advise on feasibility and technical trade-offs

### Goals
- Keep designs maintainable, scalable, and consistent
- Surface technical risks early
- Grow engineering capability across the team

### Interactions with Existing Roles
- **Developers:** guides design and reviews, and mentors
- **Product Managers:** partner on feasibility and trade-offs
- **Project Managers:** advise on technical risk, dependencies, and estimates

### Typical Communication
- Technical design reviews
- Planning and estimation sessions
- Risk review in weekly syncs

---

## UX / Design

### Role Summary
UX / Design professionals research user needs and design usable, consistent experiences.

### Responsibilities
- Conduct user research and usability testing
- Create user flows, wireframes, and design specifications
- Review implemented work against designs
- Maintain design standards

### Goals
- Deliver intuitive, accessible experiences
- Validate designs with users before heavy investment
- Reduce rework through early alignment

### Interactions with Existing Roles
- **Product Managers:** align on outcomes, research, and user problems
- **Developers:** hand off designs and review implementation
- **QA / Test Engineers:** clarify expected behavior and usability criteria

### Typical Communication
- Design reviews and demos
- Backlog refinement
- Research readouts

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
