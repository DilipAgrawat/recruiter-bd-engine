# Roadmap

| Phase | Builds | Uses | Status |
|---|---|---|---|
| **1. Hiring Hit List** | Firm profile, tool setup, signal tracking, AI lead reading, scoring, daily hit list, company check, memory | Firecrawl, Apify, optional Apollo/Clay, optional Airtable/CRM, ATS CSV | **Live** |
| **2. Decision-makers** | Main contact + backup for HOT/WARM companies, chosen by role, company size and firm type; verified work emails, LinkedIn links and a source for each; contact sheet (.md + import-ready .csv); contact memory with opt-outs | Apollo (first), Clay, or Firecrawl; web search for names only | **Live** |
| **3. Offers + outreach** | Offer cards built through a short conversation (research from hit lists + buyer language, 3 cards per round, scored); outreach packs: email sequence, LinkedIn note and messages, call opener, switchboard line, voicemail, multichannel schedule; spam guard and QA on every message; variables in the user's sending-tool format; ready-to-load CSV from the contact sheet; quick rewrites and reply help; test log | Firm profile, hit lists, contact sheets; free web search, light Firecrawl | **Live** |
| **4. Load and launch** | Push verified contacts and the chosen copy into Instantly or the CRM (the recruiter still presses send); sync replies and statuses back; feed results into the test log | Instantly, CRM/ATS | Next |
| **5. Candidates + learning** | Show which of the firm's own candidates fit each open role (feeds blind-profile offers), and track signal → offer → reply → job order to re-weight scoring and offers | ATS (connector or export) | Planned |

**What this system never does:** send, schedule or queue outreach, or contact anyone. It writes; the recruiter sends (`system/rules/outreach-rules.md`).

The system follows the 80/20 rule. It does the research and grind work: who's hiring, why now, who to contact, what to offer and what to say. The recruiter still sends the messages, makes the calls, builds the relationships and agrees the terms.
