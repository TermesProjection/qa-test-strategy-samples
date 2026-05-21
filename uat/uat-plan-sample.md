# UAT Plan Sample — CareTrack Demo

## 1. Objective

The purpose of UAT is to confirm that the main business workflows are understandable and usable for staff before release.

## 2. Participants

- Product owner
- Staff user representative
- Administrator representative
- QA support

## 3. UAT scope

The following workflows are included:

- log in as staff user
- register a new client
- search for a client
- book an appointment
- log attendance
- generate a monthly report
- export report as CSV
- verify read-only access behavior

## 4. Test data

UAT should use fictional data only.

Example client data:

| First name | Last name | Date of birth | Phone |
|---|---|---|---|
| Anna | Kovacs | 1985-04-12 | +36 30 111 2222 |
| Peter | Nagy | 1979-09-03 | +36 30 333 4444 |

## 5. UAT scenarios

### Scenario 1 — Register and find a client

1. Log in as staff user.
2. Register a new client.
3. Search for the same client by name.
4. Open the client details page.

Expected result: the client can be created, found and opened.

### Scenario 2 — Book and update an appointment

1. Open an existing client.
2. Create a new appointment.
3. Mark the appointment as attended.
4. Confirm the status appears in client history.

Expected result: appointment status is saved and visible.

### Scenario 3 — Generate a report

1. Open reports.
2. Select a date range.
3. Generate report.
4. Export CSV.

Expected result: report is generated and export matches the selected filters.

## 6. Feedback collection

Feedback should be collected in a structured format:

- what was tested
- whether the workflow was completed
- what was confusing
- what did not work
- whether the issue blocks release

## 7. UAT exit criteria

UAT is complete when:

- main workflows are completed
- blocking issues are reviewed
- product owner accepts or rejects release readiness
- agreed changes are documented
