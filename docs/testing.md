# Workbook test log

## Formula recalculation (LibreOffice, rechecked Dec 2, 2026)

All four workbooks recalculate with **zero formula errors** (rechecked Dec 2, 2026 after the Register lookup columns were added):
- construction register: DEMO and TEMPLATE
- operations calendar: DEMO and TEMPLATE

## Tracker flags and reminder stages (construction TEMPLATE)

**Setup:**
- Status date: June 1, 2027
- Milestones: Mobilization (May 20, 2027) and Steel (June 20, 2027)

| # | Case | Expected flag | Send reminder today? | Result |
|---|---|---|---|---|
| 1 | Item entered, no status | ENTER STATUS | No | Pass |
| 2 | Status N/A | N/A | No | Pass |
| 3 | Status set to Expired | EXPIRED - RENEW NOW | Yes - overdue (daily) | Pass |
| 4 | Issued, no dates entered | ENTER DATE | No | Pass |
| 5 | Issued, document has no expiry | ON FILE | No | Pass |
| 6 | Working at heights, 36-month validity lapsed | EXPIRED - RENEW NOW | Yes - overdue (daily) | Pass |
| 7 | Expiry in exactly 90 days | RENEW - 90 DAYS | Yes - 90-day | Pass |
| 8 | Expiry in exactly 60 days | RENEW - 60 DAYS | Yes - 60-day | Pass |
| 9 | Expiry in exactly 30 days | RENEW - 30 DAYS | Yes - 30-day | Pass |
| 10 | Expiry in 75 days | RENEW - 90 DAYS | No (next reminder in 15 days) | Pass |
| 11 | Expiry in 45 days | RENEW - 60 DAYS | No (next reminder in 15 days) | Pass |
| 12 | Expiry in 10 days | RENEW - 30 DAYS | No (daily alerts start the day after expiry) | Pass |
| 13 | Expiry in 120 days | VALID | No (first reminder in 30 days) | Pass |
| 14 | Expired yesterday | EXPIRED - RENEW NOW | Yes - overdue (daily) | Pass |
| 15 | Not started, milestone date passed | BLOCKING - NEEDED NOW | No | Pass |
| 16 | Applied, milestone in 19 days | DUE SOON <=30 DAYS | No | Pass |
| 17 | Not started, no milestone | OPEN | No | Pass |
| 18 | Status N/A, expiry date entered | N/A | No | Pass |
| - | Completely blank row | (blank) | (blank) | Pass |

On the demo's fixed date (May 15, 2027), 6 reminders are due: one each at 90, 60 and 30 days, plus three overdue items.

## Milestone timing column (construction TEMPLATE, Dec 2, 2026)

The old "Days to milestone" number (negative once a milestone had passed) was replaced with plain words. Same setup as above, plus a milestone dated on the status date.

| # | Case | Expected Milestone timing | Expected flag | Result |
|---|---|---|---|---|
| 19 | Not started, milestone 12 days ago | Passed 12 days ago | BLOCKING - NEEDED NOW | Pass |
| 20 | Applied, milestone in 19 days | In 19 days | DUE SOON <=30 DAYS | Pass |
| 21 | Not started, milestone on the status date | Today | BLOCKING - NEEDED NOW | Pass |
| 22 | Issued, milestone passed | Done | ON FILE | Pass |
| 23 | Status N/A | N/A | N/A | Pass |
| 24 | Not started, no milestone | (blank) | OPEN | Pass |

The DUE SOON reminder text still shows the number of days, e.g. "needed before Steel erection start on 24 May 2027 (9 days)".

## Worked example check (Dec 2, 2026)

The 12 tracker rows in [the renovation example](../examples/occupied-office-renovation.md) were entered into the TEMPLATE with a status date of Jan 20, 2027 and recalculated. The example's flags and reminders are copied from that run: 1 BLOCKING, 1 EXPIRED, 4 DUE SOON, 1 RENEW - 60, 1 RENEW - 30, 1 VALID, 1 ON FILE, 2 OPEN; 3 reminders due. Zero formula errors.

## Register lookup and "Track in Tracker?" (construction TEMPLATE, Dec 2, 2026)

Two grey columns, **Requirement (from Register)** and **Verification (from Register)**, fill in from the Register ID.

| # | Register ID typed | Expected | Result |
|---|---|---|---|
| 25 | `MOB-03` | WSIB clearance requirement; "Checked: official guidance" | Pass |
| 26 | `ACT-17` | Annual holdback release; "Secondary source - confirm" (highlighted) | Pass |
| 27 | `mob-03` (lower case) | Same as MOB-03 | Pass |
| 28 | `MOB-03 ` (trailing space) | Same as MOB-03 | Pass |
| 29 | `MOB-99` (no such ID) | "ID not found - check the Register ID" (red) | Pass |
| 30 | blank | blank | Pass |

**Track in Tracker?** is set for all 119 Register items: 72 one row, 5 one per company, 11 one per worker, 8 one per event, 23 day-to-day practice. The build checks that every DEMO Tracker row points to an item marked "Yes".

After adding the columns, the DEMO Tracker and the worked example give exactly the same flags and reminders as before.

## Reminder text dates (Dec 2, 2026)

In Excel the dates in **Reminder text (auto)** showed as numbers. The reminder text used `TEXT(date,"d mmm yyyy")`, and Excel reads that format code according to the computer's regional settings. It now builds the date from `DAY`, `MONTH` (as Jan–Dec) and `YEAR`, which reads the same in every language and region. Rechecked in LibreOffice: "30 May 2027", "14 Jul 2027". To be rechecked in Excel.

## Register ID typed on its own (Dec 2, 2026)

Found in Excel testing: typing only a Register ID left the Flag and Reminder text blank, because a row only counted as "in use" once it had an Item or a Status. A row now counts as in use as soon as any of Register ID, Item or Status is filled. Typing `MOB-03` alone now gives the flag ENTER STATUS and the reminder text "Choose a status for MOB-03." The reminder text uses the Register ID when the Item is blank. DEMO and worked-example results are unchanged.

## Operations calendar (DEMO, as-of date Nov 12, 2026)

The four added items show the expected statuses:

| Item | Expected status | Result |
|---|---|---|
| ELV-01 | On track | Pass |
| FIR-12 (no date entered) | Enter date | Pass |
| WTR-01 (due Dec 1) | Due soon | Pass |
| ENG-01 (fixed due date July 1) | On track | Pass |

In the blank TEMPLATE, every row shows "Enter date".

## Trigger dictionary

Each of the 70 trigger codes counts its Register items by exact match. CLO-06 uses two codes, so the counts total 120 for 119 items. Every code has at least one item.

## Microsoft Excel checks by the author (Dec 2, 2026)

| Check | Result |
|---|---|
| Register ID lookup fills Requirement and Verification | Pass |
| Typing a Register ID alone starts the row (ENTER STATUS, "Choose a status for …") | Pass |
| Reminder text appears when a row needs action; blank when VALID | Pass |
| Status dropdown (column I) lists all five statuses: Not started, Applied / in progress, Issued / complete, Expired, N/A | Pass |
| Column filters on the Tracker header row | Pass |
| Flag colours: ON FILE green, RENEW - 90 / 60 / 30 DAYS yellow to orange, DUE SOON amber, EXPIRED red; reminders due highlighted | Pass |
| Next reminder date and milestone timing display as dates and words | Pass |
| Register Law link opens the law on e-Laws (tested PRE-10: Building Code Act s.8(1)) | Pass |

## Operations calendar review (Dec 7, 2026)

Both operations workbooks were edited to add Law link, Other source and Verification status columns to the Register and to correct citations. After recalculation in LibreOffice: zero formula errors, and every Calendar status in the DEMO is unchanged (4 overdue, 3 due soon, 1 evidence missing, 8 on track, 14 enter date). The reminder text column (R) now builds dates with YEAR, MONTH and DAY instead of TEXT, matching the fix made to the construction Tracker.

WHM-03 sign-off (Dec 7, 2026): citation and "applies when" updated in both workbooks; recalculation shows zero formula errors and the DEMO Calendar statuses are unchanged.

OHS-09 sign-off and PRE-22 wording (Dec 7, 2026): OHS-09 citation and requirement updated in both operations workbooks; PRE-22 requirement text in the construction register now says postings may be electronic. All four workbooks recalculate with zero formula errors; a cell-by-cell comparison of the construction DEMO shows only the PRE-22 requirement cell changed.

Operations calendar in Excel (Dec 7, 2026, checked by the author): Calendar status colours show, column R reminder text shows real dates, and Register law links open e-Laws. Pass.

## Still to test in Microsoft Excel and Power Automate

- dropdowns (Milestone, Calendar events created)
- the Power Automate flow, using the test steps in [reminders-power-automate.md](reminders-power-automate.md)
