# Signal pack: Office support, customer service and HR

**For:** firms placing administrative and office staff (admin assistant, receptionist, data entry, office manager, executive assistant), customer service and call or contact center reps, HR staff (HR generalist, coordinators, in-house recruiters) and back-office operations, including bilingual roles. Mostly temp and temp-to-hire, some direct hire.
**Why this vertical:** nearly every employer needs these roles, demand spikes at predictable times of year, and companies often bring in temps first.
**Firm types this suits best:** 1. Temp and high-volume staffing (main, especially contact centers), 3. Contingent perm agency (office managers, EAs, HR), 4. Boutique specialist (executive assistants or HR), 7. RPO and project recruitment (new contact center launches).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Administrative assistant, receptionist, front desk coordinator, office assistant
- Data entry clerk, records clerk, document processor, mailroom clerk
- Office manager, executive assistant, administrative coordinator
- Customer service representative, call center agent, contact center rep, client support specialist
- Bilingual customer service rep (Spanish, French and others), bilingual admin
- HR generalist, HR coordinator, HR assistant, payroll and benefits coordinator, in-house recruiter or recruiting coordinator
- Back-office operations: claims processor, billing specialist, order entry, collections rep

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | An office, CS or HR role open 30+ days, or reposted | A |
| A2 | **Volume hiring** | 5+ CS or contact center openings at one site, or 3+ admin or HR roles at one company in a metro, or "training class starts [date]" | A |
| A3 | **Urgency language** | "immediate start", "start Monday", "temp", "temp-to-hire", "weekly pay", "bilingual differential", "seasonal", "hiring event", "open interviews", "overtime available" | A |
| A4 | **Project-driven demand** | Postings tied to a project or system change: "system conversion", "data migration", "new HRIS go-live", "records digitization", "backfile scanning", "temporary through [month]", "office move" | A |
| B1 | **New contact center or service hub** | News: new customer service center, shared-service center, claims center or back-office hub opening in the territory | B · growth |
| B2 | **Seasonal peak** | Open enrollment (Oct-Dec), tax season (Jan-Apr), holiday customer service (Nov-Jan), back-to-school, storm claims after severe weather | B · growth |
| B3 | **Office relocation or new HQ** | Company moving, consolidating or opening an office or headquarters in the territory | B · growth |
| B4 | **Contract win or launch** | Outsourcer (BPO) wins a new client program, or a company launches a product or service that needs a support team | B · growth |
| B5 | **New HR or service leader** | New CHRO, HR Director, VP Customer Experience or Contact Center Director | B · people/money |
| B6 | **Acquisition, merger or funding** | Integration needs data entry, HR onboarding and CS help; funded scale-ups build support teams | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D. Lean hardest on Indeed, ZipRecruiter, Glassdoor and Google Jobs. In the UK, Reed is strong for office roles (Apify `scrapersdelight/reed-jobs-scraper`).
- Snagajob (hourly CS and front desk roles): web search `site:snagajob.com` [title] [city].
- SHRM HR Jobs (HR roles): web search `site:jobs.shrm.org` [title] [state].
- Remote CS boards (only if the firm places remote): Himalayas and Remotive library readers (`himalayas-app`, `remotive-com`).
- Public-sector admin: USAJOBS (`usajobs-gov` library reader); state and local roles by web search `site:governmentjobs.com`.

**Company career pages**
- Large employers of CS and back-office staff in the territory: insurers, banks, health plans, utilities, telecoms, e-commerce companies, BPOs and property managers. Most use Workday, iCIMS or SuccessFactors; use the route B readers in `job-sources.md`.
- Every company with a B1 or B3 signal: new centers post on their own career page first.

**Search recipes**
- Title × territory. No date filter.
- Add "temp", "temp to hire" or "contract" for temp desks, and "bilingual" or the language for bilingual roles.
- Search "training class" or "paid training" with the metro to find contact centers hiring in waves.
- Firecrawl job search with `group_by` = "employer" shows which sites have the most CS openings.

**News and other signals** (last 30-60 days)
- `"customer service center" OR "contact center" opening [state] OR [city]`
- `"shared services center" OR "operations center" "will create" jobs [state]`
- `"new headquarters" OR "relocating headquarters" [city]`
- `"open enrollment" hiring OR "seasonal customer service" [city]`
- `"hiring event" call center OR "customer service" [city]`
- `"awarded" contract "customer service" OR "call center" [state]`
- Public data (see `system/sources/signal-sources.md`): economic-development announcements (contact centers often get state incentives), leadership changes, acquisitions, and WARN notices. A WARN notice for an office or call center rules that company out.

## Who to ask for (decision-maker titles)
1. Small offices (under about 100 staff): Office Manager, Operations Manager, Controller, or the Owner
2. Contact centers: Contact Center Director, Call Center Manager, Workforce Management Manager, VP Customer Service or Customer Experience
3. HR roles: HR Director, VP People, CHRO
4. Shared services and back office: Shared Services Director, Operations Director
5. Large companies: Talent Acquisition Manager, then contingent workforce or vendor management (MSP)

## Firm-type notes
- **Temp and high-volume:** lead with A2, B1 and B2. Time outreach 4-8 weeks before a seasonal peak.
- **Contingent perm:** office managers, EAs and HR generalists open 30+ days (A1). Ask the functional head, not the recruiter.
- **Boutique specialist:** new leaders (B5) often replace their EA or build an HR team.
- **RPO and project recruitment:** a new contact center (B1) with a stated seat count. Ask for the site director or Head of TA.

## Red flags
- Posted by a staffing agency (competitor).
- "Apply through [agency]" or MSP language: mark `uses_agency = true`. "No agencies": mark `no_agencies = true`.
- Offshoring or automation news ("moving customer service to [country]", "AI assistant replaces call center"), center closures, layoffs or WARN notices.
- Vague "work from home data entry" postings with no real company, or that ask applicants for fees. Likely scams; skip.
- BPOs with huge in-house recruiting teams. Still worth a look for overflow, but lower.
- Pay far below local market.

## Angle ideas (one line, for the card)
- New center: "Saw the new service center opening in [city]. Would temp-to-hire help fill the first training classes?"
- Seasonal: "Open enrollment is close. Do you need extra benefits reps for October to December?"
- Stale role: "Your HR Generalist role has been open since [month]. Want to see a few profiles before you repost?"
