# Requirements List

ParComm Subteam 1B - Formative 1

Requirements come from the ParComm documentation, the source code, and the running application. Each is one rule that can be tested.

| ID | Module | Description | Source |
|---|---|---|---|
| REQ-01 | User dashboard | The user dashboard is public and needs no login | user/page.tsx; doc p. 8 |
| REQ-02 | User dashboard | The page shows "X of Y spaces open right now"; the first lot is selected by default; picking a lot changes the gauge | user/page.tsx, LotPicker.tsx |
| REQ-03 | User dashboard | Status is Available below 60%, Limited from 60 to 84%, Full from 85%; free spaces are never negative | parkingStatus.ts |
| REQ-04 | User dashboard | The user dashboard updates live when occupancy changes | db.ts; doc p. 5 |
| REQ-05 | Admin dashboard | Only admin@cpu.edu.ph opens the admin dashboard; others go to the login page; Log out ends the session | admin/dashboard/page.tsx |
| REQ-06 | Admin dashboard | The totals strip (Parked now, Free spaces, Occupancy %, Log entries) and the log columns show correct data | admin/dashboard/page.tsx; doc p. 10 |
| REQ-07 | Admin dashboard | Search (plate or QR ID, any case) and the status, location and date filters combine; Clear resets; empty states show | admin/dashboard/page.tsx |
| REQ-08 | Admin dashboard | Capacity must be a whole number and not empty | capacity.ts; doc Table 5 #13 |
| REQ-09 | Admin dashboard | Capacity must be from 1 to 2000 | capacity.ts; doc Table 5 #14 |
| REQ-10 | Admin dashboard | Capacity cannot be below the vehicles parked | capacity.ts; doc Table 5 #15 |
| REQ-11 | Admin dashboard | Save is enabled only for a valid, changed value, and the saved value persists | CapacityEditor.tsx, db.ts |
| REQ-12 | Admin dashboard | A park scan is blocked when occupied ≥ capacity and the count is unchanged | db.ts; doc Table 5 #8 |
| REQ-13 | Peak-hour graph | The chart counts Arrivals (park times) or Departures (exit times) in the chosen range: Today, 7 days or 30 days | peakHours.ts |
| REQ-14 | Peak-hour graph | Counts fall in 24 hourly buckets with correct labels; the busiest hour is highlighted (a tie goes to the earliest hour) | peakHours.ts |
| REQ-15 | Peak-hour graph | "At peak" and "Total" are correct (singular and plural); the empty state and "View as table" work | PeakHoursChart.tsx; doc Table 5 #16 |

Total: 15 requirements.