# Job sources: where to look for open roles

The hit list is only as good as the places we look. **Never rely on one or two boards.** Different employers post in different places:
- Small manufacturers post on Indeed and ZipRecruiter.
- Startups post on Wellfound and their own Greenhouse or Lever page.
- Hospitals post on their own Workday or iCIMS career site and on nursing boards.
- UK firms use Reed and Totaljobs. Australian firms use Seek.

A company that posts the same role on 3+ boards is usually struggling to fill it. That's a signal too (see `system/scoring.md`).

_Scraper names and prices were checked in December 2026. They change. The scout always re-checks before running (see "Picking a scraper" below)._

---

## The routes (which tool reaches which source)

| Route | What it is | Good for |
|---|---|---|
| **Firecrawl job search** | One tool that searches many job sites and employers' own career pages. Rows come back already cleaned up. A row is marked `open` when the role was confirmed on the employer's own board. | The default for most searches. Also the best way to list **one company's** open roles (`company` = domain). |
| **Firecrawl data library** | Ready-made readers for specific boards and public data: Indeed, Glassdoor, ZipRecruiter, Wellfound, Built In, USAJOBS, Y Combinator jobs, and employer boards on Greenhouse, Lever, Workday, iCIMS, Ashby, SmartRecruiters, Workable, BambooHR, JazzHR, Paycom, Rippling, Teamtailor, SuccessFactors and more. | Reaching a **specific** board when the job search doesn't cover it. Find readers with the library search (`ls /library/jobs`), run them with the library read. Some accounts don't have library access. If refused, skip it and use another route. |
| **Apify scrapers** | One scraper per board, pay per result. | Bulk pulls from LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, Dice, Seek, Reed and others, with posted dates. |
| **Apollo** | Job postings for a company you already know (`organizations_job_postings`). | Checking target accounts, lapsed clients and top companies. Not for discovery. |
| **Web search** (Firecrawl search or Claude's built-in search) | `site:` searches on any board. | Niche boards with no scraper. Returns links, not clean rows, so read only the promising ones. |

---

## A. Big general boards

| Board | Countries | Firecrawl | Apify (first choice → backup) | Approx. Apify cost |
|---|---|---|---|---|
| **LinkedIn Jobs** | All | none direct. Use web search `site:linkedin.com/jobs` sparingly | `curious_coder/linkedin-jobs-scraper` | ~$1-2 per 1,000 |
| **Indeed** | US + 26 countries | job search (`provider: "indeed"`), or the `indeed-com` library reader | `valig/indeed-jobs-scraper` | ~$0.10 per 1,000 |
| **Glassdoor** | US (Apify covers more) | `glassdoor-com` library reader | `valig/glassdoor-jobs-scraper` → `bebity/glassdoor-jobs-scraper` | ~$0.40 per 1,000 |
| **ZipRecruiter** | US (Apify: also UK, IE, NZ, DE, FR, IN) | `ziprecruiter-com` library reader | `silentflow/ziprecruiter-scraper-ppe` → `blackfalcondata/ziprecruiter-job-scraper` | ~$1 per 1,000 |
| **Google Jobs** (picks up Monster, CareerBuilder, SimplyHired, niche boards and career sites in one search) | All | none direct | `crw/google-jobs-scraper` → `johnvc/Google-Jobs-Scraper` | ~$5-9 per 1,000. **Use sparingly:** 1-2 searches per run |
| **Multi-board in one run** (LinkedIn, Indeed, Glassdoor, Google, ZipRecruiter) | All | n/a | `openclawai/job-board-scraper` | ~$5 per 1,000. Use only when single-board scrapers fail |

## B. Company career pages (the employer's own job board)

The most trustworthy source. It confirms a role is **still open**, catches roles that never reach job boards, and exposes how many roles a company really has.

| Route | How |
|---|---|
| Firecrawl job search | `company` = domain. Add `query` for one role. `boards_only: true` returns only roles confirmed on the employer's board |
| Firecrawl data library | Readers for Greenhouse, Lever, Workday, iCIMS, Ashby, SmartRecruiters, Workable, BambooHR, JazzHR, Paycom, Rippling, Teamtailor, SuccessFactors and more (needs the employer's board name or URL) |
| Apify | `conserving_celerytop/live-career-page-jobs-api` (company name or domain in; about $0.045 per company) → `memo23/career-site-ats-jobs-api` (about $4 per 1,000 jobs; leave email lookups **off**) |
| Apollo | `organizations_job_postings` for a known company |

**Always use this route for:** target accounts, lapsed clients, and the top 10-15 companies after the first pass (to confirm the roles are still open and count the real volume).

## C. Niche boards, by vertical

Each signal pack lists its niche boards. The common ones:

| Vertical | Boards | Route |
|---|---|---|
| IT & tech | Dice | Apify `solidcode/dice-scraper` → `shahidirfan/Dice-Job-Scraper` (~$1 per 1,000) |
| | Built In | `builtin-com` library reader, or web search `site:builtin.com/job` |
| | Wellfound (startups) | `wellfound-com` library reader, or Apify `clearpath/wellfound-api-ppe` (~$3 per 1,000) |
| | Y Combinator startups | `ycombinator-com` library reader |
| | Remote boards (Himalayas, Remotive, We Work Remotely) | library readers (`himalayas-app`, `remotive-com`) or web search |
| Healthcare | Nurse.com | Apify `shahidirfan/nurse-com-jobs-scraper` (small; check it works first) |
| | NHS Jobs (UK) | Apify `shahidirfan/NHS-UK-jobs-Scraper` |
| | Vivian, Health eCareers, Incredible Health, PracticeLink (physicians), Doximity | web search `site:` or Google Jobs |
| | Hospital and health-system career sites (mostly Workday and iCIMS) | route B |
| Public sector (US) | USAJOBS | `usajobs-gov` library reader (free public data) |
| Finance & accounting | eFinancialCareers | web search `site:efinancialcareers.com` |
| Life sciences | BioSpace | web search `site:biospace.com/job` |
| Legal | LawCrossing, the ABA career center | web search `site:` |
| Education | SchoolSpring, K12JobSpot, EdJoin (California), HigherEdJobs | web search `site:` |
| Startups (any role) | Wellfound, YC, Built In | see above |

## D. Country boards

| Country | Must-use boards | Route |
|---|---|---|
| **US** | Indeed, LinkedIn, Glassdoor, ZipRecruiter, Google Jobs (+ Dice for tech, USAJOBS for public sector) | sections A and C |
| **UK** | Indeed UK, LinkedIn, **Reed**, **Totaljobs**, **CV-Library** (+ NHS Jobs for healthcare) | Reed: Apify `scrapersdelight/reed-jobs-scraper` (~$0.50 per 1,000). Totaljobs and CV-Library: Google Jobs, web search `site:`, or the multi-board Apify scraper `truefetch/job-search` (covers CV-Library) |
| **Australia / NZ** | **Seek**, Indeed AU, LinkedIn, Jora | Seek: Apify `bovi/seek-jobs-scraper` → `lergassy/seek-jobs-scraper` (~$1 per 1,000). Jora: web search |
| **Canada** | Indeed CA, LinkedIn, **Job Bank**, Glassdoor | Indeed with the Canada country setting. Job Bank: web search `site:jobbank.gc.ca` |
| **Ireland** | IrishJobs, Indeed IE, LinkedIn | web search, Indeed |
| Other | Indeed's country site + LinkedIn + the biggest local board | web search for "biggest job board in [country]" once, then note it in the profile |

---

## The source-mix rule (every hit-list run)

1. **Use at least 4 different job sources** when the tools allow it. With only one tool connected, still reach at least 2-3 sources through it (for example, Firecrawl job search + 2 library readers, or Apify LinkedIn + Indeed + Glassdoor).
2. **No single source may supply more than half the rows.** If one board floods the results, cap it and pull more from the others.
3. **Always include:**
   - the big boards for the firm's countries (section D)
   - at least one niche board from the firm's signal pack (section C), if one exists
   - company career pages (section B) for target accounts, lapsed clients and the top companies
4. **Match the source to the firm type** (see `system/firm-types.md`). Executive search leans on news and leadership signals more than job boards. Temp staffing leans on high-volume boards (Indeed, ZipRecruiter, Glassdoor, Google Jobs).
5. **Record every source used** in the run log with its row count, so the recruiter can see the spread ("Indeed 112 · Glassdoor 64 · ZipRecruiter 51 · LinkedIn 88 · career pages 37 · Dice 22").

## Picking a scraper (Apify)

1. Try the first-choice scraper above. Check it with `fetch-actor-details`: is it active, what does it cost per result, and what are its input fields.
2. If it's deprecated, failing, or priced far above normal, search the Apify Store for `"<board> jobs"` and pick:
   - not deprecated
   - the most monthly users, with a rating of 4+ if it's rated
   - a per-result price no higher than about $5 per 1,000 jobs (Google Jobs may cost more; keep it to small pulls)
3. **Never** turn on paid add-ons: email or contact lookups, "company insights", salary benchmarks, or detail pages you don't need.
4. Write any swap into the run log ("Glassdoor: first choice failed, used bebity/glassdoor-jobs-scraper instead").

## Budget split (inside the run limits from `my-firm/tools.md`)

A sensible split of a US$3 Apify budget for a 6-title × 3-location run:
- LinkedIn ~$1.00
- Glassdoor + ZipRecruiter + Indeed ~$0.40
- Niche board (Dice, Seek, Reed, …) ~$0.30
- Google Jobs (1-2 searches) ~$0.50
- Career pages for up to 15 companies ~$0.70

Firecrawl covers whatever Apify doesn't, inside its own credit limit. If only Firecrawl is connected, spread its credits the same way: job search across several titles and locations, 2-3 library readers, and career pages for the top companies.
