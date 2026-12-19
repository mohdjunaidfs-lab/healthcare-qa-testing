
# OpenEMR - Application Exploration Report

## 1. Test Environment

- Application: OpenEMR
- Version: 8.5.0
- Environment: Public Demo
- URL: https://demo.openemr.io/openemr
- Operating System: macOS
- Browser: Google Chrome
- Exploration Dates: 3 and 5 December 2026
- User Roles: Administrator and Receptionist

## 2. Objective

To understand the application functionality, identify
potential test scenarios and review proposed functional
requirements before formal test execution.

## 3. Application Modules Explored

### Calendar
- Day, Week and Month views are available.
- Provider selection is available.
- Appointment time slots are displayed.

### Patient Management
- Search or Add Patient form is accessible.
- Name, DOB and Birth Sex labels appear in red.
- Search and Create New Patient buttons are available.
- Mandatory field enforcement is yet to be tested.

### Contact Information
- Address, phone and email fields are available.
- State, Country and County dropdowns are available.
- Additional address functionality is visible.

### Patient Choices
- Provider and pharmacy selection are available.
- Communication preferences include SMS, email and voice.
- Patient portal preferences are available.
- Prevent API Access checkbox is visible.

## 4. Role-Based Access Observations

| Functionality | Administrator | Receptionist |
|---|---|---|
| Calendar | Visible | Visible |
| Patient Management | Visible | Visible |
| Search button | Visible | Visible |
| Create New Patient button | Visible | Visible |
| Admin menu | Visible | Not visible |
| Fees menu | Visible | Not visible |
| Modules menu | Visible | Not visible |
| Procedures menu | Visible | Not visible |
| Reports | Visible | Visible |

Menu visibility alone does not confirm backend
authorization enforcement.

## 5. Requirement Traceability

| Requirement ID | Module | Status |
|---|---|---|
| FR-001 | Authentication | Valid login observed |
| FR-002 | Patient Management | Interface explored |
| FR-003 | Appointment Management | Calendar explored |
| FR-004 | Role-Based Access | Preliminary comparison |
| FR-005 | Input Validation | Pending testing |

## 6. Environment Limitations

- Shared public demo environment.
- Application data and configuration may change.
- Database access has not been confirmed.
- No administrative settings were modified.

## 7. Security and Data Privacy

- No real patient information will be used.
- Session tokens and credentials will not be published.
- Existing patient records will not be modified.
- Only synthetic data will be used during test execution.

## 8. Conclusion

Initial application exploration has been completed.
Formal test planning, test case design and execution
are pending.

No defects have been confirmed during this phase.
