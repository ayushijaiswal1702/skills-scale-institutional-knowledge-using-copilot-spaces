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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator protects the team's delivery rhythm, helps the team improve its Agile practices, and removes or escalates impediments that slow delivery.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and help resolve team-level blockers
- Promote healthy backlog and sprint practices
- Coach the team on transparency, collaboration, and continuous improvement
- Surface delivery impediments and risks to the Project Manager

### Goals
- Maintain a predictable, sustainable delivery cadence
- Reduce avoidable team-level impediments
- Improve collaboration and team ownership

### Typical Communication
- Daily standups and sprint or iteration ceremonies
- Delivery impediment lists and retrospective actions
- Regular coordination with the Project Manager on risks and dependencies

### Interactions with Existing Roles
- Works with **Developers** and **QA/Testing** to keep work flowing and make impediments visible.
- Partners with the **Product Manager** to ensure backlog and acceptance criteria are ready for planning.
- Coordinates with the **Project Manager** on cross-team dependencies, delivery risks, and escalation needs.
- Supports **Stakeholders** by enabling clear demonstrations and progress visibility.

---

## Release Manager

### Role Summary
The Release Manager owns or coordinates release readiness across planning, deployment, verification, communication, and rollback. This role may be assigned to a Project Manager or a technical lead when a dedicated position is not needed.

### Responsibilities
- Coordinate release windows and deployment activities
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Maintain rollback and mitigation plans
- Coordinate release announcements and post-release verification
- Record release decisions and readiness status

### Goals
- Deliver production changes with minimal disruption
- Make release readiness and go/no-go decisions explicit
- Ensure rollback options and operational communications are prepared

### Typical Communication
- Release readiness reviews and go/no-go discussions
- Deployment and rollback checklists
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Works with **Developers** on deployable builds, deployment steps, and rollback implementation.
- Works with **QA/Testing** to confirm test completion and post-deployment verification.
- Coordinates with the **Project Manager** on schedule, communications, risks, and approvals.
- Aligns with the **Product Manager** on release scope, customer impact, and messaging.
- Keeps **Stakeholders** informed of release timing and outcomes.

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion ensures security, privacy, and compliance risks are considered throughout the project lifecycle.

### Responsibilities
- Review threat, privacy, and compliance risks
- Recommend secure design and implementation practices
- Coordinate security testing and remediation
- Support incident triage and escalation when security issues arise
- Track unresolved security risks and exceptions

### Goals
- Reduce security exposure across design and delivery
- Make security acceptance criteria and exceptions visible
- Improve the team's secure development practices

### Typical Communication
- Design and threat reviews
- Security scan and remediation reviews
- Incident and risk escalations

### Interactions with Existing Roles
- Advises **Developers** on secure implementation and remediation priorities.
- Partners with **QA/Testing** on security test coverage and acceptance criteria.
- Provides risk updates to the **Project Manager** and recommends escalation when needed.
- Helps the **Product Manager** understand trade-offs that affect scope, schedule, or customer risk.
- Coordinates with **Stakeholders** and designated security teams on approvals or incidents.

---

## Site Reliability / Operations Lead

### Role Summary
The Site Reliability or Operations Lead is responsible for operational readiness, observability, incident preparedness, and ongoing service health.

### Responsibilities
- Define service-level expectations and operational acceptance criteria
- Coordinate monitoring, alerting, dashboards, capacity, and backup needs
- Review deployment and rollback procedures
- Support incident response and operational handoffs
- Identify operational risks and reliability improvements

### Goals
- Improve service reliability and recovery readiness
- Make operational health visible
- Reduce the operational cost of releases and incidents

### Typical Communication
- Operational readiness reviews
- Monitoring and incident response documentation
- Post-release verification and incident retrospectives

### Interactions with Existing Roles
- Works with **Developers** on instrumentation, reliability improvements, and incident fixes.
- Partners with **QA/Testing** on resilience tests and production verification.
- Coordinates with the **Release Manager** and **Project Manager** on deployment readiness and rollback plans.
- Advises the **Product Manager** on reliability expectations and operational trade-offs.
- Provides operational updates to **Stakeholders** and incident responders.

---

## Customer / Support Representative

### Role Summary
The Customer or Support Representative represents customer impact and support readiness, bringing real-world feedback into planning and release decisions.

### Responsibilities
- Communicate customer pain points and support trends
- Review whether support documentation and workflows are ready
- Help prioritize fixes and clarifications based on customer impact
- Coordinate customer-facing communication for planned changes
- Capture release feedback and route issues to the delivery team

### Goals
- Reduce customer disruption and support burden
- Improve customer confidence in releases and incident responses
- Ensure customer feedback reaches decision-makers

### Typical Communication
- Product and backlog reviews
- Release readiness and support-readiness checks
- Customer feedback summaries and incident updates

### Interactions with Existing Roles
- Provides customer insights to the **Product Manager** for roadmap and backlog decisions.
- Works with **Developers** and **QA/Testing** to clarify customer-impact scenarios and reproduce support issues.
- Coordinates with the **Release Manager** and **Project Manager** on release communication and known issues.
- Collaborates with **Stakeholders** on customer communications and escalation status.

---

## Technical / Documentation Lead

### Role Summary
The Technical or Documentation Lead owns the quality, discoverability, and maintenance of technical and user-facing project documentation.

### Responsibilities
- Define documentation scope and ownership
- Maintain architecture, runbook, onboarding, API, and user documentation
- Review documentation as part of feature acceptance and release readiness
- Coordinate documentation updates with implementation and release plans
- Identify documentation gaps and assign follow-up work

### Goals
- Keep documentation accurate, accessible, and useful
- Reduce onboarding time and operational ambiguity
- Make release and support knowledge consistent

### Typical Communication
- Documentation reviews and backlog planning
- Release note and runbook updates
- Cross-functional handoff reviews

### Interactions with Existing Roles
- Partners with **Developers** to document implementation, APIs, and technical decisions.
- Works with **QA/Testing** to align documented behavior with acceptance criteria.
- Supports the **Product Manager** with user-facing feature and release documentation.
- Coordinates with the **Project Manager** and **Release Manager** to ensure documentation is included in release planning.
- Provides documentation to **Stakeholders** and support teams for onboarding and communication.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

