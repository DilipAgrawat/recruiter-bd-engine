---
name: help
description: Explains to a recruiter, in plain English, what this BD system does (hit lists, contacts, offers, outreach writing), what tasks it can do, how to ask for them (just chatting, no commands needed), which tools they need and why, what it costs, where their files are, and what's coming in later phases. Use when the user says help, asks what the system can do, asks how to use it, seems confused or stuck, says "what now", or types /help.
---

# Help

Answer what they asked. For a general "help", or when they seem lost, show this card, adjusted to their setup: use their name and niche, mark which tools are connected (check the tools you can actually see), and put the most useful next step first. Keep it to one screen.

> **What I do**
> I find companies in your niche that are hiring now or about to. I search many job boards (Indeed, LinkedIn, Glassdoor, ZipRecruiter, the boards your niche uses, and companies' own career pages), plus news about openings, funding, contracts and new leaders. I cut out agencies and your own clients, score the rest, and give you a ranked **Hiring Hit List**: why each company is worth a call, who to ask for, and a one-line angle. Then I find **the decision-makers** at your best companies, with verified work emails. I help you build an **offer** hiring managers actually reply to, and I **write your outreach**: emails, follow-ups, LinkedIn messages, a call opener and a voicemail. You send them; I never send anything.
>
> **You don't need any commands. Just tell me what you want, in your own words:**
> - "Find me companies that are hiring" → your hit list
> - "Find the contacts" or "Who do I call at Acme?" → names, titles, verified emails and LinkedIn links
> - "Help me create an offer" → 3 offers hiring managers want to reply to, built from your own wins and what's happening in your market
> - "Write my outreach" → emails, LinkedIn messages, a call opener and a voicemail, ready to load into your email tool
> - "Fix this email" (paste it) or "She replied, what do I say?" → a rewrite or a reply in seconds
> - "Check acme.com" or "Is Beta Corp worth calling?" → a quick verdict on one company
> - "Connect my tools" or "Is Apify working?" → step-by-step help
> - "Change my territory to Texas" or "We also do nursing now" → I update your profile
> - "I called Acme, meeting Tuesday" or "Beta is now a client" → I remember it
> - "Import my clients" (drag in a spreadsheet from your ATS) → I'll never pitch your own clients
>
> **Your tools:** ✅ Firecrawl · ⬜ Apify · ⬜ Apollo · … _(you need Firecrawl or Apify for hit lists, and Apollo or Clay for verified emails)_
>
> **Where your stuff is**
> - Hit lists: the `hit-lists` folder (open the `.csv` in Excel or Google Sheets)
> - Contact sheets: the `contacts` folder
> - Offers: the `offers` folder · Outreach packs: the `outreach` folder
> - Your profile: `my-firm/firm-profile.md`
>
> **Coming next**
> - Phase 4: load your contacts and messages into Instantly or your CRM, and track replies
> - Phase 5: match your own candidates to open roles
>
> What would you like to do? Type a number:
> 1. [their most useful next step]
> 2. [second]
> 3. [third]

If they prefer shortcuts, mention once: "If you like, you can also type /hit-list, /find-contacts, /build-offer, /write-outreach, /company-check, /connect-tools, /setup or /help."

Don't put the booking line on the help card. Use it only when they ask for help sending or launching campaigns (see below).

## Common questions (answer briefly when asked)
- **"Is this real? Does it work? Who made it?"** Yes, it's real and it works. It's the open-source version of a paid system FaastGrow built for recruiting and staffing firms. They tested it end to end and released it once it worked, so any recruiter can use it. Follow "About this system" in `CLAUDE.md`: no promised reply rates or revenue, no invented clients or numbers.
- **"What is a command?" / "Do I have to type commands?"** No. Commands are optional shortcuts that start with a slash. Typing what you want in plain words works just as well.
- **"What tools do I need?"** At least one of **Firecrawl** or **Apify** to read job boards; both have free plans. Both together reach the most boards. For decision-makers' verified emails: **Apollo** (recommended) or Clay. Firecrawl can find some too. Optional: Airtable or your CRM (to track your list), and an email tool such as Instantly to send the outreach I write (you load the file I give you). Just say "connect my tools" and I'll walk you through each one.
- **"How do you find the contacts?"** For each company I pick a main contact and a backup: the person who owns the open roles, plus HR or talent acquisition, adjusted for the company's size and how your firm works. Every name has a source, and every email is labeled Verified, Likely, Risky or Not found. I never guess an email.
- **"What does finding contacts cost?"** With Apollo, looking people up is free, and each email costs 1 credit (nothing if not found). I show you the names first and ask before spending. Contacts found in the last 90 days are reused for free.
- **"Why do I need tools at all?"** Finding leads means reading thousands of job posts across many boards. Firecrawl and Apify do that reading. Without them I can only do a small preview with a basic web search.
- **"Which job boards do you check?"** It depends on your niche and country. Usually Indeed, LinkedIn, Glassdoor, ZipRecruiter and Google Jobs, plus niche boards (for example Dice for tech, nursing boards for healthcare, Seek in Australia, Reed in the UK) and companies' own career pages. Each list shows the sources it used.
- **"What does it cost?"** Claude needs a paid plan (Pro or Max). Firecrawl and Apify both have free plans to start. A normal run costs about $1-3 of Apify credit plus some Firecrawl credits. I always tell you the cost first and never go over your limits.
- **"Can I run it every morning automatically?"** For now, open me and say "build my hit list". It takes about 10-15 minutes. Automatic scheduling is on the roadmap.
- **"Why is a company missing?"** I drop agencies, your clients and off-limits companies, places outside your territory, roles outside your niche, and companies with recent layoffs. Ask "why isn't X on my list?" and I'll check that run's records.
- **"Is my data safe?"** Your profile, lists, contacts, offers and messages stay in this folder and in tools you connect yourself. I never contact anyone.
- **"Can you write my emails / LinkedIn messages / call script?"** Yes. First we build the offer (what you give hiring managers that makes them reply), then I write the whole sequence: 3 emails, a LinkedIn note and messages, a call opener and a voicemail. Every message is short, checked against a spam-word list, and uses only real facts. Say "help me create an offer" or "write my outreach".
- **"Why build an offer first?"** Because hiring managers get agency emails every week. The words matter much less than what you're offering. "3 operators who can start Monday" gets replies; "we have great candidates" doesn't.
- **"Can you send them for me?"** No. I write, you send: from your email tool, LinkedIn or phone. Loading contacts and messages into Instantly or your CRM is Phase 4. If you want someone to set up and run the campaigns with you, give the booking line from `system/rules/outreach-rules.md`.
- **"Where do I paste the messages?"** The outreach pack has a `.csv` with names and roles filled in, in the right format for your tool (Instantly, Apollo, Lemlist and others). Load it, paste the emails into your sequence, send yourself a test first.
- **"Can I change how you write?"** Yes. Tell me ("never offer free candidates", "I like to sign off with Cheers") and I'll remember it for every message.
- **"How do I start over?"** Say "reset my profile". I'll confirm before changing anything.
- **"Something's not working."** Say what you see. I'll check which tools are connected and walk you through the fix.
