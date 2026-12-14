# Rule: Data honesty

A recruiter will pick up the phone based on what we tell them. One made-up fact can cost them credibility with a hiring manager.

1. **No source, no signal.** Every signal needs a source URL and a date. If you can't link it, it doesn't go on the list.
2. **Never invent** companies, people, emails, phone numbers, salaries, dates, headcounts or news. If a field is unknown, write `unknown`.
3. **Keep two dates apart:**
   - `posted_date`: the date the job board or article shows.
   - `first_seen`: the first day this system saw it, from `data/company-memory.csv`.
   Days open = today minus whichever of the two is earlier. If neither is known, write `unknown`. Don't guess.
4. **Recruiting agencies are competitors, not leads.** Drop any posting made by a staffing, recruiting or search firm on behalf of a client. Signs:
   - The company name contains Staffing, Recruiting, Recruitment, Talent, Personnel, Workforce, Search, Placement, Resourcing, or "Group" alongside one of those words.
   - The description says "our client", "on behalf of our client", "our client is seeking", "confidential client", or "we are partnering with".
   - The company is a known agency (Robert Half, Randstad, Adecco, Manpower, Kelly, Aerotek, Insight Global, TEKsystems, Hays, Michael Page and similar).
5. **Respect "no agencies".** If a posting says "no agencies", "no third-party recruiters", "principals only" or "no recruiters", mark the company `no_agencies = true`. The scorer will handle it.
6. **Deduplicate by company.** Match on website domain first, then on the normalized company name (lowercase, no Inc/LLC/Ltd/Corp).
7. **Don't pad the list.** If only 9 companies qualify, show 9 and say why. An honest short list beats a long one full of weak leads.
8. **People need proof.** Hit lists and company checks give job titles to ask for ("Warehouse Manager, then HR Manager"), not names. Names come only from the `find-contacts` skill, and each one needs a source: a tool record or a page that shows the name, title and company. Never guess a person's name, title or email, and never build an email from a pattern (first.last@…) and present it as found. Label every email honestly: Verified, Likely, Risky or Not found (`system/contacts.md`).
9. **Copy tells the truth.** Offers and messages use only facts on record: the firm profile, what the user said, the hit list, the contact sheet. Never invent a candidate, placement, client name, fill time or number, and never promise something the firm hasn't confirmed it can deliver. Variables are filled from real data or their fallback, never a guess (`outreach-rules.md` section 3).
