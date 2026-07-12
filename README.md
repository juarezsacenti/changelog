# Juarez Angelo Piazza Sacenti — Staff Software Engineer

Staff / Specialist Software Engineer at **Dynamox** (industrial IoT & predictive-maintenance platform). I lead the architecture and delivery of complex, cross-team backend and infrastructure systems, drive engineering standards, and build tooling that raises the bar for the whole department.

This page is a sanitized, public summary of my work and impact in the **first half of 2026**.

---

## Highlights — H1 2026

### Product engineering — state-based alerting system
Led, end-to-end, the design and delivery of a **state-based alerting subsystem** for the predictive-maintenance platform — from domain modeling to production rollout.
- Stack: **Python**, **Google Cloud Spanner**, **Apache Kafka**, event-driven domain layer.
- Translated an ambiguous, multi-variable problem (alert status aggregated by asset, sensor, and maintenance technique over time) into a clear technical specification that decomposed the work into independently shippable increments.
- Applied the **transactional outbox** pattern, incremental and reversible deploys behind **feature flags**, and a detection → correction → cleanup loop for production data recovery.

### Platform & CI/CD
- Authored **140+ merged pull requests** and reviewed **260+ PRs**, acting as a de-facto infrastructure/IaC gatekeeper for the department.
- Drove a **security-hardening migration** of the organization's CI/CD pipelines from deprecated app passwords to scoped, rotating access tokens — eliminating a deprecation/security risk across all automated pipelines.
- Rolled out **Infrastructure-as-Code dry-run automation** (Terraform + Google Cloud Build) across every engineering team, giving fast feedback before apply.
- Provisioned and operated production infrastructure as code (managed databases, messaging, feature flags, access control with least privilege).

### FinOps + AI tooling (open source)
- Investigated logging/observability cost (Cloud Logging + BigQuery) and turned the findings into a reusable **AI agent skill** that audits a repository's logging and produces a prioritized, cost-reduction plan.
- Designed it as a **3-layer architecture** (deterministic scanner → real-volume ranking → contextual LLM analysis), multi-language, with **5 reduction strategies** and **4 processing-type classifications**.
- Adopted across **10 engineering teams** and presented in the internal tech forum.
- 🔗 Open source: **[finops-logging-skills](https://github.com/juarezsacenti/finops-logging-skills)**

### Information security (ISO 27001)
- Revised the **backup restoration-test work instruction**, using AI to reverse-engineer and modernize the document.
- Ran a **recorded restoration drill** across managed databases and object storage, training teammates as part of the session (knowledge transfer + compliance evidence).
- Active member of the **security working group**: least-privilege access reviews, pentest statement review, email authentication (**DMARC/DKIM**), and tracking of security KPIs and the security project portfolio.
- 🔗 Open source: **[backup-operational-procedure-iso-27001](https://github.com/juarezsacenti/backup-operational-procedure-iso-27001)**

### Reliability & incident response
- **Owned a P0 postmortem** and contributed to the response of a multi-hour platform outage — documenting root causes and prevention without blame.
- Led a data-consistency investigation that fixed multiple inconsistencies in time for a major product launch.

---

## What I bring

**Technical**
- Backend architecture: domain modeling, SOLID, transactional outbox, resilient/fault-tolerant services, observability.
- Cloud & infra: Google Cloud (Spanner, BigQuery, Cloud Build, GKE), Terraform/IaC, Kafka, MongoDB.
- Continuous delivery: incremental decomposition, reversible deploys, feature flags, pipeline automation.
- Quality & security: code review at scale, automated testing, ISO 27001 practices, least privilege, secure CI/CD.

**Leadership & collaboration**
- Technical leadership of complex, cross-functional projects.
- Mentoring and growing engineers through code review and pairing; cross-team knowledge dissemination.
- Defining standards adopted beyond my own team (architecture decision records, logging practices, IaC contracts).
- Clear written communication and documentation; translating technical topics for product and business stakeholders; supporting hiring.

---

## Certifications & continuous learning (2026)
- **Google Cloud — Professional Cloud Architect**
- Internal auditor training (ISO-aligned)
- Deliberately changed technical domains mid-year (infrastructure/CI-CD → product/data-intensive backend) to keep growing.

---

_Sanitized public summary. Internal identifiers, project codenames, private repositories, and confidential details have been intentionally omitted._
