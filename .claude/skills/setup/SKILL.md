---
name: setup
description: First-time setup interview for any recruiting or staffing firm (temp, contract, perm, boutique, retained search, healthcare staffing, RPO, international; any niche). Asks short rounds of questions about the firm, how it works, what it places, territory, clients, tools and preferences, then writes the firm profile every other part of the system reads. Also used to update the profile ("change my niche", "we also do nursing now", "add a client to exclusions", "update my territory"). Use when my-firm/firm-profile.md does not exist, or when the user asks to set up, start over or change their profile.
---

# Setup: build the firm profile

Goal: in about 10 minutes of easy questions, learn enough about the firm that every hit list fits them like a glove. Follow `system/rules/talking-to-recruiters.md`. The user may not know any commands, so tell them they can just answer in their own words.

## Before you start
- If `my-firm/firm-profile.md` already exists, you're in **update mode**: ask what they want to change, change only that, show the changed lines, and confirm. Don't re-run the whole interview. If they add a new niche ("we also do nursing now"), add a second signal pack (see round 2).
- If it doesn't exist, open with something like:
  > "Hi! I'm your BD assistant. I find companies in your niche that are hiring now, or about to, tell you why each one is worth a call, find who to contact, and write your outreach. First I need to learn about your desk. It's 6 quick rounds, about 10 minutes. Just answer in your own words, and say 'skip' to anything you'd rather not answer."

## Shortcut: read their website first
After round 1, if they gave a website and Firecrawl (or another web-reading tool) is connected, read the home page plus the about/services/jobs pages. That costs only a few credits. Pre-fill rounds 2-3 from it and ask them to **confirm or correct** instead of typing from scratch:
> "From your site it looks like you place travel nurses and allied staff across Texas and Oklahoma, mostly 13-week contracts. Is that right? What would you add or change?"

If no tool is connected, use the built-in web search, or simply ask.

## The 6 rounds (max 3 questions per message)

**Round 1: You and your firm**
1. Your first name and your firm's name?
2. Your website?
3. How many recruiters are on the team, and your role (owner, BD lead, recruiter)?

**Round 2: How you work and what you place**
1. Which best describes how you work? Pick one or two:
   1. Temp or high-volume staffing (hourly workers, bill rate + markup)
   2. Contract staffing (contractors on assignments, hourly or day rate)
   3. Perm recruitment on contingency (fee when you place)
   4. Boutique specialist (small team, deep niche)
   5. Retained or executive search
   6. Healthcare staffing (travel, per diem, locum, allied)
   7. RPO or project recruitment (you run a client's hiring)
   8. International recruitment (placing people across borders)
2. What do you place? Pick the closest, or just describe it:
   1. Industrial, warehouse, manufacturing, drivers
   2. IT and tech
   3. Engineering and technical
   4. Healthcare (nursing, allied, physicians, home care)
   5. Life sciences (pharma, biotech, med device, clinical)
   6. Finance and accounting
   7. Legal
   8. Sales and marketing
   9. Executive and leadership roles (any industry)
   10. Construction and skilled trades
   11. Office support, customer service, HR
   12. Education (teachers, SPED, substitutes)
   13. Hospitality, events and retail
   14. Something else (tell me what)
3. Your 5-10 most placed job titles, most common first.

**Map the answers:**
- Firm type → `system/firm-types.md`. One main type, plus an optional second with a rough split ("contract 70%, perm 30%").
- Niche → signal pack, using `system/signal-packs/README.md`. Answers 1-13 map to `industrial`, `it-tech`, `engineering`, `healthcare`, `life-sciences`, `finance-accounting`, `legal`, `sales-marketing`, `executive-search`, `construction-trades`, `office-support`, `education`, `hospitality-retail`. "Something else" maps to `general`. Read the README to see whether their words fit an existing pack first (for example, "accountancy" is finance-accounting and "travel nursing" is healthcare).
- **Two niches?** (For example, "IT and engineering".) Set a main pack and a second pack. Hit lists search both and use the main pack for "who to ask for" when it's unclear.
- **Retained or executive search** (firm type 5) also adds the `executive-search` pack, as main or second pack, whatever the industry.
- **Boutique or executive search:** set the default list size to 15 (`system/firm-types.md`).

Confirm in one line: "Got it: contract IT staffing (with some perm), watching software, data and cloud roles."

**Round 3: Where and who**
1. Your territory: which countries, then which cities, states or regions? How far out will you go? Do you place remote roles?
2. What size companies are your sweet spot (number of employees)? Which industries are your clients usually in?
3. Who usually says "yes" to working with you at a client (job titles)?

The countries decide which job boards to use (`system/sources/job-sources.md` section D). For example, UK → Reed, Totaljobs, CV-Library; Australia → Seek.

**Round 4: Who NOT to pitch, and who you'd love to win**
1. Your current clients and any off-limits companies. Easiest: export them from your ATS as a spreadsheet (I'll walk you through it). Or type the top names, or say "later".
2. Which ATS do you use? (Bullhorn, Recruit CRM, JobAdder, Vincere, Loxo, Crelate, Avionte, Ceipal, Zoho Recruit, other, none)
3. Any dream clients you want me to watch every time? (Optional)

If they choose an export, give them the short steps from `system/tools/connect-ats.md` (Path A).

**Round 5: Your proof** (keeps the one-line angle on each card honest, helps score role value, and becomes the proof in your offers and emails. Keep it light. "Skip" is fine.)
1. One or two recent wins you're proud of. For example: "Filled 40 seasonal pickers for a 3PL in 10 days".
2. In one sentence, why do clients pick you over other agencies?
3. Typical pay range of the roles you fill, and your fee or markup (optional).

**Round 6: Tools and preferences**
Before asking, check which tools are **already connected** (tool names containing `firecrawl`, `apify`, `apollo`, `clay`, `airtable`, `instantly`, or their CRM or ATS name). Say what you found: "Good news: Firecrawl is already connected, so I can use it straight away."

Then ask:
1. Show the short tool menu from `system/tools/tool-menu.md`. Which others do you have, or are you willing to get? Be clear: **to build real hit lists you need at least Firecrawl or Apify** (both are free to start). Both together reach the most job boards.
2. Do you want lists kept in Airtable or your CRM, or are files on your computer fine? (Files are fine to start.)
3. How many companies on each hit list (default 25, or 15 for boutique and executive search), and how often: daily, 2-3 times a week, or weekly?

## Write the files
Use the templates in `system/templates/`:
1. `my-firm/firm-profile.md`, from `system/templates/firm-profile.md`. Fill every field you have. Write `unknown` or `not given` for skipped fields. Never invent.
2. `my-firm/tools.md`, from `system/templates/tools.md`. Mark what's connected now (from your check), what they have, and what they'll get. Set the mode (see the template). Use the default budget limits unless they gave their own.
3. `my-firm/exclusions.csv`, with header `company_name,domain,reason,added_date`. Add any names they typed. Reason is `client`, `off-limits`, `do-not-contact` or `competitor`.
4. `my-firm/target-accounts.csv`, with header `company_name,domain,notes`. Add dream clients, if any.
5. `my-firm/lapsed-clients.csv`, with header `company_name,domain,last_job_order_date`. Fill it only from a client import.
6. If `data/company-memory.csv` doesn't exist, create it with the header from `system/templates/data-formats.md`.

## Wrap up
Show a short summary card (not the whole file):
> **Your BD profile**
> Firm: … · Type: contract staffing (+ perm) · Niche: IT & tech
> Territory: … · Job boards I'll use: Indeed, LinkedIn, Glassdoor, ZipRecruiter, Dice, company career pages
> Watching titles: …
> Excluding: N clients · Watching: N dream clients
> Tools ready: … · Still to connect: …

Ask: "Anything to fix?" Then offer next steps. If no scraping tool is connected, put connecting first:
1. Connect your tools (needed for hit lists, about 5 minutes): just say **"connect my tools"**
2. Build your first hit list: say **"build my hit list"**
3. Create your first offer: say **"help me create an offer"**
4. See everything I can do: say **"help"**
