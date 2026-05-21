# Regression Selection Guide

Regression testing should focus on areas likely to break or areas where failure would have a high business impact.

## Always include

These checks should be included in every release:

- login with valid staff user
- login with invalid credentials
- create new client with valid data
- required field validation on client registration
- search for existing client
- book appointment for existing client
- block appointment in the past
- log attendance status
- generate appointment report
- export report as CSV
- check read-only user cannot edit records

## Include when client module changes

- duplicate client warning
- client search by partial name
- client search by phone number
- edit client details
- inactive client handling
- client history visibility

## Include when appointment module changes

- appointment time validation
- double-booking prevention
- appointment cancellation
- missed appointment status
- assigned staff filter
- appointment history in client record

## Include when reports change

- date range filtering
- staff filtering
- case type filtering
- report totals
- CSV export
- empty report state
- boundary dates

## Include when permissions change

- administrator access
- staff access
- read-only access
- direct URL access to restricted pages
- hidden actions in UI
- server-side rejection of restricted actions

## Regression notes

A small regression suite is more useful when it is stable and repeatable.

The goal is not to test everything every time, but to test the workflows most likely to catch important breakages.
