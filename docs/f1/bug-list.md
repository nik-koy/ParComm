# Bug List

ParComm Subteam 1B - Formative 1

Each failed test is logged with a unique Bug ID, severity and priority (scales in test-plan.md, section 1.10).

| Bug ID | Title | Test | Severity | Priority | Status |
|---|---|---|---|---|---|
| BUG-01 | Chart says "1 arrivals" when there is only one | TC-32 | Trivial | Low | Open |

## BUG-01 Report

| Field | Details |
|---|---|
| Bug ID | BUG-01 |
| Title | Chart says "1 arrivals" when there is only one |
| Module / REQ / Test Case | Peak-hour graph / REQ-15 / TC-32 |
| Environment | Local copy at http://localhost:3000 (npm run dev), Google Chrome |
| Preconditions | Admin account exists; activity log is empty; admin logged in |
| Steps to reproduce | 1. Clear the activity log.<br>2. Add one row with parked_at at yesterday 10:00.<br>3. Log in as admin.<br>4. Choose Arrivals and 7 days.<br>5. Read the "At peak" figure. |
| Test data | One activity_log row: parked_at yesterday 10:00 |
| Expected result | 1 arrival |
| Actual Result | 1 arrivals. Departures has the same problem: 1 departures. |
| Severity / Priority | Trivial / Low |
| Cause | components/PeakHoursChart.tsx always uses the plural word beside the<br>"At peak" number. |
| Evidence (screenshot) | TC-32a (Appendix A of the PDF report) |   