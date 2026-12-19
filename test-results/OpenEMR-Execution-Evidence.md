# OpenEMR QA — local execution evidence

Read the final checkpoint first. Earlier checkpoints are included to show how the results were verified. All identifiers are synthetic. The local lab and shared demo results are separate.

# OpenEMR patient management — local QA execution

December 19, 2026 · OpenEMR 8.6.0-dev, MariaDB 11.8, separate Docker QA lab on macOS. All data fictional. Functional checks and read-only SQL evidence. Nothing published.

**20 cases assessed: 15 passed, 5 inconclusive, 0 confirmed failures, 0 unrun.** Inconclusive means the expected behavior or persistence could not be fully verified; it does not mean pass.

- TC_001–005, 006, 008, 011, 016, 017, 019 and 020 passed as detailed in registration-review-2026-12-19.md and registration-review-batch-02-2026-12-19.md.
- TC_009 passed: DOB 2026-12-20 (one day after the local execution date) triggered the date-field validation marker, did not reach confirmation, and had zero matching SQL rows.
- TC_012 passed on the isolated retry: the home phone saved exactly as entered, 202-555-0101, on PID 6.
- TC_014 passed on the isolated retry: the example.com address saved exactly as entered on PID 7. No email was sent.
- TC_007, 013, and 015: digit-containing first name, invalid phone text, and email missing @ reached creation confirmation without the tested field showing an error. Canceled instead of approving creation. SQL counts were zero after cancellation, not evidence that the application rejected these inputs. Rules or final save behavior remain unconfirmed.
- TC_010: 2025-02-29 became 2025-03-01 and reached confirmation. Canceled before saving. SQL returned zero matches after cancellation. Silent normalization is an observation to review against a confirmed requirement.
- TC_018: the duplicate dialog listed the existing PID 1 and offered confirmation. Canceled. SQL still found exactly one original record. The local duplicate policy and final save behavior were not independently confirmed.

## Read-only SQL
```sql
SELECT 'TC_012: phone stored' AS check_name, COUNT(*) AS matches
FROM patient_data WHERE lname='Qaphonezeta' AND phone_home='202-555-0101'
UNION ALL SELECT 'TC_014: email stored', COUNT(*)
FROM patient_data WHERE lname='Qaemailzeta' AND email='qa.patient14@example.com'
UNION ALL SELECT 'TC_007: digits after cancel', COUNT(*) FROM patient_data WHERE lname='Qadigitzeta'
UNION ALL SELECT 'TC_009: future DOB', COUNT(*) FROM patient_data WHERE lname='Qafuturezeta'
UNION ALL SELECT 'TC_010: impossible DOB after cancel', COUNT(*) FROM patient_data WHERE lname='Qaimpossiblezeta'
UNION ALL SELECT 'TC_013: invalid phone after cancel', COUNT(*) FROM patient_data WHERE lname='Qaphonebadzeta'
UNION ALL SELECT 'TC_015: invalid email after cancel', COUNT(*) FROM patient_data WHERE lname='Qaemailbadzeta'
UNION ALL SELECT 'TC_018: original duplicate control', COUNT(*) FROM patient_data WHERE lname='Sharmaqalabalpha';
```

```text
check_name	matches
TC_012: phone stored	1
TC_014: email stored	1
TC_007: digits after cancel	0
TC_009: future DOB	0
TC_010: impossible DOB after cancel	0
TC_013: invalid phone after cancel	0
TC_015: invalid email after cancel	0
TC_018: original duplicate control	1
pid	lname	phone_home	email
6	Qaphonezeta	202-555-0101	
7	Qaemailzeta		qa.patient14@example.com
```

---

# OpenEMR QA — second local execution checkpoint

December 19, 2026 · OpenEMR 8.6.0-dev, isolated Mac lab, MariaDB 11.8. All records synthetic. No messages sent.

12 passed, 0 confirmed failures, 3 inconclusive, 5 unrun. TC_001–005 are documented in registration-review-2026-12-19.md.

| Case | Result | Evidence |
|---|---|---|
| TC_006 | Pass | Alphabetic name Meera Qaalphabetdelta saved as PID 2; SQL matched. |
| TC_008 | Pass | Dashboard and SQL retained 2000-02-29 on PID 3. |
| TC_011 | Pass | Dropdown offered Unassigned, Female, Male, Unknown; Unknown saved on PID 4 and SQL recorded UNK. |
| TC_012, TC_014 | Inconclusive | Contact fixture with a fictional home phone and example.com email did not appear in Finder or SQL. Phone-only retry stopped before a verified submission. Field-level cause not isolated; no defect filed. |
| TC_016 | Pass | Exact synthetic surname returned Aarav Sharmaqalabalpha, matching PID 1; opened the matching record. |
| TC_017 | Pass | Finder returned “No matching records found” for Qaneverexistdelta, then returned the positive control again. SQL also returned no row for the unused surname. |
| TC_018 | Inconclusive | The exact duplicate prompted a match showing PID 1 and a separate confirmation button. Canceled without overriding; SQL retained one matching original row. Policy not independently confirmed; no prevention claim. |
| TC_019 | Pass | Reopened PID 1 and compared submitted demographics to dashboard and SQL. |
| TC_020 | Pass | PID 5 saved without contact fields; SQL phone and email blank. |
| TC_007, TC_009, TC_010, TC_013, TC_015 | Unrun | No result scored. |

Read-only SQL against the isolated QA database:

```sql
SELECT pid, fname, lname, DOB, sex, phone_home, email
FROM patient_data
WHERE lname IN ('Sharmaqalabalpha','Qaalphabetdelta','Qaleapdelta','Qasexchoiceomega',
                'Qacontactdelta','Qaoptionalomega','Qaneverexistdelta','Qaphoneomega')
ORDER BY pid;
```

Returned PID 1–5 only for the selected identifiers as documented above. No writes were made by SQL.

---

# OpenEMR local execution — December 19, 2026

OpenEMR 8.6.0-dev / MariaDB 11.8, isolated Docker lab on macOS, administrator browser session. Synthetic identifiers only; results are from this run and not the shared demo.

**5 passed, 0 failed, 0 blocked, 15 unrun.** This is a registration checkpoint, not full suite sign-off.

| Case | Expected / actual | Database evidence |
|---|---|---|
| TC_001 | Valid registration saved and reopened from surname search. PID 1, Aarav Sharmaqalabalpha, 1995-06-15, Male matched. | 0 before; 1 after. Stored demographics matched. |
| TC_002 | Missing first name field marked with the error border; no create confirmation. | 0 for surname Qanofirstdelta. |
| TC_003 | Missing last name field marked with the error border; no create confirmation. | 0 for first name Qanolastdelta. |
| TC_004 | Blank date of birth marked with the error border; no create confirmation. | 0 for surname Qanodobdelta. |
| TC_005 | Empty Birth Sex (Unassigned, distinct from Unknown) marked with the error border; no create confirmation. | 0 for surname Qanosexdelta. |

The second through fifth checks used unique synthetic identifiers and did not override validation. For TC_003–005 the entered values and the changed validation marker were checked before and after submission; input fields were explicitly reset between these attempts. TC_006–TC_020 were not run in this batch. No defects confirmed.

## Independent database check

The query ran inside a read-only transaction and returned counts 1, 0, 0, 0, 0 in the order shown.

```sql
SELECT 'TC_001: positive control' AS test_case, COUNT(*) AS matches
FROM patient_data WHERE lname = 'Sharmaqalabalpha'
UNION ALL
SELECT 'TC_002: no first name', COUNT(*)
FROM patient_data WHERE lname = 'Qanofirstdelta'
UNION ALL
SELECT 'TC_003: no last name', COUNT(*)
FROM patient_data WHERE fname = 'Qanolastdelta'
UNION ALL
SELECT 'TC_004: no date of birth', COUNT(*)
FROM patient_data WHERE lname = 'Qanodobdelta'
UNION ALL
SELECT 'TC_005: no birth sex', COUNT(*)
FROM patient_data WHERE lname = 'Qanosexdelta';
```

---

# OpenEMR patient registration

## Local execution report · December 19, 2026

OpenEMR 8.6.0-dev, isolated Docker lab on macOS, MariaDB 11.8. The portfolio maps 20 manual cases to 10 scenarios. At the close of this first local case: **1 passed, 0 failed, 0 blocked, 19 unrun**.

### TC_001 — Register a patient with valid details

**Pass.** Requirement FR-002, scenario TS_001. Expected one retrievable patient with the submitted demographics. The assisted functional run used a synthetic patient.

| Check | Observed result |
|---|---|
| Before registration | Read-only SQL returned 0 records with surname Sharmaqalabalpha. The UI duplicate check displayed “No matches”. |
| Create | Confirming Create New Patient opened the dashboard for Aarav Sharmaqalabalpha, PID 1, DOB 1995-06-15, Birth Sex Male. |
| Retrieve independently | Global surname search returned the patient. Reopening the record displayed the same PID and demographics. |
| Verify stored data | Read-only SQL returned 1 surname match. The row for PID 1 matched all submitted fields. |

The following queries ran inside a read-only transaction against the new lab after registration.

```sql
SELECT COUNT(*) AS surname_matches
FROM patient_data
WHERE lname = 'Sharmaqalabalpha';

SELECT pid, fname, lname, DOB, sex
FROM patient_data
WHERE pid = 1 AND lname = 'Sharmaqalabalpha';
```

| pid | fname | lname | DOB | sex |
|---|---|---|---|---|
| 1 | Aarav | Sharmaqalabalpha | 1995-06-15 | Male |

TC_002 through TC_020 were unrun at this checkpoint. The four local mandatory-field rejection cases still require individual attempts and record checks. No defect was observed in TC_001.

### Earlier evidence

On December 9, the shared-demo report recorded five UI passes: valid registration (TC_001), missing first name (TC_002), missing last name (TC_003), missing date of birth (TC_004), and unassigned birth sex (TC_005). That batch had 0 UI failures, 15 unrun cases, and 0 full-case sign-offs. The earlier restart observation concerned another local lab. This December 19 run verified retrieval and database storage in the new lab.
