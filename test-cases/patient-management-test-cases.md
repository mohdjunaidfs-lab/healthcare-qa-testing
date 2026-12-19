# OpenEMR — Patient Management Test Cases

- Project: Independent Healthcare QA Portfolio
- Author: Mohammed Juned
- Document version: 1.0
- Status: Draft — Not Executed
- Environment: Authorized OpenEMR public demo, Chrome on macOS, administrator role
- Application version: 8.5.0 as documented in the test plan; verify at execution
- Requirements: [Functional requirements](../requirements/functional-requirements.md)
- Scenarios: [Test scenarios](../test-scenarios/test-scenarios.md)
- Scope: [Patient Management test plan](../test-plan/test-plan.md)

## Execution conventions

- Confirm demo access, application version, required fields and configured validation rules before execution. These are proposed requirements, not vendor-approved specifications.
- Use synthetic records only. Never modify existing records belonging to other demo users. Do not publish credentials, tokens, or unrelated patient information.
- Baseline data (B): first name Aarav; last name Sharmaqa followed by a unique alphabetic run/case suffix (e.g. Sharmaqaab); DOB 1995-06-15; Birth Sex Male if offered; complete any additional required fields with synthetic values. Use a different suffix for each creation attempt except intentional duplicate testing. Record the actual input and generated patient ID in the execution log. No real contact information: use reserved example.com emails and fictional US 202-555-0100 through 0199 numbers if compatible with demo settings. Do not trigger external communications.
- Common precondition (P): authorized demo accessible; logged in as administrator; Search or Add Patient form accessible. Start with a clean form for each independent registration case.
- For registration cases, attempt Create New Patient and complete legitimate confirmation steps when appropriate. Check for a saved record by searching the unique synthetic name. Do not override a validation error simply to force a save. For invalid cases, stop before any override of a warning.
- Execution statuses: Not Executed, Pass, Fail, Blocked. If an expectation depends on a rule not yet confirmed, record the observation and mark Blocked (or revise the expectation with documented justification before scoring). An unexpected behavior alone is not a confirmed defect. Record evidence, actual behavior, date, environment and Jira key in the execution log. Never invent results.
- Where the public demo resets, recreate only your own synthetic prerequisites or mark the dependent case Blocked.

## Test cases

### TC_001 — Register patient with valid details

- Requirement ID: FR-002
- Scenario ID: TS_001
- Test type: Positive
- Priority: High
- Preconditions: P; unique patient not already present.
- Test data: B.

**Steps**

1. Open Search or Add Patient.
2. Enter all baseline fields and any additional required synthetic values.
3. Click Create New Patient; complete normal confirmation.
4. Search for the unique patient and open the record.

**Expected result:** A new patient record is created and retrievable; entered demographics match the saved record.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_002 — Registration without first name

- Requirement ID: FR-005
- Scenario ID: TS_002
- Test type: Negative
- Priority: High
- Preconditions: P; confirm first name is required.
- Test data: B, first name blank.

**Steps**

1. Enter baseline data except first name.
2. Attempt to create the patient.
3. Inspect validation and search for the unique attempted record.

**Expected result:** If first name is required, validation identifies the missing field and prevents creation.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_003 — Registration without last name

- Requirement ID: FR-005
- Scenario ID: TS_002
- Test type: Negative
- Priority: High
- Preconditions: P; confirm last name is required.
- Test data: B, last name blank; use a unique alphabetic first name for record identification.

**Steps**

1. Fill all other required fields.
2. Attempt to create the patient.
3. Inspect validation and check whether the attempted record exists.

**Expected result:** If last name is required, validation identifies the missing field and prevents creation.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_004 — Registration without date of birth

- Requirement ID: FR-005
- Scenario ID: TS_002
- Test type: Negative
- Priority: High
- Preconditions: P; confirm DOB is required.
- Test data: B, DOB blank.

**Steps**

1. Fill the form except DOB; clear any default if possible.
2. Attempt to create the patient.
3. Inspect validation and check for a saved record.

**Expected result:** If DOB is required, creation is prevented and validation is shown. If the field cannot be cleared, document the UI constraint rather than invent a missing-value submission.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_005 — Registration without Birth Sex

- Requirement ID: FR-005
- Scenario ID: TS_002
- Test type: Negative
- Priority: High
- Preconditions: P; confirm Birth Sex is required and whether an unset state is available.
- Test data: B, Birth Sex unset (not a legitimate Unknown value).

**Steps**

1. Fill other required fields.
2. Leave Birth Sex unset if the interface allows it.
3. Attempt creation and inspect validation and record persistence.

**Expected result:** If an unset value is permitted in the form but prohibited by the requirement, saving is prevented. If no unset state is available, record the UI constraint and mark the missing-value submission Blocked.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_006 — Name containing valid alphabetic characters

- Requirement ID: FR-005
- Scenario ID: TS_003
- Test type: Positive
- Priority: High
- Preconditions: P.
- Test data: B, first name Meera; unique alphabetic surname.

**Steps**

1. Enter the alphabetic name and other baseline values.
2. Create the patient using normal confirmation.
3. Open the saved record and compare the name.

**Expected result:** The valid alphabetic name is accepted and stored accurately.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_007 — Name containing numeric characters

- Requirement ID: FR-005
- Scenario ID: TS_003
- Test type: Negative
- Priority: High
- Preconditions: P; verify configured or documented name validation rule before scoring.
- Test data: B, first name Test123.

**Steps**

1. Enter the numeric-containing first name and remaining baseline data.
2. Observe any immediate validation.
3. Attempt creation if allowed and record whether the value is accepted or rejected.

**Expected result:** If digits are prohibited by a confirmed rule, input is rejected with useful validation and no invalid record is created. Otherwise document the observed behavior without asserting a defect.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_008 — Valid date of birth

- Requirement ID: FR-005
- Scenario ID: TS_004
- Test type: Positive
- Priority: High
- Preconditions: P.
- Test data: B, DOB 2000-02-29 (valid leap day), entered in the displayed format.

**Steps**

1. Enter the DOB using the available input method.
2. Complete remaining fields and create the patient.
3. Open the record and compare the stored DOB.

**Expected result:** The valid leap-day date is accepted and saved without changing the calendar date.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_009 — Future date of birth

- Requirement ID: FR-005
- Scenario ID: TS_004
- Test type: Negative
- Priority: High
- Preconditions: P; confirm the rule for patient DOB.
- Test data: B, DOB one calendar day after the execution date.

**Steps**

1. Record the execution date and compute tomorrow’s date.
2. Enter the future DOB and other baseline data.
3. Attempt creation if allowed; observe validation and persistence.

**Expected result:** Under a confirmed no-future-DOB rule, the future date cannot be saved as a valid DOB. Record whether the UI blocks input, displays validation, or permits saving.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_010 — Invalid calendar date

- Requirement ID: FR-005
- Scenario ID: TS_004
- Test type: Negative
- Priority: High
- Preconditions: P.
- Test data: B, DOB 2025-02-29 (invalid leap day), entered in the displayed format.

**Steps**

1. Try entering the invalid date using the normal UI.
2. Observe whether the date picker or input prevents it, rejects it, or normalizes it.
3. If still allowed, attempt creation and inspect the saved date.

**Expected result:** An impossible calendar date cannot be persisted as entered. Any automatic normalization must be recorded and assessed against confirmed behavior; silent alteration is an observation to investigate.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_011 — Birth Sex dropdown selection

- Requirement ID: FR-005
- Scenario ID: TS_005
- Test type: Functional
- Priority: Medium
- Preconditions: P; record configured dropdown options.
- Test data: B, choose an offered Birth Sex value different from the initial selection, if available.

**Steps**

1. Open the Birth Sex dropdown and record the displayed options.
2. Select an available value and verify it appears in the form.
3. Complete creation and reopen the record.

**Expected result:** The dropdown offers configured options, accepts the selected value, and persists that value accurately.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_012 — Valid phone number

- Requirement ID: FR-005
- Scenario ID: TS_006
- Test type: Positive
- Priority: High
- Preconditions: P; identify phone field and accepted format.
- Test data: B, fictional phone 202-555-0101 or equivalent supported formatting.

**Steps**

1. Enter the fictional number in the selected phone field.
2. Complete registration.
3. Reopen the record and compare the stored phone value.

**Expected result:** The supported number is accepted and retained, allowing documented formatting normalization.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_013 — Invalid phone number

- Requirement ID: FR-005
- Scenario ID: TS_006
- Test type: Negative
- Priority: High
- Preconditions: P; confirm format/validation rule for the selected phone field.
- Test data: B, phone abc123.

**Steps**

1. Enter the invalid phone value in the same field as TC_012.
2. Observe any immediate validation or input restriction.
3. Attempt creation if allowed and inspect whether the value is stored.

**Expected result:** If letters or the supplied format are prohibited by a confirmed rule, the invalid value is rejected or cannot be entered. Otherwise record the behavior as an observation.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_014 — Valid email address

- Requirement ID: FR-005
- Scenario ID: TS_006
- Test type: Positive
- Priority: High
- Preconditions: P; identify email field.
- Test data: B, qa.patient14@example.com; no communication triggered.

**Steps**

1. Enter the synthetic email and baseline demographics.
2. Create the patient without enabling or triggering communications.
3. Reopen the record and check the email.

**Expected result:** The valid email is accepted and retained accurately.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_015 — Invalid email address

- Requirement ID: FR-005
- Scenario ID: TS_006
- Test type: Negative
- Priority: High
- Preconditions: P; verify the configured email validation rule.
- Test data: B, qa.patient15.example.com (missing @).

**Steps**

1. Enter the invalid email and baseline values.
2. Observe any immediate validation.
3. Attempt creation if allowed and inspect whether the value persists.

**Expected result:** If syntactically valid email is required, the invalid email is rejected with appropriate feedback; otherwise record the behavior and confirm the rule before filing a defect.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_016 — Search for existing synthetic patient

- Requirement ID: FR-002
- Scenario ID: TS_007
- Test type: Positive
- Priority: High
- Preconditions: P; TC_001 passed and its synthetic record is available, or recreate it.
- Test data: Exact first name, unique surname and patient ID recorded in TC_001.

**Steps**

1. Open patient search.
2. Enter the exact unique name using available search criteria.
3. Run the search and open the matching result.
4. Compare patient ID and demographics to TC_001.

**Expected result:** The intended synthetic patient is returned and its identity matches the recorded ID; no unrelated record is selected.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_017 — Search for nonexistent patient

- Requirement ID: FR-002
- Scenario ID: TS_007
- Test type: Negative
- Priority: High
- Preconditions: P; use a unique alphabetic name not created during this run.
- Test data: First name Qatest; unique unused alphabetic surname.

**Steps**

1. Open patient search.
2. Enter the unique nonexistent name using the same supported search criteria.
3. Run the search and inspect the results.

**Expected result:** No matching patient is returned, and the application remains usable with an empty result or suitable message.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_018 — Duplicate patient handling

- Requirement ID: FR-002
- Scenario ID: TS_008
- Test type: Functional
- Priority: High
- Preconditions: P; TC_001 synthetic record available; confirm configured duplicate handling policy.
- Test data: Exact demographics of TC_001, including name, DOB and Birth Sex.

**Steps**

1. Locate the original record and note its patient ID.
2. Open a fresh registration form and enter identical demographics.
3. Attempt Create New Patient; observe any duplicate prompt, warning or match.
4. Stop before overriding any warning; record whether a duplicate was actually created.

**Expected result:** Behavior matches the confirmed duplicate policy (e.g. warning, matching record suggestion, or prevention). Do not assume all duplicates must be blocked.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_019 — Verify saved patient details

- Requirement ID: FR-002
- Scenario ID: TS_009
- Test type: Functional
- Priority: High
- Preconditions: P; a synthetic record created by TC_001 is available.
- Test data: Recorded patient ID and actual submitted data from TC_001.

**Steps**

1. Search for the synthetic patient.
2. Open the matching record and verify its ID.
3. Compare name, DOB, Birth Sex and any other populated demographics with the submitted values.
4. Navigate away, reopen the record and repeat the comparison.

**Expected result:** All submitted fields persist accurately across reopening, allowing documented display-format normalization.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

### TC_020 — Registration without optional fields

- Requirement ID: FR-005
- Scenario ID: TS_010
- Test type: Positive
- Priority: Medium
- Preconditions: P; identify mandatory and optional fields in the current demo.
- Test data: B with confirmed optional fields (e.g. contact details if optional) left blank.

**Steps**

1. Enter only the confirmed mandatory fields.
2. Leave optional fields blank and attempt creation.
3. Complete ordinary confirmation and reopen the record.

**Expected result:** Registration succeeds with mandatory fields populated; omitted optional fields do not prevent saving.

**Actual result:** Pending execution

**Status:** Not Executed

**Defect ID:** N/A — no confirmed defect

---

## Coverage summary

| Requirement | Scenario | Test cases |
|---|---|---|
| FR-002 | TS_001 | TC_001 |
| FR-005 | TS_002 | TC_002, TC_003, TC_004, TC_005 |
| FR-005 | TS_003 | TC_006, TC_007 |
| FR-005 | TS_004 | TC_008, TC_009, TC_010 |
| FR-005 | TS_005 | TC_011 |
| FR-005 | TS_006 | TC_012, TC_013, TC_014, TC_015 |
| FR-002 | TS_007 | TC_016, TC_017 |
| FR-002 | TS_008 | TC_018 |
| FR-002 | TS_009 | TC_019 |
| FR-005 | TS_010 | TC_020 |

20 planned; 0 executed. FR-001, FR-003, FR-004 and patient updates under FR-002 are not covered by this suite.
