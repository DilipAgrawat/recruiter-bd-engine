---
name: hit-list
description: Builds the recruiter's Hiring Hit List, a ranked list of companies in their niche and territory that are hiring now or about to hire, each with a "why now", who to ask for and a one-line angle. Searches many job sources (big boards, niche and country boards, company career pages) plus news and other signals, using whichever scraping tools are connected. Runs signal-scout, then lead-reader, then lead-scorer, saves the list as .md and .csv, and optionally pushes it to Airtable or the CRM. Use when the user says "build my hit list", "who's hiring", "find me leads", "find companies", "get me job orders", "run it", "today's list" or /hit-list.
---

# Hiring Hit List

## Step 0: Preflight (silent, fast)
1. If `my-firm/firm-profile.md` is missing, say "Let's set you up first. It takes about 10 minutes." and run the `setup` skill.
2. Read `my-firm/firm-profile.md`, `my-firm/tools.md`, `system/firm-types.md` (the firm's type), the signal pack(s) named in the profile (`system/signal-packs/<pack>.md`, main and second), `system/sources/job-sources.md` and `system/sources/signal-sources.md`.
3. **Work out the real mode** from the tools you can actually see right now, not from tools.md alone. Use every connected tool:
   - **full:** Firecrawl and Apify
   - **firecrawl-only** or **apify-only**
   - **preview:** neither is connected
   If tools.md is out of date, fix it quietly. If tools.md says a tool is connected but you can't see it, say so in one line ("Apify isn't showing up right now; I'll use Firecrawl.") and carry on.
4. **Preview mode: don't fake a real list.** Say:
   > "To build a real hit list I need to read job boards, and for that you need Firecrawl or Apify connected. Both are free to start and take about 5 minutes. Want to:
   > 1. Connect one now (recommended)
   > 2. See a quick preview first: up to 10 companies from a basic web search, with fewer dates and sources"

   If they choose the preview, run the pipeline with built-in web search only, cap it at 10 companies, and label the file and the chat reply **PREVIEW**. Afterwards, offer to connect a tool again.
5. If `data/runs/<today>/` already holds a finished hit list, ask: "I already built today's list. (1) show it, (2) build a fresh one?"

## Step 1: Plan the run and show the cost
Build the plan:
- **Titles:** up to 6 core titles from the profile, most placed first. With a second pack, take 4 from the main pack and 2 from the second. Executive-search firms use senior titles only.
- **Locations:** up to 3 from the core territory. If the territory is a whole state or region, use its 2-3 biggest metros unless the profile names cities. Add "remote" if the firm places remote roles.
- **Sources (the source mix):** follow "The source-mix rule" in `system/sources/job-sources.md`:
  - the big boards for the firm's countries (section D)
  - at least one niche board from the signal pack, if it has one (section C), plus any extra boards named in the profile
  - company career pages for target accounts, lapsed clients and the top companies after the first pass (section B)
  - aim for **4 or more different job sources**, using every connected tool
- **News and other signals:** 4-6 searches from the pack's recipes and `system/sources/signal-sources.md`, filled in with the territory and client industries. Executive search and RPO: 8-10. Add any public-data checks the pack lists (contract awards, visa filings and so on).
- **Target accounts:** up to 10 from `my-firm/target-accounts.csv`.
- **Lapsed clients:** up to 15 from `my-firm/lapsed-clients.csv`.
- **Enrichment:** if Apollo or Clay is connected, enrich at most the enrich limit (default 30) of the top companies that lack size data.

Estimate the cost (see `system/rules/money-and-credits.md` and the budget split in `job-sources.md`). Example, full mode, 6 titles × 3 locations: LinkedIn ~$1.00, Glassdoor + ZipRecruiter + Indeed ~$0.40, Dice ~$0.30, Google Jobs ~$0.50, career pages ~$0.70, plus about 100-150 Firecrawl credits.

Show the plan in 4-5 lines plus the cost:
> **Today's scan:** software engineer, data engineer, DevOps engineer, Salesforce developer, QA engineer, IT project manager
> **Where:** Dallas, Austin, Houston + remote
> **Sources:** LinkedIn, Indeed, Glassdoor, ZipRecruiter, Dice, Google Jobs, company career pages + 6 news searches
> **Plus:** 4 dream clients, 12 lapsed clients
> **Cost:** about $2.90 of Apify + about 130 Firecrawl credits · **Time:** about 10-15 minutes
> Go? (yes / change something)

On the **first run ever**, or if the estimate is over the limits, wait for a "yes". Otherwise, if the user already said "run it", proceed straight away.

## Step 2: Run the helpers in order
Create `data/runs/<YYYY-MM-DD>/`. Tell the user: "Scanning now across [N] job sources and the news. I'll come back with your list in about 10-15 minutes."

1. **signal-scout:** give it the run folder, today's date, the mode, the plan (titles, locations, sources, news and other-signal searches, target accounts, lapsed clients), the budget limits, the firm type, and the paths to the profile, pack(s), tools file and both source files. It writes `raw-signals.json` and `run-log.md`.
2. **lead-reader:** give it the run folder, the paths to the profile, pack(s) and `system/firm-types.md`, and whether enrichment is allowed (which tool, and the limit). It writes `companies.json` and updates `data/role-memory.csv`.
3. **lead-scorer:** give it the run folder, today's date and the profile path. It writes `scored.json`, `hit-lists/<date>-hit-list.md` and `hit-lists/<date>-hit-list.csv`, and updates `data/company-memory.csv`.

If a helper reports a problem (a tool failed, no results), decide:
- Partial data (for example, one board failed) → continue, and mention it in the final message.
- Nothing at all → stop. Explain in plain English and suggest a fix (connect a tool, widen the territory, add titles).

## Step 3: Deliver to Airtable or the CRM (only if the profile says so)
Follow `system/templates/crm-schema.md`. Upsert by domain, and never overwrite Status or Notes. Ask before the very first write. If Airtable statuses say `Not a fit` or `Job order won`, sync those back first (see the schema rules).

## Step 4: Present the result
Keep the chat reply short. The full list is in the file.

> **Your Hiring Hit List: Thu 11 Dec**
> 6 HOT · 11 WARM · 4 WATCH, from 486 job posts on 7 sources and 38 news items
> _One-line takeaway, e.g. "Data engineering roles are piling up at Dallas healthcare companies."_
>
> **Top 5 to call this week**
> 1. **Acme Health** (84 HOT): 4 data roles open, 2 for 35+ days, posted on 3 boards; new CIO in November. Ask for: CIO, then Director of Data
> 2. …
>
> Full list with sources and angles: `hit-lists/2026-12-11-hit-list.md` (also `.csv` for Excel)

Then the **booking line** from `system/rules/outreach-rules.md` (once).

Then offer next steps:
1. Find the decision-makers and their emails at the HOT and WARM companies: "find the contacts"
2. Create an offer for these companies (if there's no chosen offer in `offers/` yet): "help me create an offer"
3. Dig into one company: "check [name]"

## Status updates (any time)
When the user reports an outcome ("called Acme", "Beta is now a client", "Gamma: not a fit"):
- Update `status` and `notes` in `data/company-memory.csv`: `contacted`, `client` or `not-a-fit`.
- For `client` or `not-a-fit`, also offer to add the company to `my-firm/exclusions.csv`.
- If Airtable is connected, update the Status field there too.
