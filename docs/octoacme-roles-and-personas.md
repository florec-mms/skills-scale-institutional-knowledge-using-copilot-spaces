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

## Executive Sponsors / Business Owners

### Role Summary
Executive Sponsors provide senior-level direction and ensure a project remains aligned with organizational strategy and its intended business outcomes.

### Responsibilities
- Champion the project and confirm its strategic alignment and business case
- Secure or escalate decisions about funding, capacity, and organizational priorities
- Make timely decisions on escalated scope, priority, or business-impact trade-offs
- Review progress toward intended outcomes and address barriers outside the delivery team's authority

### Interactions with Existing Roles
- Partner with the Project Manager on governance, escalations, major risks, and status
- Align with the Product Manager on expected value, strategic priorities, and outcome measures
- Consult Developers and technical leads when decisions have significant feasibility or technical implications

### Goals
- Realize the project's intended business outcomes
- Ensure the team has clear direction and timely organizational decisions
- Resolve escalations that cannot be handled within the delivery team

### Typical Communication
- Project kickoff and governance reviews
- Escalation and decision briefings
- Outcome and benefits reviews with the Product Manager and Project Manager

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts clarify business needs and translate them into documented, testable requirements that guide delivery.

### Responsibilities
- Elicit needs from users and stakeholders and document business requirements
- Map current and future workflows, assumptions, and constraints
- Maintain traceability between needs, requirements, and acceptance criteria
- Identify requirement gaps and coordinate clarification before they cause delivery rework

### Interactions with Existing Roles
- Work with the Product Manager to clarify customer problems, scope, and priority
- Coordinate with the Project Manager to schedule discovery, reviews, and decisions
- Collaborate with Developers and technical leads to assess feasibility and resolve ambiguities
- Work with QA / Test Leads to ensure requirements and acceptance criteria can be verified
- Consult UX Researchers / Designers on user workflows and research findings

### Goals
- Ensure the team shares a clear understanding of the problem and expected behavior
- Reduce avoidable rework caused by incomplete or conflicting requirements
- Make requirements traceable to business needs and verifiable outcomes

### Typical Communication
- Stakeholder interviews and requirements workshops
- Process maps, requirement specifications, and decision records
- Refinement sessions with Product Managers, Developers, and QA / Test Leads

---

## Technical Leads / Architects

### Role Summary
Technical Leads guide the technical approach and help ensure that solutions are feasible, secure, maintainable, and consistent with engineering standards.

### Responsibilities
- Define or review solution architecture and key technical design decisions
- Establish technical standards and guide implementation and design reviews
- Coordinate technical estimates, dependencies, and risks across Developers
- Identify technical constraints and propose options or mitigations

### Interactions with Existing Roles
- Guide Developers through design choices, implementation, and technical reviews
- Work with the Product Manager to explain technical trade-offs that affect product value or scope
- Work with the Project Manager to surface technical dependencies, estimates, and delivery risks
- Coordinate with the Release / Operations Lead on deployment, reliability, and operational requirements

### Goals
- Deliver a coherent, reliable, and maintainable technical solution
- Make technical risks and trade-offs visible early
- Enable Developers to make consistent implementation decisions

### Typical Communication
- Technical design documents and architecture reviews
- Estimation and dependency discussions
- Code reviews and technical risk updates

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers help teams understand user needs and create usable, accessible experiences that address those needs.

### Responsibilities
- Plan and conduct user research and synthesize findings
- Design user flows, interaction patterns, and interface prototypes
- Consider accessibility and usability throughout discovery and design
- Validate designs through usability testing and incorporate relevant feedback

### Interactions with Existing Roles
- Partner with the Product Manager to connect user needs to product goals and priorities
- Collaborate with the Business Analyst / Requirements Lead to understand workflows and clarify user requirements
- Work with Developers and technical leads to assess design feasibility and support implementation
- Coordinate with QA / Test Leads on usability and accessibility validation

### Goals
- Ensure solutions address validated user needs
- Improve usability and accessibility
- Reduce uncertainty about user workflows before implementation

### Typical Communication
- Research plans, findings, and user feedback summaries
- User flows, prototypes, and design reviews
- Usability and accessibility validation sessions with the delivery team

---

## QA / Test Leads

### Role Summary
QA / Test Leads coordinate quality practices and provide evidence that delivered changes meet requirements and are ready for release.

### Responsibilities
- Define test approaches and identify coverage needs across relevant test levels
- Coordinate test planning, execution, and defect triage
- Report quality risks, test results, and unresolved issues
- Support clear, verifiable acceptance criteria and release-readiness decisions

### Interactions with Existing Roles
- Work with Developers to plan testability, prevent defects, and resolve failures
- Align with the Product Manager and Business Analyst / Requirements Lead on acceptance criteria
- Coordinate with the Project Manager on quality risks, dependencies, and status
- Work with the Release / Operations Lead to confirm test evidence and readiness
- Consult UX Researchers / Designers on usability and accessibility validation

### Goals
- Identify defects and quality risks early
- Provide transparent evidence of product quality and known limitations
- Help the team make informed release-readiness decisions

### Typical Communication
- Test plans, test results, and defect reports
- Quality and readiness updates during planning and delivery
- Defect triage and release-readiness reviews

---

## Release / Operations Leads

### Role Summary
Release / Operations Leads coordinate deployment and operational readiness so that changes can be launched, monitored, and supported reliably.

### Responsibilities
- Plan deployment activities, dependencies, and operational handoffs
- Confirm monitoring, support, rollback, and incident-response arrangements
- Coordinate release-readiness checks and communicate deployment status
- Capture operational feedback and follow-up actions after release

### Interactions with Existing Roles
- Coordinate with Developers and technical leads on deployment steps, observability, and rollback plans
- Work with QA / Test Leads to confirm test evidence and open quality risks
- Align with the Project Manager on release timing, dependencies, and stakeholder communications
- Work with the Product Manager on launch impact and post-release outcome monitoring
- Escalate material business or go/no-go impacts to the Executive Sponsor / Business Owner

### Goals
- Make releases predictable and operationally supportable
- Reduce deployment risk and improve recovery when issues occur
- Ensure teams are prepared to monitor and support changes after launch

### Typical Communication
- Release plans, readiness checklists, and deployment updates
- Operational runbooks and support handoff notes
- Post-release monitoring and incident reviews

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

