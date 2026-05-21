# Test Strategy — CareTrack Demo Web App

## 1. Purpose

This document describes a simple test strategy for CareTrack Demo, a fictional case management and appointment web application.

The goal is to verify that core business workflows work correctly before release and that important regression areas are covered.

## 2. Scope

The following areas are in scope:

- Login and session handling
- Client registration
- Client search
- Appointment booking
- Attendance logging
- Report generation
- CSV export
- Role-based access
- Data validation
- Basic usability checks

## 3. Out of scope

The following areas are not covered in this strategy:

- Full security penetration testing
- Full accessibility audit
- Load testing with production-size traffic
- Native mobile application testing
- Third-party system certification

## 4. Test levels

### Functional testing

Validate individual features against requirements and acceptance criteria.

### Integration testing

Check that connected workflows work together, for example client registration followed by appointment booking and report generation.

### Regression testing

Confirm that existing high-value flows still work after changes.

### UAT support

Support business users with realistic test scenarios and collect feedback before release.

### Production validation

Run a short smoke checklist after deployment.

## 5. Test approach

Testing should focus on business risk and data correctness.

Priority should be given to workflows that affect:

- client records
- appointments
- attendance status
- report totals
- exports
- access permissions

## 6. Entry criteria

Testing can start when:

- build is available in the test environment
- main requirements are documented
- test users and roles are created
- basic test data is available
- known blockers are documented

## 7. Exit criteria

Testing can be considered complete when:

- critical and high severity defects are resolved or accepted
- regression checklist is passed
- report totals are validated
- role-based access is checked
- UAT feedback is reviewed
- release readiness checklist is completed

## 8. Test data

Test data should include:

- active staff user
- administrator user
- read-only user
- active clients
- inactive clients
- appointments with different statuses
- records across multiple date ranges
- duplicate-like client examples

## 9. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Duplicate client records | Split history and incorrect reports | Add duplicate checks and data validation tests |
| Wrong report totals | Incorrect management or audit data | Compare UI totals, table rows and CSV exports |
| Weak role validation | Unauthorized data changes | Test each role with positive and negative scenarios |
| Poor validation messages | User confusion and support requests | Check required fields and error messages |
| Regression after workflow changes | Existing flows break silently | Maintain a small high-value regression suite |

## 10. Deliverables

- test cases
- regression checklist
- bug reports
- UAT checklist
- release readiness note
- QA sign-off summary
