# Ontario Facilities Compliance Calendar

*The operations half of this repository. The construction half and the [handover map](../docs/handover-map.md) show how a new building's compliance passes to this calendar.*

An Excel compliance calendar for a mid-size Ontario office (20+ workers). It tracks recurring obligations under the **Occupational Health and Safety Act (OHSA)**, the **Ontario Fire Code (O. Reg. 213/07)**, **WHMIS (Reg. 860)** and the **AODA**. Four building-system duties found through the handover map are also included: elevator licence, integrated fire systems testing, backflow testing and energy and water reporting. Each item has an owner, frequency, next-due date and evidence trail.

## Files

| File | Purpose |
|---|---|
| `Ontario_Compliance_Calendar_TEMPLATE.xlsx` | Blank template. Enter your own owners and dates. |
| `Ontario_Compliance_Calendar_DEMO.xlsx` | Same workbook with fictional sample dates, so you can see the flags working. |

## What is inside

- **Calendar** – 30 recurring obligations. Enter *Last completed*; the sheet calculates *Next due*, *Days to due* and *Status*, and drafts a reminder message for each item.
- **Register** – 33 obligations (including event-driven ones) with citation, statutory vs. best-practice basis, applicability threshold, evidence to keep, a **Law link** to the act, regulation or by-law itself, an **Other source** link to official guidance where useful, a **Verification status**, and a sign-off column.
- **Checklists** – JHSC monthly workplace inspection and monthly fire-safety walk-through.
- **README** – instructions and limits.

## Colour flags

| Status | Colour | Meaning |
|---|---|---|
| OVERDUE | Red | Next due date has passed |
| Due soon | Amber | Due within the window (default 30 days, adjustable) |
| Evidence missing | Blue | Done, but no evidence on file |
| On track | Green | Nothing needed yet |
| Enter date | Grey | No completion date recorded |

## How to use

1. Open the **Calendar** tab and fill the yellow cells.
2. Delete rows that do not apply (for example sprinklers, or JHSC items if you have fewer than 20 workers).
3. Leave *As-of date* blank to use today, or type a date to audit a past point in time.
4. Store evidence in SharePoint or a shared drive and paste the link in *Evidence location*.

## How it was built

Obligations, reminder text and checklists were drafted with AI assistance (Claude) in November 2026. On **December 7, 2026** every obligation was reviewed against e-Laws and official pages:

| Verification status | Obligations |
|---|---|
| Checked: official text | 21 |
| Checked: official guidance | 3 |
| Secondary source – confirm | 6 |
| Not verified – confirm | 3 |

What the review changed:
- Links to other towns' fire pages (St. Clair, Hamilton, Georgina), a draft Fire Code PDF and an unrelated agricultural page were replaced with the Fire Code, OHSA, Reg. 1101, Reg. 860, O. Reg. 191/11, O. Reg. 209/01, O. Reg. 506/18 and the Region of Peel by-law.
- **First aid box inspection (OHS-11):** the law requires it at least every 3 months (Reg. 1101 s.6), not monthly. The calendar keeps a monthly check and labels it good practice.
- **Policy posting (OHS-03 to OHS-05):** not required where five or fewer workers are regularly employed.
- **Harassment program review (OHS-06):** OHSA s.32.0.7(1)(c).
- **Fire drills (FIR-02):** at least once in each 12 months for supervisory staff; records kept 12 months.
- **Emergency lighting (FIR-06, FIR-07):** the Fire Code now points to Section 6.7 for testing intervals.
- **Fire alarm (FIR-09, FIR-10):** inspect and test to CAN/ULC-S536; the monthly and annual intervals come from that standard.
- **Elevators (ELV-01):** licence (s.12), one-year initial licence (s.28), posting (s.30), registered contractor (s.32).
- **Backflow (WTR-01):** Region of Peel By-law 10-2017; devices tested every year.
- **WHMIS labels and SDS (WHM-03):** signed off by the author on Dec 7, 2026 against Reg. 860 ss.8(1), 8(3), 10(1) and 17(1)-(2). Consumer products, such as many retail cleaning products and toners, are exempt from the label and SDS sections (s.4(2)(e)). The six-month check is internal practice.
- **Required postings (OHS-09):** signed off by the author on Dec 7, 2026. Since 2024 the OHSA copy, the health and safety policy, the violence and harassment policies and the JHSC names may be posted in a readily accessible electronic format (OHSA s.25(2)(i), (k), s.32.0.1(2), s.9(32)). Form 82 must still be posted on paper (Reg. 1101 s.3), and the first aid notice board must show Form 82, valid certificates and the inspection card (s.1(1)(b)).
- **Accessibility training (AOD-04):** applies to every obligated organization, including those with fewer than 50 employees.
- The reminder text now builds dates without Excel's TEXT function, so it reads the same in any regional setting.

Fire Code Part 6 intervals (extinguishers, emergency lighting, sprinklers, integrated testing) could not be read on e-Laws, so those items stay marked "confirm". Each requirement should still be confirmed by a person against the regulation text; the Register has a sign-off column for that.

## Disclaimer

This is a planning tool, not legal advice. Requirements depend on workforce size, building type and lease terms, and regulations change. Confirm every item against the current regulation before relying on it.

## Licence

MIT (see the repository root).
