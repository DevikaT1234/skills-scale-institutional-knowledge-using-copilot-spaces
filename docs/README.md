# OctoAcme Project Management Docs

This folder describes how OctoAcme manages cross-functional projects, from validating an idea to learning from delivery. The process is customer-first and iterative: teams define measurable outcomes, deliver work in small increments, use evidence to guide decisions, and make ownership and risks visible.

## Project management process

Projects begin with an initiation one-pager that states the problem, goal, success measures, stakeholders, timeline, resources, and initial risks. Once stakeholders agree on priority, success measures are clear, and team capacity is confirmed, the team plans delivery by prioritizing and estimating a backlog, defining acceptance criteria and the Definition of Done, mapping dependencies, and agreeing on milestones. During execution, teams track work on a project board, review progress in standups and weekly syncs, and demonstrate completed work at sprint or milestone reviews. Releases require acceptance criteria to be met, passing CI and security checks, smoke tests, release notes, and a rollback or mitigation plan; teams verify deployments and communicate releases to stakeholders.

The Project Manager coordinates schedules, dependencies, risks, and communications; the Product Manager owns product outcomes, roadmap and backlog priorities, and success measures. Developers design, implement, test, and review changes; QA/Testing validates acceptance criteria; stakeholders provide input and approvals. Communication uses shared project artifacts as a source of truth, regular team and stakeholder updates, and clear escalation from the team through the PM and Product Lead to the sponsor. Risks are recorded with impact, likelihood, owner, mitigation, and status, then reviewed regularly.

Quality is planned through clear acceptance criteria and a Definition of Done, then reinforced through small pull requests, code review, automated CI tests and linting, unit and applicable integration tests, security scanning, and manual acceptance testing when needed. Critical flows receive end-to-end smoke tests before release, with post-deployment verification afterward. Retrospectives after sprints, releases, milestones, and incidents capture lessons and assign a small number of owned, time-bound improvement actions that are followed up and measured.

## Process documents

- [Project management overview](octoacme-project-management-overview.md)
- [Project initiation](octoacme-project-initiation.md)
- [Project planning](octoacme-project-planning.md)
- [Execution and tracking](octoacme-execution-and-tracking.md)
- [Risks and communication](octoacme-risks-and-communication.md)
- [Release and deployment](octoacme-release-and-deployment.md)
- [Retrospective and continuous improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and personas](octoacme-roles-and-personas.md)