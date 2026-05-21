# Manual Testing Portfolio

![Domain](https://img.shields.io/badge/Domain-Healthcare%20SaaS%20%7C%20E--commerce-blue?style=flat-square)
![Artifacts](https://img.shields.io/badge/Artifacts-Test%20Plans%20%7C%20Test%20Cases%20%7C%20Bug%20Reports-informational?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-TestRail%20%7C%20Jira%20%7C%20Postman-orange?style=flat-square)

A collection of professional QA artifacts demonstrating structured manual testing skills across **Healthcare SaaS** and **E-commerce** domains. All documents follow industry-standard templates aligned with TestRail and Jira workflows.

> These artifacts represent the type of work produced across 4+ years of QA practice including projects in healthcare tech (Randox, ALFA CARE, OGOW Health) and automotive e-commerce (Drive Shops).

---

## Contents

| Artifact | File | Description |
|---|---|---|
| Test Plan | [`test-plans/healthcare-saas-test-plan.md`](test-plans/healthcare-saas-test-plan.md) | Full test plan for a Healthcare SaaS Patient Management module — scope, strategy, entry/exit criteria, risk register |
| Test Cases | [`test-cases/patient-registration-test-cases.md`](test-cases/patient-registration-test-cases.md) | 15 structured test cases covering happy path, negative, boundary, RBAC, and HIPAA audit scenarios |
| Bug Reports | [`bug-reports/bug-report-examples.md`](bug-reports/bug-report-examples.md) | 3 detailed bug reports: a P1 HIPAA RBAC bypass, a P2 future DOB validation failure, and a P3 duplicate notification defect |

---

## Test Plan Highlights

- **Scope definition** — in-scope modules, explicitly excluded areas (billing, mobile, EHR integrations)
- **Test strategy** — functional, regression, boundary, security (RBAC), and exploratory testing
- **Entry and exit criteria** — clear go/no-go thresholds with defect density targets
- **Defect severity SLAs** — P1 same-day fix, P2 within-sprint, P3/P4 backlog
- **Risk register** — environment instability, incomplete requirements, time constraints with mitigations

---

## Test Case Highlights

15 cases across P1, P2, and P3 priority levels:

- Required field validations (First Name, Last Name, DOB, Phone, Email)
- **Boundary testing** — 100-character limit, future date rejection
- **RBAC enforcement** — Nurse role denied access to registration
- **HIPAA audit log** — verify CREATE action logged with user, resource, and timestamp
- **Duplicate detection** — warning when matching name + DOB already exists

---

## Bug Report Highlights

| ID | Title | Severity | Impact |
|---|---|---|---|
| BUG-001 | Patient DOB accepts future dates | P2 — High | Invalid records affect age-based clinical logic |
| BUG-002 | Nurse role can export all patient data via URL manipulation | P1 — Critical | HIPAA violation — bulk PHI accessible to non-admin roles |
| BUG-003 | Duplicate confirmation email sent on appointment creation | P3 — Medium | Poor patient experience; indicates duplicate event trigger |

---

## Skills Demonstrated

- Test planning and scope definition
- Risk-based test prioritisation
- Structured test case design (equivalence partitioning, boundary value analysis)
- RBAC and security-focused test scenarios
- HIPAA-compliance awareness in healthcare domain
- Professional defect reporting with reproduction steps, impact analysis, and recommendations
- Agile sprint-based testing workflow (Jira + TestRail)

---

## Author

**Hamza Maqsood** — Senior QA Engineer
[LinkedIn](https://www.linkedin.com/in/hamza-balouch/) | [GitHub](https://github.com/hamzabalouch1) | hamzabalouch1@gmail.com
