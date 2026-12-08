# OctoAcme Project Management Docs

This folder brings together OctoAcme's project management guidance, from validating an idea through delivery and continuous improvement.

## Process overview

Projects begin with **initiation**: confirm the business need and measurable outcomes, identify stakeholders and risks, and decide whether to proceed. In **planning**, the team turns approved work into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, milestones, and identified dependencies. During **execution**, teams deliver small increments, track work on a project board, and review progress against milestones and success metrics. **Release** work includes release notes, smoke tests, deployment verification, and a rollback or mitigation plan. After a sprint, release, or milestone, a **retrospective** captures lessons and turns them into owned, trackable improvements.

The Project Manager coordinates delivery, schedules, risks, and communication; the Product Manager defines outcomes and prioritizes work; developers build and test; QA validates quality and acceptance criteria; and stakeholders provide input and approvals. Teams coordinate through regular standups, weekly delivery and PM/Product Manager syncs, sprint or milestone demos, and stakeholder updates. Risks and blockers are reviewed regularly and escalated through the team, Project Manager, Product Lead, and sponsor when needed.

Quality is part of each delivery: write unit tests for new logic, add integration tests where applicable, and run end-to-end smoke tests for critical flows before release. Pull requests should be small where possible, include an issue link and acceptance criteria, pass automated tests and linting, and receive the required review approval. Releases also require passing CI and security scans, post-deployment checks, and a documented rollback or mitigation plan.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](octoacme-roles-and-personas.md)
