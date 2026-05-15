# Test Plan — Healthcare SaaS Patient Management Module

**Project:** CareTrack SaaS (Patient Management System)
**Version:** 2.4.0
**Prepared by:** Hamza Maqsood — Senior QA Engineer
**Date:** May 2026

---

## 1. Scope

### In Scope
- Patient registration and profile management
- Appointment scheduling and calendar sync
- Clinical notes creation and editing
- Role-based access control (Admin, Doctor, Nurse, Receptionist)
- Email and SMS notification triggers
- HIPAA-compliant audit log entries

### Out of Scope
- Billing and insurance modules (separate release)
- Mobile application (covered under separate test plan)
- Third-party EHR integrations

---

## 2. Test Objectives

- Verify all patient management workflows function correctly per requirements
- Validate role-based permissions prevent unauthorized data access
- Confirm HIPAA compliance for audit logging and data masking
- Ensure notification triggers fire accurately on scheduled events
- Identify defects before UAT handoff

---

## 3. Test Strategy

| Type | Approach |
|---|---|
| Functional | Manual test execution against acceptance criteria |
| Regression | Re-run impacted test cases after each bug fix |
| Boundary | Validate date fields, character limits, required fields |
| Security | Verify RBAC — cross-role access attempts |
| Exploratory | Session-based testing on high-risk modules |

---

## 4. Entry Criteria

- Build deployed to staging environment
- All P1/P2 bugs from previous sprint resolved
- Smoke test suite passes (10 critical path tests)
- Test data prepared in staging database

---

## 5. Exit Criteria

- 100% of planned test cases executed
- Zero open P1 (Critical) defects
- Zero open P2 (High) defects blocking core workflows
- Defect density below 2 bugs per 100 test cases
- Sign-off from Product Owner

---

## 6. Test Environment

| Item | Details |
|---|---|
| Environment | Staging (staging.caretrack.io) |
| Browser | Chrome 124, Firefox 125, Edge 124 |
| OS | Windows 11, macOS Sonoma |
| Database | PostgreSQL 15 (staging snapshot) |
| Test Data | Synthetic — no real patient data used |

---

## 7. Defect Severity Levels

| Severity | Definition | SLA |
|---|---|---|
| P1 – Critical | System crash, data loss, HIPAA breach | Fix same day |
| P2 – High | Core workflow blocked | Fix within 1 sprint |
| P3 – Medium | Non-critical feature broken, workaround exists | Fix in next sprint |
| P4 – Low | Cosmetic issue, minor UX | Backlog |

---

## 8. Test Deliverables

- Completed test case execution results (TestRail)
- Defect report (Jira)
- Test summary report
- Go/No-Go recommendation

---

## 9. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Staging environment instability | Daily smoke test; escalate to DevOps immediately |
| Incomplete requirements | Raise clarification tickets in Jira before test case creation |
| Time constraint | Prioritize P1/P2 scenarios; defer P4 to post-release |
