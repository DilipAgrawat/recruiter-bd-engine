# CRM layout (Airtable or another CRM)

Use this when the user wants hit lists to go into Airtable or another CRM, not only into the folder.

## Airtable
Create this once, only after the user says yes:
- **Base:** `BD Engine - {{firm_name}}`
- **Table:** `Hit List`

| Field | Type |
|---|---|
| Company | Single line text (primary field) |
| Domain | URL |
| Tier | Single select: HOT, WARM, WATCH |
| Score | Number |
| Fit | Number |
| Intent | Number |
| Why now | Long text |
| Open roles | Number |
| Top role | Single line text |
| Max days open | Number |
| Ask for | Single line text |
| Angle | Long text |
| Location | Single line text |
| Sources | Long text |
| Hit list date | Date |
| Status | Single select: New, Researching, Called, Meeting booked, Job order won, Not now, Not a fit |
| Notes | Long text |

**Rules:**
- **Upsert by Domain.** If a company is already in the table, update Score, Tier, Why now, Open roles, Max days open and Hit list date. **Never overwrite Status or Notes.** Those belong to the recruiter.
- Before each later run, read the Status column back. Companies marked `Not a fit` go into `my-firm/exclusions.csv` (ask first the first time). Companies marked `Job order won` get `status = client` in memory.

## Other CRMs (HubSpot, Pipedrive, Salesforce, Zoho and others)
1. Check whether Claude has a connection for that CRM. In Claude, open Settings → Connectors and search for the CRM's name.
2. If a connection exists, create **companies** (not contacts) with the fields above as properties or notes. Ask before the first write.
3. If no connection exists, give the user the `.csv` file from `hit-lists/` and explain how to import it into that CRM: most CRMs have Import → Companies → upload CSV.
