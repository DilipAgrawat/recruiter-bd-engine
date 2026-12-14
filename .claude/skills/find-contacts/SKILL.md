---
name: find-contacts
description: Finds the decision-makers at the recruiter's best companies, a main contact and a backup per company, with their title, verified work email, LinkedIn link and a source for each. By default it runs on the HOT and WARM companies from the latest hit list. It can also run on companies the user names. Uses Apollo first, then Clay, then Firecrawl, with a light web-search mode if none is connected. Saves a contact sheet (.md) and an import-ready file (.csv). Messages are written afterwards by write-outreach. Use when the user says "find the contacts", "who do I call at Acme", "get me names and emails", "find decision-makers", "who's the hiring manager", "find contacts for my top 10" or /find-contacts.
argument-hint: "[optional: company names, or 'top 10']"
---

# Find contacts (decision-makers)

Read `system/contacts.md` (who to look for, email labels, reuse) before you start. This skill researches people; messages come next, from `write-outreach`.

## Step 0: Preflight (silent, fast)
1. If `my-firm/firm-profile.md` is missing, run the `setup` skill first.
2. Read `my-firm/firm-profile.md`, `my-firm/tools.md`, `system/firm-types.md` and the profile's signal pack(s). Profiles and tools files made before Phase 2 have no contact sections. Use the defaults (2 contacts per company, phones off, contact limit 30), and quietly add the missing sections from `system/templates/firm-profile.md` and `system/templates/tools.md`.
3. **Work out the contact route** from the tools you can actually see right now:
   - **Apollo** connected → Apollo (main route)
   - else **Clay** → Clay
   - else **Firecrawl** → Firecrawl people search + email lookup
   - else → **light mode**: built-in web search for public pages only. Names, titles and sources, but **no emails**. Say so up front:
     > "To find verified emails I need Apollo or Clay connected (Firecrawl works too). Without one I can still find names and titles from public pages, but no emails. Want to:
     > 1. Connect Apollo now (recommended, about 5 minutes)
     > 2. Go ahead with names only"
   If Apollo is connected but fails mid-run, fall back to the next route and say so in one line.

## Step 1: Pick the companies
- **Default:** the HOT and WARM companies from the latest hit list in `hit-lists/` (read the run's `data/runs/<date>/scored.json` for full records). Order by rank.
- **Named companies** ("find contacts at Acme and Beta"): use those. If a company has no record yet, run a quick `company-check` first for its domain, size and "ask for" titles, or at least find its domain with one search.
- **"Top 10" or "just the HOT ones":** do what they said.
- Cap at the **contact limit** in `my-firm/tools.md` (default 30 companies). If there are more, take the top ones by rank and say how many were left out.
- Drop excluded, client and `not-a-fit` companies (they shouldn't be on the list anyway, but check).
- **Reuse:** for each company, check `data/contact-memory.csv`. Fresh contacts (under 90 days) are reused for free. Only the rest need a search.
- If the latest hit list is more than 7 days old, say so and offer to build a fresh one first. Don't insist.

## Step 2: Two passes, one "yes"
The work runs in two passes so the user approves spending only once, on an exact number:
- **Pass 1, pick the people:** find who works at each company and choose the best main and backup contact. No emails yet.
- **Pass 2, get the emails and write the sheet:** reveal work emails for the chosen people only, then write the contact sheet.

Create (or reuse) `data/runs/<YYYY-MM-DD>/`. The helper is **contact-finder**. Give it, every time:
- the run folder, today's date and the **pass** (`pick` or `finish`)
- the route (apollo / clay / firecrawl / light), contacts per company (profile setting, default 2) and the credit cap
- the list of companies (name, domain, location of the open roles, size, tier, score, ask_for, why_now, top role, max days open, angle) and the reused contacts to carry over
- the paths to `system/contacts.md`, the profile, the signal pack(s), `system/firm-types.md`, `system/templates/contacts.md`, `system/templates/data-formats.md` and `data/contact-memory.csv`

### Apollo route (search is free, emails cost 1 credit each)
1. Say: "Looking up the decision-makers at your [N] companies. This part is free and takes a few minutes."
2. Run **contact-finder, pass `pick`**. It writes `<run>/contact-picks.json` and reports how many people it chose, how many already have an email on file in Apollo (free) and how many need a reveal.
3. Show a short preview (top 5 companies, name and title only), then ask for the spend. Apollo's connection has its own required confirmation wording and may first check whether the account uses a "waterfall" lookup. Call Apollo's profile check once (credit usage and waterfall capability), then ask using Apollo's exact sentence for the real count, for example:
   > "This will enrich 22 people and consume up to 22 credits (1 credit per match, no charge for unmatched). Do you want to proceed?"

   If the account defaults to a waterfall lookup (variable cost), follow Apollo's wording for that, and recommend the standard lookup to keep costs predictable.
4. On "yes", run **contact-finder, pass `finish`**. Tell it the user approved revealing work emails for exactly the people in `contact-picks.json` (state the count and the lookup type) in batches of 10, and that phones and personal emails stay off.

### Clay or Firecrawl route (the search itself uses credits)
1. Estimate the spend for both passes: companies × contacts per company. For Firecrawl, set a hard `max_credits` cap from the budget in `my-firm/tools.md`. For Clay, use the figure Clay shows if it gives one.
2. Ask once:
   > **Find contacts for:** 14 companies (6 HOT, 8 WARM) · 2 people each · 3 already found earlier (free)
   > **Cost:** up to about 120 Firecrawl credits · **Time:** about 5-8 minutes
   > Go? (yes / fewer companies / just the HOT ones)
3. On "yes", run **contact-finder** `pick`, then `finish`, with the approved cap.

### Light mode (no contact tool)
No spend. Run `pick` with route `light`, then `finish`. The sheet has names, titles and sources, and the email column says "Not found: connect Apollo to get emails".

### Either route
Never start spending without a clear "yes". If the user says "fewer" or "just the HOT ones", trim the list and ask again.

Pass `finish` writes `<run>/contacts.json`, `contacts/<date>-contacts.md` and `contacts/<date>-contacts.csv`, and it updates `data/contact-memory.csv`.

If the helper reports partial results (nobody found at some companies), carry on and mention it. If nothing was found at all, explain in plain English and suggest a fix: another tool, wider titles, or checking the company domain.

## Step 3: Present the result
Keep the chat short. The full sheet is in the file.

> **Your contact sheet: Thu 11 Dec**
> 26 people at 14 companies · 19 verified emails · 4 likely · 1 risky ⚠ · 2 not found
>
> **Top 5 to call first**
> 1. **Acme Logistics** (84 HOT): **Jane Ortiz**, Distribution Center Manager · ✅ verified email · backup: Tom Reyes, HR Manager
> 2. …
>
> Full sheet with emails, LinkedIn links and sources: `contacts/2026-12-11-contacts.md` (also `.csv`, ready to load into your CRM or email tool)

No booking line on contact sheets.

Then the next steps. If the user has no chosen offer in `offers/` yet, put "create an offer" first:
1. Write the outreach for these people (emails, LinkedIn, call opener): "write my outreach"
2. Show the full sheet here
3. Find contacts for more companies

Mention once: "Tell me what happens ("Jane at Acme: meeting Tuesday") and I'll keep your memory up to date." 

## Status updates (any time)
When the user reports on a **person** ("Jane said not now", "Tom left Acme", "Jane asked us not to contact her", "emailed Jane"):
- Update that person's `status` and `notes` in `data/contact-memory.csv`: `contacted`, `replied`, `meeting`, `not-now`, `left-company`, `do-not-contact` or `opted-out`.
- `do-not-contact` and `opted-out` are permanent. The system never surfaces that person again. Confirm in one line.
- A meeting or a job order also updates the company in `data/company-memory.csv` (`contacted` or `client`).

## Never
- Leave a message request unanswered. If the user asks for one mid-run, finish the sheet, then hand straight over to `write-outreach` to write it.
- Guess a name, title or email, or build an email from a pattern.
- Reveal phone numbers or personal emails unless the user asks for a specific person, after quoting the extra cost.
- Contact anyone. This skill finds the people; `write-outreach` writes their messages, and the recruiter sends them.
