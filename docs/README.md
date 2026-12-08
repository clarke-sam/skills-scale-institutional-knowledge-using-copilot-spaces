# OctoAcme Project Management Docs

This directory contains OctoAcme's shared project management guidance. Use this README as the entry point for understanding the project lifecycle and for finding the detailed process document you need.

## Project management process overview

OctoAcme manages projects through a clear lifecycle: initiation, planning, execution and tracking, release and deployment, and retrospective-driven improvement. Initiation validates the business need, success metrics, stakeholders, timeline, resources, and initial risks through a one-pager and decision gate. Planning turns approved work into a prioritized backlog with estimates, acceptance criteria, dependencies, a Definition of Done, milestones, and an initial test plan.

During execution, delivery teams use a shared project board, short feedback cycles, demos, and regular status and risk reviews. Named roles provide clear ownership: the Project Manager coordinates delivery, schedules, risks, dependencies, and communications; the Product Manager defines outcomes and prioritizes the backlog; developers implement and test the solution; and QA or testing roles validate quality and acceptance. Stakeholders provide inputs, approvals, and timely decisions.

Communication is structured around daily standups, weekly delivery or PM-and-PdM syncs, milestone demos, stakeholder updates, and a shared source of truth for status and risks. Blockers are triaged first within the team and escalated through the PM, Product Lead, and sponsor as their impact grows. Quality is built into delivery through unit and integration tests, automated CI and security checks, smoke tests, manual QA when needed, pull request review, and documented acceptance criteria.

Before release, teams confirm that acceptance criteria and CI checks are complete, document release notes and rollback options, and run smoke tests. Production work includes deployment verification and stakeholder communication. After sprints, releases, milestones, or incidents, retrospectives capture lessons and convert priority improvements into owned, time-bound actions. These practices support iterative delivery, measurable outcomes, clear ownership, and continuous improvement.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, roles, lifecycle, key artifacts, and communication cadence.
- [Project Initiation Guide](octoacme-project-initiation.md) — validate a proposal, align stakeholders, define outcomes, and decide whether to proceed to planning.
- [Project Planning](octoacme-project-planning.md) — turn approved work into a prioritized backlog, estimates, milestones, a Definition of Done, and an initial test plan.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — coordinate delivery using team rhythms, a project board, pull request and quality practices, metrics, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — maintain and monitor the risk register, communicate status, and follow escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — prepare, deploy, verify, communicate, and roll back releases when needed.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — capture learnings and track a small set of measurable improvement actions.
- [Personas](octoacme-roles-and-personas.md) — describe the responsibilities and communication patterns of developers, product managers, and project managers.

## Maintaining this documentation

Update this README whenever process documents are added, removed, or renamed so it remains a reliable entry point to the OctoAcme documentation set.
