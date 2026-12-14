# Signal pack: Hospitality and retail

**For:** firms placing hotel, restaurant, events and venue, catering, casino and retail staff, seasonal workers and hospitality management (temp, seasonal, perm). For retail distribution centers, also use `industrial.md`.
**Why this vertical:** turnover is high, demand rises and falls with seasons and events, and openings and events are announced publicly months ahead.
**Firm types this suits best:** 1. Temp and high-volume staffing (main: banquets, events, seasonal), 3. Contingent perm agency and 4. Boutique specialist (hospitality management, chefs), 7. RPO and project recruitment (pre-opening teams), 8. International (seasonal visa workers).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Hotel: front desk agent, night auditor, housekeeper / room attendant, houseperson, maintenance engineer
- Food & beverage: line cook, prep cook, dishwasher, server, bartender, barista, banquet server, banquet captain
- Events and venues: event staff, catering server, concessions, usher, event security, setup crew, event coordinator
- Casinos: table games dealer, cage cashier, slot attendant, security officer, surveillance operator
- Retail stores: sales associate, cashier, stock associate, visual merchandiser, loss prevention, key holder
- Management: general manager, assistant GM, F&B director, executive chef, restaurant manager, store manager, district manager, director of sales

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A role open 30+ days, or reposted. Chef, GM and director of sales roles often sit open | A |
| A2 | **Volume hiring** | 5+ hourly openings at one property, venue or store, or the same role across 3+ locations in a metro, or "pre-opening team" | A |
| A3 | **Urgency language** | "hiring event", "open interviews", "job fair", "on-the-spot offers", "immediate start", "same-day pay", "weekly pay", "sign-on bonus", "now hiring all positions", "seasonal", "holiday help" | A |
| A4 | **Event or contract-driven demand** | Postings tied to an event, season or contract: "for the [festival]", "stadium season", "banquet season", "pre-opening", a food-service contract at a venue | A |
| B1 | **New hotel, resort, casino or venue** | Opening, reopening after renovation, or a rebrand to a new flag | B · growth |
| B2 | **New stores or restaurants** | Chain enters the territory, new locations announced, flagship store opening | B · growth |
| B3 | **Big event in the territory** | Convention, trade show, major sports event, festival, concert series. Venues, caterers and hotels staff up | B · growth |
| B4 | **Seasonal peak** | Summer resort season, ski season, holiday retail (Oct-Dec), spring break, wedding season | B · growth |
| B5 | **New owner, manager or GM** | Hotel sold, new management company, new GM or regional VP. Staff turnover and rehiring often follow | B · people/money |
| B6 | **Funding or acquisition** | Restaurant group or retail chain raises money, is acquired, or is taken over by private equity | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D. Lean hardest on Indeed, ZipRecruiter, Glassdoor and Google Jobs; most hourly roles never reach LinkedIn.
- Restaurants: Poached (`site:poachedjobs.com`) and Culinary Agents (`site:culinaryagents.com`), by web search.
- Hotels: Hcareers (`site:hcareers.com`) and Hospitality Online (`site:hospitalityonline.com`), by web search.
- Hourly roles of every kind: Snagajob, web search `site:snagajob.com` [title] [city].
- Seasonal resort and park jobs: CoolWorks, web search `site:coolworks.com`.
- Casinos: Casino Careers, web search `site:casinocareers.com`.
- Retail: AllRetailJobs, web search `site:allretailjobs.com`.
- UK: Caterer.com for hospitality, web search `site:caterer.com`.

**Company career pages**
- Hotel brands' career sites list many properties, but most branded hotels are run by a management company. Find the management company and check its career page too.
- Restaurant groups often post on Harri: web search `site:harri.com` [brand or city].
- Retail chains, casino operators and venue or concessions operators mostly use Workday, iCIMS or SuccessFactors. Use the route B readers in `job-sources.md`.
- Every company with a B1 or B2 signal: pre-opening hiring starts on the career page 2-4 months before opening.

**Search recipes**
- Title × territory. No date filter.
- Search "hiring event", "job fair" or "open interviews" with the city to catch A3 fast.
- Add "seasonal", "holiday" or "summer" for seasonal desks, 6-10 weeks before the season.
- Firecrawl job search with `group_by` = "employer" shows which properties and chains post the most.

**News and other signals** (last 30-90 days)
- `"hotel" OR "resort" "set to open" OR "grand opening" [city] OR [state]`
- `"opening" new location restaurant OR store [city]`
- `"casino" OR "resort" expansion OR construction [state]`
- `"convention" OR "festival" "expected to draw" [city]`
- `"seasonal hiring" OR "holiday hiring" [retailer or state]`
- `"hotel" sold OR acquired OR "new management" [city]`
- `"hiring event" OR "job fair" hotel OR casino OR restaurant [city]`
- Public data (see `system/sources/signal-sources.md`): economic-development announcements, building permits and construction news, US visa labor filings (seasonal H-2B for resorts), and WARN notices for closures. State liquor licence applications also flag new restaurants and bars early (web search `[state] liquor license application [city]`).

## Who to ask for (decision-maker titles)
1. Hotels and resorts: General Manager, Director of Operations, Director of Human Resources, then department heads (Executive Housekeeper, F&B Director, Director of Banquets)
2. Restaurants: General Manager or Owner; for groups, Director of Operations or Area Director
3. Events, venues and catering: Venue General Manager, Director of Event Services, Catering Director, Staffing or Labor Manager
4. Casinos: VP Human Resources, Director of Table Games, Director of Food & Beverage
5. Retail: Store Manager, District Manager, Regional HR Manager, Director of Store Operations
6. Multi-unit brands: Director of Talent Acquisition, VP Operations

## Firm-type notes
- **Temp and high-volume:** banquets, events, concessions and seasonal staff. Lead with A2, A3, B3 and B4. Speed wins; ask the department head who books the shifts.
- **Contingent perm and boutique:** GMs, chefs, directors of sales and store managers. Weight A1, B1 (pre-opening leaders) and B5.
- **RPO and project recruitment:** a new resort or casino (B1) needs hundreds of hires before opening. Ask the GM or VP HR.
- **International:** resorts that use seasonal visa workers; check "visa sponsorship" in postings and US visa filings.

## Red flags
- Posted by a staffing agency or a shift app (competitor).
- "Apply through [agency]": mark `uses_agency = true`. "No agencies": mark `no_agencies = true`.
- Closures, layoffs or WARN notices; opening delayed or cancelled.
- Franchise or brand confusion: the brand is not always the employer. Make sure you have the operator or management company.
- Union property where hiring runs through a union hall.
- The season or event has already passed. The signal has expired.
- Tipped roles with base pay far below market. Hard to fill and low markup.

## Angle ideas (one line, for the card)
- New opening: "Saw [hotel] opens in March. Want help staffing the pre-opening team, from front desk to banquets?"
- Stale role: "Your line cook role has been posted for 5 weeks. Would a few pre-screened cooks for a working interview help?"
- Event: "With [convention] in town in June, do you need extra banquet servers for those weeks?"
