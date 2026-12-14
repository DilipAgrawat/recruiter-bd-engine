# Recruiter BD Engine

**Your AI business development desk for recruiting and staffing firms.** It finds companies hiring in your niche right now, finds the decision-makers, builds an offer hiring managers reply to, and writes your outreach. You run it by chatting in plain English. No code.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Built for Claude Code](https://img.shields.io/badge/Built%20for-Claude%20Code-D97757)
![Also runs in](https://img.shields.io/badge/Also%20runs%20in-Codex%20%C2%B7%20Antigravity-4285F4)
![No code needed](https://img.shields.io/badge/Setup-no%20code-blue)

> **The open-source version of a paid FaastGrow system.** [FaastGrow](https://www.faastgrow.com) built the Recruiter BD Engine to do one job: business development for recruiting and staffing firms. We tested it end to end, and once it worked, we open-sourced it so any recruiter can use it. We don't just ship products. We test them, and when they work, we give them away.

---

## The problem it solves

Agency recruiters lose much of their week deciding **who** to call before they make a single call:

- Junior recruiters spend about **27% of their time researching new business and client contacts, plus 15% prospecting**, or roughly 18-23 hours a week ([Recruiter.com survey](https://www.recruiter.com/recruiting/how-much-time-do-recruiters-spend-not-filling-jobs)).
- Business development is the **second-biggest drain on an agency recruiter's day**, after sourcing ([Top Echelon survey](https://pinnacle.topechelon.com/survey-recruiter-productivity-or-lack-of-it/)).
- Across sales roles, reps spend only **28% of their week actually selling** ([Salesforce State of Sales](https://www.salesforce.com/news/stories/sales-research-2023/)).

Then the pitch lands in an inbox next to ten other agencies saying "we have great candidates."

## What you get

```mermaid
flowchart LR
  A[Say hi:<br/>6-round setup] --> B[Hiring<br/>Hit List]
  B --> C[Decision-makers<br/>+ verified emails]
  C --> D[3 offer cards<br/>you pick one]
  D --> E[Outreach pack:<br/>email, LinkedIn, call]
  E --> F[You send]
```

| You say | You get |
|---|---|
| "Find me companies that are hiring" | A ranked **Hiring Hit List** (HOT / WARM / WATCH) of companies in your niche and territory, each with why now, who to ask for and a one-line angle. Agencies and your own clients are removed. |
| "Find the contacts" | A main contact and a backup per company, with work emails labeled Verified, Likely, Risky or Not found, plus LinkedIn links and a source for every name. |
| "Help me create an offer" | 3 named offers built from your real wins and what's happening in your market. You pick one. |
| "Write my outreach" | 3-4 short emails, a LinkedIn note and follow-up messages, a call opener, objection handlers and a voicemail, plus a `.csv` ready for Instantly, Apollo or Lemlist. |
| "Check acme.com" | A one-screen verdict on any company: Call now, Worth a try, Wait or Skip. |
| "I called Acme, meeting Tuesday" | It remembers, so nobody gets pitched twice and opt-outs stay out for good. |

It works for **temp, contract, perm, boutique, retained, healthcare staffing, RPO and international** firms, with signal packs for 13 verticals (industrial, IT, engineering, healthcare, life sciences, finance, legal, sales, executive, construction, office support, education, hospitality) plus a general pack.

## Time it gives back

A typical week of BD for one recruiter covers 25 target companies. These are estimates; your numbers will vary with your niche and tools.

| Task | By hand | With the engine |
|---|---|---|
| Scan job boards, career pages and news; remove agencies and clients; rank who's worth a call | 5-8 hours | About 15 minutes per hit list |
| Find 2 decision-makers and verified emails per company | 2-3 hours | Minutes, after you approve the credits |
| Build an offer and write an email, LinkedIn and phone sequence | 3-4 hours | A 20-30 minute conversation |
| **Total** | **10-15 hours a week** | **About 1 hour** |

The outcome to aim for: more conversations with hiring managers who are **hiring right now**, often before other agencies spot the opening.

## Install

Pick the app you use. Each one takes about 2 minutes. The Recruiter BD Engine is a ready-made project folder: you download it once, open it in your AI app and start chatting.

### Claude Desktop (recommended)

You need a paid Claude plan (Pro, Max, Team or Enterprise).

1. Download the folder: **[Download ZIP](https://github.com/DilipAgrawat/recruiter-bd-engine/archive/refs/heads/main.zip)**.
2. Unzip it somewhere easy to find, for example *Documents*. You'll get a folder called `recruiter-bd-engine-main` (you can rename it).
3. Open Claude Desktop and switch to the **Code** tab.
4. Choose that folder as your project folder, and type:
   > **hi**

The assistant introduces itself, runs a short setup interview about your desk (6 rounds, skip anything), and then walks you through connecting your tools. The first time it saves a file or uses a tool, click **Allow** (or **Always allow**).

### Claude Code

Paste these lines into your terminal, one at a time:

```
git clone https://github.com/DilipAgrawat/recruiter-bd-engine.git
cd recruiter-bd-engine
claude
```

Then type **"hi"**.

<details>
<summary>Other ways to open it in Claude Code</summary>

**VS Code:** install the Claude Code extension, choose **File → Open Folder**, pick `recruiter-bd-engine`, open the Claude Code panel and type **"hi"**.

**No git?** Use the [Download ZIP](https://github.com/DilipAgrawat/recruiter-bd-engine/archive/refs/heads/main.zip) link, unzip it, then run `claude` from inside the folder.
</details>

### Other AI agents (Codex, Antigravity and more)

The repo includes an `AGENTS.md` file and skills in the open SKILL.md format (`.agents/skills/`), so agents that read them pick the system up automatically.

- **OpenAI Codex:** clone or download the folder, run `codex` inside it (or open the folder as a project in the Codex app or IDE extension), and type **"hi"**.
- **Google Antigravity:** choose **File → Open Folder**, pick the folder, and type **"hi"** in the agent panel.

Connect Firecrawl, Apify and Apollo as MCP servers in that app's settings. The 4 background helpers are a Claude feature, so elsewhere the agent runs their steps itself and a hit list takes a little longer. Everything else works the same way.

### Updating

New versions don't install themselves. To get the latest:

- **Installed with git (Claude Code, Codex, Antigravity):** in the folder, run `git pull`.
- **Installed from the ZIP:** download the new ZIP, then copy these folders from your old copy into the new one: `my-firm`, `data`, `hit-lists`, `contacts`, `offers` and `outreach`.

Your firm profile, lists, contacts and outreach live in your own folder and are never uploaded, so updating doesn't touch them.

New to all this? The step-by-step guide for non-technical users is in **[START-HERE.md](START-HERE.md)**.

## Tools you connect

| Tool | What it does | Needed? | Cost |
|---|---|---|---|
| **Firecrawl** or **Apify** | Reads job boards, career pages and news | Yes, at least one | Free plans to start. A normal run costs about $1-3. |
| **Apollo** (or Clay) | Decision-makers and verified work emails | For contacts | About 1 credit per email found |
| Airtable or your CRM | Tracks your list | Optional | Free plans available |
| Instantly, Apollo, Lemlist, Outlook | Sends what the engine writes | Optional | Your existing tool |

In Claude, tools connect through Settings → Connectors. In Codex and Antigravity, add them as MCP servers. The assistant guides you either way, and it always shows the cost before spending.

## Rules it never breaks

- **Writes, never sends.** You read every message and send it yourself.
- **Never invents.** No made-up candidates, placements, clients or numbers. Every signal links to its source and date.
- **Never guesses emails.** Every email is labeled honestly.
- **Respects "no".** Opt-outs and do-not-contact people are permanent.
- **Your data stays yours.** Profiles, lists and contacts stay in your folder and the tools you connect.

## Make it yours

Everything is plain-text instructions, so you can edit it without code. Change how your outreach sounds in `system/outreach/beliefs.md`, what counts as a hiring signal in `system/signal-packs/`, and how companies are ranked in `system/scoring.md`.

## Roadmap

✅ **Phase 1:** Hiring Hit List · ✅ **Phase 2:** decision-makers and emails · ✅ **Phase 3:** offers and outreach · 🔜 **Phase 4:** load and launch into Instantly or your CRM · 🔜 **Phase 5:** match your own candidates to open roles

## Built by FaastGrow

**Want help launching your outreach?** Dilip sets up and runs your campaigns with you: sending domains and inbox warm-up, deliverability, A/B testing and reply handling, so your outreach turns into job orders. **[Book a call](https://www.faastgrow.com/book)**

## License

MIT © 2026 FaastGrow. Free to use, change and share. See [LICENSE](LICENSE).
