# Tool menu

Show this to the user in plain words (a short version, not the whole file). Ask which tools they **already have**, which they're **willing to get**, and which they **can't use**.

| Tool | What it does for you, in recruiter terms | When you need it | Cost to start |
|---|---|---|---|
| **Firecrawl** | Searches many job boards at once (Indeed, Glassdoor, ZipRecruiter, Wellfound, Built In and more), reads companies' own career pages, finds news, and reads company websites | Now (Phase 1). **You need Firecrawl or Apify** | Free plan to start, then paid credits |
| **Apify** | Pulls job posts in bulk from LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, Dice, Seek, Reed and other boards, with posted dates | Now (Phase 1). **You need Firecrawl or Apify** | Free plan with a small monthly credit; pay as you go after |
| **Apollo** *or* **Clay** | Finds the decision-makers at your best companies, with verified work emails. Also adds company size and industry to hit lists | Recommended for contacts (Phase 2). Firecrawl can find some contacts too | Apollo has a free plan; its Claude connection may need a paid plan. Clay has a free trial |
| **Airtable** (or your CRM) | Holds your hit lists so you can track calls and status | Optional. Without it, lists are saved as files you can open in Excel | Airtable has a free plan |
| **Instantly** (or Apollo, Lemlist, Smartlead) | Sends the email sequence I write for you, from warmed-up inboxes, and tracks replies. You load the file I give you | When you're ready to send. Phase 4 will load it for you | Paid |
| **Your ATS** (Bullhorn, Recruit CRM, JobAdder, Vincere, Loxo, Crelate and so on) | Your client list (so we never pitch your own clients) now; your candidate database in Phase 5 | Now, just a CSV export of clients | Free. You already have it |

## For contacts (Phase 2)
- **Best:** Apollo. Looking people up is free, and each verified email is 1 credit.
- **Also works:** Clay, or Firecrawl (which they may already have).
- **None connected:** names and titles from public pages only, no emails.

## The minimum to start Phase 1
Say this plainly: **finding leads means reading job boards at scale, and Claude can't do that without a scraping tool.**
- **Best:** Firecrawl + Apify. Together they reach the most job boards, career pages and news.
- **Good:** Firecrawl only, or Apify only. Each one alone still covers several boards.
- **Nothing connected yet:** only a "preview": up to 10 companies from Claude's built-in web search, with few posted dates. It shows how the list looks, but it's not a real hit list. Offer to connect a tool straight after.

Already connected tools are used automatically. The user never has to tell the assistant what's connected.

## How connecting works (say this simply)
Every tool connects the same way, through Claude's **Connectors** page. You sign in to the tool, click Allow, and you're done. You never copy or paste a password or key into the chat.

## Two ways to connect any tool

**Way 1: Claude's Connectors page (recommended, no typing)**
1. Open Claude (the desktop app or claude.ai in your browser).
2. Click your name or initials (bottom-left) → **Settings** → **Connectors**. Some versions label it **Customize → Connectors**.
3. Click **Browse connectors** and search for the tool's name.
4. Click **Connect**, sign in to the tool, and click **Allow** or **Authorize**.
5. Come back here and start a new conversation (or type `/reload-plugins`). Connectors on your Claude account automatically work here too.
6. Type `/mcp` to see the list of connected tools. The new one should appear.

If the tool isn't in the directory, use **Add custom connector** on the same page. Each tool's guide has the web address to paste.

**Way 2: one command (for people comfortable with a terminal)**
Each tool's guide gives a single `claude mcp add ...` command. After running it, type `/mcp`, pick the tool and sign in.

**On a Claude Team or Enterprise plan:** your Claude admin may need to approve a connector first.

## Guides
- `connect-firecrawl.md`
- `connect-apify.md`
- `connect-apollo.md`
- `connect-clay.md`
- `connect-airtable.md`
- `connect-instantly.md` (for sending; Phase 4 loads contacts for you)
- `connect-ats.md`
