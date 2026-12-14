# Signal pack: Construction and skilled trades

**For:** firms placing craft workers and skilled trades (electricians, plumbers, HVAC techs, carpenters, pipefitters, ironworkers, heavy equipment operators), site management (project managers, superintendents, estimators, safety managers) and facilities maintenance staff, across commercial, residential, infrastructure, heavy civil, energy, solar and utility construction.
**Why this vertical:** work is won project by project, so demand follows public events (awards, permits, groundbreakings, funding), and skilled trades are short in most markets.
**Firm types this suits best:** 1. Temp and high-volume staffing (craft labor and crews), 3. Contingent perm agency (PMs, supers, estimators, safety), 2. Contract staffing (project-length site roles), 7. RPO and project recruitment (megaproject ramps).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Electrician (journeyman, apprentice, master), electrical helper, lineman
- Plumber, pipefitter, steamfitter, welder, sprinkler fitter
- HVAC technician, HVAC installer, refrigeration tech, building engineer
- Carpenter, drywall finisher, ironworker, concrete finisher, general laborer
- Heavy equipment operator, crane operator, CDL driver (dump, lowboy)
- Project manager, superintendent, assistant superintendent, foreman, estimator, scheduler
- Safety manager, site safety officer, QA/QC inspector
- Facilities maintenance technician, maintenance supervisor, solar installer

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A trade or site-management role open 30+ days, or reposted. Supers, estimators and licensed electricians often sit open for months | A |
| A2 | **Volume or crew hiring** | 3+ open roles in the firm's titles at one contractor in the same metro, or one posting for several workers ("hiring 10 journeyman electricians") | A |
| A3 | **Urgency language** | "immediate start", "start Monday", "per diem", "travel pay", "overtime available", "50+ hours", "sign-on bonus", "tool allowance", "manpower needed" | A |
| A4 | **Project-driven demand** | Posting names a project or site, or a public job: "data center project", "hospital project in [city]", "duration of project", "shutdown/turnaround", "prevailing wage", "Davis-Bacon", "certified payroll" | A |
| B1 | **Project award** | News or public record: contractor won a bid or was selected as GC, CM or design-build team | B · growth |
| B2 | **Groundbreaking or big permit** | "breaks ground", "topping out", or a large commercial building permit filed in the territory | B · growth |
| B3 | **Public infrastructure funding** | State DOT lettings, transit or water projects funded, school or hospital bond passed, federal infrastructure grants to the territory | B · growth |
| B4 | **Megaproject in the territory** | Data center, chip fab, battery plant, LNG, utility-scale solar or transmission line. GCs and every trade sub will need crews | B · growth |
| B5 | **Storm or disaster recovery** | Hurricane, flood, wildfire or hail damage in the territory. Restoration and roofing contractors ramp fast | B · growth |
| B6 | **New branch or market entry** | Contractor opens an office or yard in the territory | B · growth |
| B7 | **Acquisition or new leader** | Contractor acquired (private-equity roll-ups are common in HVAC, plumbing and electrical), or new VP Operations or COO | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D. Indeed, ZipRecruiter and Google Jobs carry most trade roles; LinkedIn matters more for PMs, supers and estimators.
- ConstructionJobs.com: web search `site:constructionjobs.com` [title] [state].
- iHireConstruction: web search `site:ihireconstruction.com` [title].
- BlueRecruit (skilled trades): web search `site:bluerecruit.us` [trade] [state].
- Craigslist "skilled trade" jobs (small contractors): web search `site:[city].craigslist.org` [trade]. Read only promising links.
- USAJOBS (federal facilities trades and maintenance): `usajobs-gov` library reader. State and local facilities roles: web search `site:governmentjobs.com`.

**Company career pages**
- The top general contractors, specialty (MEP) subs and civil contractors in the territory. Find them with web search `"top contractors" [state] site:enr.com` or the local business journal's list.
- Facilities services firms, property managers, utilities and electric co-ops, and solar EPCs.
- Many contractors use Paycom, BambooHR, JazzHR or Workday. Use the route B readers in `job-sources.md`.

**Search recipes**
- Trade × territory. No date filter.
- Add licence words to find hard roles: "journeyman", "master electrician", "EPA 608", "OSHA 30", "CDL".
- Search the project name or site city from a B1-B4 news item. That shows which contractors and subs are posting for it.
- Firecrawl job search with `group_by` = "employer" shows which contractors are posting the most.

**News and other signals** (last 30-60 days)
- `"awarded" contract construction [state] OR [city]`
- `"breaks ground" OR "groundbreaking" [city] OR [county]`
- `"data center" OR "battery plant" OR "semiconductor" construction [state]`
- `"general contractor" selected OR "construction manager" selected [state]`
- `"bond" passed school OR hospital construction [county]`
- `"DOT" letting OR "bid opening" highway OR bridge [state]`
- `"storm damage" OR "hurricane" rebuild contractors [state]`
- Public data (see `system/sources/signal-sources.md`): building permits and construction-start news, government contract awards (SAM.gov, USASpending, UK Contracts Finder and Find a Tender, AusTender, CanadaBuys), economic-development announcements, and WARN notices to rule companies out.

## Who to ask for (decision-maker titles)
1. Small contractors (under about 50 staff): Owner or President, then Operations Manager
2. Mid-size contractors: VP Operations, General Superintendent, Project Executive, Director of Field Operations, then HR Manager
3. Large GCs: Regional VP Construction, Director of Talent Acquisition, Craft Workforce or Craft Recruiting Manager
4. Facilities: Facilities Director, Director of Plant Operations, Maintenance Manager
5. Utilities and energy: Construction Manager, Director of Field Services

## Firm-type notes
- **Temp and high-volume:** lead with A2, A3, B4 and B5. Ask the superintendent or operations manager when the project mobilizes.
- **Contingent perm:** PMs, supers, estimators and safety managers. Weight A1 and B1; a contract win usually means a new super or PM.
- **Contract staffing:** public works with "prevailing wage" (A4) and government awards (B3) need inspectors, schedulers and PMs for the project's length.
- **RPO and project recruitment:** a megaproject (B4) with a stated workforce number. Ask the Director of Talent Acquisition at the GC.

## Red flags
- Posted by a staffing agency or craft labor provider (competitor).
- "Apply through [agency]": mark `uses_agency = true`. "No agencies": mark `no_agencies = true`.
- Union-signatory contractor that hires craft only through the union hall. Site-management roles may still be open to the firm.
- Bid invitations or subcontractor solicitations ("ITB", "seeking subcontractors") are not job postings. Skip them.
- "1099 only" or "must have own crew": they want subs, not workers.
- Project cancelled, on hold, or permit denied in the news. Layoffs or WARN notices in the last 90 days.
- A licence the firm can't source in that state (master electrician, state plumbing licence).

## Angle ideas (one line, for the card)
- Award: "Congrats on the [project] award. When do you start staffing field crews for it?"
- Stale role: "Your Senior Estimator role has been open since [month]. Would a short list of estimators in [metro] help?"
- Megaproject: "With the [data center] starting in [county], would extra electricians for mobilization be useful?"
