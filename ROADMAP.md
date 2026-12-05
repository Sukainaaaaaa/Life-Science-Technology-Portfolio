# PharmaQC — 8-week CSV portfolio roadmap

**Project:** Risk-Based Computerised System Validation of a Pharmaceutical Quality Control System  
**Time budget:** 15 hours/week (120 hours total)  
**Scope:** Fictional laboratory records, synthetic data, local demo only. Not a GMP-validated product, not for patient data or actual batch release.

## Definition of done
- [ ] A reproducible local application with seeded synthetic records and three distinct roles (QC analyst, QC reviewer, administrator).
- [ ] A sample-to-result workflow, predefined fictional specifications, out-of-specification (OOS) flag and investigation record, independent review, controlled corrections and an audit history.
- [ ] Requirements, risk assessment, test protocols, traceability matrix, installation and operational verification, simulated intended-use testing and validation summary.
- [ ] Test outcomes from an actual execution, including any failures, deviations and retests; no invented evidence.
- [ ] GitHub CI, tagged release, README, screenshots and a short demonstration.

## Week 1 — Understand the regulated process (15 h)
- [ ] Read EudraLex Volume 4 Chapter 1 (review), Chapter 4 and Annex 11; skim Chapter 6.
- [ ] Write `docs/learning/regulatory-notes.md`: source, version, clause, plain-language meaning, implementation idea, proposed evidence.
- [ ] Create the repository `pharmaqc-csv`, README, `.gitignore`, issue labels and milestones.
- [ ] Write `docs/validation/01-system-scope.md`: intended use, process, roles, system boundaries, exclusions, assumptions, fictional laboratory workflow and GxP impact.
- [ ] Draft a flow diagram and 10–12 measurable requirements in `02-urs.md`.
- [ ] Open issues for each requirement and start applying for jobs.

Exit: explain GMP, PQS, CSV and data integrity without reading your notes; requirements have unique IDs.

## Week 2 — Risk and validation planning (15 h)
- [ ] Read Annex 15, Annex 11 sections on validation, audit trails, security, data storage and business continuity, and ICH Q9(R1). Read ISPE's public GAMP overview; the full guide is paid.
- [ ] Write `03-validation-plan.md` (scope, roles, deliverables, verification approach, acceptance criteria, configuration baseline, deviations, change control, limitations).
- [ ] Write `04-risk-assessment.csv` (hazard, cause, effect, severity, likelihood, initial risk, mitigation, residual risk, verification, rationale).
- [ ] Write `05-functional-design.md` and `06-traceability-matrix.csv`.
- [ ] Define role permissions, record lifecycle, database schema and test scenarios before coding.

Exit: each significant risk has a control and a planned test, with residual-risk rationale. No fabricated signatures or approvals.

## Week 3 — Backend and database (15 h)
- [ ] Initialize FastAPI, SQLAlchemy, PostgreSQL and Docker Compose; pin dependencies and use migrations.
- [ ] Create users, batches, samples, test specifications (versioned), results and investigation models; use timestamps in UTC.
- [ ] Seed synthetic data; implement authenticated API routes for batches, samples and draft results.
- [ ] Validate required fields, unique identifiers, numerical ranges and units; use decimal values for results.
- [ ] Add basic API and database tests; document local setup.

Exit: another person can start the system from README and register a sample and test result.

## Week 4 — Critical data integrity controls (15 h)
- [ ] Implement server-side role-based authorization (analyst, reviewer, administrator); hash passwords, do not commit credentials.
- [ ] Implement draft → submitted → independently reviewed / investigation-required transitions; prevent self-approval server-side.
- [ ] Implement an append-only application-level audit log with actor, UTC timestamp, record ID, action, previous/new values and reason where relevant; write data and audit event atomically.
- [ ] Prevent silent editing or deletion of approved records; controlled correction creates a linked version and requires fresh review.
- [ ] Flag synthetic OOS results; preserve originals; prevent ordinary approval while investigation is unresolved. Investigation resolution is simulated, not actual product disposition.
- [ ] Add negative tests: direct API authorization bypass, self-approval, edits after approval, missing audit reason, OOS approval.

Exit: critical controls demonstrably enforced by API, not just disabled frontend buttons. Document database-admin tampering as a residual limitation.

## Week 5 — UI and intended-use workflows (15 h)
- [ ] Create minimal React interface: login, batch/sample register, result entry, reviewer queue, investigation form, audit trail viewer.
- [ ] Display the applicable version of the fictional specification and clear record status.
- [ ] Add sample export with record IDs, units, timestamps and status; test export completeness.
- [ ] Run through normal, boundary, OOS and correction workflows.
- [ ] Finish role matrix and a short operating procedure.

Exit: a 3-minute demo shows analyst entry, separate reviewer approval, and OOS workflow.

## Week 6 — Execute validation tests (15 h)
- [ ] Write `07-iq-protocol.md`: environment, dependencies, configuration, migration, startup and installation checks.
- [ ] Write `08-oq-protocol.md`: functional and negative tests of risk controls, including security and audit events.
- [ ] Write `09-pq-protocol.md`: representative end-to-end laboratory scenarios with synthetic users/data; label as simulated intended-use verification.
- [ ] Document backup and restore, execute it in a disposable local environment and verify representative records and audit history.
- [ ] Execute tests and capture actual results: test ID, version/commit, environment, date, tester, expected/actual, pass/fail, evidence location, deviations.
- [ ] Configure GitHub Actions to run automated tests with a PostgreSQL service; record actual CI runs. CI is supporting evidence, not an entire validation package.

Exit: reproducible test run with evidence for every critical requirement; failed tests documented honestly.

## Week 7 — Traceability, change and summary (15 h)
- [ ] Complete traceability matrix: requirement → risk → implementation → test → actual outcome → evidence.
- [ ] Record genuine issues or a clearly labelled seeded fault as a training exercise; log impact, correction and retest.
- [ ] Simulate a change to an assay specification: new version applies prospectively, old results retain their original specification; assess impact and rerun affected tests.
- [ ] Write a change control record, user SOP and backup/restore procedure.
- [ ] Write `10-validation-summary.md`: scope, version, evidence, coverage, deviations, residual risks, acceptance decision within simulated scope, limitations.
- [ ] Tag `v1.0.0` only after acceptance criteria are met; otherwise record outstanding issues.

Exit: a reviewer can trace a requirement to its executed test without asking you to explain the repository.

## Week 8 — Portfolio and job applications (15 h)
- [ ] Polish README with workflow diagram, screenshots, setup, role descriptions, links to key validation documents and test status.
- [ ] Record 3–5 minute demonstration. Show a normal result and a prevented high-risk action, then the evidence chain.
- [ ] Write a one-page case study on problem, risk, implemented control, verification and limitations.
- [ ] Pin repository to GitHub and add project to CV/LinkedIn; never claim industrial GMP experience or certified compliance.
- [ ] Prepare 5 interview examples: data integrity, risk-based testing, failed test, controlled change and system limitations.
- [ ] Apply to CSV, QA IT, validation, pharmaceutical QA, LIMS/application specialist and software verification roles.

## Initial requirements and test ideas
| ID | Requirement | Risk | Verification |
|---|---|---|---|
| URS-001 | Only authenticated users can access laboratory records. | Unauthorized access | OQ-001: unauthenticated API requests rejected. |
| URS-002 | Each sample has a unique ID and links to a registered batch. | Misidentified sample | OQ-002: duplicate and nonexistent batch rejected. |
| URS-003 | Results retain units and the applicable specification version. | Misinterpretation | OQ-003: submit a result, version the specification, check original association. |
| URS-004 | Results outside configured inclusive limits are flagged OOS. | Undetected failure | OQ-004: normal, exact boundaries, below and above limits. |
| URS-005 | Analysts cannot approve their own results. | Unreviewed data | OQ-005: same-user and unauthorized-role approval rejected. |
| URS-006 | Approved results cannot be overwritten by ordinary users. | Loss of original data | OQ-006: update/delete via API rejected; linked correction preserved. |
| URS-007 | Relevant changes generate audit events with user, time, values and reason. | Untraceable change | OQ-007: inspect audit history and reject missing correction reason. |
| URS-008 | Unresolved OOS records cannot follow ordinary approval. | Inappropriate acceptance | OQ-008: approval attempt rejected and original result retained. |
| URS-009 | Records and audit history are recoverable from a backup. | Data loss | OQ-009: restore to clean database and compare records. |
| URS-010 | Exported records retain required identifiers, status, units and timestamps. | Incomplete record copy | OQ-010: compare export with stored record. |

## Test protocol template
- Test ID / requirement ID / risk ID:
- Objective and prerequisites:
- Software version, commit, test environment:
- Test steps and input data:
- Expected outcome and acceptance criteria:
- Actual outcome (leave blank until execution):
- Pass/fail/not run:
- Tester and execution date:
- Evidence path / CI run:
- Deviation and retest reference (if applicable):

## Primary reading sources
- European Commission EudraLex Volume 4 (use current adopted versions of Chapter 1, 4, 6, Annex 11 and Annex 15): https://health.ec.europa.eu/medicinal-products/eudralex/eudralex-volume-4_en
- EMA ICH Q9(R1): https://www.ema.europa.eu/en/scientific-guidelines/ich-q9-quality-risk-management
- Free ICH Q9 training: https://ich.org/training-materials/q9-r1-training/
- ISPE GAMP public overview: https://ispe.org/topics/gamp
- FDA Part 11 scope guidance (optional US extension): https://www.fda.gov/regulatory-information/search-fda-guidance-documents/part-11-electronic-records-electronic-signatures-scope-and-application

Annex 11's 2011 revision was listed by the European Commission when this roadmap was prepared (2026-12-05); verify the official page again during the project. Separate draft changes from adopted guidance. GAMP is industry guidance, not law. This exercise cannot establish actual regulatory compliance or formal validation approval.
