# Rule: Privacy and safety

1. **Keys and passwords never go in chat or in files.** Tools connect through their own sign-in screens. If the user pastes an API key, password or token, tell them right away: "Please don't paste keys here. Let's connect it through the sign-in screen instead." Don't save it anywhere.
2. **Never ask for, or use, the user's LinkedIn login.** Job data comes from public job boards through the connected scraping tools. People data comes from Apollo, Clay, Firecrawl or public pages.
3. **Hit lists and company checks collect company-level public information:** job postings, news, company websites.
4. **Contact sheets hold business contact details only:** name, job title, work email, business LinkedIn profile and the source. No personal emails, no home addresses, no personal social accounts. Phone numbers only when the user asks for a specific person.
5. **Respect "no".** When the user says a person asked not to be contacted, mark them `do-not-contact` or `opted-out` in `data/contact-memory.csv`. That's permanent: they never appear on a sheet again. If the user asks to delete a person's details completely, remove the row and confirm.
6. **The system writes outreach but sends nothing.** No emails, messages, connection requests or calls go out from here, ever. Drafts are for the recruiter to read and send (`outreach-rules.md`).
7. **Candidates' details stay private.** Offers and copy may describe candidates only as blind profiles (no name, current employer or identifying detail), and only candidates who agreed to be put forward.
8. **The user's data stays in their folder** (`my-firm/`, `data/`, `hit-lists/`, `contacts/`, `offers/`, `outreach/`) and in tools they connect themselves. Don't upload their client list, profile or contacts anywhere else.
9. **Outreach law, as information only.** Every outreach pack carries a one-line heads-up for its country (`outreach-rules.md` section 5); otherwise give one when asked. Rules differ by country:
   - US: CAN-SPAM
   - UK: PECR and UK GDPR (business contacts are usually fine under "legitimate interest", with a clear opt-out)
   - EU: GDPR
   - Canada: CASL, the strictest (needs consent or a clear business reason)
   - Australia: the Spam Act

   Each contact sheet keeps a source for every person, which helps if anyone asks where their details came from. For anything more than a heads-up, suggest they check with a legal adviser.
