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
- Provides test results and outstanding issues to the Release / Deployment Manager before rollout
- Coordinates evidence and control validation with the Compliance / Risk Officer and Security Lead

### Decision Boundaries and Handoffs
Owns coordination of the test approach and reporting of evidence. Product acceptance and release go/no-go decisions remain with designated decision-makers. Escalates unresolved high-impact quality risks to the Project Manager and Product Manager and records the final disposition in the decision log.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the team maintain an effective delivery rhythm, remove impediments, and continuously improve how work flows.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Help surface and resolve delivery impediments and cross-team dependencies
- Encourage transparent work in progress, sustainable pace, and continuous improvement
- Track agreed improvement actions and follow up with owners
- Establish backup facilitation coverage for planned absences

### Interactions with Existing Roles
- Coordinates with Project Managers on dependencies, risks, and status without taking over project accountability
- Works with Product Managers to keep backlog items understood and ready
- Helps Developers and QA coordinate blockers and improve team practices
- Supports Engineering Leads and the Release / Deployment Manager by making cross-team flow issues visible

### Decision Boundaries and Handoffs
Facilitates the team process but does not set product priorities or change project commitments independently. Escalates unresolved impediments to the Project Manager and relevant leads.

---

## UX/UI Designer

### Role Summary
The UX/UI Designer researches user needs and designs accessible, usable interactions and visual experiences that support product outcomes.

### Responsibilities
- Synthesize user research into design requirements
- Create flows, prototypes, and interface specifications
- Identify accessibility and usability considerations early
- Validate designs and incorporate feedback
- Produce approved design specifications and accessibility criteria for delivery handoff

### Interactions with Existing Roles
- Partners with Product Managers and Business Analysts to connect customer needs, requirements, and scope
- Collaborates with Developers and Engineering Leads on feasibility and implementation details
- Works with QA to make usability and accessibility expectations verifiable
- Shares findings with Stakeholders and Project Managers when scope, risk, or milestones are affected

### Decision Boundaries and Handoffs
Owns design recommendations and communicates constraints. Product Managers own priorities, while Developers own implementation choices. Escalates unresolved customer-impact or feasibility conflicts to the Product Manager and Engineering Lead. Hands approved specifications to Developers and QA.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead ensures teams can measure whether product changes achieve intended outcomes and that decisions are based on trustworthy evidence.

### Responsibilities
- Define measurement plans and instrumentation requirements
- Validate metric definitions, data quality, and reporting assumptions
- Analyze outcomes and communicate findings and limitations
- Recommend follow-up investigation or measurement improvements
- Maintain backup access to reporting plans and metric definitions

### Interactions with Existing Roles
- Works with Product Managers and Business Analysts to define success metrics
- Coordinates with Developers and Operations / SRE owners on instrumentation and data quality
- Partners with Project Managers to include analytics dependencies in plans and status updates
- Presents evidence to Stakeholders and supports Compliance / Risk reviews when relevant

### Decision Boundaries and Handoffs
Owns measurement guidance and evidence caveats. Product Managers and Stakeholders make prioritization decisions. Escalates unreliable, missing, or disputed data to the Project Manager and Product Manager.

---

## Security Lead / Security Reviewer

### Role Summary
The Security Lead or Security Reviewer identifies and mitigates security risks throughout design, implementation, and release.

### Responsibilities
- Advise on security requirements, threats, and controls
- Review significant changes and security risks
- Coordinate security testing and remediation
- Escalate security concerns through incident and risk processes
- Maintain backup coverage for required security reviews

### Interactions with Existing Roles
- Advises Developers and Engineering Leads on secure design and remediation
- Coordinates with QA and Compliance / Risk owners on validation and evidence
- Works with Project Managers to record risks, owners, mitigations, and escalation paths
- Advises Architects on security-sensitive design decisions
- Coordinates release requirements with the Release / Deployment Manager
- Works with Operations / SRE owners on security incidents and operational controls

### Decision Boundaries and Handoffs
Provides security assessments and required control guidance. Risk acceptance follows designated organizational security and business authorities. Escalates incidents through the security incident process and unresolved release-impacting risks to the Sponsor or designated authority.

---

## Support / Customer Success Representative

### Role Summary
The Support / Customer Success Representative brings customer-impact knowledge into delivery and prepares customer-facing teams for changes and known issues.

### Responsibilities
- Share recurring feedback, support trends, and operational concerns
- Identify documentation, training, and service-readiness needs
- Prepare support teams with release information and escalation contacts
- Relay post-release feedback and incidents to delivery teams
- Assign or identify a backup representative for launch and incident coverage

### Interactions with Existing Roles
- Works with Product Managers and Business Analysts to communicate customer needs
- Coordinates with Developers and Operations / SRE owners on defects and workarounds
- Partners with the Release / Deployment Manager on launch communications and readiness
- Works with the Change Manager on rollout communications and rollback messaging
- Provides customer-impact updates to Project Managers and Stakeholders

### Decision Boundaries and Handoffs
Represents customer and support needs but does not set product priorities or authorize releases. Escalates significant customer impact through the agreed incident process and provides launch readiness status to the Release / Deployment Manager.

---

## Release / Deployment Manager

### Role Summary
The Release / Deployment Manager coordinates release readiness, deployment activities, verification, and communication so changes can be delivered safely.

### Responsibilities
- Maintain the release schedule and deployment plan
- Confirm approvals, release notes, smoke tests, rollback plans, and readiness evidence
- Coordinate deployment communications and post-deployment verification
- Route failed deployments and incidents through rollback and incident processes
- Maintain a named backup for scheduled and emergency releases

### Interactions with Existing Roles
- Aligns with Project Managers on milestones, risks, dependencies, and stakeholder communication
- Confirms implementation readiness with Developers and Engineering Leads
- Confirms verification evidence with QA
- Coordinates launch scope and timing with Product Managers
- Coordinates customer communication with Support / Customer Success
- Consults Security and Compliance / Risk owners on required checks
- Partners with Change Managers and Operations / SRE owners on approval, rollout, rollback, and monitoring

### Decision Boundaries and Handoffs
Coordinates the release process and reports readiness. Go/no-go authority must be assigned explicitly. Escalates unmet release criteria to the designated decision-maker and hands post-release monitoring to Operations / SRE or the on-call owner.

---

## Stakeholders and Sponsors

### Role Summary
Stakeholders provide domain input, constraints, and feedback. Sponsors hold explicit accountability for strategic alignment, major trade-offs, funding, and priority decisions.

### Responsibilities
- Provide timely expertise, requirements, and feedback
- Confirm alignment with business and customer needs
- Make or obtain decisions within delegated authority
- Support escalation and remove organizational barriers
- Assign an authorized alternate for time-sensitive decisions

### Interactions with Existing Roles
- Work with Product Managers on outcomes and trade-offs
- Receive progress, risk, and decision updates from Project Managers
- Consult specialists, including QA, Security, Compliance, Analytics, Design, Architecture, and Support
- Provide approvals through agreed governance channels
- Resolve matters escalated by Change Managers or Release / Deployment Managers when they exceed delivery-team authority

### Decision Boundaries and Handoffs
Decision rights should be recorded in the project plan or decision log. Stakeholder input does not imply approval authority. Sponsors communicate decisions and constraints to Product Managers and Project Managers.

---

## Engineering Lead / Technical Lead

### Role Summary
The Engineering Lead or Technical Lead owns technical direction and cross-team engineering decisions while helping the team deliver feasible, maintainable solutions.

### Responsibilities
- Set technical direction within agreed architecture and organizational standards
- Coordinate cross-team engineering dependencies and delivery feasibility
- Guide Developers on implementation trade-offs and technical debt
- Identify delivery risks and propose mitigations
- Coordinate technical delivery escalation and designate backup technical coverage
- Maintain engineering readiness for major releases and operational handoffs

### Goals
- Deliver reliable and maintainable systems
- Resolve cross-team technical dependencies
- Balance speed, quality, scalability, and operational suitability

### Interactions with Existing Roles
- Partners with Product Managers and Business Analysts on feasibility and option analysis
- Coordinates with Project Managers on technical dependencies, estimates, and delivery risks
- Works with Developers on implementation choices and code quality
- Coordinates test strategy and defect resolution with QA
- Partners with Architects on decisions that span components or systems
- Coordinates with Security and Compliance / Risk owners on technical controls and evidence
- Hands operational responsibilities and unresolved incidents to Operations / SRE owners
- Aligns release readiness with the Release / Deployment Manager

### Decision Boundaries and Handoffs
Owns delivery-level technical decisions within approved architecture and standards. Escalates cross-system, high-cost, or high-risk design decisions to the Architect and relevant Sponsor or governance authority. Provides implementation and risk handoff to Developers and Operations / SRE owners.

---

## Architect / Technical Design Authority

### Role Summary
The Architect or Technical Design Authority provides architecture guidance and approves or advises on significant technical design decisions affecting systems, integrations, security, or scalability.

### Responsibilities
- Establish and communicate architecture principles and constraints
- Review major designs and cross-system dependencies
- Document significant decisions, alternatives, and consequences
- Identify architectural risks and required mitigations
- Coordinate architecture review coverage and designate backup reviewers

### Goals
- Maintain coherent, scalable, secure, and maintainable technical designs
- Reduce unintended cross-system and integration risk
- Make architecture decisions transparent and reusable

### Interactions with Existing Roles
- Partners with Product Managers and Engineering Leads on scope and technical trade-offs
- Works with Developers to assess feasibility and implementation implications
- Reviews security-sensitive designs with the Security Lead
- Coordinates compliance constraints with Compliance / Risk officers
- Advises QA on architectural test coverage and environment needs
- Consults Change Managers and Operations / SRE owners on rollout and operational impact

### Decision Boundaries and Handoffs
Owns architecture recommendations and designated architecture approvals. Product Managers retain priority decisions, and Developers or Engineering Leads retain implementation decisions within approved constraints. Escalates exceptions and high-impact risk acceptance to Sponsors or the organization's designated technical and business authorities. Hands approved designs and decision records to Engineering Leads and Developers.

---

## Change Manager / Change Advisory Representative

### Role Summary
The Change Manager or Change Advisory Representative assesses and coordinates significant changes to reduce delivery, operational, security, and compliance risk.

### Responsibilities
- Coordinate change assessments and required approvals
- Maintain the change record, implementation plan, evidence, and communications
- Verify rollout, rollback, and contingency plans
- Coordinate stakeholder and support communications
- Escalate unapproved or incomplete changes
- Maintain backup change coordination coverage

### Goals
- Ensure significant changes follow agreed governance
- Reduce failed, unplanned, or poorly communicated changes
- Make approval, implementation, and rollback accountability explicit

### Interactions with Existing Roles
- Partners with Project Managers on plans, dependencies, schedules, and status
- Works with Release / Deployment Managers on readiness, deployment, rollback, and timing
- Coordinates QA evidence and unresolved defects with QA Leads
- Reviews controls and risk evidence with Security and Compliance / Risk owners
- Coordinates customer and support communications with Support / Customer Success
- Consults Operations / SRE owners on monitoring and incident readiness
- Presents unresolved trade-offs to Sponsors or designated approvers

### Decision Boundaries and Handoffs
Owns change coordination and completeness checks, not individual technical or product decisions. Approval authority follows the organization's change process. Escalates unmet approval criteria or rejected changes to the designated decision-maker and hands approved changes to the Release / Deployment Manager and Operations / SRE owner.

---

## Operations / SRE / On-call Owner

### Role Summary
The Operations / SRE / On-call Owner owns operational readiness, monitoring, incident response, and reliability expectations across production services.

### Responsibilities
- Define operational readiness and reliability requirements
- Establish monitoring, alerting, runbooks, backups, and recovery procedures
- Coordinate incident response, escalation, and post-incident actions
- Validate operational handoff and on-call coverage
- Maintain backup and escalation coverage for on-call responsibilities
- Track operational risks and reliability improvements

### Goals
- Improve service availability and recovery
- Ensure changes are observable and operable
- Reduce incident impact and repeat failures

### Interactions with Existing Roles
- Partners with Developers and Engineering Leads on observability and operational handoffs
- Coordinates validation and evidence with QA
- Works with Release / Deployment Managers on deployment readiness and post-deployment verification
- Coordinates customer-impact escalation with Support / Customer Success
- Consults Security and Compliance / Risk owners on operational controls and incident obligations
- Partners with Architects on reliability and resilience decisions
- Reports operational status and risks to Project Managers and Stakeholders

### Decision Boundaries and Handoffs
Owns operational readiness and incident response within approved reliability and safety constraints. Can stop or initiate rollback when the documented incident or deployment process authorizes it, and escalates material risk or recovery failures to the designated incident authority and Project Manager. Hands verified recovery and improvement actions to Developers and relevant delivery leads.

---

## Compliance / Risk Officer

### Role Summary
The Compliance / Risk Officer provides regulatory and organizational compliance guidance and ensures obligations are considered and evidenced throughout delivery.

### Responsibilities
- Identify applicable policies, regulations, and contractual obligations
- Define required controls, evidence, and review checkpoints
- Assess compliance and regulatory risk
- Coordinate control validation and remediation
- Escalate unresolved obligations and risk acceptance matters
- Maintain backup coverage for required compliance reviews

### Goals
- Prevent unaddressed regulatory or policy obligations
- Produce complete and traceable compliance evidence
- Make unresolved risk ownership explicit

### Interactions with Existing Roles
- Advises Product Managers and Stakeholders on scope and obligation trade-offs
- Partners with Project Managers on compliance dependencies, milestones, and risk reporting
- Coordinates control evidence and testing with QA
- Works with Security on security controls and incident obligations
- Reviews significant designs and changes with Architects and Change Managers
- Works with Operations / SRE owners on evidence, retention, monitoring, and incident obligations
- Coordinates release readiness with the Release / Deployment Manager

### Decision Boundaries and Handoffs
Provides compliance findings and required-control guidance, but does not independently prioritize product scope or accept all organizational risk. Risk acceptance follows the organization's designated authority. Escalates unresolved high-impact obligations to the Sponsor or risk committee and hands approved evidence requirements to QA and delivery teams.

---

## Business Analyst

### Role Summary
The Business Analyst translates stakeholder needs into clear requirements and acceptance criteria while maintaining traceability from need to delivery.

### Responsibilities
- Facilitate stakeholder requirement discovery
- Document requirements, constraints, dependencies, and acceptance criteria
- Analyze scope, process, and impact
- Maintain requirement traceability and decision records
- Support validation and refine requirements as evidence is learned
- Maintain backup coverage for requirement clarifications and stakeholder handoffs

### Goals
- Ensure shared understanding of stakeholder needs
- Improve requirement quality and traceability
- Reduce rework caused by ambiguous or conflicting scope

### Interactions with Existing Roles
- Partners with Product Managers on problem statements, prioritization, and scope
- Collaborates with UX/UI Designers on user needs and workflows
- Clarifies technical dependencies and estimates with Developers and Engineering Leads
- Works with QA to ensure requirements become testable acceptance criteria
- Coordinates delivery impacts and decisions with Project Managers
- Engages Stakeholders and Sponsors for requirements and approvals
- Supports Change Managers and Compliance / Risk owners with impact and evidence needs

### Decision Boundaries and Handoffs
Owns requirement analysis and documentation, not product priority or approval authority. Product Managers retain backlog priority, while Stakeholders or Sponsors retain decisions within their delegated authority. Escalates conflicting or unresolved requirements to the Product Manager and Project Manager and hands approved requirements to delivery and QA teams.

---

## Assigning and Using Personas

- At initiation or planning, identify which personas are needed and name an accountable person for each responsibility, even when one person holds multiple personas.
- Clarify decision authority, backup coverage, and escalation paths rather than assuming they are identical across teams.
- Use role interactions to agree on handoffs, communication cadence, required artifacts, and approval evidence.
- Tailor the persona set to project size and risk; not every project needs a separate person for every role.
- Review the following proposed personas when complex or regulated project conditions apply:
  - Engineering Lead / Technical Lead
  - Architect / Technical Design Authority
  - Change Manager / Change Advisory Representative
  - Operations / SRE / On-call Owner
  - Compliance / Risk Officer
  - Business Analyst
- Use these persona definitions as prompts for Copilot Spaces and to frame role-specific guidance in planning and delivery exercises.

## test commit a change with creating new branch 
Add a new line for testing
