# PharmaQC | Pharmaceutical Validation Portfolio

**Risk-Based Computerised System Validation of a Pharmaceutical Quality Control System**

Independent educational portfolio combining pharmaceutical quality, regulatory requirements and software engineering. PharmaQC models a fictional QC laboratory recording batch-associated samples, test results, specification versions, independent review, out-of-specification (OOS) investigations and controlled corrections.

> Project status: planning / Week 1. No application, executed tests or validation approval yet. Synthetic data only. Not a GMP-validated product, not for patient data or real manufacturing/batch release.

## Start here
- [Eight-week roadmap](ROADMAP.md) — study plan and deliverables.
- [GitHub Issues](https://github.com/Sukainaaaaaa/pharmaqc-csv./issues) — weekly tasks and progress.
- [Existing GMP study notes](01-GMP-and-Quality-Fundamentals/) — original learning work.
- [Regulatory learning journal](docs/learning/regulatory-notes.md)
- [System scope](docs/validation/01-system-scope.md)
- [User requirements](docs/validation/02-urs.md)
- [Validation documentation](docs/validation/)
- [Evidence guide](docs/evidence/README.md)

## Planned workflow
```mermaid
flowchart TD
    A[Register batch] --> B[Register sample]
    B --> C[Record result against versioned specification]
    C --> D{Within specification?}
    D -->|Yes| E[Independent review]
    D -->|No| F[OOS investigation]
    E --> G[Reviewed record]
    F --> H[Preserved investigation record]
    G --> I[Controlled correction if required]
    I --> E
```

All relevant record changes are planned to generate audit events. No automated batch release.

## Planned technology
Python, FastAPI, SQLAlchemy, PostgreSQL, React, Docker Compose, Pytest and GitHub Actions. Setup instructions will be added when the application exists.

## Validation approach
Intended use → user requirements → risk assessment → design → implementation → verification → traceability → simulated validation summary. Consult the current adopted EU GMP Annex 11 and Annex 15, Chapter 1/4/6, ICH Q9(R1) and relevant industry guidance. The documentation templates are educational starting points, not proof of compliance.

## Working method
Complete weekly issues, make small descriptive commits, and link each requirement to risk controls and actual test evidence. Do not invent results, dates, signatures or approvals. Keep secrets and personal or real pharmaceutical data out of this public repository.
