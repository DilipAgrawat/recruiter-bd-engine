# Finding decision-makers: the rules

Used by the `find-contacts` skill and the `contact-finder` helper. The goal is **the right two people per company**, each with a source and an honest label on their email. We don't want the most people.

## 1. Who to look for

Build a title ladder for each company from these inputs, in this order:
1. The company's **"Ask for"** titles from the hit list or company check (`ask_for` in `companies.json`).
2. The signal pack's **"Who to ask for"** section (`system/signal-packs/<pack>.md`).
3. The firm type's **"Ask for"** line (`system/firm-types.md`).
4. The profile's **"Who usually signs off on hiring at their clients"**.

Then adjust for the **company size**:

| Company size | Main contact | Backup contact |
|---|---|---|
| Under 50 staff | Owner, President, CEO or General Manager | The head of the function (Ops Manager, Office Manager, Practice Manager) |
| 50-500 | The head of the function that owns the open roles (Plant Manager, IT Director, Controller, Director of Nursing) | HR Manager or HR Director |
| 500-5,000 | The hiring manager at the site or department with the open roles, closest to the work | Talent Acquisition Manager or HR Business Partner for that site |
| 5,000+ | The site or department leader where the roles are (not corporate HQ) | Director of Talent Acquisition, or Vendor/Contingent Workforce Manager when the company uses an MSP |
| Unknown size | Use the 50-500 row | |

Firm-type overrides:
- **Retained or executive search:** the main contact is the CEO, board chair, CHRO or PE operating partner. Never junior HR.
- **Temp and high-volume:** the site, shift or operations manager beats corporate HR. Speed wins.
- **Healthcare staffing:** CNO, Director of Nursing or the unit manager, then the workforce or contract-labor manager.
- **RPO:** Head of TA, CHRO or VP People, then the COO.
- **Contract staffing:** the hiring manager who owns the project, then vendor management at big companies.

**Location matters.** If the open roles are at one site, prefer people based at or responsible for that site or region. A plant manager in Ohio is no use for roles in Texas.

**Two different people, two different angles.** The backup should be a different person in a different lane: usually one hiring manager and one HR/TA person. Two people from the same team are a weak pair.

## 2. Who never goes on the sheet
- People at a staffing, recruiting or search firm (competitors), including in-house "recruiters" employed by an agency.
- Anyone whose current role at this company can't be confirmed. If they left, they don't count.
- Anyone in `data/contact-memory.csv` with status `do-not-contact`, `opted-out` or `left-company`.
- Companies that are excluded, clients, or `not-a-fit` (check `my-firm/exclusions.csv` and `data/company-memory.csv`).
- Board members, investors or interns, unless the firm is in retained search and the person is the board chair.

## 3. Email labels (be honest)
| Label | Meaning | Comes from |
|---|---|---|
| **Verified** | The tool says the mailbox was checked and accepts mail | Apollo `email_status: verified`; Firecrawl enrich `verified: true` with `domain_match` true; Clay when it says the email was validated |
| **Likely** | Found by a tool, on the company's own domain, but not checked | Apollo "likely" or "extrapolated" or "guessed"; Firecrawl unverified on the company domain; Clay with no validation info |
| **Risky** | Catch-all domain, a different domain from the company's, or a tool warning | Firecrawl `employer_mismatch`; any address not on the company domain; catch-all |
| **Not found** | No work email found | Blank email |

Rules:
- **Work emails only.** Never personal addresses (gmail, yahoo, outlook, hotmail, icloud and similar) and never role inboxes (info@, hr@, jobs@, careers@). Leave those out.
- **Never build an email from a pattern** (first.last@company.com) and present it as found. If the tools don't return one, the label is "Not found".
- Risky emails stay on the sheet with a ⚠ warning, so the recruiter can check them. They're left out of the "ready to load" export (see the template).

## 4. Sources
Every person needs one source that shows their name, title and company. Use the tool record (for example "Apollo, 11 Dec 2026"), a company page URL (team page, press release, news article), or a public profile URL. No source, no person.

## 5. Phone numbers
**Off by default.** They cost several times more than an email. Turn them on only when the user asks for a specific person or company ("get me Jane's number"), after quoting the extra cost. Never pull personal mobiles in bulk.

## 6. Reuse before you spend
Check `data/contact-memory.csv` first. If a person at this company was found in the last **90 days** and is still `found` or `contacted`, reuse them at no cost. After 90 days, re-check that they're still in the role before reusing them. People move jobs often.
