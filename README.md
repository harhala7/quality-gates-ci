# quality-gates-ci

## Purpose
This project demonstrates how a QA Engineer makes GO / NO-GO release decisions
based on CI test results, with a focus on core business flows and access control (RBAC).
Automation is treated as a source of data, not the goal.

## Quality Gates (Release Policy)

### NO-GO (Release Blocked)
Release is blocked if any of the following occur:
- Any core / critical test fails
- Any authentication or authorization test fails (authN / authZ), including RBAC checks

Reason:
Failure in these areas means the system cannot be trusted for release,
either from a business or access control perspective.

### GO with Risk
Release may proceed only if:
- A non-core test fails
- The issue is known, documented, and explicitly accepted as a risk

### GO
Release is approved if:
- All core and RBAC-related tests pass
- No new regressions are detected

## Example Release Decisions

### NO-GO Example (RBAC)

Release decision: NO-GO

Reason:

Failed RBAC check: user without required role accessed admin-only functionality

Risk:
Unauthorized access cannot be ruled out.


### GO Example
Release decision: GO

Reason:

All core and RBAC tests passed

No new regressions detected


## What This Project Does NOT Do
- It does not introduce new UI or API automation frameworks
- It does not optimize for test coverage as a primary KPI
- It does not treat passing tests as automatic release approval
