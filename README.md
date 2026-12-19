# OpenEMR Patient Registration QA

A healthcare QA portfolio project focused on one question: when a patient registration is accepted, can the right record be found again, and when a required field is missing, does the database stay unchanged?

## Test scope

Patient registration, required-field validation, date handling, contact fields, patient search, and duplicate prompts. The test plan maps **20 manual cases to 10 scenarios**. All records are fictional. Testing used an isolated OpenEMR 8.6.0-dev environment on macOS with Docker and MariaDB 11.8. SQL checks were read-only.

## Results at a glance

| Local run · December 19, 2026 | Count |
|---|---:|
| Passed | 15 |
| Inconclusive | 5 |
| Confirmed failures | 0 |
| Unrun | 0 |

- **Valid registration:** The patient was searchable and reopened with the expected demographics. The exact-name SQL count went from zero to one.
- **Missing required fields:** The browser flagged a missing first name, last name, birth date, and birth sex in separate attempts. SQL found zero matching rows for all four.
- **Date boundary:** A valid leap day was saved unchanged, and a future birth date was rejected. The impossible date 2025-02-29 changed to 2025-03-01 before confirmation. That attempt was canceled and recorded as an observation, not a defect or a passed test.
- **Duplicate handling:** The prompt showed the matching record and still offered confirmation. The attempt was canceled; no claim is made that duplicates are prevented.

## Evidence

Start with the local execution report for the results by case, exact SQL, and what remains unverified. The earlier public-demo UI checks are separate and are not included in the local totals.

- [Test plan](test-plan/test-plan.md)
- [Test scenarios](test-scenarios/test-scenarios.md)
- [Test cases](test-cases/patient-management-test-cases.md)
- [Local execution report](test-results/OpenEMR-Execution-Evidence.md)

This is an independent portfolio exercise, not a production, security, or compliance assessment.
