# Tools: {{firm_name}}

_Last checked: {{date}} · The assistant re-checks connections at the start of every conversation and updates this file._

| Tool | Job in the system | Needed from | User has it? | Connected & tested? | Notes |
|---|---|---|---|---|---|
| Firecrawl | Job search across many boards and company career pages, news, company websites | Phase 1. **Firecrawl or Apify is required for hit lists** | {{yes/no/will get}} | {{yes/no}} | |
| Apify | Bulk job scraping: LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, Dice, Seek, Reed and more | Phase 1. **Firecrawl or Apify is required for hit lists** | | | |
| Apollo | Company size/industry and job postings; **decision-makers and verified work emails** (main route for contacts) | Phase 1 optional, **Phase 2 recommended** | | | |
| Clay | Alternative to Apollo for enrichment and contacts | Phase 1 optional, Phase 2 (if no Apollo) | | | |
| Airtable / CRM: {{crm_name}} | Where the hit list lives | Phase 1 optional | | | |
| Instantly | Sending the email sequences the system writes (user loads the CSV) | Optional; Phase 4 loads for you | | | |
| ATS: {{ats_name}} | Clients to exclude now; candidates in Phase 5 | Phase 1 (spreadsheet export), Phase 5 | | | {{connector / CSV export / not possible}} |

## Budget limits per hit-list run
- Apify: US${{apify_limit, default 3}}
- Firecrawl: {{firecrawl_limit, default 300}} credits
- Apollo / Clay: enrich at most {{enrich_limit, default 30}} companies

## Budget limits per contact search
- Contact limit: at most {{contact_limit, default 30}} companies × {{contacts_per_company, default 2}} people
- Apollo: 1 credit per work email found. Always shown and approved before spending.
- Firecrawl: counts toward the run limit above
- Phone numbers: off unless asked for a specific person

## Contact route
{{apollo | clay | firecrawl | light}}
<!--
apollo    = Apollo people search (free) + work-email reveal (1 credit each). Best.
clay      = Clay contact search + work-email data point.
firecrawl = Firecrawl people search + email lookup. Good backup if they have no Apollo or Clay.
light     = no contact tool: names and titles from public pages only, no emails.
-->


## Mode
{{full | firecrawl-only | apify-only | preview}}
<!--
full           = Firecrawl + Apify. Widest reach: every board in system/sources/job-sources.md.
firecrawl-only = Firecrawl job search + data library readers + news. Good reach.
apify-only     = Apify scrapers across several boards + free web search for news. Good reach.
preview        = no scraping tool yet. Only for a quick taste with Claude's built-in web search: up to 10 companies,
                 few posted dates, clearly labeled "preview". Not a real hit list. Always offer to connect a tool.
-->
