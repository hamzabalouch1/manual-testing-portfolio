# Bug Reports

**Project:** CareTrack SaaS
**Reporter:** Hamza Maqsood — Senior QA Engineer

---

## BUG-001 — Patient DOB accepts future dates without validation error

| Field | Detail |
|---|---|
| **ID** | BUG-001 |
| **Title** | Patient registration form accepts future date of birth |
| **Severity** | P2 — High |
| **Priority** | High |
| **Status** | Open |
| **Module** | Patient Management > Registration |
| **Environment** | Staging — v2.4.0, Chrome 124, Windows 11 |
| **Reported by** | Hamza Maqsood |
| **Date** | 2026-05-10 |

**Steps to Reproduce:**
1. Log in as Admin
2. Navigate to Patients > Add Patient
3. Fill all required fields
4. Set Date of Birth to any future date (e.g., 2030-01-01)
5. Click "Save"

**Expected Result:**
Validation error: "Date of Birth cannot be a future date." Form not submitted.

**Actual Result:**
Patient is saved successfully with a future DOB. No validation error shown.

**Impact:**
Data integrity risk — records with invalid DOB may affect age-based clinical logic and reporting.

---

## BUG-002 — Nurse role can access Admin-only patient export function

| Field | Detail |
|---|---|
| **ID** | BUG-002 |
| **Title** | Nurse role can download patient data export (RBAC bypass) |
| **Severity** | P1 — Critical |
| **Priority** | Critical |
| **Status** | Open |
| **Module** | Patient Management > Export |
| **Environment** | Staging — v2.4.0, Chrome 124 |
| **Reported by** | Hamza Maqsood |
| **Date** | 2026-05-10 |

**Steps to Reproduce:**
1. Log in as a user with Nurse role
2. Navigate to Patients list
3. Append `/export/csv` to the URL manually: `staging.caretrack.io/patients/export/csv`
4. Observe response

**Expected Result:**
403 Forbidden. Nurse role should not have access to patient export.

**Actual Result:**
Full patient CSV file is downloaded including names, DOB, contact details, and diagnoses.

**Impact:**
HIPAA violation risk — unauthorized bulk export of PHI (Protected Health Information) by non-admin roles.

**Recommendation:**
Implement server-side RBAC check on the export endpoint. UI hiding is insufficient.

---

## BUG-003 — Appointment confirmation email fires twice for same booking

| Field | Detail |
|---|---|
| **ID** | BUG-003 |
| **Title** | Duplicate confirmation email sent to patient on appointment creation |
| **Severity** | P3 — Medium |
| **Priority** | Medium |
| **Status** | Open |
| **Module** | Appointments > Scheduling > Email Notifications |
| **Environment** | Staging — v2.4.0 |
| **Reported by** | Hamza Maqsood |
| **Date** | 2026-05-11 |

**Steps to Reproduce:**
1. Log in as Receptionist
2. Navigate to Appointments > New Appointment
3. Select patient, doctor, and time slot
4. Click "Confirm Appointment"
5. Check the patient's email inbox

**Expected Result:**
One confirmation email sent to patient.

**Actual Result:**
Two identical confirmation emails received within 2 seconds of each other.

**Impact:**
Poor patient experience; potential confusion about appointment status. May indicate a duplicate event trigger in the notification service.

**Attachments:**
`inbox-screenshot-duplicate-email.png` (attached in Jira)
