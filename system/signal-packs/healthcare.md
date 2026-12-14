# Signal pack: Healthcare

**For:** firms placing nurses, allied health, physicians and advanced practice providers, home health and long-term care staff, and healthcare admin and revenue cycle staff, on travel, per diem, locum tenens, contract or perm.
**Firm types this suits best:** Healthcare staffing (travel, per diem, locum tenens, allied), Contingent perm agency, Boutique specialist (physician, APP or specialty nursing), International and cross-border recruitment. For health-system executives, use `executive-search.md` alongside this pack.
**Why this vertical:** facilities hire all year, shortages in nursing and many allied roles are chronic, and hospitals post openly with unit, shift and pay details, so demand is easy to see.

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Registered nurse (RN): ICU, ER, OR, L&D, med-surg, telemetry, PACU, NICU, cath lab, dialysis, behavioral health
- LPN/LVN, CNA, patient care tech, medical assistant
- Allied: radiology tech (X-ray, CT, MRI), sonographer, respiratory therapist, surgical tech, lab tech / medical technologist, pharmacy tech, sterile processing tech
- Therapy: physical therapist (PT), occupational therapist (OT), speech-language pathologist (SLP), PTA, COTA
- Physicians (hospitalist, anesthesiology, emergency medicine, psychiatry and so on) and APPs: nurse practitioner (NP), physician assistant (PA), CRNA
- Home health and long-term care: home health aide, home care RN, hospice RN, MDS coordinator, Director of Nursing (SNF)
- Admin and revenue cycle: medical coder (CPC, CCS), medical biller, patient access rep, prior authorization specialist, revenue cycle manager, HIM tech

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A specialty nursing, allied or physician role open 30+ days, or reposted. Night shift, ICU, OR and L&D roles repost often | A |
| A2 | **Volume at one facility** | 5+ open clinical roles at one hospital or campus, or 3+ at a clinic, SNF or home health branch. Or the same role across several units or shifts | A |
| A3 | **Urgency language** | "sign-on bonus", "incentive pay", "crisis pay", "critical need", "immediate start", "start date flexible for the right candidate", "relocation", or a higher rate or bonus on a repost | A |
| A4 | **Contract and project demand** | "travel", "13-week", "locum tenens", "interim", "per diem", "PRN", "float pool"; EHR go-live roles (Epic, Oracle Health); coding backlog or remote coder contracts | A |
| B1 | **New facility or unit** | News: new hospital, tower, ER, ICU beds, surgery center, cancer center, behavioral health unit, urgent care, clinic or SNF; "breaks ground", "opens", "adds beds" | B · growth |
| B2 | **Certificate of need or new license** | State approves a certificate of need (CON), a bed increase or a new service (cath lab, NICU, trauma level). Hiring follows the opening date | B · growth |
| B3 | **New service line or program** | New cardiac, oncology, transplant or behavioral health program, new residency program, home health or hospice entering a new county | B · growth |
| B4 | **New clinical leader** | New CNO, Director of Nursing, CMO, VP Patient Care Services or SNF administrator in the last 90 days | B · people/money |
| B5 | **Merger, acquisition or affiliation** | Health-system merger, PE purchase of a physician group, home health or SNF chain, or a new management company | B · people/money |
| B6 | **Funding (clinic chains and digital health only)** | A raise by a telehealth, retail clinic, home care or behavioral health chain. Funding means little for hospitals | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any of the above at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards:** the big boards for the firm's countries (`system/sources/job-sources.md`, sections A and D). Then the niche boards:
- Nurse.com: Apify `shahidirfan/nurse-com-jobs-scraper` (small; check it works first)
- NHS Jobs (UK): Apify `shahidirfan/NHS-UK-jobs-Scraper`
- Vivian (travel, per diem and perm nursing and allied): web search `site:vivian.com`
- Health eCareers: web search `site:healthecareers.com`
- Incredible Health (nurses): web search `site:incrediblehealth.com`
- PracticeLink (physicians and APPs): web search `site:practicelink.com`
- Doximity (physicians): Google Jobs or web search `site:doximity.com`
- Gaswork (anesthesiologists and CRNAs): web search `site:gaswork.com`
- myCNAjobs (CNAs, caregivers, home care): web search `site:mycnajobs.com`
- USAJOBS (VA medical centers): `usajobs-gov` library reader. Only if the firm works with federal facilities

**Company career pages** (route B): most hospitals and health systems post every unit's openings on their own Workday or iCIMS site. Check it to count real volume by unit, spot per diem and float pool openings, and confirm roles are still open. Do this for hospitals in the territory, SNF and assisted living chains, home health and hospice agencies, physician groups, surgery centers and dialysis providers.

**Search recipes:**
- Title × city, with the specialty in the title: "ICU RN" [city], "travel CT tech" [state]. No date filter.
- Travel and per diem firms: add "travel", "per diem", "PRN", "contract" as variants. Perm firms: drop them.
- Locums: "locum tenens" + specialty + state. Perm physician: PracticeLink and Doximity.
- Once a facility shows up twice, pull its career site and count openings by unit.
- UK: NHS Jobs by band, trust and region. Australia: Seek with "registered nurse" + state.

**News and other signals** (last 30-60 days):
- `"new hospital" OR "patient tower" [state] opening`
- `"certificate of need" approved [state]`
- `"behavioral health" OR "psychiatric hospital" opening [state]`
- `"surgery center" OR "urgent care" opens [city]`
- `"chief nursing officer" named OR appointed [state]`
- `health system merger OR acquisition [state]`
- `"home health" OR hospice expands [state]`
- Facility and certificate-of-need news, PE deals and WARN layoff notices: see `system/sources/signal-sources.md`.

## Who to ask for (decision-maker titles)
1. Hospitals: CNO, Director of Nursing, unit manager (ICU, ER, OR); for allied, the department director (Director of Imaging, Rehab Director, Lab Director, Director of Respiratory Care)
2. Large health systems: workforce or contract labor manager, Vendor Management / Contingent Workforce Manager (if they use an MSP), Director of Talent Acquisition
3. Physician and APP roles: CMO, VP Medical Affairs, practice administrator, in-house physician recruitment lead
4. SNF, assisted living, home health and hospice: Administrator, Director of Nursing, branch or agency director, Regional Director of Operations
5. Revenue cycle and admin: Revenue Cycle Director, HIM Director, Business Office Manager

## Firm-type notes
- **Travel and per diem:** lead with A2, A3, A4 and new units (B1, B2). Check for an MSP before calling. If there is one, the play is getting on the vendor list, not calling the unit manager.
- **Locum tenens:** physician and CRNA roles open 60+ days, new service lines (B3), and new or rural facilities.
- **Perm and boutique:** stale specialty roles (A1) and new clinical leaders (B4). Fewer, higher-fee targets.
- **International:** long-running RN and therapist vacancies and "visa sponsorship" language. In the US, nurses and physical therapists usually go through Schedule A green cards, so they rarely show up in PERM data. In the UK, NHS trusts recruit overseas nurses through their own programs.

## Red flags
- Posted by a staffing agency (competitor). Big healthcare names: AMN Healthcare, Aya Healthcare, Cross Country Healthcare, Medical Solutions, CHG Healthcare (CompHealth, Weatherby), LocumTenens.com. Travel postings on Vivian and similar boards are mostly agency jobs. If the facility is named, it can still be a lead: mark `uses_agency = true`.
- An MSP or vendor-management system is mentioned (for example ShiftWise or Medefis). Mark `uses_agency = true`. Still a lead, but the route in is the vendor list.
- The system runs its own internal travel or float pool program to cut agency spend. Weaker for travel firms, still fine for perm.
- News of "reducing contract labor", unit closures, layoffs, bankruptcy or WARN notices in the last 90 days.
- Strike notices. Strike staffing is specialized work. Flag it, don't score it as a normal lead.
- Rates far below the local market. Hard to fill even for an agency, so mention it.

## Angle ideas (one line, for the card)
- Stale role: "Your nights ICU RN role has been posted for 6 weeks. Happy to send a couple of profiles of nurses open to a 13-week contract."
- New unit: "Saw the new behavioral health unit opens in the spring. Are you planning the staffing ramp yet?"
- Volume: "Noticed 12 open nursing roles across your main campus. Would per diem cover help while you hire perm?"
