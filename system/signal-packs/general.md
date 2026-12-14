# Signal pack: General (any other niche)

**For:** the fallback pack. Most niches now have their own pack: industrial, it-tech, engineering, healthcare, life-sciences, finance-accounting, legal, sales-marketing, executive-search, construction-trades, office-support, education and hospitality-retail. Use this one for anything else, for example energy & utilities, government and public sector, nonprofit, agriculture, media, transport & aviation, and real estate.
**Why this vertical:** every niche shares the same core hiring signals, so a firm outside the main packs still gets a solid hit list.
**Firm types this suits best:** all 8. Check `system/firm-types.md` for the firm's type and weight its top signals.

Build the search from the firm profile: their job titles, territory and client industries. Use these universal signals.

## Job titles to watch
Use the titles in the firm profile. This pack has no fixed list, because "general" covers every other niche. If the profile lists fewer than 5 titles:
- Ask the user for 2-3 more ("What else do you place most?"), or
- Add the obvious next-level titles of what they already listed (for example "lineman" → "journeyman lineman", "line foreman"), or
- Run one Google Jobs or Firecrawl job search for their top title in the territory, and take the related titles that employers post alongside it.

Never pad the list with titles the firm doesn't place.

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | One of the firm's roles open 30+ days, or reposted | A |
| A2 | **Multiple openings** | 3+ of the firm's roles at one company | A |
| A3 | **Urgency** | "immediate", "urgent", "ASAP", "sign-on bonus", raised pay on a repost | A |
| A4 | **Project or contract-driven demand** | Postings tied to a project, contract or program: "contract", "project-based", "through [month]", "new program" | A |
| B1 | **Funding or investment** | Raised money in the last 60 days | B · people/money |
| B2 | **Expansion** | New office, site, clinic, branch or market; a contract or grant award | B · growth |
| B3 | **Leadership change** | New leader in the function the firm hires for (new CFO for finance recruiters, new CNO for nursing, and so on) | B · people/money |
| B4 | **Acquisition or merger** | Bought, merged or taken over by private equity | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Executive search
For retained or executive search, use `executive-search.md` alongside this pack.

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D (Indeed, LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, plus the country boards).
- Niche boards for common "other" niches (web search `site:` unless a reader is named):
  - Government and public sector: USAJOBS (`usajobs-gov` library reader); state and local roles on `site:governmentjobs.com`
  - Nonprofit: Idealist (`site:idealist.org`)
  - Agriculture and food: AgCareers.com (`site:agcareers.com`)
  - Oil, gas and energy: Rigzone (`site:rigzone.com`)
  - Aviation: JSfirm (`site:jsfirm.com`)
  - Trucking and transport: CDLjobs.com (`site:cdljobs.com`)
  - Media and publishing: Mediabistro (`site:mediabistro.com`)
- No niche board you know? Run one Google Jobs search for the core title. It shows which niche boards carry that role.

**Company career pages**
- The biggest employers of the firm's titles in the territory, plus every target account and lapsed client. Use route B in `job-sources.md`.

**Search recipes**
- The firm's titles × territory. No date filter.
- Add the client industries from the profile to narrow broad titles ("project manager" + "utility").
- Firecrawl job search with `group_by` = "employer" shows who is hiring most.

**News and other signals** (last 30-60 days)
- `"opens" OR "expands" OR "new headquarters" [industry] [state]`
- `"raises" OR "secures funding" [industry] [city]`
- `"appoints" OR "names" [function leader title] [industry] [state]`
- `"acquires" OR "acquired by" [industry] [state]`
- `"awarded" contract OR grant [industry] [state]`
- `"will create" jobs [industry] [state]`
- Public data (see `system/sources/signal-sources.md`): funding data, government contract awards, economic-development announcements, leadership changes, and WARN layoff notices to rule companies out.

## Who to ask for (decision-maker titles)
1. The head of the function the firm recruits for (CFO / Controller for finance, Director of Nursing for healthcare, VP Sales for sales, and so on)
2. Then HR or Talent Acquisition
3. At small companies: the Owner, President or General Manager

## Firm-type notes
- **Temp and high-volume:** weight A2, A3 and B2. Ask for the site or operations manager.
- **Contingent perm and boutique:** weight A1 and B3. Ask for the functional head.
- **Contract staffing:** weight A4 and contract or grant awards.
- **Retained executive search:** use `executive-search.md` first; this pack adds the job-board view.

## Red flags
- Agency postings (competitors).
- "No agencies" or "no third-party recruiters": mark `no_agencies = true`.
- "Apply through [agency]" or MSP/vendor language: mark `uses_agency = true`.
- Recent layoffs, hiring freezes or WARN notices.
- Companies outside the territory.

## Angle ideas (one line, for the card)
- Stale role: "Your [title] role has been open since [month]. Would it help to see a few profiles before you repost it?"
- Expansion: "Congrats on the new [city] office. Who's leading the hiring for it?"
- New leader: "Saw [company] has a new [function head]. Is the team growing this year?"
