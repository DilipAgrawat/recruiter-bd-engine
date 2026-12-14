---
name: company-check
description: Quick BD research on one company. Is it hiring in the recruiter's niche, how long have roles been open, is there news (expansion, funding, new leader), is it a client or excluded, what does it score, and who should they ask for? Returns a one-screen card with a verdict: Call now, Worth a try, Wait, or Skip. Checks the company's own career page plus job boards and news. Use when the user says "check acme.com", "is [company] worth calling?", "research [company]", "what do you know about [company]", pastes a company website, or types /company-check.
argument-hint: "[company name or website]"
---

# Company check

## 1. Identify the company
- Take the name or website from the user. If you only have a name and several companies share it, ask one quick question (city? website?).
- Find the domain with one search if it's missing.
- Look it up in `my-firm/exclusions.csv`, `my-firm/lapsed-clients.csv`, `my-firm/target-accounts.csv` and `data/company-memory.csv`. If it's a current client or off-limits, say so first: "Heads up: Acme is on your client list." Ask whether they still want the check.

## 2. Gather evidence (keep it cheap: about 10-40 Firecrawl credits or under $0.20 of Apify)
Use every connected tool, and check **at least 2-3 sources**, not just one board.
1. **Open roles** in the firm's niche:
   - **The employer's own career page first** (it proves the roles are still open): Firecrawl job search with `company` = domain, or the Apify career-page scraper, or Apollo company job postings.
   - **Then 1-2 boards**, to see how long roles have been out there and how widely they're posted: Firecrawl job search with `query` = core title + `company`, or the Apify LinkedIn or Glassdoor scraper filtered to the company (about 25 results). Add the pack's niche board if it has one.
   - No scraping tool connected? Use web search for `<company> careers <niche title>` and `"<company>" jobs site:indeed.com`, and say the check is lighter than usual.
2. **News and other signals**, last 90 days: one search for `"<company>"` plus expansion, new facility, funding, contract, appoints, acquisition, layoffs. Add one pack-specific check if it's cheap (for example a contract-award search for an engineering firm's prospect).
3. Optional, only if Apollo or Clay is connected: one enrichment for size and industry. Tell the user if it costs a credit.
4. Use the firm type (`system/firm-types.md`) to judge what matters: for a retained-search firm, a new CEO outweighs ten junior postings.

Follow `system/rules/data-honesty.md`: every fact needs a source and a date.

## 3. Score
Use `system/scoring.md` (fit + intent) on this one company. Use `role-memory.csv` for first-seen dates if the company has been seen before.

## 4. Answer with one card

> **Acme Logistics** · acmelogistics.com · Columbus, OH · 3PL · about 800 staff
> **Verdict: Call now** (82 HOT, Fit 42 · Intent 40)
> **Why now:** 6 warehouse roles open; 2nd-shift forklift unfilled 35 days; new DC announced Nov 18.
> **Open roles:** Forklift Operator (2nd), 35 days · Material Handler ×4, 6 days · Maintenance Tech, 12 days
> **Ask for:** Distribution Center Manager, then HR Manager
> **Angle:** "Is the 2nd-shift forklift role still open? Happy to send a couple of certified operators' profiles."
> **Watch out:** none / "Says no agencies" / "Already uses an agency"
> **Sources:** [Their careers page](url) (checked today) · [Indeed](url) (Nov 6) · [LinkedIn](url) (Nov 6) · [News](url) (Nov 18)

**Verdict by score:**
- 75+ → **Call now**
- 60-74 → **Worth a try**
- 45-59 → **Wait** (I'll keep watching it)
- under 45, or excluded → **Skip**, with the reason

## 5. Save and offer
1. Add or update the company in `data/company-memory.csv` and the roles in `data/role-memory.csv`.
2. Offer (for "Call now" or "Worth a try", put the contacts first):
   1. Find the decision-makers and their emails here: "find the contacts at [company]"
   2. Add it to your dream-client watch list
   3. Write a message to this company from your offer: "write an email to [company]"

No booking line on a single company check.
