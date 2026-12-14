# Signal pack: Sales and marketing

**For:** firms placing sales, marketing, customer success and sales engineering talent, from SDR/BDR to VP level, mostly perm with some contract.
**Firm types this suits best:** Contingent perm agency, Boutique specialist (for example SaaS sales or medical device sales), RPO and project recruitment (SDR and AE team build-outs), Contract staffing (marketing contractors, interim marketing leaders). For CRO and CMO search, use `executive-search.md` alongside this pack.
**Why this vertical:** go-to-market hiring follows public events (funding, a new sales or marketing leader, product launches, new markets), and sales roles turn over often, so new openings appear all year.

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- SDR / BDR, inside sales rep, lead development rep
- Account executive (SMB, mid-market, enterprise), territory or field sales rep, regional sales manager
- Account manager, customer success manager (CSM), renewals manager, onboarding / implementation manager
- Sales manager, Director of Sales, VP Sales; sales operations / RevOps analyst, sales enablement
- Sales engineer, solutions engineer or consultant, pre-sales
- Marketing manager, demand generation, growth marketing, product marketing manager (PMM), content, field and event marketing, marketing operations, paid media
- Industry sales: medical device rep, industrial or distribution sales rep, channel / partner manager

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A quota-carrying or marketing role open 30+ days, or reposted. Often the profile or pay doesn't match the market | A |
| A2 | **Multiple GTM openings** | 3+ SDR/BDR openings at once, 3+ AE roles across territories, or a cluster of sales, marketing and CS roles at one company (a go-to-market build) | A |
| A3 | **Urgency language** | "immediate start", "ASAP", "hiring multiple", "start this quarter", "sign-on bonus", "guaranteed commission" or "draw", "relocation", or a higher base or OTE on a repost | A |
| A4 | **Project and build-out demand** | "first sales hire", "founding AE", "build the team", "new territory", "launch", "go-to-market", "contract marketer", "interim", "fractional CMO", "6-month contract" | A |
| B1 | **Product launch** | New product, platform or line of business announced. Needs launch marketing, PMMs and specialist sellers | B · growth |
| B2 | **New market, territory or office** | "expands into", "enters the US market", "opens London office", a new region or vertical | B · growth |
| B3 | **Major partnership or distribution deal** | A new channel, reseller or marketplace deal. Brings partner and channel managers | B · growth |
| B4 | **Funding round** | Seed to Series C in the last 60 days. Sales and marketing hiring usually follows | B · people/money |
| B5 | **New sales or marketing leader** | New CRO, VP Sales, CMO, VP Marketing or Head of Growth in the last 90 days. New leaders tend to rebuild their teams | B · people/money |
| B6 | **Acquisition or merger** | Sales teams combine, cross-sell plans need reps, and some leaders leave | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any of the above at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards:** the big boards for the firm's countries (`system/sources/job-sources.md`, sections A and D). LinkedIn matters most for sales roles. Then the niche boards:
- Built In (tech sales and marketing): `builtin-com` library reader, or web search `site:builtin.com/job`
- Wellfound (startups): `wellfound-com` library reader, or Apify `clearpath/wellfound-api-ppe`
- Y Combinator startups: `ycombinator-com` library reader
- Remote boards (Himalayas, Remotive, We Work Remotely): library readers `himalayas-app`, `remotive-com`, or web search. Only if the firm places remote roles
- RepVue (sales jobs): web search `site:repvue.com`
- MedReps (medical device and pharma sales): web search `site:medreps.com`

**Company career pages** (route B): Series A-C startups (Greenhouse, Lever, Ashby) to count go-to-market roles, mid-market B2B companies, and manufacturers or distributors with field sales teams. Use Firecrawl job search with `company` = domain to see the full sales, marketing and CS headcount plan.

**Search recipes:**
- Title × territory, with the segment: "Enterprise Account Executive" [city], "SDR" [city]. Add "remote" if the firm places remote. No date filter.
- Search "founding", "first sales hire" and "first marketing hire" separately. These are high-value builds.
- Medical device: add "medical device", "capital equipment", "surgical" with the territory.
- Retained or VP desks: senior titles only ("VP Sales", "CRO", "CMO", "Head of Marketing").

**News and other signals** (last 30-60 days):
- `raises "Series A" OR "Series B" [industry] [city]`
- `"names" OR "appoints" "Chief Revenue Officer" OR "VP of Sales" [industry]`
- `"appoints" "Chief Marketing Officer" OR "VP Marketing" [industry]`
- `"launches" platform OR product [industry] [city]`
- `"expands into" OR "enters" market [industry] [country or region]`
- `"opens" sales office OR headquarters [city]`
- `acquires OR "acquired by" [industry] [state]`
- Funding data and leadership changes: see `system/sources/signal-sources.md`.

## Who to ask for (decision-maker titles)
1. Startups (under about 50 staff): CEO or founder, then the first sales or marketing leader
2. Scale-ups (about 50-500): CRO, VP Sales, VP Marketing or CMO, VP Customer Success, then the Head of Talent
3. Large companies: the regional VP or Sales Director for the territory, Marketing Director, then the TA Manager who covers sales hiring

## Firm-type notes
- **Perm and boutique:** stale quota-carrying roles (A1) and a new sales leader (B5) are the best leads. Pitch on knowing the territory and the buyer.
- **RPO and project:** SDR and AE build-outs (A2, A4) after a funding round (B4).
- **Contract:** launch marketing (B1), campaign work and interim marketing leaders. Ask the CMO or VP Marketing.
- **Retained:** CRO and CMO searches. Use `executive-search.md`.

## Red flags
- Posted by a recruiting agency (competitor). Sales and marketing names include Betts Recruiting, Aquent, Robert Half (Marketing & Creative) and Hays.
- Commission-only or "1099 commission only" roles. Usually not worth a fee.
- The same AE role posted all year in many cities. May be a high-turnover sales floor: fine for volume desks, weak for perm fees.
- Sales layoffs, "sales reorg" or a hiring freeze in the last 90 days.
- Big tech companies with large in-house recruiting teams.
- "No agencies" or "no recruiters". Mark `no_agencies = true`.

## Angle ideas (one line, for the card)
- Funding: "Congrats on the Series B. If you're adding AEs this quarter, happy to send a couple of profiles of reps who've sold into your market."
- New leader: "Saw the new CRO announcement. If the sales team is being reshaped, would a short list of SDR managers be useful?"
- Stale role: "Your Enterprise AE role has been open 6 weeks. Would it help to see two reps who've sold to your buyer?"
