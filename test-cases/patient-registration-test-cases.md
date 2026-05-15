# Test Cases — Patient Registration

**Module:** Patient Management > Registration
**Prepared by:** Hamza Maqsood
**Total Cases:** 15

---

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-PR-001 | Successful patient registration with all required fields | User logged in as Admin or Receptionist | 1. Click "Add Patient" 2. Fill First Name, Last Name, DOB, Gender, Contact 3. Click "Save" | Patient created; confirmation message shown; patient appears in list | P1 |
| TC-PR-002 | Registration fails when First Name is empty | Logged in as Admin | 1. Click "Add Patient" 2. Leave First Name blank 3. Fill all other fields 4. Click "Save" | Inline validation error: "First Name is required"; form not submitted | P1 |
| TC-PR-003 | Registration fails when Last Name is empty | Logged in as Admin | 1. Click "Add Patient" 2. Leave Last Name blank 3. Click "Save" | Inline validation error: "Last Name is required" | P1 |
| TC-PR-004 | Registration fails when DOB is in the future | Logged in as Admin | 1. Click "Add Patient" 2. Enter DOB as tomorrow's date 3. Click "Save" | Error: "Date of Birth cannot be a future date" | P2 |
| TC-PR-005 | Phone number accepts valid format (+92 XXX XXXXXXX) | Logged in as Admin | 1. Add Patient 2. Enter phone: +923001234567 3. Save | Patient saved; phone stored correctly | P2 |
| TC-PR-006 | Phone number rejects invalid format | Logged in as Admin | 1. Add Patient 2. Enter phone: "abc123" 3. Save | Error: "Invalid phone number format" | P2 |
| TC-PR-007 | Email field accepts valid email | Logged in as Admin | 1. Add Patient 2. Enter email: test@example.com 3. Save | Patient saved; email stored | P2 |
| TC-PR-008 | Email field rejects invalid format | Logged in as Admin | 1. Add Patient 2. Enter email: "notanemail" 3. Save | Error: "Invalid email address" | P2 |
| TC-PR-009 | Duplicate patient detection by name and DOB | Patient "John Doe, 1990-01-01" exists | 1. Add Patient 2. Enter same name and DOB 3. Save | Warning: "A patient with this name and date of birth already exists. Continue?" | P1 |
| TC-PR-010 | Nurse role cannot register patients | Logged in as Nurse | 1. Navigate to Patient Registration | "Add Patient" button is not visible or returns 403 | P1 |
| TC-PR-011 | First Name accepts up to 100 characters | Logged in as Admin | 1. Enter 100-character string in First Name 2. Save | Patient saved successfully | P3 |
| TC-PR-012 | First Name rejects more than 100 characters | Logged in as Admin | 1. Enter 101-character string in First Name | Input truncated at 100 characters OR validation error shown | P3 |
| TC-PR-013 | HIPAA audit log records patient creation | Logged in as Admin | 1. Register a new patient 2. Go to Audit Logs | Log entry shows: action="CREATE", resource="Patient", user=admin, timestamp | P1 |
| TC-PR-014 | Cancel button discards unsaved data | Logged in as Admin | 1. Start filling registration form 2. Click "Cancel" | Confirmation dialog shown; on confirm, form cleared; no patient created | P3 |
| TC-PR-015 | Patient ID is auto-generated and unique | Logged in as Admin | 1. Register Patient A 2. Register Patient B 3. Compare Patient IDs | Both patients have unique, non-null IDs | P1 |
