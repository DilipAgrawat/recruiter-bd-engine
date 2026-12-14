# Signal pack: Engineering and technical

**For:** firms placing engineers and technical staff in manufacturing, construction, infrastructure, energy, data centers and the built environment.
**Why this vertical:** engineering roles take a long time to fill, and contract awards and big build projects are public, so demand shows up in the news before it shows up on job boards.
**Firm types this suits best:** 3. Contingent perm agency (main), 2. Contract staffing (project engineers, inspectors, designers), 4. Boutique specialist (one discipline or region), 7. RPO and project recruitment (big plant or project ramps).
For field crews and site management on construction jobs, also use `construction-trades.md`.

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Mechanical / electrical / civil / structural engineer
- Project engineer, process engineer, quality engineer, manufacturing engineer
- Controls / automation engineer, PLC programmer
- Construction project manager, superintendent, estimator, scheduler
- HVAC / MEP engineer, commissioning engineer
- Field service technician, CAD / Revit designer

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | An engineering role open 30+ days. These are hard to fill, so this signal is common and valuable | A |
| A2 | **Multiple engineering openings** | 3+ engineering or technical roles at one company or site | A |
| A3 | **Urgency** | "immediate need", "relocation assistance", "sign-on bonus", "project starting [month]" | A |
| A4 | **Project-driven demand** | Postings that name a project, program or plant: "for our new [city] facility", "data center project", "duration of project", "contract through [month]" | A |
| B1 | **Contract or project award** | News or public award: company won a construction, infrastructure, defense or government contract | B · growth |
| B2 | **Big build projects** | Data center, semiconductor fab, battery plant, energy or utility project announced in the territory | B · growth |
| B3 | **New office or plant** | Expansion into the territory | B · growth |
| B4 | **New engineering or operations leader** | New VP Engineering, VP Operations or Project Director | B · people/money |
| B5 | **Acquisition or funding** | Engineering firm acquired (common with private-equity roll-ups), merged, or raised money | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D (Indeed, LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, plus the country boards).
- USAJOBS (public-sector engineers: Army Corps, DOT, VA, Navy facilities): `usajobs-gov` library reader.
- State and local government engineering roles (DOTs, cities, counties, water utilities): web search `site:governmentjobs.com` [title] [state].
- IEEE Job Site (electrical, controls, power): web search `site:jobs.ieee.org`.
- Defense engineering (only if the firm can source clearances): ClearanceJobs, web search `site:clearancejobs.com`.
- Google Jobs picks up many small engineering boards in one search. Use it for 1-2 discipline searches per run.

**Company career pages**
- Engineering and design firms (A/E firms), EPC contractors, OEMs, utilities and data-center developers. Many use Workday, iCIMS or Deltek-hosted career pages; use route B in `job-sources.md`.
- Every company that won an award (B1) or is tied to a big build (B2): check the career page. Hiring often starts there.

**Search recipes**
- Title × territory. No date filter.
- Add licence and software words to find senior, hard-to-fill roles: "PE", "EIT", "Revit", "AutoCAD", "Allen-Bradley", "Siemens PLC".
- Search the project name or site city from a B1/B2 news item to find the contractors and suppliers posting for it.

**News and other signals** (last 30-60 days)
- `"awarded" contract engineering OR construction [state]`
- `"data center" construction [state] OR [city]`
- `"breaks ground" plant OR facility [state]`
- `"selected" design-build [state]`
- `site:enr.com [state] OR [city] project`
- `"semiconductor" OR "battery plant" OR "gigafactory" [state]`
- `"acquires" engineering firm [state]`
- Public data (see `system/sources/signal-sources.md`): government contract awards (SAM.gov and USASpending in the US, Contracts Finder and Find a Tender in the UK, AusTender, CanadaBuys), economic-development announcements, building permits and construction-start news. For quick checks you can still search `site:sam.gov` or `site:usaspending.gov` with the company or industry, or `site:contractsfinder.service.gov.uk` for the UK.

## Who to ask for (decision-maker titles)
1. Engineering Manager, Director of Engineering, Project Director, Construction Manager
2. VP Operations, Plant Manager (manufacturing)
3. At small engineering firms: Principal or Owner

## Firm-type notes
- **Contingent perm:** A1 is the main signal. Stale engineering roles are common and the hiring manager usually welcomes help.
- **Contract staffing:** follow contract awards (B1) and A4 project postings. Ask for the Project Director.
- **Boutique specialist:** keep only the exact discipline (say, controls engineers) and check career pages for every company.
- **RPO and project recruitment:** a big build (B2) with a stated job count is the lead. Ask for the COO or Head of Talent Acquisition.

## Red flags
- Posted by an agency.
- "No agencies" or "no third-party recruiters": mark `no_agencies = true`.
- "Apply through our staffing partner": mark `uses_agency = true`.
- Layoffs or WARN notices in the last 90 days.
- Requires a security clearance the firm can't source (only matters if the profile says so).
- Project cancelled or on hold in the news.

## Angle ideas (one line, for the card)
- Contract win: "Congrats on the I-70 award. If you're staffing up project engineers for it, I have two PEs local to Denver."
- Stale role: "Your Controls Engineer role has been open since October. I'm working with a PLC/Allen-Bradley engineer open to a move."
- Big build: "Saw the new data center going up in [county]. Are you adding commissioning or MEP engineers for it?"
