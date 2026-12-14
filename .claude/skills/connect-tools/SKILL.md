---
name: connect-tools
description: Walks a non-technical recruiter through connecting their tools to Claude one at a time (Firecrawl, Apify, Apollo, Clay, Airtable or another CRM, Instantly, and their ATS via CSV or connector), tests each connection with a free or near-free check, and records the result in my-firm/tools.md. Use when the user says "connect my tools", asks how to connect a specific tool, asks whether a tool is working, or says "test Apify", "test Firecrawl" and similar.
---

# Connect tools

Goal: get the tools the user has or will get connected and tested, one at a time, with zero tech jargon.

## Step 1: Know where we are
1. Read `my-firm/tools.md`. If it doesn't exist, run the tool questions from round 6 of the `setup` skill first.
2. **Check what's already connected** by looking at the tools available to you in this conversation. A tool counts as connected if you have tools whose names contain:
   - `firecrawl` → Firecrawl
   - `apify` → Apify
   - `apollo` → Apollo
   - `clay` → Clay
   - `airtable` → Airtable
   - `instantly` → Instantly
   - the ATS or CRM name the user gave (for example `hubspot`, `bullhorn`)
3. Tell the user in one short list what's connected and what isn't. Example:
   > ✅ Firecrawl: connected
   > ⬜ Apify: not connected yet
   > ⬜ Airtable: not connected (optional)
   > ⏭ Instantly: optional, only when you're ready to send

## Step 2: Pick the next tool
If **neither Firecrawl nor Apify** is connected, start there and say why in one line: "These two are what let me read job boards. Without one of them I can't build a real hit list. Both are free to start."

If a tool is already connected, don't walk them through it again. Just test it (step 4).

Suggest this order and only cover what they have or will get:
1. Firecrawl
2. Apify
3. Apollo (or Clay): needed for decision-makers' verified emails
4. ATS client export (CSV)
5. Airtable or their CRM
6. Instantly (only if they already have it)

Ask: "Shall we connect [tool] now? Takes about 3 minutes."

## Step 3: Walk them through it
Open the matching guide in `system/tools/` (`connect-<tool>.md`) and give the steps **one block at a time**: account first, then connecting, then "tell me when you've clicked Allow". Wait for the user between blocks.

Important things to tell them:
- Connecting happens on Claude's **Settings → Connectors** page, in their browser or the desktop app. They don't type keys into this chat.
- After connecting, they need to **start a new conversation** here (or type `/reload-plugins`) before the tool shows up. Reassure them: "Everything is saved. When you come back, just say 'continue connecting tools'."
- If they're on a Claude Team or Enterprise plan, an admin may need to approve the connector.

## Step 4: Test each tool (cheap or free checks only)

| Tool | Test | Cost |
|---|---|---|
| Firecrawl | Scrape the firm's own home page (markdown, main content only) and quote its page title | about 1 credit |
| Apify | Search the Apify Store for "LinkedIn jobs" and "Glassdoor jobs" and confirm the first-choice scrapers in `system/sources/job-sources.md` are found and active | free |
| Apollo | Fetch the user's Apollo profile or credit balance | free |
| Clay | Get the current workspace | free |
| Airtable | List bases. Then **ask** before creating the `BD Engine - [firm]` base with the `Hit List` table from `system/templates/crm-schema.md` | free |
| Instantly | List sending accounts or campaigns. **Read only.** Never send, create or change anything | free |
| ATS (connector) | List a few companies, read only | free |
| ATS (CSV) | Read the file and count rows. Map the columns: company name, website, last job order date | free |

Report each result in one line: "✅ Apify works: I can see the LinkedIn, Glassdoor and ZipRecruiter job scrapers." If a test fails, use the "If it doesn't work" section of that tool's guide.

## Step 5: Import clients (if they gave a CSV)
1. Read the CSV and find the company name, website or domain, and last job order date columns. Ask if it's unclear.
2. Last job order within 12 months, or no date given → add to `my-firm/exclusions.csv` with reason `client`.
3. Last job order 6-12 months ago → also add to `my-firm/lapsed-clients.csv` (win-back candidates). Clients with a last job order over 12 months ago go **only** to `lapsed-clients.csv`.
4. Report back: "Imported 142 clients: 118 active (I'll never pitch them cold), 24 lapsed (I'll flag them if they start hiring again)."

## Step 6: Save and suggest next
1. Update `my-firm/tools.md`: the connected/tested column, today's date, and the mode (full / firecrawl-only / apify-only / preview).
2. Offer next steps:
   1. Build your first hit list: just say **"build my hit list"**
   2. Connect another tool
   3. See everything I can do: say **"help"**
