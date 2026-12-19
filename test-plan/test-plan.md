# Test Plan - OpenEMR Patient Management

## 1. Project Overview

- Application: OpenEMR
- Version: 8.5.0
- Module: Patient Management
- Testing Type: Manual Functional Testing
- Environment: Public Demo Environment
- Prepared By: Mohammed Juned
- Document Version: 1.0
- Status: Draft

## 2. Test Objective

The objective of this test plan is to validate the
functionality, usability and reliability of the
Patient Management module in OpenEMR.

Testing will focus on patient registration, field
validation, contact information, patient search
and duplicate patient handling.
## 3. Test Scope

### 3.1 In Scope

- Patient registration
- Mandatory field validation
- Patient demographic information
- Contact information validation
- Patient search functionality
- Duplicate patient handling
- Patient record verification

### 3.2 Out of Scope

- Insurance processing
- Medical billing
- Employer information
- Clinical prescriptions
- Performance testing
- Security testing
- Automation testing
## 4. Testing Strategy

The Patient Management module will be tested
manually using the following testing techniques:

- Functional Testing
- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Exploratory Testing
- Regression Testing
## 5. Test Environment

- Application: OpenEMR
- Application Version: 8.5.0
- Environment: Public Demo
- Operating System: macOS
- Browser: Google Chrome
- User Role: Administrator
- Testing Method: Manual Testing

### Tools

- Google Chrome - Test Execution
- VS Code - Test Documentation
- Git - Version Control
- GitHub - Portfolio Repository (planned)
- Chrome DevTools - Application Inspection

### Test Data

Only synthetic patient data will be used.
No real patient or confidential medical
information will be entered into the application.
## 6. Entry and Exit Criteria

### 6.1 Entry Criteria

- Application is accessible.
- Test environment is available.
- Test requirements are documented.
- Test cases are prepared.
- Required user access is available.
- Synthetic test data is prepared.

### 6.2 Exit Criteria

- All planned test cases have been executed.
- All identified defects have been documented.
- Critical and high-severity defects have been
  resolved or formally accepted.
- Resolved defects have been retested.
- Test execution results have been documented.
- Test summary report has been prepared.
## 7. Test Deliverables

The following documents and reports will be
prepared during the testing process:

- Functional Requirements Document
- Test Plan
- Test Scenarios
- Test Cases
- Test Data
- Defect Reports
- Test Execution Results
- Test Summary Report
- Requirements Traceability Matrix (RTM)
## 8. Defect Management

All defects identified during testing will be
documented and tracked.

Each defect report will include:

- Defect ID
- Defect Title
- Module
- Environment
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status
- Supporting Evidence

Defects will be classified based on their
severity and priority.

Resolved defects will be retested when
fixes are available.
## 9. Risks and Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Test environment unavailable | High | Verify availability before testing |
| Public demo data reset | High | Maintain synthetic test data locally |
| Incomplete requirements | Medium | Document assumptions and limitations |
| Shared test environment | Medium | Use unique synthetic patient records |
| Limited user permissions | Medium | Verify access before execution |
| Browser connectivity issues | Medium | Check connectivity and retry |
| Unavailable defect fixes | Medium | Document unresolved defects |
## 10. Test Schedule

| Activity | Estimated Duration |
|---|---|
| Requirement Analysis | 1 day |
| Application Familiarisation | 1 day |
| Test Planning | 1 day |
| Test Scenario Development | 1 day |
| Test Case Development | 2 days |
| Test Data Preparation | 1 day |
| Test Execution | 2 days |
| Defect Reporting | During execution |
| Test Summary Report | 1 day |

The schedule may be adjusted based on application
availability, testing progress and identified defects.
