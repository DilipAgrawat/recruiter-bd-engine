# Firm types: how the business model changes the hunt

Two things describe every recruiting firm:
1. **What they place** (the vertical) → a signal pack in `system/signal-packs/`.
2. **How they get paid** (the firm type) → this file.

A healthcare firm doing travel nursing and a healthcare firm doing retained search for hospital CEOs need completely different hit lists. Always use **both**.

The `setup` skill asks for the firm type in round 2 and writes it into the profile as `Firm type`. A firm can be a mix (for example "contract IT 70%, perm 30%"). Then use the main type for scoring, and the second type's top signals as extras.

---

## The 8 firm types

### 1. Temp and high-volume staffing
**Looks like:** light industrial, warehouse, call centers, hospitality, events, admin temps. Bill rate plus markup. Many placements, small margin each.
**A good lead:** a site with lots of hourly openings, a seasonal peak or a new facility. Speed wins.
**Top signals:** volume (A2), urgency, sign-on bonuses, pay raises (A3), new facility or expansion (B), seasonal peak.
**Weak signals:** funding rounds, executive hires.
**Best sources:** Indeed, ZipRecruiter, Glassdoor, Google Jobs, company career pages, local news and economic-development announcements.
**Ask for:** site, plant or operations manager, then site HR.

### 2. Contract staffing (IT, engineering, professional)
**Looks like:** contractors billed by the hour on 3-12 month assignments: W2, 1099, C2C, or day-rate in the UK.
**A good lead:** a company already buying contractors, or about to start a project.
**Top signals:** contract language in postings, project-driven demand (A4: migrations, implementations, new programs), contract or grant awards, stale technical roles (A1).
**Weak signals:** single junior perm roles.
**Best sources:** LinkedIn, Dice (tech), Indeed, company career pages, government contract awards, project news.
**Ask for:** the hiring manager who owns the project (Engineering Manager, IT Director, Program Manager), then procurement or vendor management at large companies.

### 3. Contingent perm agency
**Looks like:** a fee on placement (typically 15-25% of salary). Generalist or specialist. The classic agency model.
**A good lead:** a company with roles it can't fill itself, especially roles open 30+ days, several openings in one function, and no big in-house TA team.
**Top signals:** stale or reposted roles (A1), multiple openings in the niche (A2), growth news (B).
**Weak signals:** companies with large in-house TA teams (`in_house_recruiters = yes`).
**Best sources:** all big boards for the country, niche boards for the vertical, career pages.
**Ask for:** the functional head (Finance Director, Head of Engineering, Sales Director), then HR or TA.

### 4. Boutique specialist (1-10 recruiters, deep niche)
**Looks like:** a small team known in a tight niche (say, "controls engineers in the Midwest" or "M&A lawyers in London"). Fewer, bigger fees. Relationships matter most.
**A good lead:** a company in the exact niche, at the right size, with a hard-to-fill role, and ideally a route in (past client, dream client).
**Top signals:** stale niche roles (A1), target-account and lapsed-client activity (C1/C2), a new functional leader (B), funding or expansion.
**Weak signals:** volume hiring outside the exact niche.
**Hit-list tweaks:** a **shorter list (default 15)**. A tighter niche match: only core titles score full niche points. Enrich and check career pages for every listed company.
**Ask for:** the functional head, by exact title on the card. Say "find the contacts" to get the name.

### 5. Retained executive search
**Looks like:** C-suite, VP, director and board roles. Retainer in thirds, around 30-35% of first-year cash. Few job-board postings: most exec roles are never advertised.
**A good lead:** a company where leadership is about to change.
**Top signals:** leadership departures ("steps down", "retires", "resigns"), a new CEO (who rebuilds the team), private-equity acquisitions (new owners replace or add leaders within 6-12 months), funding rounds (Series B+), IPO plans, mergers, rapid expansion, and a long-open VP or director posting.
**Weak signals:** junior or hourly postings, volume hiring.
**Best sources:** news, press releases (GlobeNewswire, PR Newswire, Business Wire), funding data, PE deal news, company leadership pages, then LinkedIn and career pages for senior postings only.
**Hit-list tweaks:** news-led runs. Job searches use senior titles only ("VP", "Director", "Chief", "Head of", "General Manager"). Default list of 15.
**Ask for:** CEO, board chair, CHRO, or the PE operating partner.

### 6. Healthcare staffing (travel, per diem, locum tenens, allied)
**Looks like:** nurses, allied health and physicians placed on short assignments or per diem shifts, plus some perm. Hospitals, health systems, clinics, long-term care, home health.
**A good lead:** a facility with chronic vacancies, a new unit or facility opening, or a crisis-pay posting.
**Top signals:** many open nursing or allied roles at one facility (A2), crisis or incentive pay, sign-on bonuses, "travel" or "per diem" language, new hospitals, units or clinics (B), certificate-of-need approvals, stale specialty roles (A1).
**Weak signals:** funding rounds (except for digital health and clinic chains).
**Best sources:** health-system career sites (mostly Workday and iCIMS), Indeed, nursing boards (Nurse.com, Vivian, Health eCareers), PracticeLink for physicians, NHS Jobs in the UK, and healthcare news.
**Ask for:** CNO, Director of Nursing, unit or department manager, then the workforce or contract labor manager, or MSP/vendor management at big systems.
**Note:** many large systems buy agency staff through an MSP or vendor-management program. Flag `uses_agency` when a posting or news mentions one. It's still a lead, but the route in is different.

### 7. RPO and project recruitment
**Looks like:** the firm runs all or part of a company's hiring: a team for a set period, a project (say, "hire 50 engineers for the new plant"), or embedded recruiters.
**A good lead:** a company with a **big hiring wave** it can't handle in-house.
**Top signals:** large volume (10+ open roles), new facility or market entry, big funding rounds, acquisitions, a new TA leader, and "build a team" news.
**Weak signals:** single roles.
**Best sources:** career pages (to count real volume), news, funding data, LinkedIn.
**Ask for:** Head of Talent Acquisition, CHRO or VP People, COO.

### 8. International and cross-border recruitment
**Looks like:** placing candidates from one country into another (nurses into the UK or US, engineers into the Gulf, tech talent into Europe), often with visa sponsorship.
**A good lead:** an employer with chronic shortages that sponsors visas.
**Top signals:** "visa sponsorship" in postings, repeat or stale roles (A1), large volume in shortage roles, and in the US, H-1B or PERM labor filings for the role (public data; see `system/sources/signal-sources.md`).
**Best sources:** Indeed and LinkedIn in the destination country, public visa-filing data, career pages.
**Ask for:** HR Director, Head of TA, or the international recruitment lead.

---

## How firm type changes scoring

`system/scoring.md` applies this after picking the base intent points:
- **+5** if the company's strongest signal is one of the firm type's **top signals**.
- **−5** if the strongest signal is one of its **weak signals**.

Intent stays capped at 50. The list size default changes only where this file says so (boutique and executive search: 15).

## If the firm doesn't fit a type
Use **3. Contingent perm agency** for perm-heavy firms, or **1. Temp and high-volume staffing** for temp-heavy firms. Note the real model in the profile's Notes.
