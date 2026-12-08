# Worked example: renovating one floor of an occupied office

This example takes one fictional job from scope to handover through the construction register. It is the quickest way to learn how the workbook is meant to be used. The guide [`docs/how-to-use.md`](../docs/how-to-use.md) explains each tab; this page shows them working together.

> **Use it as a screening aid.** The register points to the rules that probably apply and where to read them. It does not decide them. Every item marked **Confirm** below must be checked against the official source before anyone relies on it, and the consultants and authorities named still make the calls that are theirs to make.

## 1. The job

| | |
|---|---|
| Building | Fictional 5-storey office building in Brampton, Ontario, built in 1985. Sprinklered, with a fire alarm system and an approved fire safety plan. The owner has an asbestos survey and an asbestos management program. |
| Work area | All of Level 3, about 1,500 m². Floors 1, 2, 4 and 5 stay occupied throughout. |
| Scope | Interior demolition; new steel-stud partitions; new lighting, power and data; HVAC upgrade (new ductwork and VAV boxes; two old A/C units removed); washroom renovation; new ceiling grid and tiles; sprinkler heads and fire alarm devices relocated to suit the new layout. |
| Parties | Owner and property manager; Northgate Builders as general contractor and constructor; trade subcontractors; an abatement subcontractor; an architect and engineers. All fictional. |
| Contract | Stipulated price, signed December 2026, well over $50,000. About 16 weeks on site. |
| Crew | Peaks at about 15 workers. |

**Two things make this job different from the new build.**
1. **The ceiling tiles are asbestos-containing.** The owner's survey lists them, and every tile on Level 3 comes down. That makes the asbestos survey, the classification of the work and the abatement plan the first things to settle, before tender and before mobilization.
2. **Compulsory trades work beside occupied floors.** The plumber, electricians, refrigeration mechanics and sprinkler fitters must hold a Certificate of Qualification or be registered apprentices. Their certificates are checked on the Skilled Trades Ontario public register and tracked for renewal like any permit.

## 2. Pick the triggers

Open the **Triggers** tab. For each code decide Yes, No or To assess for **this** job.

Your answers can differ from the tab's *Renovation scenario* column. That column is a broad screen for the renovation module; this is one specific, smaller job. Here, for example, the crew never reaches 20, so `WORKERS_20_PLUS` is No.

**Yes (24 codes)**

| Trigger code | Why it applies here |
|---|---|
| `ALWAYS` | Any construction project |
| `PERMIT_WORK` | New partitions, washroom and fire protection changes need a building permit |
| `PART3_DESIGN` | A 5-storey office is a Part 3 building |
| `NOP_THRESHOLD` | Contract value is well over $50,000 |
| `CONTRACT_2026_PLUS` | Contract signed in December 2026 |
| `EXISTING_BUILDING` | Alteration of a 1985 building |
| `OCCUPIED_BUILDING` | Tenants stay on floors 1, 2, 4 and 5 |
| `ACM_PRESENT` | The building's asbestos survey lists the Level 3 ceiling tiles |
| `ACM_DISTURB` | Every ceiling tile on Level 3 comes down |
| `WORKERS_5_PLUS` | Peak crew about 15 |
| `WORKERS_6_PLUS` | Peak crew about 15 |
| `WORKERS_6_19` | Peak crew about 15, so a health and safety representative rather than a joint committee |
| `ENCLOSED_STOREYS` | The work floor is an enclosed storey |
| `HAZ_PRODUCTS` | Adhesives, sealants, solvents and firestop products |
| `SILICA_DUST` | Core drilling the slab for new washroom drains |
| `HOT_WORK` | Soldering copper pipe for the washrooms |
| `EWP` | Scissor lifts for ceiling work |
| `ELECTRICAL` | New lighting, power and data circuits |
| `COMPULSORY_TRADES` | Electricians, plumbers, sheet metal workers, refrigeration mechanics, sprinkler fitters |
| `REFRIGERANT_WORK` | Two old floor-level A/C units are removed |
| `FIRE_ALARM_SPRINKLER` | The building has a fire alarm and sprinklers |
| `FIRE_SYSTEM_SHUTDOWN` | Sprinkler zone drained to move heads for the new ceiling |
| `FIRE_SYSTEM_ALTERED` | Sprinkler heads and fire alarm devices relocated |
| `EGRESS_AFFECTED` | The Level 3 corridor to the east stair is inside the work area |

**To assess (decide before the related work starts)**

| Trigger code | What decides it |
|---|---|
| `ASBESTOS_TYPE3` | The abatement consultant classifies the operation under O. Reg. 278/05 from the method and the material. Do not guess it. |
| `LEAD_DISTURB` | Depends on whether the survey found lead in paint on the walls being demolished. |
| `MOULD_FOUND` | Depends on what is found behind the washroom walls. Plan a stop-and-assess step. |
| `PCB_EQUIPMENT` | Check the labels on the old light fixture ballasts before disposal. |
| `INTEGRATED_SYSTEMS` | New air handling may be tied to the fire alarm (fan shutdown). Ask the engineer. |
| `OCCUPANCY` | Ask the building department whether the renovated floor needs a permit to occupy or only final inspections. |
| `FALL_HAZARD` | Depends on the work methods. Lift work is covered by the EWP items. |
| `FALL_PROTECTION_USE` | Only if any worker will wear a harness or use travel restraint. |
| `OPIOID_RISK` | Employer's own risk assessment. |

**No (examples)**

| Trigger code | Why not |
|---|---|
| `WORKERS_20_PLUS` | Peak crew is about 15, so no joint health and safety committee and no 20+ worker items |
| `PUBLIC_WAY / CITY_ROW_WORK` | Deliveries use the loading dock; nothing on the sidewalk or road |
| `SITE_TRAILERS` | Site office is a vacant suite on Level 3 |
| `TEMP_HEAT` | The building is heated |
| `GAS` | No gas piping or appliances in scope |
| `HEALTHCARE_FACILITY` | No clinic tenants. If a tenant were a clinic, switch this to Yes and CSA Z317.13 applies |
| `ELEVATOR_ALTERATION` | Elevators are not touched |
| `All site-work codes (EXCAVATION, CRANE, DEWATER, EXCESS_SOIL, NEW_SERVICES and so on)` | No work outside the building |

## 3. Filter the Register

On the **Register** tab, filter the **Trigger code** column to the Yes codes. (Use *Text Filters > Contains* if you type them one at a time: one item, CLO-06, carries two codes.)

That gives **64 of the 119 requirements**. Another **9** wait on the "To assess" codes.

| Phase | Items |
|---|---|
| 1. Pre-construction | 14 |
| 2. Mobilization | 18 |
| 3. Active construction | 11 |
| 4. Specialized work | 7 |
| 5. Inspections | 6 |
| 6. Completion and handover | 8 |

**17 of the 64** are marked **Confirm** in the verification column. Check those on e-Laws or the authority's page first, and record your check in the Register's *Confirmed on e-Laws* column.

### The filtered list

"Module" shows whether the item comes from the core register or the renovation module. Items marked † are written for new buildings and need adapting; see the notes after the table.

| ID | Module | Requirement | Trigger | Track in Tracker? | Verification |
|---|---|---|---|---|---|
| **1. Pre-construction** | | | | | |
| PRE-08 | Core | Design by architect and professional engineer; designer qualifications | `PART3_DESIGN` | Yes: one row | **Confirm** |
| PRE-09 † | Core | Retain architect and P.Eng for general review during construction | `PART3_DESIGN` | Yes: one row | Official text |
| PRE-10 | Core | Building permit (full, staged or conditional) | `PERMIT_WORK` | Yes: one row | Official text |
| PRE-11 | Core | Designated substances determination and list to bidders | `ALWAYS` | Yes: one row | **Confirm** |
| PRE-12 | Core | Name the constructor in the contract | `ALWAYS` | Yes: one row | Official guidance |
| PRE-20 | Core | Construction Act compliance: 10% holdback, prompt payment, adjudication | `ALWAYS` | No | **Confirm** |
| PRE-21 | Core | Insurance certificates: general liability, builder's risk / course of construction, auto, professional liability | `ALWAYS` | Yes: one per company | Official guidance |
| PRE-22 | Core | Contractor prequalification: H&S policy, violence and harassment policy, safety record | `ALWAYS` | Yes: one per company | Official text |
| PRE-23 † | Core | Energy efficiency compliance (Part 3 building) | `PART3_DESIGN` | Yes: one row | Official text |
| REN-01 | Renovation | Apply OBC Part 11 (Renovation): classify the work as basic or extensive renovation and document any compliance alternatives | `EXISTING_BUILDING` | Yes: one row | Official guidance |
| REN-02 | Renovation | Hazardous building materials survey of the work area (asbestos, lead, mercury, silica, PCBs, mould) before tender | `EXISTING_BUILDING` | Yes: one row | Official guidance |
| REN-03 | Renovation | Keep the building's asbestos management program current; inform contractors and occupants | `ACM_PRESENT` | Yes: one row | Official guidance |
| REN-09 | Renovation | Revise the building's fire safety plan before work starts: temporary measures for occupants and for fire hazards created by the work | `OCCUPIED_BUILDING` | Yes: one row | Official text |
| REN-20 | Renovation | Barrier-free (Section 3.8) upgrades triggered by an extensive renovation | `EXISTING_BUILDING` | Yes: one row | Official text |
| **2. Mobilization** | | | | | |
| MOB-01 | Core | Notice of Project (NOP) to MLITSD | `NOP_THRESHOLD` | Yes: one row | Official guidance |
| MOB-02 | Core | Registration of constructor and every employer | `ALWAYS` | Yes: one per company | Official text |
| MOB-03 | Core | WSIB clearance certificate for every contractor and subcontractor | `ALWAYS` | Yes: one per company | Official guidance |
| MOB-04 | Core | Constructor's posted notice (name, head office, nearest MLITSD office; JHSC/HSR names) | `ALWAYS` | Yes: one row | Official text |
| MOB-05 | Core | OHSA copy, ministry poster and employer H&S policy posted | `ALWAYS` | Yes: one row | Official text |
| MOB-06 | Core | Written emergency procedures, reviewed with JHSC/HSR and posted; two-way emergency communication | `ALWAYS` | Yes: one row | Official text |
| MOB-07 | Core | Appoint a competent supervisor; weekly inspection of equipment, supports and access | `WORKERS_5_PLUS` | Yes: one row | Official text |
| MOB-08 | Core | Basic OHS awareness training for workers and supervisors | `ALWAYS` | Yes: one per worker | Official text |
| MOB-09 | Core | Health and safety representative (HSR) | `WORKERS_6_19` | Yes: one row | Official guidance |
| MOB-16 | Core | Toilets and clean-up facilities sized to worker count | `ALWAYS` | No | Official text |
| MOB-17 | Core | First aid kit, trained first aider and posted first aid poster | `ALWAYS` | Yes: one per worker | Official text |
| MOB-18 † | Core | Fire protection while the building is under construction (no Fire Code construction-site fire safety plan for new buildings) | `ALWAYS` | No | **Confirm** |
| MOB-19 | Core | Site-specific safety plan, hazard assessment and worker orientation | `ALWAYS` | Yes: one row | **Confirm** |
| MOB-20 | Core | WHMIS labels, safety data sheets and worker education | `HAZ_PRODUCTS` | Yes: one per worker | **Confirm** |
| MOB-22 | Core | Washroom cleaning records | `ALWAYS` | No | Official guidance |
| REN-12 | Renovation | Separate the work from occupants: hoarding, dust partitions, negative air where needed, controlled access and signage | `OCCUPIED_BUILDING` | Yes: one row | Official text |
| REN-13 | Renovation | Plan and approve shutdowns (electrical, mechanical, water, fire systems, elevators) with the building operator; give occupants advance notice | `OCCUPIED_BUILDING` | Yes: one per event | Official text |
| REN-14 | Renovation | Construction emergency procedures aligned with the building's fire safety plan and evacuation | `OCCUPIED_BUILDING` | Yes: one row | Official text |
| **3. Active construction** | | | | | |
| ACT-03 | Core | Monthly workplace inspection by JHSC worker member or HSR | `WORKERS_6_PLUS` | No | **Confirm** |
| ACT-04 † | Core | Fire extinguishers on each storey and near hazards; monthly inspection; standpipes within two storeys of top work level | `ENCLOSED_STOREYS` | No | Official text |
| ACT-06 | Core | Hot work precautions: permit system and fire watch | `HOT_WORK` | No | **Confirm** |
| ACT-07 | Core | Dust control and silica exposure | `SILICA_DUST` | Yes: one per worker | **Confirm** |
| ACT-08 | Core | Head protection; Type 2 headwear where side-impact hazard exists | `ALWAYS` | No | Official text |
| ACT-09 | Core | Report fatalities, critical injuries, occupational illness and prescribed incidents | `ALWAYS` | No | Official guidance |
| ACT-10 | Core | Housekeeping, access, stairs and ladders | `ALWAYS` | No | Official text |
| ACT-15 | Core | Spill prevention and reporting | `ALWAYS` | No | Official text |
| ACT-17 | Core | Mandatory annual holdback release | `CONTRACT_2026_PLUS` | Yes: one per event | **Confirm** |
| REN-10 | Renovation | Fire protection shutdowns (impairments): notify the fire department and occupants; put alternative measures such as a fire watch in place | `FIRE_SYSTEM_SHUTDOWN` | Yes: one per event | Official text |
| REN-11 | Renovation | Keep exits and means of egress usable; provide signed temporary egress routes when exits are affected | `EGRESS_AFFECTED` | No | Official text |
| **4. Specialized work** | | | | | |
| SPW-06 | Core | Elevating work platforms (scissor and boom lifts): new regulation | `EWP` | Yes: one per worker | Official text |
| SPW-07 | Core | Electrical work by licensed electrical contractor; ESA notification and inspections | `ELECTRICAL` | Yes: one per company | Official guidance |
| SPW-08 | Core | Lockout/tagout and energized work controls | `ELECTRICAL` | No | Official text |
| SPW-11 | Core | Only certified tradespeople or registered apprentices in compulsory trades | `COMPULSORY_TRADES` | Yes: one per worker | Official guidance |
| SPW-13 | Core | Welding and cutting: cylinders and housekeeping | `HOT_WORK` | No | Official text |
| REN-05 | Renovation | Asbestos work procedures by operation type (1, 2, 3); enclosure and clearance air testing after indoor Type 3 work | `ACM_DISTURB` | Yes: one row | Official guidance |
| REN-17 | Renovation | Refrigerant recovery by certified persons during HVAC replacement | `REFRIGERANT_WORK` | Yes: one per worker | **Confirm** |
| **5. Inspections** | | | | | |
| INS-01 | Core | Permit posted on site; certified drawings on site | `PERMIT_WORK` | No | Official text |
| INS-02 | Core | Notify the CBO at each mandatory stage; inspection within 2 days | `PERMIT_WORK` | Yes: one per event | Official text |
| INS-03 † | Core | General review reports from architect and P.Eng to CBO | `PART3_DESIGN` | Yes: one row | Official text |
| INS-04 | Core | ESA inspections and Certificate of Acceptance; authorization to the distributor to connect | `ELECTRICAL` | Yes: one row | Official guidance |
| INS-06 † | Core | Fire alarm verification and sprinkler / standpipe acceptance tests | `FIRE_ALARM_SPRINKLER` | Yes: one row | Official text |
| REN-15 | Renovation | Re-verify altered fire alarm devices and circuits (CAN/ULC-S537) and test altered sprinkler work before the area is reoccupied | `FIRE_SYSTEM_ALTERED` | Yes: one row | **Confirm** |
| **6. Completion and handover** | | | | | |
| CLO-01 | Core | Certificate of substantial performance; publication; lien period | `ALWAYS` | Yes: one row | **Confirm** |
| CLO-02 | Core | Holdback release and finishing holdback | `ALWAYS` | Yes: one row | **Confirm** |
| CLO-03 † | Core | As-built drawings, O&M manuals, warranties, commissioning reports, FM training | `ALWAYS` | Yes: one row | **Confirm** |
| CLO-04 † | Core | Fire safety plan for the occupied building approved by the Chief Fire Official | `FIRE_ALARM_SPRINKLER` | Yes: one row | **Confirm** |
| CLO-05 | Core | Baseline life-safety test records handed to FM | `FIRE_ALARM_SPRINKLER` | Yes: one row | Official text |
| CLO-09 | Core | Close all permits and hand compliance to operations | `ALWAYS` | Yes: one row | **Confirm** |
| REN-06 | Renovation | Asbestos work report for each Type 2 / Type 3 worker | `ACM_DISTURB` | Yes: one per worker | Official text |
| REN-21 | Renovation | Update building records after the renovation: fire safety plan, asbestos inventory, as-builts, life-safety test records | `OCCUPIED_BUILDING` | Yes: one row | Official guidance |

**† Adapt these to a renovation:**

- **PRE-23:** Written for new buildings. Ask the designer which energy rules apply to the replaced HVAC and lighting.
- **CLO-04:** The building already has an approved fire safety plan. Here this means getting the revised plan (REN-09) accepted and the final version back on file.
- **MOB-18:** Its note about no construction-site fire safety plan is for new buildings. Here the building's own fire safety plan applies and is revised under REN-09; the construction fire protection duties still apply.
- **ACT-04:** Written for buildings under construction. Applied here to the Level 3 work area.
- **INS-06:** Applies to the altered sprinkler zone, not the whole building.
- **CLO-03:** Limit to the Level 3 systems that changed.
- **PRE-09:** Confirm with the architect the scope of general review needed for this alteration.
- **INS-03:** Goes with PRE-09.

**Waiting on "To assess":**

| ID | Requirement | Decided by |
|---|---|---|
| MOB-23 | Naloxone kit and trained worker | `OPIOID_RISK` |
| REN-04 | Advance notice to the MLITSD inspector before Type 3 asbestos work (and before glove-bag removal of 1 m2 or more of insulation) | `ASBESTOS_TYPE3` |
| ACT-01 | Fall protection hierarchy; written rescue procedures before fall arrest or nets | `FALL_HAZARD` |
| ACT-02 | Working at heights training (CPO-approved provider) | `FALL_PROTECTION_USE` |
| REN-07 | Lead-containing paint and materials: classify the work and set controls | `LEAD_DISTURB` |
| REN-08 | Mould found behind finishes: stop, contain, assess and remediate | `MOULD_FOUND` |
| REN-18 | PCB-containing equipment (older light ballasts, transformers): identify and dispose of correctly | `PCB_EQUIPMENT` |
| INS-08 | Occupancy permit / permission to occupy | `OCCUPANCY` |
| INS-10 | Integrated fire protection and life safety systems testing (CAN/ULC-S1001) | `INTEGRATED_SYSTEMS` |

### The asbestos thread

The ceiling tiles drive five linked items. Settle them in this order.

1. **REN-02 Hazardous materials survey of the work area, before tender.** Update the existing survey for Level 3 so the tender documents carry it. The register's law column cites OHSA s.30 and O. Reg. 278/05: the owner must identify the material to be disturbed, or treat it as asbestos-containing, before tendering or arranging the work.
2. **REN-03 Asbestos management program.** The owner keeps it current and tells contractors what is where.
3. **REN-05 Work procedures by operation type.** The abatement consultant classifies the removal (Type 1, 2 or 3) and writes the procedures. This example does not guess the type: the classification depends on the method and the material, and it is the consultant's call under the regulation.
4. **REN-04 Advance notice to MLITSD**, only if the work is Type 3 (this is why `ASBESTOS_TYPE3` is "To assess"). It brings in the Type 3 worker and supervisor training tickets.
5. **REN-06 Asbestos work report** for each Type 2 or Type 3 worker. If the work is indoor Type 3, REN-05 also covers clearance air testing inside the enclosure.

### The accessibility thread

REN-20 decides whether the new floor has to meet the barrier-free rules in Section 3.8 of the Building Code. Under Article 11.3.3.2, this job is an **extensive renovation**: the old partitions and ceilings are removed and new ones installed. If Level 3 is let as one suite, it meets all three conditions in Sentence 11.3.3.2(2): new interior walls, more than 300 m², and a floor reached by a passenger elevator. **Full Section 3.8 then applies to the suite**: barrier-free path of travel, entrances, washrooms and the rest. If the floor is split into smaller suites, only the specific Section 3.8 sentences in 11.3.3.2(3) apply to each. Where full compliance is impracticable, Article 11.5.1.1 lets the chief building official accept a compliance alternative. The architect settles this at design stage, before the permit application.

### The occupied-building thread

REN-09 (revise the fire safety plan before work starts), REN-10 (notify the fire department and occupants during sprinkler or alarm shutdowns, with a fire watch), REN-11 (keep exits usable), REN-12 (separate the work from occupants), REN-13 (agree shutdowns) and REN-14 (align the construction emergency procedures with the building's plan) all exist because tenants stay in the building. REN-15 then re-verifies the relocated fire alarm devices and sprinkler work before the floor is handed back.

## 4. Pick the tickets

From the **Tickets** tab, the credentials this job needs:

| Ticket | When required | Who needs it on this job |
|---|---|---|
| Basic OHS awareness - worker | Required - all workers | Every worker |
| Basic OHS awareness - supervisor | Required - by role | Every supervisor |
| Competent supervisor | Required - by role | The appointed site supervisor |
| First aid / CPR | Required - by role | The designated first aider on each shift |
| Professional engineer / architect | Required - by role | The design professionals |
| WHMIS worker education | Required when doing the task | Workers using or near the adhesives, solvents and sealants |
| Mobile elevating work platform operator | Required when doing the task | Scissor lift operators |
| EWP make/model familiarization | Required when doing the task | Operators on a model their training did not cover |
| Electrician - construction and maintenance | Required when doing the task | Electricians |
| Electrical contractor licence (LEC) | Required - by role | The electrical subcontractor's business |
| Master electrician licence (designated) | Required - by role | The person the LEC designates |
| Plumber | Required when doing the task | Plumbers on the washroom work |
| Sheet metal worker | Required when doing the task | Ductwork installers |
| Refrigeration and air conditioning systems mechanic | Required when doing the task | Mechanics removing the A/C units |
| Refrigerant handling certificate | Required when doing the task | Whoever recovers the refrigerant |
| Sprinkler and fire protection installer | Required when doing the task | Fitters relocating sprinkler heads |
| Fire alarm technician | Required when doing the task | Whoever verifies the relocated devices |
| Fire watch | Required when doing the task | Persons on fire watch during impairments or hot work |
| Asbestos instruction (Type 1 / Type 2) | Required when doing the task | Workers in Type 1 or Type 2 operations |
| Asbestos abatement worker (Type 3) | Required when doing the task | Only if the consultant classifies the work as Type 3 |
| Asbestos abatement supervisor (Type 3) | Required when doing the task | Only if the work is Type 3 |
| Respirator fit test | Required when doing the task | Anyone wearing a tight-fitting respirator (abatement, silica) |
| Working at heights | Required when doing the task | Only if anyone uses fall protection equipment |

Not needed on this job: crane, hoisting, traffic control, heavy equipment, gas technician, elevating device mechanic, excess soil qualified person, JHSC certified member.

## 5. Load the Tracker

**49 of the 64 items** go into the Tracker; the other 15 do not. Filter the Register's **Track in Tracker?** column to the "Yes" values: those have a document, date or deadline to chase. "No" items are site rules (housekeeping, head protection, lockout) checked on inspections. The column also says how many rows to add: one row, one per company (each WSIB clearance), one per worker (each certificate) or one per event (each shutdown).

In a copy of the TEMPLATE:
1. Put the job's milestones in the **Milestones** list (columns Z to AB).
2. Add one row for each permit, notice, clearance and ticket you need to chase. Type its **Register ID**: the requirement and its verification status fill in from the Register. Give the row a short name, then enter its status, any dates and the milestone it is needed before.
3. Set the status date. Leave it blank to use today's date.

The rows below were entered into the real TEMPLATE with a status date of **January 20, 2027**. The flags and reminders are what the workbook calculated, not typed in.

**Milestones:** Tenant notice issued (Jan 18, 2027) · Contractor mobilization (Feb 1) · Asbestos abatement start (Feb 8) · Sprinkler and fire alarm shutdown (Mar 15) · Tenant move-in (May 17).

| Register ID | Item | Holder | Status | Milestone timing | Flag | Reminder today? |
|---|---|---|---|---|---|---|
| REN-02 | Hazardous materials survey update - Level 3 | Owner (fictional) | Issued / complete | Done | ON FILE | No |
| REN-13 | Shutdown schedule agreed with property manager | Northgate Builders (GC) | Not started | Passed 2 days ago | BLOCKING - NEEDED NOW | No |
| PRE-10 | Building permit (Part 11 alteration) | Owner (fictional) | Applied / in progress | In 12 days | DUE SOON <=30 DAYS | No |
| MOB-01 | Notice of Project to MLITSD | Northgate Builders (GC) | Not started | In 12 days | DUE SOON <=30 DAYS | No |
| REN-09 | Revised fire safety plan for the construction period | Owner (fictional) | Applied / in progress | In 12 days | DUE SOON <=30 DAYS | No |
| MOB-03 | WSIB clearance | Sub E - Electrical | Issued / complete | Done | EXPIRED - RENEW NOW | Yes - overdue (daily) |
| MOB-03 | WSIB clearance | Sub F - Abatement | Issued / complete | Done | RENEW - 60 DAYS | Yes - 60-day |
| REN-05 | Asbestos abatement plan and procedures | Sub F - Abatement | Applied / in progress | In 19 days | DUE SOON <=30 DAYS | No |
| SPW-11 | Plumber CofQ (306A) | Worker 05 (Sub G - Plumbing) | Issued / complete | Done | RENEW - 30 DAYS | Yes - 30-day |
| SPW-06 | EWP operator training | Worker 02 (Sub E) | Issued / complete | Done | VALID | No |
| REN-10 | Fire department and occupant notice for the impairment | Owner (fictional) | Not started | In 54 days | OPEN | No |
| REN-15 | Fire alarm re-verification (CAN/ULC-S537) | Sub H - Fire alarm | Not started | In 117 days | OPEN | No |

**How to read it on January 20:**
- **BLOCKING:** the shutdown schedule (REN-13) should have been agreed before the tenant notice went out two days ago. Fix this first.
- **EXPIRED:** the electrical subcontractor's WSIB clearance ran out on January 15. Get a new one before they return to site. Its owner gets an email every day until it is renewed.
- **DUE SOON:** the permit, the Notice of Project, the revised fire safety plan and the abatement plan are all needed before mobilization or abatement in the next 3 weeks.
- **RENEW - 30 / 60 DAYS:** the plumber's certificate and the abatement subcontractor's WSIB clearance reach a reminder point today, so their owners get an email and an Outlook calendar event (see [reminders guide](../docs/reminders-power-automate.md)).
- **ON FILE / VALID:** done; nothing to chase.
- **OPEN:** the shutdown notice and fire alarm re-verification are not urgent yet. They become DUE SOON 30 days before their milestones.

## 6. Hand over to operations

At handover the renovation changes records that the facility manager keeps using. **REN-21** (update building records) and **CLO-09** (close permits and hand over) point to these:

| Construction record | What it becomes in the [operations calendar](../operations/) |
|---|---|
| Revised fire safety plan, final version | The building's current fire safety plan; staff training and drills follow it |
| Fire alarm re-verification and sprinkler test reports | Baseline for the annual fire alarm and sprinkler inspections |
| Asbestos clearance report and updated survey | The asbestos management program and its periodic reinspection |
| New washroom fixtures, backflow device if one was added | Added to maintenance and testing schedules |
| HVAC equipment list and refrigerant records | Added to the HVAC maintenance plan |

See [`docs/handover-map.md`](../docs/handover-map.md) for the full map.

## What this example does not do

- It does not classify the asbestos work, set exposure limits or state area thresholds. Those come from O. Reg. 278/05 and the abatement consultant.
- It does not replace the permit review, the designers' judgment or the authorities' decisions.
- It is one fictional job. A different building, scope or municipality changes the triggers.

*Generated from the same data that builds the workbooks, so the item list matches the Register (Version 3.1, Dec 2, 2026).*
