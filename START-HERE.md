# Recruiter BD Engine: start here

> **The open-source version of a paid FaastGrow system.** FaastGrow built the Recruiter BD Engine for recruiting and staffing firms, tested it end to end, and released this version once it worked, so any recruiter can use it.

**What this is:** your AI BD assistant. Every time you ask, it scans many job boards, companies' own career pages and the news in your niche and territory, and finds companies that are **hiring now or about to hire**. It cuts out agencies and your own clients, and hands you a ranked **Hiring Hit List** with the reason to call, who to ask for and a one-line angle. Then it finds **the decision-makers** at your best companies, with verified work emails and LinkedIn links, helps you build an **offer** hiring managers want to reply to, and **writes your outreach**: emails, follow-ups, LinkedIn messages, a call opener and a voicemail.

**Who it's for:** any recruiting or staffing firm. Temp, contract, perm, boutique, retained search, healthcare staffing, RPO or international, in any niche: industrial, IT, engineering, healthcare, life sciences, finance, legal, sales, executive, construction, office support, education, hospitality and more.

**You run it by chatting.** No coding, and no commands to learn. Just type what you want, like you'd ask a colleague.

---

## What you need
1. **A paid Claude plan** (Pro or Max) at claude.ai
2. **The Claude desktop app** (download it from claude.ai/download), or VS Code with the Claude Code extension
3. **This folder** saved somewhere on your computer, for example in Documents
4. **At least one scraping tool: Firecrawl or Apify.** Both are free to start. They're what let the assistant read job boards. Having both is best. The assistant walks you through connecting them step by step.
5. **For contacts: Apollo** (recommended) or Clay. They find decision-makers' verified work emails. Firecrawl can find some too.
6. **To send emails (optional):** any email tool you already use (Instantly, Apollo, Lemlist, Outlook...). The assistant writes the messages; you send them.

## Get started (5 minutes)
1. Open the **Claude desktop app** and go to the **Code** section.
2. Choose **this folder** (`recruiter-bd-engine`) as the project folder.
3. In the chat box, type **hi**.
4. Answer the questions about your desk. It's 6 short rounds, and you can skip any.
5. When it asks, connect your tools. It shows you exactly where to click.
6. Say **"find me companies that are hiring"** and get your first list in about 10-15 minutes.
7. Say **"find the contacts"** to get the decision-makers at your HOT and WARM companies.
8. Say **"help me create an offer"**, pick the offer you like, then say **"write my outreach"**. You get the emails, LinkedIn messages and call opener, plus a file ready to load into your email tool.

The first time the assistant uses a tool or saves a file, Claude may ask for permission. Click **Allow**. If you don't want to be asked again for that tool, click **Always allow**.

## Things you can say
| Say this (in your own words) | What happens |
|---|---|
| "Find me companies that are hiring" | A fresh ranked list of companies to call |
| "Find the contacts" or "Who do I call at Acme?" | Names, titles, verified work emails and LinkedIn links |
| "Help me create an offer" | 3 offers hiring managers want to reply to; you pick |
| "Write my outreach" | Emails, follow-ups, LinkedIn messages, call opener and voicemail |
| "Fix this email" (paste it) | A shorter, sharper version that passes the spam check |
| "She replied 'send me info', what do I say?" | A short reply you can send |
| "Check acme.com" | A one-screen BD verdict on any company |
| "Connect my tools" | Step-by-step help connecting Firecrawl, Apify, Apollo, Airtable and more |
| "I called Acme, meeting Tuesday" | It remembers, so your lists stay fresh |
| "We also place nurses now" | It updates your profile |
| "Help" or "What can you do?" | A simple menu of everything it can do |

Not sure what to type? Just say **"help"**, and pick a number from the menu.

_Prefer shortcuts? You can also type `/hit-list`, `/find-contacts`, `/build-offer`, `/write-outreach`, `/company-check`, `/connect-tools`, `/setup` or `/help`. Completely optional._

## Where your files are
- `hit-lists/`: every hit list (`.md` to read, `.csv` for Excel or Google Sheets)
- `contacts/`: every contact sheet (`.md` to read, `.csv` to load into your CRM or email tool)
- `offers/`: your offers, with the research behind them
- `outreach/`: your outreach packs (`.md` to read, `.csv` to load into your email tool)
- `my-firm/`: your profile, connected tools, exclusions and dream clients
- `data/`: the system's memory. Leave this folder alone.

## Good to know
- **It never contacts anyone.** It researches and writes. You send the messages and make the calls.
- **It tells you the cost before spending.** A typical hit list costs about $1-3 in tool credits. Contacts cost about 1 Apollo credit per verified email.
- **It never invents facts.** Every signal links to its source and date, and every contact has a source.
- **Every message uses real facts only.** No invented candidates, placements or numbers. Your wins come from your profile, and you approve the offer before anything is written.
- **Want help launching?** Dilip sets up and runs campaigns with you: sending domains, inbox warm-up, deliverability, A/B testing and reply handling. [Book a call](https://www.faastgrow.com/book).
