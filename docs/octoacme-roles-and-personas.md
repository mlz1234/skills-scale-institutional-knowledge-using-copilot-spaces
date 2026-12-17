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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments, rollback options, and stakeholder communications are handled consistently.

### Responsibilities
- Maintain the release checklist and deployment calendar
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Coordinate staging and production deployment windows
- Verify rollback and mitigation plans before approval
- Coordinate release announcements and post-deployment verification

### Goals
- Reduce release risk and deployment surprises
- Improve release predictability and auditability
- Ensure business, support, and technical stakeholders are prepared

### Typical Communication
- Release planning and go/no-go meetings
- Release status updates and incident escalation
- Deployment notes and post-release summaries

### Interactions with Existing Roles
- Works with Project Managers to align the release schedule, dependencies, and stakeholder updates.
- Works with Product Managers to confirm scope, timing, and customer communications.
- Works with Developers to confirm build readiness and rollback procedures.
- Works with QA/Testing to verify acceptance, smoke tests, and release-quality criteria.

---

## QA Leads

### Role Summary
QA Leads define and maintain the quality strategy for a project, ensuring test coverage, defect handling, and acceptance validation are planned and visible.

### Responsibilities
- Define the test strategy and quality metrics
- Maintain test plans, acceptance-validation criteria, and defect triage practices
- Coordinate manual and automated testing with delivery teams
- Identify quality risks and recommend mitigations
- Support release readiness and post-release verification

### Goals
- Detect defects early and reduce escaped defects
- Make acceptance criteria testable and measurable
- Maintain consistent quality practices across increments

### Typical Communication
- Test planning and defect triage sessions
- Quality-risk updates in delivery syncs
- Acceptance and release-readiness reports

### Interactions with Existing Roles
- Partners with Developers on testability, automated coverage, and defect resolution.
- Collaborates with Product Managers to clarify acceptance criteria and customer-impact risks.
- Coordinates with Project Managers on quality risks, milestones, and release readiness.
- Provides Quality validation to stakeholders before key approvals.

---

## Security Leads

### Role Summary
Security Leads provide security guidance, oversee risk-based security validation, and coordinate remediation and incident escalation for projects.

### Responsibilities
- Define applicable security requirements and review points
- Coordinate threat reviews and security scanning remediation
- Track security risks and acceptance decisions
- Support incident response and security escalation
- Verify that security constraints are included in release planning

### Goals
- Prevent avoidable vulnerabilities from reaching production
- Make security risks and exceptions visible
- Improve consistent incident and remediation practices

### Typical Communication
- Security design reviews and risk assessments
- Remediation and incident escalations
- Release security-readiness updates

### Interactions with Existing Roles
- Guides Developers on secure design and remediation.
- Works with QA Leads to incorporate security validation and regression checks.
- Advises Project Managers on security dependencies, exceptions, and escalation.
- Supports Product Managers and stakeholders with clear risk and trade-off information.

---

## Business or Process Analysts

### Role Summary
Business or Process Analysts clarify business needs and translate stakeholder input into requirements, workflows, and measurable process outcomes.

### Responsibilities
- Gather and validate business requirements and process constraints
- Document workflows, decisions, dependencies, and data needs
- Translate stakeholder inputs into actionable backlog details
- Support baseline and success-measurement analysis
- Identify process impacts and adoption requirements

### Goals
- Improve requirement accuracy and traceability
- Reduce ambiguity and rework across delivery teams
- Connect delivered changes to business outcomes

### Typical Communication
- Requirements and process workshops
- Backlog refinement and stakeholder validation
- Benefits and outcome reviews

### Interactions with Existing Roles
- Partners with Product Managers to refine problem statements, priorities, and success metrics.
- Converts stakeholder needs into clear inputs for Developers and QA.
- Works with Project Managers to document dependencies and process changes.
- Collaborates with QA and stakeholders to validate acceptance and business readiness.

---

## Stakeholder Liaison or Change Managers

### Role Summary
Stakeholder Liaisons and Change Managers prepare teams and customers for product or process changes, keeping communications and adoption activities aligned with delivery.

### Responsibilities
- Maintain stakeholder and audience-specific communication plans
- Coordinate training, documentation, migration, and adoption activities
- Capture stakeholder feedback and change readiness concerns
- Support release announcements and post-release adoption reviews
- Identify change-related risks and mitigation actions

### Goals
- Increase stakeholder readiness and adoption
- Reduce disruption caused by unclear or poorly timed changes
- Keep stakeholder feedback connected to project decisions

### Typical Communication
- Stakeholder briefings and change-readiness reviews
- Training and rollout communications
- Feedback, readiness, and adoption updates

### Interactions with Existing Roles
- Coordinates with Project Managers on schedules, messages, and change dependencies.
- Works with Product Managers on the change value proposition and stakeholder priorities.
- Gives Developers and QA advance notice of migration, support, or usability needs.
- Represents stakeholder concerns back to the delivery and approval teams.

---

## Site Reliability or Operations Representatives

### Role Summary
Site Reliability or Operations Representatives ensure that deployed services are observable, supportable, and maintainable under real operating conditions.

### Responsibilities
- Define operational readiness, monitoring, alerting, and support requirements
- Validate observability and incident runbooks
- Coordinate capacity, availability, and service-level considerations
- Support deployment, rollback, incident response, and post-release monitoring
- Document operational ownership and escalation paths

### Goals
- Improve production reliability and recovery time
- Make operational risks and support responsibilities explicit
- Ensure the team can detect and respond to failures quickly

### Typical Communication
- Operational readiness reviews
- Service-level and capacity planning
- Incident and post-incident updates

### Interactions with Existing Roles
- Partners with Developers on instrumentation, reliability improvements, and runbooks.
- Coordinates with QA on operational validation and failure scenarios.
- Works with Release Managers on deployment monitoring and rollback readiness.
- Advises Project Managers and stakeholders on operational risks and dependencies.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

