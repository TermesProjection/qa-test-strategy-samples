# Risk-Based Testing Matrix

This matrix helps decide which areas should receive the most attention before release.

## Risk scale

- Impact: Low / Medium / High / Critical
- Likelihood: Low / Medium / High
- Test priority: Low / Medium / High

| Area | Risk | Impact | Likelihood | Test priority | Suggested coverage |
|---|---|---:|---:|---:|---|
| Login | Users cannot access the system | High | Medium | High | Valid login, invalid login, inactive account, empty fields |
| Client registration | Required data is missing or duplicated | High | High | High | Required fields, duplicate warning, save confirmation |
| Client search | Staff cannot find records | Medium | Medium | Medium | Search by name, ID and phone number |
| Appointment booking | Past or double-booked appointments are allowed | High | High | High | Past date, same staff/time, missing required fields |
| Attendance logging | Status is wrong or not saved | High | Medium | High | Attended, missed, cancelled, cancellation reason |
| Reports | Totals do not match records | Critical | Medium | High | UI totals, table rows, filters, CSV export |
| Role-based access | Restricted actions are visible or usable | Critical | Medium | High | Admin, staff and read-only permissions |
| CSV export | Exported data does not match UI filters | High | Medium | High | Date, staff and case type filters |
| Usability | Staff misunderstand workflow | Medium | Medium | Medium | Clear labels, error messages, workflow steps |
| Performance | Reports load slowly | Medium | Low | Low | Basic observation during report generation |

## Notes

High-risk areas should be included in every release regression cycle.

Low-risk areas can be tested with spot checks unless the related code changed.
