# Signal sources beyond job boards

Job postings show who is hiring **now**. These sources show who is **about to** hire, often 30-90 days before the postings appear. That's when an agency that calls first wins the job order.

Use several of these on every run, alongside the job sources in `system/sources/job-sources.md`. Which ones matter most depends on the signal pack and the firm type (executive search lives on news; temp staffing lives on facility openings).

_Availability was checked in December 2026. Firecrawl data library readers need library access on the user's Firecrawl account. If a reader is refused, use the web-search route instead. Never stop the run over it._

---

| Signal | Why it predicts hiring | Route (best first) |
|---|---|---|
| **News and press releases** (openings, expansions, contracts, launches) | Companies announce growth before they post roles | Firecrawl search with `sources: ["news"]` and `tbs: "qdr:m"` (past month) → Claude's built-in web search. Press-release wires: add `site:globenewswire.com`, `site:prnewswire.com`, `site:businesswire.com` |
| **Funding rounds** | Fresh money is spent on people within 30-90 days | Firecrawl data library (funding providers; Firecrawl also has a ready "freshly funded hiring shortlist" recipe in its library skills) → news searches: `"raises" "Series A" OR "Series B" [industry] [city]` |
| **Government contract and grant awards** | A won contract means staff to deliver it, often fast | **US:** Firecrawl library readers for SAM.gov and USASpending → web search `site:sam.gov` or `site:usaspending.gov` [company]. **UK:** web search `site:contractsfinder.service.gov.uk` or `site:find-tender.service.gov.uk`. **Canada:** Firecrawl library `canadabuys-canada-ca` → web search `site:canadabuys.canada.ca`. **Australia:** web search `site:tenders.gov.au` |
| **Economic-development announcements** | State and city press releases name the company, the site and "will create X jobs" | Web search: `"will create" jobs [state] site:.gov` · `"economic development" "new facility" [state]` |
| **Construction starts and permits** | A building going up means a site to staff | News: `"breaks ground" [city]`, `"groundbreaking" [industry] [state]`, `"building permit" [company]` |
| **Leadership changes** | New leaders build teams; departures create searches | News: `"appoints" OR "names" [title] [industry]`, `"steps down" OR "retires" [title] [industry]` |
| **Mergers, acquisitions and private equity deals** | New owners add or replace leaders and finance teams | News: `"acquired by" "private equity" [industry] [state]`, `"completes acquisition" [industry]` |
| **US visa labor filings (H-1B LCA, PERM)** | A company filing for many foreign workers in a role has a lasting shortage of that role | Firecrawl library reader `dol-gov` (search filings by employer and job title, by state) |
| **Healthcare facility news** | New hospitals, units, clinics and approvals mean nurse and allied hiring | News: `"new hospital" OR "new clinic" OR "opens" [state]`, `"certificate of need" approved [state]` |
| **School and public budgets** | Bond approvals and new schools mean teacher and SPED hiring | News: `"bond" approved "new school" [county]`, `"school district" "teacher shortage" [state]` |
| **Company data** (size, industry, job count) | Confirms fit and real volume | Apollo company search and enrich → Clay → Firecrawl `people_company_search` / `people_company_enrich` (if available) → the company website |

## Negative signals (check before a company goes on the list)

| Signal | What to do | Route |
|---|---|---|
| **Layoffs or WARN notices** (US mass-layoff filings) in the last 90 days | Exclude the company (rule 5 in `system/scoring.md`) | News: `"[company]" layoffs`. Web search: `"WARN notice" [state] [company]` |
| **Hiring freeze or closure** | Exclude | News: `"[company]" "hiring freeze" OR "closing" OR "bankruptcy"` |
| **Posting says it's handled by an agency or MSP** | Keep the company, but flag `uses_agency` | The posting text |

## How many to run
- Default: **4-6 news or other-signal searches** per run (from the signal pack's recipes), plus negative checks only for the top 25 companies.
- Executive search and RPO firms: **8-10** news searches; this is their main source.
- Always fill in the territory and the client industries from the firm profile. Never run a search with a blank `[state]` or `[industry]`.

## Rules for using these signals
- A news item only counts if it names **a specific company** and a **specific event** inside the territory or client industries.
- Use the article's own date as `posted_date`. Older than 90 days → don't use it (older than 180 days for funding or contract awards that run for years).
- One event reported by 5 outlets is **one** signal. Keep the most detailed source.
