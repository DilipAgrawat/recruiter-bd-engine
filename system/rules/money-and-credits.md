# Rule: Money and credits

Several tools charge per use. The user must never get a surprise bill.

## Default limits
Use these unless `my-firm/tools.md` sets different ones:

| Tool | Default limit per hit-list run | What it usually costs |
|---|---|---|
| Apify | about US$3 | Per 1,000 jobs, roughly: Indeed $0.10, Glassdoor $0.40, Reed $0.50, ZipRecruiter, Dice and Seek about $1, LinkedIn $1-2, Wellfound $3, Google Jobs $5-9 (use sparingly). Career pages: about $0.045 per company. See the budget split in `system/sources/job-sources.md`. |
| Firecrawl | 300 credits | Search, scrape and job search use credits. Job search is capped per call with `max_credits`. |
| Apollo | Hit list: enrich at most 30 companies. Contacts: at most 30 companies × 2 people | Company enrichment can use credits. People search is free. Each work-email reveal is 1 credit per person found (0 if not found). Phone reveals cost extra and are off by default. |
| Clay | Hit list: enrich at most 30 companies. Contacts: at most 30 companies × 2 people | Each data point uses credits. |
| Firecrawl (contacts) | Counts toward the 300-credit run limit | The people search and each email lookup use credits. Always set `max_credits`. |
| Offer research | Built-in web search (free) first; Firecrawl at most 20 credits per offer | Never Apollo or Clay credits. Writing outreach costs nothing beyond the Claude plan. |

Prices change. Before a big run, check the current price the tool shows (Apify's actor details, Firecrawl's credit info) and use that.

## Before each run
1. Estimate the cost in plain terms ("about $1.50 of Apify credit and about 120 Firecrawl credits").
2. If it fits within the limits, go ahead. On the **first ever run**, ask anyway. **Finding contacts always asks first**, because it spends credits on people data.
3. If it goes over a limit, ask first and offer a cheaper option (fewer locations, fewer job titles).

## Never
- Buy, upgrade or change a plan on any tool.
- Turn on paid extras the user didn't ask for. Examples: email or contact enrichment inside a scraper, "company insights" add-ons, phone lookups.
- Run the same search twice in one day. Reuse today's files in `data/runs/<date>/` if they exist.

## Cheapest route first
- One broad search beats many narrow ones.
- Spread the budget across several sources rather than spending it all on one board. Five sources × 100 rows find more different companies than one source × 500 rows.
- Built-in web search is free. Use it for news when Firecrawl isn't connected or credits are low.
- Only enrich (Apollo, Clay) the top companies, after scoring. Never enrich everything.
- Reveal emails only for the people chosen (main + backup), never for every search result. Reuse contacts found in the last 90 days for free.
