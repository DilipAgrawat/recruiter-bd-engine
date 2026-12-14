# Signal pack: Executive search (cross-industry)

**For:** retained and executive search firms, and boutiques that place senior leaders: C-suite, VP, director, board, general manager and plant or site leaders, in any industry.
**Firm types this suits best:** Retained executive search, Boutique specialist (senior roles in one niche), Contingent perm agency (director-level desks), interim executive firms (treat as Contract staffing).
**Why this vertical:** most senior roles are never advertised, but the events that create them (departures, new owners, funding, IPO plans, mergers) are public and usually reported.

**Industry for every query** comes from the client industries in the firm profile. If the firm works in one vertical, read that vertical's pack too (for example `healthcare.md`) for context and leader titles.

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- C-suite: CEO, President, COO, CFO, CRO, CMO, CTO / CIO, CHRO / Chief People Officer, General Counsel / CLO
- Industry leaders: Chief Medical Officer, CNO (healthcare), CSO (biotech), Chief Underwriting Officer (insurance)
- SVP and VP of any function (Operations, Sales, Finance, Engineering, HR, Supply Chain)
- Director-level heads ("Head of X", "Director of X"), only if the firm places director-level
- General Manager, Managing Director, Country Manager, business unit President
- Plant Manager, Site Director, multi-site Operations Director
- Board: independent / non-executive director, board chair, audit committee chair, advisory board

## Signals

Runs are **news-led**. Spend most of the budget on news and filings; job boards are a cross-check.

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Long-open senior posting** | A VP, director, chief or GM role open 30+ days, or reposted. The internal search is struggling | A |
| A2 | **Several senior openings** | 2+ VP, director or C-level roles open at once at one company. A leadership rebuild | A |
| A3 | **Urgency language** | "immediate", "effective immediately" (in a departure notice), "critical hire", "newly created role", or a repost with the title raised (Director to VP) | A |
| A4 | **Interim and transformation demand** | "interim CEO/CFO/COO", "transformation", "carve-out", "integration lead", "turnaround", "chief restructuring officer" | A |
| B1 | **Leadership departure or succession** | "steps down", "retires", "resigns", "departs", "to leave", an announced retirement date, or a leader gone from the leadership page | B · people/money |
| B2 | **New CEO** | A new CEO in the last 6 months. New CEOs often reshape the top team in their first year | B · people/money |
| B3 | **PE acquisition or new portfolio company** | A private-equity buyout or add-on. New owners often replace or add leaders (CFO, COO, CRO) within 6-12 months | B · people/money |
| B4 | **Funding round, Series B or later** | A growth round in the last 90 days. First VPs and C-suite hires usually follow | B · people/money |
| B5 | **IPO plans** | Confidential filing, banks hired, IPO reported. Needs public-company CFO, GC, independent directors, investor relations | B · people/money |
| B6 | **Merger or acquisition** | Combined leadership teams, new business unit heads, integration leaders, and departures on both sides | B · people/money |
| B7 | **Turnaround, restructuring or activist** | Chapter 11 or administration, "strategic review", an activist investor stake, a CEO removed. Interim and permanent leaders needed | B · people/money |
| B8 | **Board change** | A director resigns, the board expands, a new committee forms, or a board is built ahead of an IPO | B · people/money |
| B9 | **Expansion needing a site or country leader** | New plant, new country office, new business unit. Brings Plant Manager, GM or Country Manager searches | B · growth |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any of the above at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards** (senior titles only): the big boards for the firm's countries (`system/sources/job-sources.md`, sections A and D), with LinkedIn first (Apify `curious_coder/linkedin-jobs-scraper`). Then:
- Ladders (senior and higher-paid roles, US): web search `site:theladders.com`
- Exec-appointments (Financial Times, senior roles, UK and international): web search `site:exec-appointments.com`
- Many senior postings are placed by search firms. Drop those, but note that the company is already working with a firm.

**Company career pages and leadership pages** (route B): check the career page for senior roles, and the "Leadership", "Team" and press pages for changes. A leader missing from the team page is a departure signal. PE firms' websites list their portfolio companies: use them to find recent buyouts in the firm's industries.

**Search recipes:**
- Senior titles only: "Chief", "VP", "Vice President", "Director", "Head of", "General Manager", "Managing Director", "President", "Plant Manager". Combine with the firm's client industries and territory. No date filter.
- For a company found in the news, use Firecrawl job search with `company` = domain to see whether senior roles are posted.

**News and other signals** (last 30-90 days; senior moves are slower than job postings):
- `"steps down" OR "to retire" OR resigns CEO OR CFO OR COO [industry] [state]`
- `"names" OR "appoints" "chief executive officer" [industry] [state]`
- `"private equity" acquires OR "investment in" OR "acquired by" [industry] [state]`
- `raises "Series B" OR "Series C" OR "Series D" [industry]`
- `"initial public offering" OR "confidentially submitted" [industry]`
- `merger OR "to combine" [industry] [state]`
- `"interim CEO" OR "interim CFO" [industry]`
- `"strategic alternatives" OR "Chapter 11" OR "activist investor" [industry]`
- Press wires (GlobeNewswire, PR Newswire, Business Wire) carry most appointment and departure notices.
- Public data: SEC 8-K Item 5.02 (officer and director departures and appointments) through the `sec-gov` reader in the Firecrawl data library; UK Companies House officer changes, PE deal news and funding data: see `system/sources/signal-sources.md`.

## Who to ask for (decision-maker titles)
1. Private, founder- or family-owned: CEO or owner, then the board chair
2. PE-backed: the PE firm's Operating Partner or Talent Partner (Head of Portfolio Talent), then the portfolio company CEO
3. Venture-backed: CEO, then the lead investor's talent partner or a board member
4. Public and large private companies: CHRO, Head of Executive Recruiting; for CEO and board roles, the board chair or the nominating and governance committee chair
5. Site and plant leaders: COO, SVP Operations or the regional VP

## Firm-type notes
- **Retained:** lead with departures (B1), new CEOs (B2), PE deals (B3) and IPO plans (B5). One clear reason per company. Default list of 15.
- **Boutique and director-level contingent:** long-open senior postings (A1, A2) and new leaders below the C-suite. A new VP often hires their own directors.
- **Interim executive:** interim language (A4), turnarounds (B7) and sudden departures ("effective immediately").
- **Board search:** IPO plans (B5) and board changes (B8).

## Red flags
- The role is already posted by a search firm. Big names: Korn Ferry, Spencer Stuart, Heidrick & Struggles, Russell Reynolds Associates, Egon Zehnder. Mark `uses_agency = true`. Lower priority, but keep watching: searches stall.
- A successor is already named ("succeeded by", "will be replaced by", internal promotion).
- Liquidation, mass layoffs or a hiring freeze (unless the firm does turnaround or interim work).
- A departure tied to a scandal or legal case. Keep the angle neutral and never mention it.
- The company is below the firm's size or fee floor.

## Angle ideas (one line, for the card)
- Departure: "Saw the news on your CFO's planned retirement. If you're starting succession planning, I'd welcome a short call on how we'd approach it."
- PE deal: "Congrats on the new investment. If leadership hires are part of the first-year plan, happy to share how we run confidential searches."
- Stale senior role: "Your VP Operations role has been open 2 months. Would a confidential shortlist approach help?"
