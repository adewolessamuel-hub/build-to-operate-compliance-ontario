# Ontario Construction Project Compliance Register

**New here?** Start with the [how-to guide](../docs/how-to-use.md).

This is a compliance register and a worker credentials register for commercial construction in Ontario, covering both a new build and a renovation inside an occupied building, with a tracker that flags what is expiring or blocking work. It is the construction half of this repository. The [operations calendar](../operations/) covers the building once it is occupied, and the [handover map](../docs/handover-map.md) connects the two.

**Scenarios (fictional):**
1. **New build:** a new 4-storey office building in Brampton, Ontario. It is about 6,000 m², steel-framed and sprinklered, with 2 elevators and gas-fired rooftop units. A general contractor is the constructor, the workforce peaks at about 65, and construction runs through 2027–2028.
2. **Renovation:** one floor of an occupied 1980s office building in Brampton. The work includes new partitions, HVAC replacement and electrical upgrades, while tenants stay on the other floors.

## Renovation / occupied-building module (REN items)

The module adds 21 items:
- OBC Part 11 renovation rules
- hazardous building materials survey before tender (asbestos, lead, mercury, silica, PCBs, mould)
- the building's asbestos management program
- MLITSD notice before Type 3 asbestos work, Type 1/2/3 procedures and clearance air testing
- lead and mould controls
- revising the building's fire safety plan before work starts (Fire Code Div B 2.8.2.1(5))
- fire protection impairments: notify the fire department and occupants, plus a fire watch (Fire Code Div B 1.1.1.1, 2.8.2.1(2)(h))
- keeping exits usable (2.7.1.7)
- separating occupants from the work
- shutdown coordination
- emergency procedures aligned with the building's plan
- re-verifying altered fire alarm and sprinkler work
- infection control in health care settings (CSA Z317.13)
- refrigerant recovery, PCB equipment and elevator alterations
- barrier-free upgrades
- updating building records at handover

Filter the Register's **Module** column, or use the Triggers tab's *Renovation scenario* column. For a full walk-through on one job, see the [worked renovation example](../examples/occupied-office-renovation.md).

## Files

| File | Purpose |
|---|---|
| `Ontario_Construction_Compliance_Register_TEMPLATE.xlsx` | Blank template. The Register and Tickets tabs are filled in; the Tracker is empty except for one example row. |
| `Ontario_Construction_Compliance_Register_DEMO.xlsx` | The same workbook with fictional Tracker data and a fixed status date (May 15, 2027), so every flag type appears. |

## Tabs

| Tab | Contents |
|---|---|
| **Register** | 119 requirements (98 core items, plus a 21-item **renovation / occupied-building module**), grouped into six phases: pre-construction, mobilization, active construction, specialized work, inspections, and completion and handover. For each requirement it shows:<ul><li>when it is required</li><li>whether it goes in the Tracker, and how many rows (one, per company, per worker or per event)</li><li>who is legally responsible, who coordinates and who provides the evidence</li><li>the issuing authority</li><li>the law and section</li><li>the evidence to keep</li><li>timing and renewal</li><li>a risk rating</li><li>whether projects commonly miss it, and the control</li><li>a link to the law itself (e-Laws, the Building Code compendium or the by-law), a second link to an official guide or process page where useful, and the verification status</li></ul> |
| **Triggers** | A dictionary of 70 trigger codes. Each code is a work activity, a site condition or a threshold (for example `EXCAVATION_1_2M`, `CRANE` or `WORKERS_20_PLUS`). Every Register item carries one, so you can filter the Register down to the requirements that apply to a given project. This is the logic a future web app would use. |
| **Tickets** | 36 worker licences, certificates and training requirements. Each is classed as a government licence, government-approved training, trade Certificate of Qualification, professional designation or employer training, so an employer training record is never recorded as a licence. |
| **Tracker** | The working layer for a live project. Enter permits, clearances and tickets with their status, dates and owner email. Type a Register ID and the requirement and its verification status fill in from the Register. The tracker calculates the expiry date, days left, the milestone timing in words ("In 9 days", "Passed 12 days ago", "Done") and a flag, and sets a reminder stage: 1st at 90 days, 2nd at 60 days, 3rd at 30 days, and overdue (remind daily). It also shows the next reminder date and whether a reminder is due today, and drafts the message. The data is an Excel table (`tblTracker`) that a Power Automate flow reads to send emails and Outlook calendar invitations: see [reminders guide](../docs/reminders-power-automate.md). |

### "When required"
- **Required – every project:** applies to every build of this kind.
- **Required when it applies:** compulsory once its trigger happens. A trigger can be a work activity, a site condition or a threshold such as 20 workers. If the trigger never happens on the project, mark the item N/A.
- **Tickets:**
  - *Required – all workers*: every worker on site.
  - *Required – by role*: only the person in that role, such as the appointed supervisor, the designated first aider or the design professionals.
  - *Required when doing the task*: the individual worker doing that task.

## Updated after a verification pass (Nov 29, 2026; renovation module researched Dec 1, 2026)
- The Ontario Fire Code has **no construction-site fire safety plan for new buildings**: Ontario did not adopt NFC 5.6, and OFC Part 8 covers demolition only. Fire protection during construction comes from O. Reg. 213/91 ss.17 and 52–57.
- Construction dewatering above 50,000 L/day must be registered on the **EASR, with no upper limit since July 1, 2025**.
- Under the **Construction Act** (Jan 1, 2026), annual holdback release is mandatory, and notices must be published on Daily Commercial News, Link2Build or Ontario Construction News.
- **Elevating work platforms** move to O. Reg. 117/26 on Jan 1, 2027, and operator training is valid for 5 years.
- **Type 2 head protection** is required where there is a side-impact hazard, from July 1, 2027.
- In **Brampton**, heavy construction equipment cannot run from 7 pm to 7 am, or until 9 am on weekends and holidays (Public Nuisance By-law 136-2018).
- **New items:**
  - menstrual products on site (20+ workers)
  - washroom cleaning records
  - naloxone kits, based on a risk assessment
  - integrated fire and life safety system testing (CAN/ULC-S1001)
  - energy code compliance
  - construction waste audit for projects of 2,000 m² or more
  - mandatory annual holdback release

## Verification
Each item is marked with how it was checked:

| Status | Items | Meaning |
|---|---|---|
| Checked: official text | 47 | Checked against the official law text (e-Laws or the Building Code compendium). |
| Checked: official guidance | 48 | Checked against a government, municipal or agency page. |
| Secondary source – confirm | 12 | Taken from a reliable secondary source; to be confirmed before relying on it. |
| Not verified – confirm | 12 | Not yet checked; to be confirmed before relying on it. |

The **Confirmed on e-Laws** column records my own check of each item. It is filled in as I sign items off.

## Limits
See [Known limitations](../README.md#known-limitations) in the main README. In short: this is a portfolio template, not legal advice. Municipal processes differ outside Brampton and the Region of Peel. Federal requirements (except PCB equipment), residential-only rules and full demolition are out of scope.

See [methodology](../docs/methodology.md) and [regulatory sources](../docs/regulatory-sources.md).

*Built by Adewole Samuel, PMP, CFM. AI helped with the research drafting and the workbook build. I am confirming each requirement against official sources.*
