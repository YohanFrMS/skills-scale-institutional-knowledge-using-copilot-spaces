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

## UX/Design Leads

### Role Summary
UX/Design Leads ensure the team understands user needs and delivers accessible, coherent experiences. They own user research, experience design, accessibility, and design-system decisions.

### Responsibilities
- Lead or coordinate user research and usability validation
- Define interaction flows, visual direction, and accessibility requirements
- Maintain and apply shared design-system patterns
- Convert findings into design artifacts and acceptance criteria
- Identify usability risks and propose mitigations

### Goals
- Improve task success and usability
- Increase design consistency and accessibility
- Resolve major experience risks before implementation

### Typical Communication
- Research summaries and usability findings
- Wireframes, prototypes, and design specifications
- Design reviews and accessibility checkpoints

### Interactions and Escalation
- Partner with Product Managers on problem framing, prioritization, and user value; the Product Manager approves product trade-offs.
- Consult Developers during design review to validate feasibility and confirm implementation-ready acceptance criteria.
- Work with Project Managers to expose design dependencies and incorporate research or design milestones into delivery plans.
- Escalate unresolved accessibility, user-risk, or scope conflicts through the Product Manager for product decisions and the Project Manager for schedule or dependency impacts.

---

## Quality Assurance / Test Leads

### Role Summary
Quality Assurance / Test Leads own test strategy and release-quality evidence. They make quality risks visible and coordinate effective manual and automated verification.

### Responsibilities
- Define test strategy, coverage, quality criteria, and entry/exit criteria
- Coordinate defect triage and release-readiness reviews
- Support test automation and the prevention of recurring defects
- Validate that acceptance criteria are testable and traceable
- Report quality trends and unresolved customer risk

### Goals
- Prevent defects from reaching customers
- Increase automation coverage for meaningful risks
- Provide clear, repeatable release-readiness evidence

### Typical Communication
- Test plans and quality dashboards
- Defect reports and triage notes
- Release-readiness checklists

### Interactions and Escalation
- Partner with Developers on test automation, test environments, and root-cause prevention.
- Work with Product Managers to confirm acceptance criteria and align release risk with customer impact.
- Coordinate with Project Managers on quality gates, defect scope, and schedule impact.
- Escalate unresolved release-blocking defects to the Project Manager for delivery decisions and the Product Manager for customer-risk trade-offs.

---

## Release Managers / Delivery Leads

### Role Summary
Release Managers / Delivery Leads coordinate production delivery, deployment readiness, and launch communication. They turn release risk and rollout dependencies into an executable plan.

### Responsibilities
- Maintain release plans, change records, and deployment checklists
- Coordinate change approvals and operational readiness
- Verify rollback, recovery, and launch communication plans
- Track release dependencies and blocked approvals
- Lead go/no-go communication within agreed decision boundaries

### Goals
- Deliver releases predictably and with controlled risk
- Ensure rollback and recovery plans are actionable
- Keep launch stakeholders informed and aligned

### Typical Communication
- Release calendars and deployment runbooks
- Change records and go/no-go reports
- Launch notices and rollback updates

### Interactions and Escalation
- Partner with Project Managers on release timelines, dependencies, and risk reporting.
- Work with Developers and QA Leads to confirm deployment evidence, test status, and rollback readiness.
- Coordinate with Product Managers on launch scope, customer messaging, and business impact.
- Escalate unresolved approval or readiness blockers to the Project Manager for coordination and the appropriate accountable owner for final go/no-go decisions.

---

## DevOps / Site Reliability Engineers

### Role Summary
DevOps / Site Reliability Engineers improve delivery infrastructure, observability, operational readiness, and incident practices. They make services deployable and supportable.

### Responsibilities
- Operate and improve build, deployment, and environment infrastructure
- Define observability, alerting, capacity, and reliability practices
- Support incident response, post-incident reviews, and remediation
- Assess operational dependencies and service-level risks
- Automate repeatable operational and recovery tasks

### Goals
- Improve deployment reliability and recovery time
- Reduce operational toil and unplanned incidents
- Provide actionable evidence about service health

### Typical Communication
- Platform and infrastructure runbooks
- Service-level dashboards and incident reports
- Deployment and operational-readiness reviews

### Interactions and Escalation
- Partner with Developers on deployability, telemetry, failure modes, and service ownership.
- Work with Product Managers to translate service-level expectations into technical targets and risk trade-offs.
- Coordinate with Project Managers on operational dependencies, launch risk, and remediation work.
- Escalate service-impacting or unresolved reliability risks through incident or project management channels; Product Managers decide customer-facing trade-offs when feature scope competes with reliability work.

---

## Business Analysts / Stakeholder Liaisons

### Role Summary
Business Analysts / Stakeholder Liaisons clarify business needs, process impacts, requirements, and stakeholder decisions. They create a shared understanding across business and delivery teams.

### Responsibilities
- Facilitate discovery with users and business stakeholders
- Document business rules, process changes, and requirements
- Trace decisions and open questions to backlog items
- Validate that delivered behavior meets stated business needs
- Surface conflicting stakeholder needs and decision owners

### Goals
- Reduce ambiguity and rework
- Identify process and policy impacts early
- Keep stakeholder decisions visible and actionable

### Typical Communication
- Requirements and process maps
- Stakeholder decision logs
- Discovery findings and acceptance scenarios

### Interactions and Escalation
- Partner with Product Managers on discovery, backlog detail, and priority trade-offs.
- Work with Project Managers to record stakeholder decisions, dependencies, and unresolved actions.
- Consult Developers to validate requirement interpretation and agree on testable implementation details.
- Escalate conflicting or unowned decisions to the Project Manager for facilitation and the Product Manager for backlog or product authority.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads define threat, privacy, and compliance requirements and coordinate review and remediation. They establish evidence needed for security and regulatory decisions.

### Responsibilities
- Define security and compliance requirements and review gates
- Assess threats, control gaps, and residual risk
- Coordinate security testing and remediation
- Maintain evidence of approvals and required controls
- Advise on policy, privacy, and regulatory impacts

### Goals
- Reduce preventable security and compliance exposure
- Produce clear, reviewable risk and remediation records
- Embed required controls without avoidable delivery friction

### Typical Communication
- Threat models and control checklists
- Security review findings and remediation plans
- Compliance evidence and exceptions

### Interactions and Escalation
- Partner with Developers on secure implementation, threat-model actions, and remediation validation.
- Work with Product Managers on risk, scope, and customer-impact trade-offs.
- Coordinate with Project Managers on review gates, deadlines, evidence, and unresolved dependencies.
- Escalate critical or unresolved exposure through the established security incident process and Project Manager; only designated security or compliance authorities can accept exceptional risk.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define instrumentation and success measures, review analyses, and validate outcome claims. They ensure decisions are based on reliable and interpretable data.

### Responsibilities
- Define metrics, experiments, and instrumentation requirements
- Review event schemas and data-quality risks
- Build or validate analyses and reporting
- Identify measurement limitations and confounding factors
- Connect product outcomes to evidence and follow-up actions

### Goals
- Improve the reliability of success and health metrics
- Deliver timely, understandable evidence
- Prevent outcome claims from overstating available data

### Typical Communication
- Measurement plans and experiment definitions
- Dashboards and analysis briefs
- Data-quality and instrumentation reviews

### Interactions and Escalation
- Partner with Product Managers on success measures, experiments, and outcome interpretation.
- Work with Developers on event design, data contracts, implementation validation, and observability.
- Coordinate with Project Managers on analysis dependencies, reporting milestones, and data risks.
- Escalate unreliable, inaccessible, or disputed data through the Project Manager for delivery impact and the Product Manager or data authority for metric or outcome decisions.

---

## Change / Customer Adoption Leads

### Role Summary
Change / Customer Adoption Leads plan training, documentation, rollout communications, and customer support. They reduce friction and improve successful adoption.

### Responsibilities
- Develop role-based training and documentation plans
- Coordinate rollout and customer communication
- Identify user groups affected by process or product changes
- Measure adoption and collect post-launch feedback
- Coordinate known limitations and support readiness

### Goals
- Increase successful adoption and reduce avoidable support demand
- Keep affected customers informed and prepared
- Feed adoption evidence back into delivery priorities

### Typical Communication
- Training plans and release documentation
- Customer and stakeholder rollout communications
- Adoption dashboards and feedback summaries

### Interactions and Escalation
- Partner with Product Managers on customer value, messaging, and adoption priorities.
- Work with Project Managers on launch plans, readiness milestones, and dependencies.
- Consult Developers and QA Leads on feature behavior, known limitations, support content, and release timing.
- Escalate unresolved launch-readiness or adoption risks to the Project Manager for coordination and the Product Manager for scope or customer-impact decisions.

---

## Role Assignment and Interaction Matrix

Teams do not need to add every persona as a separate person. Assign each persona as a core role when it owns recurring decisions or work, or as a consulted/shared role when a smaller team can combine the accountability with another role.

| Persona | Owning or approving decisions | Consulted/shared with | Escalate unresolved blockers to |
|---|---|---|---|
| UX/Design Lead | Design direction, usability, and accessibility requirements | Product Manager on scope; Developer on feasibility; Project Manager on sequencing | Product Manager for product trade-offs; Project Manager for delivery impact |
| Quality Assurance / Test Lead | Test strategy and release-quality evidence | Developer on automation; Product Manager on acceptance; Project Manager on gates | Project Manager for schedule impact; Product Manager for customer-risk decisions |
| Release / Delivery Lead | Release coordination and go/no-go readiness | Project Manager on timeline; Developer/QA on evidence; Product Manager on scope | Project Manager and the designated release decision owner |
| DevOps / SRE | Operational readiness, reliability controls, and incident response | Developer on telemetry; Product Manager on service expectations; Project Manager on dependencies | Incident or engineering authority; Project Manager for delivery impact |
| Business Analyst / Liaison | Requirement interpretation and stakeholder decision records | Product Manager on backlog; Project Manager on dependencies; Developer on validation | Product Manager for product authority; Project Manager for coordination |
| Security / Compliance Lead | Security/compliance requirements and exception evidence | Developer on implementation; Product Manager on risk trade-offs; Project Manager on gates | Security/compliance authority or incident process |
| Data / Analytics Lead | Metric definitions and evidence quality | Product Manager on outcomes; Developer on instrumentation; Project Manager on reporting | Product or data authority; Project Manager for delivery impact |
| Change / Adoption Lead | Adoption plan and rollout readiness | Product Manager on messaging; Project Manager on launch; Developer/QA on readiness | Product Manager for scope; Project Manager for launch coordination |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

