# Data formats

The helpers pass work to each other through files in `data/runs/<YYYY-MM-DD>/`. Keep to these shapes exactly.

## 1. `raw-signals.json`, written by signal-scout
A JSON array. One object per signal (one job posting, or one news item):

```json
{
  "signal_id": "s-001",
  "company_name": "Acme Logistics",
  "company_domain": "acmelogistics.com",
  "signal_code": "A1",
  "kind": "job",
  "headline": "Forklift Operator - 2nd Shift",
  "location": "Columbus, OH",
  "posted_date": "2026-11-06",
  "seen_date": "2026-12-11",
  "source": "linkedin",
  "via": "apify",
  "source_url": "https://...",
  "pay": "$19-21/hr",
  "snippet": "Up to 500 characters of the posting or article that show the signal",
  "flags": ["urgency", "no_agencies", "uses_agency", "agency_posting", "contract"]
}
```

Notes:
- `kind`: `job` or `news`.
- `source`: the board or source the item came from, lowercase with hyphens. For example `linkedin`, `indeed`, `glassdoor`, `ziprecruiter`, `google-jobs`, `dice`, `wellfound`, `builtin`, `seek`, `reed`, `totaljobs`, `cv-library`, `usajobs`, `nurse-com`, `nhs-jobs`, `career-page` (the employer's own board), `news`, `press-release`, `contract-award`, `visa-filing`, `web`. If Firecrawl job search doesn't say which board, use `firecrawl-jobs`.
- `via`: the tool that fetched it: `firecrawl`, `apify`, `apollo` or `web-search`.
- `company_domain`: `null` if unknown. `posted_date`: `null` if unknown.
- `flags`: use only these values: `urgency`, `no_agencies`, `uses_agency`, `agency_posting`, `contract`, `repost`, `pay_raise`, `layoffs`, `visa_sponsorship`, `confirmed_open` (seen open on the employer's own board in this run).

## 2. `companies.json`, written by lead-reader
A JSON array. One object per company:

```json
{
  "company_name": "Acme Logistics",
  "domain": "acmelogistics.com",
  "location": "Columbus, OH",
  "industry": "Third-party logistics",
  "size_estimate": "500-1,000",
  "size_source": "apollo | website | linkedin | unknown",
  "open_roles": [
    {"title": "Forklift Operator - 2nd Shift", "location": "Columbus, OH", "posted_date": "2026-11-06", "days_open": 35, "pay": "$19-21/hr", "url": "https://...", "boards": ["indeed", "ziprecruiter", "career-page"], "confirmed_open": true}
  ],
  "open_roles_count": 6,
  "sources": ["indeed", "ziprecruiter", "linkedin", "career-page", "news"],
  "signals": [
    {"code": "A1", "summary": "Forklift role open 35 days", "date": "2026-11-06", "url": "https://..."},
    {"code": "B1", "summary": "New DC announced in Grove City", "date": "2026-11-18", "url": "https://..."}
  ],
  "no_agencies": false,
  "uses_agency": false,
  "in_house_recruiters": "unknown",
  "why_now": "6 warehouse roles open, 2nd-shift forklift unfilled 35 days, new DC announced Nov 18.",
  "ask_for": ["Distribution Center Manager", "HR Manager"],
  "angle": "Your 2nd-shift forklift role has been open over a month. We have certified operators ready this week.",
  "notes": ""
}
```

## 3. `scored.json`, written by lead-scorer
The same objects as `companies.json`, plus:

```json
{
  "fit": {"niche": 15, "location": 10, "size": 10, "role_value": 5, "agency_friendly": 5, "total": 45},
  "intent": {"base": 25, "stacking": 5, "urgency": 0, "freshness": 0, "target": 0, "total": 30},
  "score": 75,
  "tier": "HOT",
  "excluded_reason": null
}
```

Excluded companies stay in the file with a reason in `excluded_reason`, and `tier` is `EXCLUDED`.

## 4. `data/company-memory.csv`, the long-term memory (one row per company)
```
domain,company_name,first_seen,last_seen,times_seen,last_score,last_tier,oldest_open_role_date,status,notes
```
- `status`: `new`, `on-list`, `contacted`, `client`, `not-a-fit`, `excluded`. The user can change it by chatting ("mark Acme as contacted").
- `oldest_open_role_date`: the earliest posted or first-seen date among roles still open. This is how the system spots roles that stay open across runs.

## 5. `data/role-memory.csv`: role-level memory, maintained by lead-reader
```
company_key,company_name,title,location,first_seen,last_seen,url
```
- `company_key`: the domain if known, otherwise the normalized company name.
- This file is how the system knows a role has stayed open across runs, even when the job board hides the original posted date.

## 6. `hit-lists/<YYYY-MM-DD>-hit-list.csv`, the import-ready export
```
rank,tier,score,fit,intent,company,domain,location,why_now,open_roles_count,top_role,max_days_open,ask_for,angle,sources,status
```
`sources` holds the URLs, separated by ` | `. `status` starts as `New`.

---

## Phase 2: contacts

## 7. `contact-picks.json`, written by contact-finder (pass `pick`)
A JSON array. One object per company:

```json
{
  "company_name": "Acme Logistics",
  "domain": "acmelogistics.com",
  "rank": 1,
  "tier": "HOT",
  "score": 84,
  "ladder": ["Distribution Center Manager", "Operations Manager", "HR Manager"],
  "nobody_found": false,
  "picks": [
    {
      "role": "main",
      "full_name": "Jane Ortiz",
      "first_name": "Jane",
      "last_name": "Ortiz",
      "title": "Distribution Center Manager",
      "location": "Columbus, OH",
      "linkedin_url": "https://www.linkedin.com/in/...",
      "route": "apollo",
      "tool_ref": {"apollo_id": "64b...", "clay_task_id": null, "clay_entity_id": null},
      "email_on_file": false,
      "why_picked": "Runs the Columbus DC where the 6 open roles are",
      "source": "Apollo people search, 2026-12-11",
      "source_url": null
    }
  ]
}
```
- `role`: `main` or `backup`.
- `last_name` may be masked in Apollo search results. Keep what the tool gave. Pass `finish` fills in the full name from the reveal.
- `email_on_file`: true when the tool already holds an email for this person (an Apollo saved contact). No reveal is needed.
- `source_url`: required for route `light` (the page that names the person). Optional for tool routes.

## 8. `contacts.json`, written by contact-finder (pass `finish`)
Same shape as section 7, plus these fields on each pick:

```json
{
  "email": "jane.ortiz@acmelogistics.com",
  "email_label": "Verified",
  "email_source": "apollo",
  "phone": null,
  "reused": false
}
```
- `email_label`: `Verified`, `Likely`, `Risky` or `Not found` (`system/contacts.md`, section 3).
- `email`: `null` when not found. Never a guessed pattern.

## 9. `contacts/<YYYY-MM-DD>-contacts.csv`, the import-ready export
One row per person:
```
rank,tier,score,company,domain,contact_role,first_name,last_name,full_name,title,email,email_label,linkedin_url,person_location,why_now,top_role,max_days_open,angle,source,found_date,status
```
- `contact_role`: `main` or `backup`. `status` starts as `New`.
- `why_now`, `top_role`, `max_days_open` and `angle` are copied from the company record, so a CRM or email tool can use them later as personalization fields. They're facts, not messages.
- **Ready-to-load rows** are those with `email_label` `Verified` or `Likely`. The `.md` sheet says how many there are. The outreach pack's CSV (`write-outreach`, `system/outreach/variables.md`) and Phase 4 loading use only those.

## 10. `data/contact-memory.csv`, long-term memory of people (one row per person)
```
person_key,company_domain,company_name,full_name,title,email,email_label,linkedin_url,first_found,last_checked,status,notes
```
- `person_key`: the LinkedIn URL if known, otherwise `<lowercase full name>|<company domain>`.
- `status`: `found`, `contacted`, `replied`, `meeting`, `not-now`, `left-company`, `do-not-contact`, `opted-out`. The user changes it by chatting ("Jane at Acme: meeting Tuesday", "Tom left Acme").
- `do-not-contact` and `opted-out` are permanent. The system never surfaces that person again.
- Reuse rule: under 90 days since `last_checked` → reuse for free. Older → re-check that they're still in the role.
