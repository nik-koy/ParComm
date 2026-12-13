# Test Plan

SE 2240 Software Testing - Formative 1: Test Plan and Design

ParComm Subteam 1B (Delos Santos, Jayme, Olmo)

## 1.1 Introduction

This document is the Formative 1 test plan and design for Subteam 1B of the ParComm project. ParComm is a Next.js and Firebase web application that tracks vehicle entry and exit at Central Philippine University using QR tickets, and shows live parking occupancy to the public, guards and administrators. This plan covers the planning, design and manual execution of tests for three modules. Formatives 2 and 3 will automate these same tests.

| Module | In scope | Teacher’s Focus |
|---|---|---|
| User dashboard | Public page: campus summary, lot picker, lot cards, occupancy gauge, status (Available / Limited / Full), live updates | Active ticket, history |
| Admin dashboard | Access control for admin@cpu.edu.ph, campus totals, activity log (search and filters), lot capacity editor and capacity limits, log out | Lot capacity limits; activity log |
| Peak-hour graph | Arrivals and Departures by hour, Today / 7 days / 30 days ranges, busiest hour, empty-data case, View as table | Aggregation by hour; empty-data case |

Scope note: the user dashboard in the current build shows live lot availability only. The active ticket and history features are not implemented, so they are not tested.

Out of scope: performance, security and automated tests (Formatives 2 and 3), camera behavior, and the live deployed site. All testing is done on a local copy.

## 1.2 Testing Objectives

- Verify that every requirement of the three modules behaves as documented, with at least one test per requirement.
- Verify the lot status thresholds, the lot capacity limits (1 to 2000, not below parked vehicles) and the full-lot block.
- Verify that the peak-hour graph groups arrivals and departures by hour for each time range, including empty data.
- Apply equivalence partitioning (EP), boundary value analysis (BVA) and decision tables (DT) with valid and invalid inputs.
- Meet or exceed the teacher's minimum of 21 manual tests and log every defect found.

## 1.3 Testing Approach and Roles

Black-box testing from the requirements, the ParComm documentation and the running application. Test cases are designed with EP, BVA and decision tables, executed by hand, and each result is recorded with a screenshot. Every failure is logged as a bug with steps, severity and priority.

| Member | Role | Responsibility |
|---|---|---|
| Delos Santos | Test lead, requirements | Test plan, requirements list, traceability matrix, final report; runs TC-01 to TC-09 (user dashboard) |
| Jayme | Test designer | Technique design and test data; runs TC-10 to TC-26 (admin dashboard) |
| Olmo | Executor, defect reporter | Runs TC-27 to TC-33 (peak-hour graph); screenshots and bug list |

## 1.4 Test Environment

| Item | Detail |
|---|---|
| Application | ParComm, forked from the team repository, run locally with npm run dev at http:// localhost:3000 |
| Stack | Next.js (App Router), React, TypeScript, Firebase Authentication and Cloud Firestore |
| Backend | Own test Firebase project (parcomm-test), Email/Password sign-in, Firestore in test mode |
| Accounts | admin@cpu.edu.ph (admin) and guard@cpu.edu.ph (guard), both email and password (no Google sign-in) |
| Browser / device | Google Chrome on a laptop |
| Tools | Google Sheets (test cases), Firebase console (data setup), screenshot tool, GitHub Desktop |
| Safety | Local copy only, never the live site. The .env.local file with Firebase keys is not committed. |

## 1.5 Test Data

Eight parking lots are seeded in the parking_areas collection with occupied = 0. Total capacity is 156 spaces. Capacity tests change this total, so capacities are reset afterwards.

| Lot | Capacity | Lot | Capacity |
|---|---|---|---|
| Administration Building | 10 | University Gym | 30 |
| Henry Luce Library | 20 | Elementary | 20 |
| Rose Memorial Auditorium | 16 | Engineering | 20 |
| SHS | 30 | University Church | 10 |

Activity log rows are created by hand in the activity_log collection, with parked_at and exited_at set to the time each test needs. Yesterday's times are used for 7-day tests so they stay in range whenever the test is run. Row format:

| qrId | plate_number | status | parked_at | exited_at |
|---|---|---|---|---|
| GUEST-700001 | ABC-1234 | Exited | today 10:30 | today 11:30 |
| GUEST-700002 | XYZ-5678 | Parked | yesterday 09:10 | (empty) |
| GUEST-700003 | JKL-4321 | Not Parked | (empty) | (empty) |

## 1.6 Schedule

| Date | Activity | Output |
|---|---|---|
| Sat, Dec 12 | Set up app and Firebase; write requirements; design test cases and traceability | Running app, REQ list, test cases |
| Sun, Dec 13 | Execute all test cases; screenshots; log bugs; compile PDF; commit and tag f1; submit on Canvas | Results, bug list, submitted PDF |
| Mon, Dec 14, 1:00 - 3:30 PM | Defense, 15 minutes per subteam | Walk-through, two justified tests, questions |

## 1.7 Entry and Exit Criteria

| Entry criteria | Exit criteria |
|---|---|
| The app runs locally and connects to the test Firebase<br>project.<br>Admin and guard accounts can log in.<br>Lots and log rows are seeded.<br>Requirements and test cases are written and reviewed | All 33 test cases are executed with actual results and<br>pass/fail.<br>Every requirement has at least one executed test.<br>Every failure is logged as a bug with severity and<br>priority.<br>Screenshots collected, PDF submitted, repo tagged f1 |

## 1.8 Test Automation (Formatives 2 and 3)

| Formative | What will be automated from these tests |
|---|---|
| F2: unit and integration (minimum 28) | Status thresholds and percent (getStatus, getPercentFull, freeSpaces), capacity validation (parseCapacity, validateCapacity), and peak-hour pipeline (hourlyTraffic, peakOf, hourLabel) are automated with Firebase stubbed. BVA tests TC-04 to TC-07 and TC-18 to TC-23 convert directly. |
| F3: Selenium end-to-end (minimum 14) | Admin checks lot status and the activity log; admin edits a lot capacity; the user dashboard shows an updated lot after a scan. One k6 performance script and one ZAP security scan per subteam. |

## 1.9 Risks and Issues

| Risk | Impact | Mitigation |
|---|---|---|
| Submission is due one day before the defense | Late work loses 10% per day | Fixed schedule; submit before the deadline |
| Timestamps are set by the server | Time-range tests cannot run through the app | Edit parked_at and exited_at in the Firestore console of the own test project |
| Capacity changes alter the 156 total | Later tests show unexpected totals | Reset capacities after capacity tests |
| Status thresholds (60%, 85%) are only in the code | Expected results come from reading the code | Source stated in REQ-03; re-check any surprising result |
| Scanner (REQ-12) is outside the module list | The test needs a guard account and tickets | Confirm scope with the instructor; note any dependency |
| Firebase quota or test-mode limits | The app cannot read or write data | Dedicated test project with small data |

## 1.10 Reporting, Severity and Priority

Results are recorded in the test case table with a screenshot per test. Each failed test is entered in the bug list with a unique Bug ID.

| Severity (impact) | Meaning in ParComm |
|---|---|
| Critical | Crash, wrong occupancy count, or wrong capacity saved; blocks the main function |
| Major | A feature gives the wrong result and there is no workaround |
| Minor | Wrong behavior or message, but a workaround exists |
| Trivial | Cosmetic issue or typo; function is not affected |

| Priority (urgency to fix) | Meaning |
|---|---|
| High | Fix first; blocks testing or release |
| Medium | Fix in the normal course of work |
| Low | Fix when time allows |

## 1.11 Minimum Coverage

| Module | Level | Minimum F1 | Our tests | Test IDs |
|---|---|---|---|---|
| User dashboard | 2 | 6 | 9 | TC-01 to TC-09 |
| Admin dashboard | 3 | 9 | 17 | TC-10 to TC-26 |
| Peak-hour graph | 2 | 6 | 7 | TC-27 to TC-33 |
| Total |  | 21 | 33 |  |