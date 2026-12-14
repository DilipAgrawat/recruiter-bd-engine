# Signal pack: Industrial and light industrial

**For:** staffing firms placing warehouse, logistics, manufacturing, skilled trades and production staff (temp, temp-to-hire, direct hire).
**Why this vertical:** it's the fastest-growing US staffing segment (SIA forecasts +7% for 2026), and its hiring signals are very public.
**Firm types this suits best:** 1. Temp and high-volume staffing (main), 3. Contingent perm agency (supervisors, maintenance, skilled trades), 7. RPO and project recruitment (new-facility ramps).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Warehouse associate, picker/packer, material handler, shipping & receiving clerk
- Forklift operator, reach truck operator, order selector
- Machine operator, CNC machinist, assembler, production associate
- Welder, maintenance technician, industrial electrician
- Production supervisor, shift lead, quality inspector
- CDL Class A driver, yard jockey

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A posting 30+ days old, or seen again after it disappeared, or "reposted" on LinkedIn | A |
| A2 | **Volume hiring** | One company with 3+ open hourly roles in the same metro, or the same role across several shifts (1st/2nd/3rd, weekend) | A |
| A3 | **Urgency language** | "immediate start", "start this week", "sign-on bonus", "weekly pay", "daily pay", "hiring event", "open interviews", "walk-in interviews", "now hiring all shifts", or a pay rise on a repost | A |
| A4 | **Contract-driven ramp** | Postings tied to a new customer, line or program: "new production line", "new client account" (3PLs), "launch", "ramp-up", "temporary through [month]" | A |
| B1 | **New facility** | News: new distribution center, fulfillment center, warehouse, plant, or expansion; "breaks ground", "opens", "will create X jobs" | B · growth |
| B2 | **Economic development announcement** | State or county press release about a company investing and creating jobs in the territory | B · growth |
| B3 | **Seasonal peak** | Logistics and retail peak (Aug-Nov); food processing and produce seasons; manufacturing ramp after new contracts | B · growth |
| B4 | **New site leader** | News or announcement of a new Plant Manager, GM or Site Director | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D. Lean hardest on Indeed, ZipRecruiter, Glassdoor and Google Jobs; small manufacturers and warehouses post there first, often not on LinkedIn.
- Snagajob (hourly roles): web search `site:snagajob.com` [title] [city].
- Jobs In Logistics (warehouse, supply chain, dispatch): web search `site:jobsinlogistics.com`.
- CDLjobs.com (drivers): web search `site:cdljobs.com` [city or state].
- Craigslist "jobs" section (small plants and shops in smaller metros): web search `site:[city].craigslist.org` [title]. Read only promising links.

**Company career pages**
- Big local employers: DCs, 3PLs, food and beverage plants, parts suppliers, building-products makers. Many use Workday, iCIMS, UKG or Paycom; use the route B readers in `job-sources.md`.
- Always check career pages for any company with a B1 or B2 signal. New sites often post on the company site weeks before the big boards.

**Search recipes** (recruiter's titles × territory)
- Firecrawl job search: `query` = title, `location` = city or metro, `limit` 25-50, `group_by` = "employer" for a quick "who is hiring most" view.
- Apify LinkedIn jobs scraper: keywords = title, location = metro. No date filter, because we need old posts too.
- Apify Indeed jobs scraper: title + location + country.
- Add shift words to find volume: "2nd shift", "3rd shift", "weekend shift", "all shifts".
- Search urgency words on their own plus the metro ("hiring event" warehouse [city]) to catch A3 fast.

**News and other signals** (last 30 days, territory states/cities)
- `"new distribution center" [state]`
- `"fulfillment center" opening [state]`
- `"manufacturing plant" expansion [state] jobs`
- `"will create" jobs [state] manufacturing OR warehouse`
- `"breaks ground" facility [state]`
- `"hiring event" OR "job fair" warehouse OR plant [city]`
- `site:[local business journal domain] warehouse OR plant [county]`
- Public data: state and county economic-development announcements and incentive awards (B2), and **WARN layoff notices** to rule companies out. Both are in `system/sources/signal-sources.md`.

## Who to ask for (decision-maker titles)
1. Site level: Warehouse Manager, Distribution Center Manager, Operations Manager, Plant Manager, Production Manager, General Manager
2. HR: HR Manager, HR Business Partner (site), HR Generalist
3. Multi-site companies: Regional Operations Director, Director of Talent Acquisition

## Firm-type notes
- **Temp and high-volume:** lead with A2, A3, B1 and B3. Speed wins, so ask for the site or shift manager, not corporate HR.
- **Contingent perm:** look past the hourly noise for stale supervisor, maintenance tech and CNC roles (A1). These pay a real fee.
- **RPO and project recruitment:** a new facility with a stated job count (B1/B2) is the lead. Ask for the Director of Talent Acquisition or the site GM.

## Red flags
- Posted by a staffing agency (competitor).
- "Apply through [Agency name]", or the posting says it's managed by a staffing partner. The company already uses an agency. Still a lead, but lower: mark `uses_agency = true`.
- "No agencies" or "no third-party recruiters": mark `no_agencies = true`.
- Layoffs, closures or WARN notices at this company in the last 90 days.
- Pay far below local market. Hard to fill even for an agency, so mention it.
- Facility announced but opening pushed back, or the project paused in the news.

## Angle ideas (one line, for the card)
- Stale role: "Your 2nd-shift forklift role has been open over a month. We have certified operators ready this week."
- New facility: "Congrats on the new Reno DC. Happy to help staff the opening ramp."
- Volume: "Saw 8 open roles across your Columbus site. We can fill shift gaps in days, not weeks."
