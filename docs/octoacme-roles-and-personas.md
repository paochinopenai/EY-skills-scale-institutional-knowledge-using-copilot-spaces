# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A persona describes a set of responsibilities, not necessarily a dedicated full-time position; smaller teams may assign multiple personas to one person. When responsibilities are combined, teams should still name a clear owner for decisions and handoffs.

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

## QA Lead / Test Manager

### Role Summary
The QA Lead or Test Manager coordinates the quality strategy and makes verification expectations visible throughout delivery. This role may be held by a QA specialist or shared with team members who own testing responsibilities.

### Responsibilities
- Define the test approach, coverage, and evidence needed for acceptance
- Coordinate test planning across unit, integration, end-to-end, and manual testing as appropriate
- Triage defects with the team and track their impact on acceptance and release readiness
- Surface quality risks, gaps, and test environment needs early

### Interactions with Existing Roles
- Works with Product Managers to turn acceptance criteria into testable outcomes and agree on quality expectations
- Partners with Developers on testability, automated coverage, defect fixes, and regression evidence
- Coordinates with Project Managers on quality risks, dependencies, status, and readiness checkpoints
- Provides test results and outstanding issues to the Release/Deployment Manager before a rollout

### Decision Boundaries and Handoffs
Owns coordination of the test approach and reporting of evidence; product acceptance and release go/no-go remain with the designated decision-makers. Escalates unresolved high-impact quality risks to the Project Manager and Product Manager.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the team maintain an effective delivery rhythm, remove impediments, and continuously improve how work flows. This facilitation responsibility may be combined with the Project Manager role when the team makes ownership explicit.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help surface and resolve delivery impediments and cross-team dependencies
- Encourage transparent work-in-progress, sustainable pace, and continuous improvement
- Track agreed improvement actions and help the team follow up

### Interactions with Existing Roles
- Coordinates with Project Managers on delivery dependencies, risks, and status without taking over project accountability
- Works with Product Managers to keep backlog items understood, ready, and sequenced effectively
- Helps Developers and QA coordinate work, identify blockers, and improve team practices

### Decision Boundaries and Handoffs
Facilitates the team's process but does not independently set product priorities or change project commitments. Escalates impediments that the team cannot resolve to the Project Manager and relevant leads.

---

## UX/UI Designer

### Role Summary
The UX/UI Designer researches user needs and designs usable, accessible interactions and visual experiences that support the product's intended outcomes.

### Responsibilities
- Conduct or synthesize user research and translate findings into design requirements
- Create flows, prototypes, and interface specifications
- Identify accessibility and usability considerations early
- Validate designs with users or stakeholders and incorporate feedback

### Interactions with Existing Roles
- Partners with Product Managers to connect customer needs, product outcomes, and feature scope
- Collaborates with Developers on feasibility, design behavior, and implementation details
- Works with QA to make usability and accessibility expectations verifiable
- Shares research findings with Stakeholders and Project Managers when they affect scope, risks, or milestones

### Decision Boundaries and Handoffs
Owns design recommendations and communicates constraints; Product Managers own product priority and Developers own implementation choices in collaboration with the team. Hands off approved design specifications and validation criteria to delivery.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead ensures teams can measure whether product changes achieve their intended outcomes and that decisions are informed by trustworthy evidence.

### Responsibilities
- Define measurement plans, data requirements, and instrumentation needs
- Validate metric definitions, data quality, and reporting assumptions
- Analyze outcomes and communicate findings, limitations, and trends
- Recommend follow-up investigation or measurement improvements

### Interactions with Existing Roles
- Works with Product Managers to define success metrics and interpret results against product goals
- Coordinates with Developers on instrumentation, event definitions, and data quality
- Partners with Project Managers to include analytics dependencies and validation in plans and status updates
- Presents evidence to Stakeholders to support decisions and trade-offs

### Decision Boundaries and Handoffs
Owns measurement guidance and communicates evidence and caveats; Product Managers and Stakeholders make prioritization and investment decisions. Shares agreed metrics and reporting needs with the team before implementation.

---

## Security Lead / Security Reviewer

### Role Summary
The Security Lead or Security Reviewer helps teams identify and mitigate security risks and ensures security expectations are considered during design, implementation, and release.

### Responsibilities
- Advise on security requirements, threat considerations, and appropriate controls
- Review significant changes or risks according to the team's security process
- Coordinate or recommend security testing and remediation
- Escalate security concerns and direct teams to the security incident process when needed

### Interactions with Existing Roles
- Advises Developers on secure design and implementation and reviews remediation plans
- Coordinates with QA on security validation and evidence
- Works with Project Managers to record security risks, owners, mitigations, and escalation paths
- Advises Product Managers and Stakeholders on security implications of scope and risk decisions
- Coordinates release requirements with the Release/Deployment Manager

### Decision Boundaries and Handoffs
Provides security assessment and required control guidance; risk acceptance follows the organization's designated security and business authority. Security incidents follow the security incident runbook and escalation process.

---

## Support / Customer Success Representative

### Role Summary
The Support / Customer Success Representative brings customer-impact knowledge into delivery and helps prepare customer-facing teams for changes, known issues, and support needs.

### Responsibilities
- Share recurring customer feedback, support trends, and operational concerns
- Identify documentation, training, and service-readiness needs
- Prepare support teams with release information, known issues, and escalation contacts
- Relay post-release feedback and incidents to the delivery team

### Interactions with Existing Roles
- Works with Product Managers to communicate customer needs and inform prioritization
- Coordinates with Developers on known defects, workarounds, and technical issue triage
- Partners with the Release/Deployment Manager on launch communications and support readiness
- Provides customer-impact updates to Project Managers and Stakeholders when risks or incidents arise

### Decision Boundaries and Handoffs
Represents customer and support needs, but does not independently set product priorities or authorize releases. Hands off production issues through the agreed support and incident channels.

---

## Release / Deployment Manager

### Role Summary
The Release / Deployment Manager coordinates release readiness, deployment activities, and communication so that changes can be delivered and verified safely. This responsibility may be assigned to an existing team member when a separate role is not needed.

### Responsibilities
- Coordinate the release schedule, readiness checklist, and deployment plan
- Confirm that required approvals, release notes, smoke tests, and rollback or mitigation plans are in place
- Coordinate deployment communications and post-deployment verification
- Ensure incidents or failed deployments are routed through the incident and rollback process

### Interactions with Existing Roles
- Aligns with Project Managers on milestones, dependencies, risks, and stakeholder communications
- Confirms implementation readiness with Developers and verification evidence with QA
- Coordinates launch timing and release scope with Product Managers
- Works with Support / Customer Success on customer communications and support readiness
- Consults the Security Lead on required security checks and unresolved security risks

### Decision Boundaries and Handoffs
Coordinates the release process and reports readiness; go/no-go authority must be explicitly assigned by the project or organization. Escalates unmet release criteria to the designated decision-maker and hands post-release monitoring to the on-call or operations owner.

---

## Stakeholders and Sponsors

### Role Summary
Stakeholders provide domain input, constraints, and feedback. A Sponsor is a stakeholder with explicit accountability for strategic alignment, major trade-offs, or funding and priority decisions.

### Responsibilities
- Provide timely expertise, requirements, and feedback within their area
- Confirm alignment with relevant business or customer needs
- Sponsors make or obtain decisions on major scope, funding, priority, and risk trade-offs within their authority
- Support escalation and remove organizational barriers when needed

### Interactions with Existing Roles
- Work with Product Managers on outcomes, priorities, and product trade-offs
- Receive progress, risk, and decision updates from Project Managers
- Consult relevant specialists, including QA, Security, Analytics, Design, and Support, before decisions that affect their areas
- Provide approvals or decisions through the agreed governance and communication channels

### Decision Boundaries and Handoffs
Decision rights should be stated in the project plan or decision log; stakeholder input does not imply approval authority. Sponsors communicate decisions and constraints back to Product Managers and Project Managers for planning and execution.

---

## Assigning and Using Personas

- At initiation or planning, identify which personas are needed and name an accountable person for each responsibility, even when one person holds multiple personas.
- Clarify decision authority, backup coverage, and escalation paths for the project rather than assuming these are identical across teams.
- Use the role interactions above to agree on handoffs, communication cadence, and required artifacts.
- Tailor the set of personas to the project's size and risk; not every project needs a separate person for every role.
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise and as persona prompts for Copilot Spaces to shape role-specific guidance.
