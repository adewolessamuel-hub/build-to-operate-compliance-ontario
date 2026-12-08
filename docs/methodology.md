# Methodology: how requirements were researched and verified

**The guiding principle: regulatory accuracy comes before AI.** AI helped find, organize and draft requirements. Each requirement must trace back to legislation or an official source, and a person must confirm it before anyone relies on it.

## 1. Scope

| | Construction register | Operations calendar |
|---|---|---|
| Building | New 4-storey office, about 6,000 m², Brampton, Ontario, plus a renovation of one floor in an occupied 1980s office building (both fictional) | Mid-size Ontario office, 20+ workers (fictional) |
| Phase | Approvals through handover | Day-to-day operation |
| Regimes | OHSA and O. Reg. 213/91, Building Code Act and OBC 2024, Fire Code, Construction Act, environmental regulations, WSIB, ESA, TSSA, Skilled Trades Ontario, City of Brampton and Region of Peel | OHSA, Fire Code, WHMIS, AODA, first aid |
| Out of scope | Federal requirements (except PCB equipment), residential-only rules (HCRA, Tarion), full demolition | Lease-specific obligations, specialized systems |

The scope is deliberately narrow. One realistic scenario, done in depth, is more useful than a generic list for every project type.

## 2. Source hierarchy

Sources were used in this order of preference:

1. **Legislation on Ontario e-Laws** (statutes and regulations, with section numbers)
2. **The official Building Code compendium** and ministry pages (MLITSD, MMAH, MECP, Office of the Fire Marshal)
3. **Regulators and agencies:** WSIB, ESA, TSSA, Skilled Trades Ontario, Ontario One Call, RPRA
4. **Municipal sources:** City of Brampton, Region of Peel and Credit Valley Conservation by-laws and permit pages
5. **Recognized associations and law firms** (IHSA, WSPS, OAA, Hicks Morley, Cassels), labelled *secondary*

Vendor blogs and marketing pages were not used as evidence.

## 3. Research process

1. **Framing:** a structured investigation prompt (`prompts/compliance-investigation-prompt.md`) set out what to find: permits, OHS duties, worker credentials, contractor duties, fire, environment, inspections and closeout.
2. **First pass:** AI-assisted research (Claude) drafted the register, with sources gathered from the official pages above.
3. **Second pass:** a separate, deeper verification on November 29, 2026 checked every item that was not yet confirmed. It produced 15 corrections and 7 new requirements. Examples:
   - Ontario has no Fire Code fire safety plan for construction sites.
   - The EASR dewatering registration has had no upper limit since July 1, 2025.
   - Annual holdback release has been mandatory since January 1, 2026.
4. **Labelling:** each item is tagged with how it was checked (see section 4) and whether it is statutory, a municipal process, a contractual requirement or best practice.
5. **Third pass:** on December 1, 2026, the renovation / occupied-building module (21 items) was researched. Fire Code articles 1.1.1.1, 2.7.1.7 and 2.8.2.1 were read on e-Laws. Check them against the 2026 consolidation.
6. **Human sign-off:** the author confirms each item against e-Laws and initials the *Confirmed on e-Laws* column.

## 4. Verification levels

| Level | Meaning | Use |
|---|---|---|
| **Checked: official text** | The section was read on e-Laws or in the official Building Code compendium | Reliable as of the date shown |
| **Checked: official guidance** | Read on an official government, municipal or agency page | Reliable for the process. Confirm section numbers in the law itself |
| **Secondary source – confirm** | From a law firm or safety association, or the regulation was not re-read | Confirm before relying on it |
| **Not verified – confirm** | A working citation only | Confirm before relying on it |

Construction register status (Dec 7, 2026, 119 items):
- 47 items checked against official text
- 48 checked against official guidance
- 12 secondary
- 12 not verified

### Law links (Dec 7, 2026)

Each Register item now links to the law itself, not to a guide about it, so section numbers can be checked with Ctrl + F. Guides, forms and process pages moved to a second column, "Other official source".

### Link and citation review (Dec 7, 2026)

A third research pass opened the source link of every Register item and checked citations against official text. It found 16 links to the wrong page, 10 secondary sources where an official page exists, 6 links to draft or proposed text (mostly the Fire Marshal's "Proposed Changes" PDF) and 1 broken legacy link. Fixes applied:
- **Zoning (PRE-01):** Brampton's new Zoning By-law 14-2026 is under appeal; both it and By-law 270-2004 apply, the more restrictive provision prevailing.
- **Energy (PRE-23):** the requirement is Article 12.2.1.2(2) of the 2024 Code, not 12.2.1.1 (Reserved); CO2e is Article 12.2.2.1.
- **Fire Code items** (MOB-18, ACT-06, SPW-14, INS-10, CLO-05) now point to the Fire Code in force or the Fire Marshal's communiqué, not the draft. Ontario sets no fixed fire-watch duration for hot work.
- **Wrong regulation links fixed:** gas (SPW-09), confined spaces (SPW-12), WHMIS (MOB-20), accessibility (CLO-07).
- **New item MOB-24:** defibrillator on projects with 20 or more workers (O. Reg. 213/91 s.27.1, in force Jan 1, 2026).
- Statuses were raised only where the official text or page was actually read, and lowered where an item's only support was a secondary source. Items the review did not reopen kept their earlier status.
- Where the Fire Code page on e-Laws was too long to read in full (Section 5.17, Section 6.10), the item stays marked "confirm" or cites the Fire Marshal's guidance.

## 5. How "when required" is decided

Every requirement has a **trigger code**, such as `EXCAVATION_1_2M`, `CRANE` or `WORKERS_20_PLUS`. A requirement applies when its trigger applies to the project. If a trigger never occurs, the item is N/A. It is not optional.

- **Register:** *Required – every project* or *Required when it applies*
- **Tickets:**
  - *Required – all workers*
  - *Required – by role* (for example the appointed supervisor or the designated first aider)
  - *Required when doing the task* (the individual worker who does the task)

The trigger dictionary is the logic a future web app would use to generate a project's requirement list.

## 6. Keeping it current

- Each item carries the date it was last researched. Re-check items every quarter, and whenever e-Laws shows an amendment.
- **Watch list of upcoming changes that affect a 2027–2028 build:**
  - Jan 1, 2027: O. Reg. 117/26 elevating work platforms; excess soil landfilling restriction
  - July 1, 2027: Type 2 head protection where there is a side-impact hazard
  - Fire Code O. Reg. 303/25: content not yet reviewed
- **Known conflict:** Brampton's construction curfew is 7 pm in the by-law text and 9 pm in City news releases. The register follows the by-law.

## 7. Limitations

This is a professional reference and portfolio project, not legal advice. Municipal processes differ outside Brampton and Peel. Confirm every item with the authority named before relying on it. To report an error, open a GitHub issue with the item ID and the source.
