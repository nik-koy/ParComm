# Test Cases

ParComm Subteam 1B - Formative 1

Setup: Engineering capacity 100 for status tests; Elementary capacity 20 for capacity tests. Techniques: EP (equivalence partitioning), BVA (boundary value analysis), DT (decision table). P = Pass, F = Fail.

## User dashboard

| TC | REQ | Tech | Precondition | Steps | Test data | Expected result | Actual result | P/F |
|---|---|---|---|---|---|---|---|---|
| TC-01 | REQ-01 | EP | Signed out; app running | 1. Open localhost:3000.<br>2. Click Continue as user. | none | User dashboard opens with no login asked | Opened without asking to log in | P |
| TC-02 | REQ-02 | EP | All 8 lots have occupied 0 | 1. Open the user<br>dashboard and read the<br>summary line.<br>2. In Firestore, set<br>University Gym occupied.<br>3. Read the summary line<br>again. | occupied 0, then 10 | "156 of 156 spaces open right now.", then "146 of 156 spaces open right now." | From "156 of 156 spaces open right now.", "146 of 156 spaces open right now." is shown | P |
| TC-03 | REQ-02 | EP | Lots seeded; user dashboard open | 1. Reload and note which<br>lot the gauge shows.<br>2. Pick a lot in the picker.<br>3. Click a lot card. | Engineering (picker), SHS (card) | The first lot returned is shown at load; the gauge changes to Engineering, then SHS | The first lot returned is shown at load; the gauge changes to Engineering, then SHS | P |
| TC-04 | REQ-03 | BVA | Engineering capacity is 100 (set with Edit limits) | 1. In Firestore, set<br>Engineering occupied.<br>2. Open the user<br>dashboard and select<br>Engineering.<br>3. Read the percent and<br>status pill. | occupied = 59 | 59% full, Available | 59% full, Available | P |
| TC-05 | REQ-03 | BVA | Same as TC-04 | Same steps as TC-04 | occupied = 60 | 60% full, Limited | 60% full, Limited | P |
| TC-06 | REQ-03 | BVA | Same as TC-04 | Same steps as TC-04 | occupied = 84 | 84% full, Limited | 84% full, Limited | P |
| TC-07 | REQ-03 | BVA | Same as TC-04 | Same steps as TC-04 | occupied = 85 | 85% full, Full | 85% full, Full | P |
| TC-08 | REQ-03 | BVA | Elementary capacity is 20 | 1. In Firestore, set<br>Elementary occupied.<br>2. Open the user<br>dashboard and select<br>Elementary.<br>3. Read open spaces and<br>percent. | occupied = 25 | Open spaces 0 (not negative), 100% | Open spaces 0 (not negative), 100% | P |
| TC-09 | REQ-04 | EP | User dashboard open in one tab, Firestore console in another | 1. Note the University<br>Gym count.<br>2. In Firestore, change<br>Gym occupied.<br>3. Watch the user<br>dashboard without<br>reloading. | occupied 0 changed to 5 | The count updates by itself within moments | The count updates by itself within moments | P |

## Admin dashboard

| TC | REQ | Tech | Precondition | Steps | Test data | Expected result | Actual result | P/F |
|---|---|---|---|---|---|---|---|---|
| TC-10 | REQ-05 | DT | Signed out | 1. Open localhost:3000/<br>admin/dashboard. | none | Redirected to / login-page | Redirected to / login-page | P |
| TC-11 | REQ-05 | DT | Logged in as the guard account | 1. Open localhost:3000/<br>admin/dashboard. | guard account | Redirected to / login-page | Redirected to / login-page | P |
| TC-12 | REQ-05 | DT | Admin account exists in Firebase | 1. Log in as admin.<br>2. Check the dashboard<br>opens.<br>3. Click Log out.<br>4. Open /admin/<br>dashboard again. | admin@cpu.edu.ph | Dashboard opens after login; after logout it is blocked and you go to the login page | Dashboard opens after login; after logout it is blocked and you go to the login page | P |
| TC-13 | REQ-06 | EP | Gym occupied = 3; 3 activity_log rows seeded; admin logged in | 1. Read the totals strip.<br>2. Read each log row. | 3 rows with different plates and statuses | Parked now 3, Free spaces 153, Occupancy 2%, Log entries 3; each row shows QR ID, plate, time, status, location | Parked now 3, Free spaces 153, Occupancy 2%, Log entries 3; each row shows QR ID, plate, time, status, location | P |
| TC-14 | REQ-07 | EP | activity_log seeded; admin logged in | 1. Type part of a seeded<br>plate in lowercase into the<br>search box.<br>2. Note the rows.<br>3. Replace it with text that<br>matches nothing. | abc (lowercase part of a plate), then zzzz | Matching rows shown with case ignored; then "No matching entries" | "abc" shows only plate ABC-1234 (1 of 3 entries); "zzzz" shows "No matching entries" | P |
| TC-15 | REQ-07 | DT | Rows seeded with different statuses and locations | 1. Click the Parked filter.<br>2. Choose one location in<br>the dropdown.<br>3. Note the rows.<br>4. Click Clear. | Parked + one lot | Only rows matching both filters; Clear resets all filters. (Check "No activity yet" on the empty log before seeding) | Parked + University Gym shows only plate ABC-1234 (1 of 5 entries); Clear brings back all 5 rows; the empty log shows "No activity yet" | P |
| TC-16 | REQ-08 | EP | Admin logged in; Edit limits on; Elementary capacity 20, occupied 0 | 1. Clear the Elementary<br>input and type the value.<br>2. Read the message<br>under the input.<br>3. Check the Save button. | 12.5 | "Capacity must be a whole number." | "Capacity must be a whole number." | P |
| TC-17 | REQ-08 | EP | Same as TC-16 | 1. Clear the Elementary<br>input.<br>2. Read the message.<br>3. Check the Save button. | empty | "Enter a capacity.", Save disabled | "Enter a capacity.", Save disabled | P |
| TC-18 | REQ-09 | BVA | Same as TC-16 | Same steps as TC-16 | 0 | "Capacity must be at least 1.", Save disabled | "Capacity must be at least 1.", Save disabled | P |
| TC-19 | REQ-09 | BVA | Same as TC-16 | 1. Type the value.<br>2. Click Save.<br>3. Click Done and read<br>the lot list. | 1 | No error; saved; list shows 0/1 | No error; saved; list shows 0/1 | P |
| TC-20 | REQ-09 | BVA | Same as TC-16 | Same steps as TC-19 | 2000 | No error; saved; list shows 0/2000 | No error; saved; list shows 0/2000 | P |
| TC-21 | REQ-09 | BVA | Same as TC-16 | Same steps as TC-16 | 2001 | "Capacity cannot exceed 2000.", Save disabled | "Capacity cannot exceed 2000.", Save disabled | P |
| TC-22 | REQ-10 | BVA | Same as TC-16, but Elementary occupied = 5 in Firestore | Same steps as TC-16 | 4 | "5 vehicles are parked here, so capacity must be at least 5.", Save disabled | "5 vehicles are parked here, so capacity must be at least 5.", Save disabled | P |
| TC-23 | REQ-10 | BVA | Same as TC-22 | Same steps as TC-19 | 5 | No error; saved; list shows 5/5 | No error; saved; list shows 5/5 | P |
| TC-24 | REQ-11 | DT | Elementary capacity 20; admin logged in | 1. Click Edit limits. 2.<br>Leave the Elementary<br>value unchanged. 3.<br>Check the Save button. | 20 (unchanged) | Save disabled | Save disabled | P |
| TC-25 | REQ-11 | DT | Same as TC-24 | 1. Change the value and<br>click Save. 2. Check the<br>check mark. 3. Check the<br>Firestore value. 4. Open<br>the user dashboard. | 20 changed to 25 | Check mark shown; Firestore and the user dashboard show 25 | Check mark shown; Firestore and the user dashboard show 25 | P |
| TC-26 | REQ-12 | BVA | Gym capacity 30 and occupied 30 in Firestore; guard logged in | 1. Generate a QR for a<br>plate. 2. Open Scan QR,<br>choose Park in and<br>University Gym. 3. Scan<br>the QR. | plate ABC-1234 | "Scan blocked: University Gym is completely full (30/30).", occupied stays 30 | "Scan blocked: University Gym is completely full (30/30)." shown; occupied stays 30 | P |

## Peak-hour graph

| TC | REQ | Tech | Precondition | Steps | Test data | Expected result | Actual result | P/F |
|---|---|---|---|---|---|---|---|---|
| TC-27 | REQ-13 | EP | One activity_log row with parked_at and exited_at set in Firestore | 1. Open the admin<br>dashboard; choose<br>Arrivals and Today.<br>2. Note the bar.<br>3. Click Departures and<br>note the bar. | parked_at today 10:30; exited_at today 11:30 | Arrivals bar at 10 AM; Departures bar at 11 AM | Arrivals bar at 10 AM (1 arrival); Departures bar at 11 AM (1 departure) | P |
| TC-28 | REQ-13 | BVA | Two rows seeded | 1. Choose Arrivals and<br>Today.<br>2. Read Total and the<br>bars. | Row A parked_at yesterday 23:59; Row B today 00:00 | Total 1; one bar at 12 AM; yesterday's row not counted | Total 1 today; one bar at 12 AM; yesterday's row not counted | P |
| TC-29 | REQ-13 | BVA | Two rows seeded | 1. Choose Arrivals and 7<br>days.<br>2. Read Total. | Row A parked_at 6 days ago 00:00; Row B 7 days ago 23:59 | Total 1 (only Row A counted) | Total 1 in the last 7 days; only Row A counted | P |
| TC-30 | REQ-14 | BVA | Four rows seeded | 1. Choose Arrivals and 7<br>days.<br>2. Check the bars.<br>3. Open View as table<br>and read the hour labels. | parked_at yesterday at 00:15, 11:15, 12:15 and 23:15 | 24 hourly buckets; labels "12 – 1 AM", "11 AM – 12 PM", "12 – 1 PM", "11 PM – 12 AM" | 24 bars; labels "12 – 1 AM", "11 AM – 12 PM", "12 – 1 PM", "11 PM – 12 AM", 1 arrival each | P |
| TC-31 | REQ-14 | DT | Two rows seeded | 1. Choose Arrivals and 7<br>days.<br>2. Read the Busiest hour<br>and the highlighted bar. | parked_at yesterday 09:10 and 15:10 (a tie) | Busiest hour is "9 – 10 AM" (the earliest hour wins) | Busiest hour is "9 – 10 AM"; only the 9 AM bar is highlighted | P |
| TC-32 | REQ-15 | EP | One row seeded | 1. Choose Arrivals and 7 days; read "At peak".<br>2. Add a second row in the same hour.<br>3. Read "At peak" and Total again. | parked_at yesterday 10:00, then also 10:30 | "1 arrival", then "2 arrivals"; Total matches | At peak shows "1 arrivals" instead of "1 arrival", then "2 arrivals"; Total is 1, then 2 (BUG-01) | F |
| TC-33 | REQ-15 | EP | No rows with exited_at in the last 7 days | 1. Choose Departures and 7 days.<br>2. Read the chart message.<br>3. Open View as table. | none | "No departures logged in the last 7 days."; the table says there is nothing to show | "No departures logged in the last 7 days." shown; the table says "Nothing to show for this range." | P |

Total: 33 test cases (32 passed, 1 failed). Screenshots for each test are in Appendix A of the PDF report.