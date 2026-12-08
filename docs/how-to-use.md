# How to use the Build-to-Operate Compliance Toolkit

This guide is for someone opening the workbooks for the first time: a project coordinator, site administrator, project manager or facility manager. It takes about 20 minutes to read with the DEMO file open beside it.

For a complete walk-through on one job, see the worked example: [renovating one floor of an occupied office](../examples/occupied-office-renovation.md).

> **Before you rely on anything:** the register is a screening aid. It tells you which Ontario requirements probably apply, who owns them and where to read them. It does not replace the law, your consultants or the authorities. Check every item marked "confirm" against the official source first. See [Known limitations](../README.md#known-limitations).

---

## 1. Which file to open

| You want to… | Open |
|---|---|
| See how it works, with every flag showing | `construction/…Register_DEMO.xlsx` |
| Use it on a real construction or renovation project | a **copy** of `construction/…Register_TEMPLATE.xlsx` |
| Track recurring duties in an occupied building | `operations/…Calendar_TEMPLATE.xlsx` (see [operations/README](../operations/README.md)) |

Use Microsoft Excel (desktop or Microsoft 365). The files were built and tested in LibreOffice; Excel testing is still pending (see [testing](testing.md)).

**Colour code in the Tracker:** yellow cells are for you to fill in. Grey cells calculate themselves. Do not type over grey cells.

## 2. The five tabs

| Tab | What it answers | You will mostly… |
|---|---|---|
| **README** | What the workbook is and how to read its labels | read it once |
| **Triggers** | Which conditions make a requirement apply? | decide Yes / No / To assess for your project |
| **Register** | What is required, why, who owns it, how to prove it, and does it need tracking? | filter it to your project |
| **Tickets** | Which worker licences, certificates and training are needed? | pick the ones your trades and roles need |
| **Tracker** | Which permits, clearances and tickets are expiring or holding up work? | update it every week |

---

## 3. Step by step

### Step 1: Describe the project

Write down, in a few lines, what you are building or changing: new build or renovation, occupied or vacant, size, trades, crew size, anything unusual (asbestos, a crane, work on the road). You will use this to answer the trigger questions.

### Step 2: Pick the triggers (Triggers tab)

Each row is a condition such as `EXCAVATION_1_2M`, `CRANE`, `OCCUPIED_BUILDING` or `WORKERS_20_PLUS`.

1. Read the **Meaning** column.
2. Decide for your project: **Yes**, **No** or **To assess**. You can add your own column for this.
3. The *New build scenario* and *Renovation scenario* columns show the answers for the two sample projects. Use them as a starting point, not as your answer.
4. The *Register items* column shows how many requirements each code switches on.

"To assess" means you do not know yet, for example whether mould is behind a wall. Keep a list of these and settle each one before the related work starts.

### Step 3: Filter the Register to your project (Register tab)

1. Turn on filters (they are already on the header row).
2. In the **Trigger code** column, tick the codes you marked Yes.
3. If you are not altering an existing building, you can also filter **Module** to "Core (all projects)".

What is left is your project's requirement list. For each item, read across:

| Column | What it tells you |
|---|---|
| **When required** | *Required – every project*, *Required when it applies* (its trigger has happened) or *Best practice / contractual* |
| **Track in Tracker?** | Whether it has a document, date or deadline to chase, and how many Tracker rows it needs (see Step 5) |
| **Legally responsible / Coordinates / Provides evidence** | Who carries the legal duty, who runs it day to day and who hands over the proof |
| **Authority** and **Law** | Who issues or enforces it, and the act, regulation and section |
| **Docs** | The evidence to keep on file |
| **Renewal** | Whether it expires and how often |
| **Risk** and **Commonly missed?** | Where projects get caught out, and the control |
| **Law link** | Opens the act or regulation itself (e-Laws), the 2024 Building Code compendium, or the municipal by-law. Use Ctrl + F with the section number from the Law column |
| **Other official source** | A plain-language guide, process page or form, where one helps |
| **Verification status** | How it was checked (see below) |

**Verification status:**
- *Checked: official text* or *Checked: official guidance*: checked against e-Laws, the Building Code or a government page during research (Nov 29 – Dec 1, 2026). Still re-check before you rely on it, because rules change.
- *Secondary source – confirm* or *Not verified – confirm*: **check it before you use it**.

**Where to read the law:** most Ontario acts and regulations are on e-Laws (ontario.ca/laws). Open the current version and use Ctrl + F for the section number. The exception is the **2024 Building Code**: its e-Laws page (O. Reg. 163/24) only adopts the Code by reference, so read the Code itself in the **2024 Building Code Compendium** on ontario.ca. When you have, put your initials and date in the **Confirmed on e-Laws** column.

### Step 4: Pick the tickets (Tickets tab)

Each row is a worker credential. The **When required** column says who needs it:

| Label | Meaning | Example |
|---|---|---|
| Required – all workers | Every worker on site | Basic OHS awareness |
| Required – by role | Only the person in that role | The appointed supervisor; the designated first aider |
| Required when doing the task | Only the worker doing that task | A plumber's Certificate of Qualification; a scissor-lift operator's training |

The **Credential type** column keeps different kinds of credential apart: a government licence, a trade Certificate of Qualification, government-approved training and an employer's own training record are not the same thing and are not interchangeable.

For compulsory trades (electrician, plumber, sheet metal, refrigeration, steamfitter, sprinkler fitter, hoisting engineer), check each worker's certificate or apprenticeship on the Skilled Trades Ontario public register.

### Step 5: Decide what goes into the Tracker

Not every Register item belongs in the Tracker. Filter your project's list by the **Track in Tracker?** column:

| Value | Meaning | Example | Tracker rows |
|---|---|---|---|
| Yes - one row | One permit, notice, plan or report for the project | Building permit, Notice of Project | 1 |
| Yes - one per company | Each contractor and subcontractor needs its own | WSIB clearance, insurance certificate | 1 per company |
| Yes - one per worker | Each worker doing the task needs their own | Working at heights, Certificate of Qualification | 1 per worker |
| Yes - one per event | Needed each time something happens | Each building inspection stage, each fire system shutdown, each formwork pour | 1 per event |
| No - day-to-day practice | A site rule checked on inspections; nothing to chase | Housekeeping, head protection, lockout | none |

The DEMO's new 4-storey office has 36 Tracker rows. A real project of that size usually needs more, mostly WSIB clearances and worker tickets as trades arrive.

### Step 6: Set up the Tracker

Start from a copy of the TEMPLATE.

1. **Delete the example row** (row 7, marked "EXAMPLE – delete this row").
2. **Status date (cell C3):** leave it blank to use today's date. Type a date only if you want to see the tracker "as of" another day. The DEMO has May 15, 2027 typed in so its flags never change.
3. **Milestones (columns Z to AB):** replace the sample names and dates with your project's key dates, such as *Mobilization*, *Abatement start*, *Fire system shutdown* or *Occupancy*. Items will be tied to these.
4. **Add one row per thing to chase:** each permit, notice, clearance and ticket. Fill in the yellow cells:

| Column | Enter |
|---|---|
| Register ID | The matching Register item, e.g. `MOB-03` for a WSIB clearance. The grey **Requirement** and **Verification** columns then fill in from the Register. "ID not found" means the ID is mistyped |
| Item | Your own short name, e.g. "WSIB clearance" or "Plumber CofQ" |
| Holder | Whose it is, e.g. "Sub A – Excavation" or "Worker 05" |
| Owner (role), Owner email | Who is responsible for getting it. The email is used for reminders |
| Status | Pick from the list: Not started · Applied / in progress · Issued / complete · Expired · N/A |
| Issued / completed | The date it was issued |
| Validity (months) **or** Expiry on document | Use *Expiry on document* if the document shows a date. Use *Validity* only when the law fixes it (e.g. 36 for working at heights) |
| Required before (milestone) | Pick the milestone it must be in place before |
| Evidence location | Where the document is filed, e.g. a SharePoint folder |

The template has 60 ready rows. If you need more, insert rows **inside** the table (right-click a row > Insert > Table Rows Above) so the grey formulas copy down, and check they did.

### Step 7: Read the flags

The **Flag** column sorts every row into one of these. The counts appear at the top of the sheet.

| Flag | What it means | What to do |
|---|---|---|
| **EXPIRED – RENEW NOW** | It has expired, or you set it to Expired | Renew it before the holder works again. Reminded daily |
| **BLOCKING – NEEDED NOW** | Not issued, and the milestone it is needed for is today or has passed | Fix first. Work may be held up |
| **RENEW – 30 / 60 / 90 DAYS** | Issued, expiring within that many days | Start the renewal. Reminders go out at exactly 90, 60 and 30 days |
| **DUE SOON <=30 DAYS** | Not issued, milestone within 30 days | Chase it this week |
| **VALID** | Issued, more than 90 days left | Nothing to do |
| **ON FILE** | Issued, does not expire | Nothing to do |
| **OPEN** | Not issued, milestone more than 30 days away (or none set) | Watch it |
| **ENTER DATE / ENTER STATUS** | Something is missing | Complete the row |
| **N/A** | Does not apply | Nothing |

**Milestone timing** shows, in words, how far the item's milestone is: "In 9 days", "Today", "Passed 12 days ago", or "Done" once the item is issued.

**Days to expiry** counts days from the status date to the expiry date. A negative number means it has already expired.

### Step 8: Keep it current

A 10-minute weekly routine:
1. Sort or filter by **Flag**. Deal with EXPIRED and BLOCKING first.
2. Update the **Status** of anything that moved this week.
3. When a renewal arrives, enter the new issue and expiry dates.
4. Add rows for new subcontractors and workers as they mobilize (the "one per company" and "one per worker" items).
5. If a "To assess" trigger is now settled, go back to the Register and add its items.

The flags and day counts recalculate every time you open the file (when C3 is blank).

### Step 9 (optional): Automatic reminders

The Tracker's data is an Excel table called `tblTracker`. A Microsoft 365 Power Automate flow can read it every morning and email each owner, with an Outlook calendar event, at 90, 60 and 30 days before expiry, then daily once overdue. The **Reminder stage**, **Send reminder today?** and **Reminder text** columns show exactly what the flow would send. Set-up steps: [reminders-power-automate.md](reminders-power-automate.md). The flow has not been tested yet.

### Step 10: Hand over to operations

When the project closes (Register items CLO-03, CLO-05, CLO-09 and, for renovations, REN-21), the records that keep recurring duties alive pass to the facility manager: the fire safety plan, fire alarm and sprinkler test reports, elevator licence, backflow test reports, the asbestos inventory. The [handover map](handover-map.md) shows where each one lands in the operations calendar.

---

## 4. Common mistakes

- **Using the DEMO for a real project.** Its status date is fixed, so the flags never move. Use the TEMPLATE.
- **Typing in grey cells.** That deletes the formula. Undo, or copy the formula from the row above.
- **Ticking every trigger.** The point is a shorter, project-specific list. "Just in case" ticks bury the items that matter.
- **Treating "confirm" items as settled.** They are leads, not answers.
- **Entering a validity period that the law does not set.** If the document has an expiry date, use it.
- **Leaving "To assess" open.** Decide it before the work it affects starts.

## 5. Where to go next

- [Worked example: occupied-office renovation](../examples/occupied-office-renovation.md)
- [Methodology](methodology.md): how requirements were researched and labelled
- [Regulatory sources](regulatory-sources.md): every source, by authority
- [Testing log](testing.md): what has and has not been tested
