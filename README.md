# Build-to-Operate Compliance Toolkit (Ontario)
### Construction and facilities compliance for the built environment: from project planning to building operations

This toolkit answers six questions for a construction project and the building it delivers:

1. Which compliance obligations apply?
2. Why do they apply?
3. Who is responsible?
4. Who authorizes them?
5. What evidence proves them?
6. Have they been met?

Most compliance tools stop when construction ends. This one follows the building through **handover into day-to-day operation**. A facility manager inherits the building's compliance obligations, not just its keys.

```mermaid
flowchart LR
    A["Plan<br/>approvals & permits"] --> B["Mobilize<br/>notices, WSIB, locates"]
    B --> C["Build<br/>safety, tickets, inspections"]
    C --> D["Hand over<br/>occupancy, tests, records"]
    D --> E["Operate<br/>recurring compliance calendar"]
    style D fill:#2E7D7A,color:#fff
```

## What's in this repository

| Folder | What it is | Main files |
|---|---|---|
| [`construction/`](construction/) | **Construction compliance register** for two scenarios: a new 4-storey office in Brampton, Ontario, and a renovation inside an occupied office building. Covers approvals through handover. | Register (119 requirements, including a 21-item renovation / occupied-building module), Triggers (70 codes), Tickets (36 worker credentials), Tracker (pulls each requirement from the Register by ID; expiry and milestone flags; 90/60/30-day reminders) |
| [`operations/`](operations/) | **Facilities compliance calendar** for an occupied Ontario office: recurring OHSA, Fire Code, WHMIS and AODA duties | Calendar (30 recurring items), Register (33 obligations), inspection checklists |
| [`docs/how-to-use.md`](docs/how-to-use.md) | **Start here.** Step-by-step guide to the workbooks: pick triggers, filter the register, set up the tracker, read the flags | |
| [`examples/occupied-office-renovation.md`](examples/occupied-office-renovation.md) | **Worked example**: one floor of an occupied 1980s office renovated, from scope and triggers to tickets, tracker flags and handover | |
| [`docs/handover-map.md`](docs/handover-map.md) | **How construction becomes operations**: what each handover item becomes in the calendar | |
| [`docs/methodology.md`](docs/methodology.md) | How requirements were researched, verified and labelled | |
| [`docs/regulatory-sources.md`](docs/regulatory-sources.md) | Every source cited, grouped by authority | |
| [`docs/reminders-power-automate.md`](docs/reminders-power-automate.md) | **Expiry reminders by email and Outlook calendar**: at 90, 60 and 30 days before expiry, then daily when overdue (Microsoft 365) | |
| [`docs/testing.md`](docs/testing.md) | Workbook test log: formula, flag, reminder and trigger checks | |
| [`prompts/`](prompts/) | The investigation prompt that framed the research | |

Each workbook comes in two versions:
- **DEMO**: fictional data, so every flag shows.
- **TEMPLATE**: blank, ready to use.

## What makes it different

- **Who does what.** Each requirement shows who is *legally responsible*, who *coordinates* and who *provides the evidence*.
- **Register drives the Tracker.** Each Register item says whether it needs tracking and how many rows (per project, company, worker or event). Type its ID in the Tracker and the requirement fills in.
- **Applies only when triggered.** Requirements are linked to trigger codes, such as excavation over 1.2 m, a crane on site or 20+ workers. A project gets its own list, not a generic one.
- **Credentials classified correctly.** A government licence, a trade Certificate of Qualification, approved training and an employer's training record are never confused.
- **Statutory versus everything else.** Statutory duties, municipal processes, contract terms and best practice are kept separate.
- **Verification shown openly.** Each item shows how it was checked, and there is a sign-off column for confirming it against e-Laws.
- **Reminders that chase renewals.** Owners are emailed and sent Outlook calendar invitations at 90, 60 and 30 days before a ticket, clearance or permit expires, then emailed daily once it is overdue.
- **Built for the handover.** Fire safety plans, verification reports, elevator licences and test records feed straight into the operations calendar.

## Quick start

1. Read [`docs/how-to-use.md`](docs/how-to-use.md) (about 20 minutes).
2. Open `construction/…_DEMO.xlsx` and start with the **Tracker**. The status date is fixed, so you can see expired WSIB clearances, a blocking JHSC and expiring tickets.
3. Follow the [worked renovation example](examples/occupied-office-renovation.md) to see triggers, register, tickets and tracker used together on one job.
4. Read [`docs/handover-map.md`](docs/handover-map.md), then open `operations/…_DEMO.xlsx` to see the same building in operation.
5. For a real project, work in a copy of the TEMPLATE and confirm each item against the official source.

## Status (December 7, 2026)

| Part | Status |
|---|---|
| Construction register (Ontario, new commercial build) | Released. Two research passes |
| Renovation / occupied-building module | Released Dec 1, 2026. Asbestos, lead and mould; fire safety plan revision; fire protection impairments; temporary egress; occupant protection; shutdowns; infection control in health care settings |
| Register verification overall | 95 of 119 items checked against official text or guidance; 24 marked "confirm". Full link and citation review on Dec 7, 2026: 33 links replaced or corrected, zoning, energy and Fire Code citations fixed, defibrillator (AED) requirement added. Author sign-off under way (PRE-02, PRE-22 and MOB-05 signed) |
| Operations calendar (Ontario office) | Released. Reviewed Dec 7, 2026: every obligation links to the law; 24 of 33 checked against official text or guidance, 9 marked "confirm". Author sign-off under way (OHS-09 and WHM-03 signed) |
| Handover map | Released. The 4 operating duties it found have been added to the calendar |
| How-to guide and worked renovation example | Released Dec 2, 2026 |
| Register-to-Tracker link | Released Dec 2, 2026. "Track in Tracker?" column on the Register; the Tracker fills in each requirement from its Register ID |
| Name | Renamed Dec 7, 2026 from "Construction Compliance Intelligence" to Build-to-Operate Compliance Toolkit, to reflect both the construction and facilities sides |


## Known limitations

Read these before using the toolkit on a real project.

- **It is a screening aid, not a decision.** The register shows which Ontario requirements probably apply and where to read them. Your consultants, the building department, the fire department, MLITSD and the other authorities named still make the decisions that are theirs. It is not legal advice and does not replace professional or regulatory approval.
- **Many requirements are conditional.** Most items apply only when their trigger happens (a crane, excavation over 1.2 m, 20+ workers, asbestos to be disturbed). Choosing the triggers is a judgment about your project. A wrong choice gives a wrong list.
- **24 of the 119 register items are marked "confirm".** 12 come from reliable secondary sources and 12 are working citations not yet checked. Do not rely on them until they have been checked on e-Laws or the authority's own page. The other 95 were checked against official text or guidance between Nov 29 and Dec 7, 2026, but laws and guidance change, so re-check anything you act on.
- **Municipal processes differ.** Permits, road occupancy, noise hours and fire department procedures are based on Brampton and the Region of Peel. Other municipalities do things differently.
- **Scope limits.** Ontario commercial construction and office operations only. Residential-only rules, full demolition and most federal requirements are out of scope. Asbestos, lead and mould items point to the rules; they do not classify the work or replace a qualified consultant.
- **Testing so far.** All workbooks recalculate without errors in LibreOffice, and the tracker's flag, reminder, milestone and Register-lookup logic passed 30 test cases. In Microsoft Excel, the author has checked the construction Tracker (Register lookup, reminder text, Status dropdown, filters, flag colours, Register law links) and the operations calendar (status colours, reminder text, Register law links). The Power Automate reminder flow has not been tested yet. See [testing](docs/testing.md).
- **Fictional data.** The DEMO projects, companies, people and email addresses are invented.

## About

Built by **Adewole Samuel, PMP, CFM**. He is a certified project and facilities manager with 8+ years across construction delivery and facility operations. AI (Claude) helped with research drafting and building the workbooks. Each requirement shows its own verification status. In the construction register, 95 of 119 requirements have been checked against official Ontario legislation or government guidance. The other 24 are marked "confirm" and are being verified against e-Laws. The author records his own check of each item in the Register's "Confirmed on e-Laws" column. See the [methodology](docs/methodology.md).

**Disclaimer:** this is a professional reference and portfolio project, not legal advice. Regulations change and municipal processes differ. Confirm every requirement with the authority named before relying on it.

**Licence:** MIT
