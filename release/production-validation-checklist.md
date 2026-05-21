# Production Validation Checklist

This checklist is intended for a short post-deployment smoke check.

## Login

- [ ] Login page loads
- [ ] Staff user can log in
- [ ] Invalid login still shows an error
- [ ] User can log out

## Client records

- [ ] Client search page loads
- [ ] Existing client can be opened
- [ ] Client details display correctly
- [ ] New client form opens

## Appointment flow

- [ ] Appointment page loads
- [ ] Existing appointment list is visible
- [ ] New appointment form opens
- [ ] Required field validation works

## Reports

- [ ] Reports page loads
- [ ] Report can be generated for a small date range
- [ ] Report total is visible
- [ ] CSV export starts successfully

## Permissions

- [ ] Read-only user can view records
- [ ] Read-only user cannot edit records
- [ ] Staff user can access operational workflows
- [ ] Administrator can access reports

## Final status

- [ ] Production validation passed
- [ ] Production validation passed with notes
- [ ] Production validation failed

## Notes

Document any unexpected behavior, slow pages or missing data.
