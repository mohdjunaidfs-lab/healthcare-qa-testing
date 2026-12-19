# OpenEMR — Patient Management Test Data

- Suite: [Patient management test cases](../test-cases/patient-management-test-cases.md)
- Version: 1.0
- Classification: Synthetic test data only
- Status: Prepared; not executed

## Baseline (B)

| Field | Value |
|---|---|
| First name | Aarav |
| Last name | Sharmaqa + unique alphabetic suffix per creation attempt |
| Date of birth | 1995-06-15 (use the UI's date format) |
| Birth Sex | Male, if offered |
| Other mandatory fields | Synthetic values appropriate to the configured field; record actual inputs |
| Optional fields | Blank unless required by the case |

Example surname: Sharmaqadecta. Search before using it; choose a different alphabetic suffix if already present. Never change another demo user's records. For each creation attempt use a distinct name except TC_018, which intentionally reuses TC_001 data. Do not enable or trigger external communications.

## Case-specific data

| Case | Data (changes from B unless noted) |
|---|---|
| TC_001 | Baseline with unused unique surname; record generated patient ID |
| TC_002 | First name blank; unique surname |
| TC_003 | Last name blank; unique alphabetic first name, e.g. Aaravqadectc |
| TC_004 | DOB blank, if UI permits |
| TC_005 | Birth Sex unset, if UI permits; not the legitimate Unknown option |
| TC_006 | First name Meera; unique surname |
| TC_007 | First name Test123 |
| TC_008 | DOB 2000-02-29 (valid leap day) |
| TC_009 | DOB one calendar day after execution date; compute at execution |
| TC_010 | DOB 2025-02-29 (invalid leap day) |
| TC_011 | A configured Birth Sex option different from the initial selection, if available |
| TC_012 | Fictional phone 202-555-0101 or supported equivalent formatting |
| TC_013 | Phone abc123; same field as TC_012 |
| TC_014 | Email qa.patient14@example.com |
| TC_015 | Email qa.patient15.example.com (missing @) |
| TC_016 | Exact synthetic name and patient ID recorded in TC_001 |
| TC_017 | First name Qatest; unused alphabetic surname |
| TC_018 | Exact TC_001 demographics; stop before overriding any duplicate warning |
| TC_019 | TC_001 patient ID and all actual submitted demographic values |
| TC_020 | Only confirmed mandatory fields; leave optional fields blank |

## Execution notes

- Confirm the current demo version and configured validation rules before scoring.
- Use the exact input format displayed by the application. Do not force values through browser tools or bypass validation.
- If a rule is unconfirmed, record the observation and mark the case Blocked (or revise the expected result with documented justification before scoring).
- Record the actual submitted values and synthetic patient ID in the execution record, not in this reusable data specification.
- Do not include real patient data, credentials, tokens, or unrelated demo records in evidence or public repositories.
