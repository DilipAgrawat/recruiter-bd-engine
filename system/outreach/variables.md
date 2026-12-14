# Variables: formats and where the data comes from

Copy is drafted with neutral variables (`{first_name}`, `{role}`). The finished pack converts them to the format of the tool the recruiter sends from. The wrong format means a prospect receives "Hi {{firstName}}", so get this right and tell the user to send themselves one test first.

---

## 1. Format by sending tool

| Sending tool | First name | Company | Custom field (e.g. role) | Notes |
|---|---|---|---|---|
| **Instantly** | `{{firstName}}` | `{{companyName}}` | `{{role}}` (named exactly like the CSV column) | Custom fields come from the CSV columns you upload |
| **Apollo sequences** | `{{first_name}}` | `{{company}}` | pick from Apollo's variable menu | Custom fields must exist in Apollo first |
| **Lemlist** | `{{firstName}}` | `{{companyName}}` | `{{role}}` (CSV column name) | |
| **Smartlead** | `{{first_name}}` | `{{company_name}}` | `{{role}}` (CSV column name) | |
| **Email Bison** | `{FIRST_NAME}` | `{COMPANY}` | `{ROLE}` (capitals, same as the CSV column) | |
| **HubSpot / Outreach / Salesloft / other CRM** | `[First name]` | `[Company]` | `[Role]` | Insert the tool's own token from its menu where the brackets are |
| **By hand** (Outlook, Gmail, LinkedIn, phone) | `[First name]` | `[Company]` | `[Role]` | The ready-to-load CSV has every value filled in per person |

Formats change. If the user's tool shows something different in its variable menu, use that and update this table.

**Spintax** (rotating word choices): only if the tool supports it. Instantly: `{{RANDOM | lined up | found}}`. Others: leave spintax out and write one clean version.

## 2. The standard variables

Use only variables that can be filled from real data. Every one has a fallback written into the pack.

| Variable | Filled from | Clean-up | Fallback when empty |
|---|---|---|---|
| `first_name` | contact sheet `first_name` | Proper case. Skip rows with no first name. | no fallback: row left out of the CSV |
| `company` | contact sheet `company` | Short spoken name, no Inc/LLC/Ltd, banned words removed (`spam-guard.md` section 4) | "your team" |
| `role` | contact sheet `top_role` | Short, plural if several ("forklift operators"), no codes or req numbers ("Forklift Operator - 2nd Shift (Req 4471)" → "forklift operators") | "the roles you're filling" |
| `city` | the company's role location from the hit list (`scored.json`), else the contact's `person_location` | City only, no state codes unless needed | "your area" or drop the phrase |
| `shift` | the posting, only if it names a shift | "2nd shift", "nights", "weekends" | drop the phrase |
| `sender_name`, `sender_firm`, `sender_phone` | firm profile, "Offers and outreach" | | ask the user once |

Rules:
- **Never fill a variable with a guess.** No data, use the fallback.
- **Don't use `max_days_open`, the score or `why_now` as copy variables.** They choose who gets which offer and help the recruiter prepare calls. They don't go in the message.
- **Fallbacks are tested:** write each email once with the fallbacks in, and check it still reads well.
- In the CSV, **fill the fallback straight into the cell** when data is missing, so no tool needs fallback syntax.

## 3. The ready-to-load CSV

`outreach/<date>-<segment>.csv`, one row per contact with a **Verified** or **Likely** email from the latest contact sheet (Risky and Not found are left out; say how many).

```
first_name,last_name,email,company,title,role,city,shift,linkedin_url,offer_name,contact_role,tier,email_label,sequence_start
```

- `contact_role`: `main` or `backup`. Backups start 3-4 days after the main contact at the same company (`sequence_start`).
- `offer_name`: which offer card this contact gets (when testing 2-3 offers, split the list evenly and by tier, so each offer gets a fair mix of HOT and WARM).
- Never include anyone whose status in `data/contact-memory.csv` is `do-not-contact`, `opted-out`, `left-company`, `replied` or `meeting`.
- The column names match the custom variables, so tools like Instantly and Lemlist map them automatically.
