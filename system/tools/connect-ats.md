# Your ATS (Bullhorn, Recruit CRM, JobAdder, Vincere, Loxo, Crelate, Avionte and others)

**Why it matters:**
- **Now (Phase 1):** your **client list**, so the system never puts your own clients on a cold hit list. It also catches **lapsed clients** (no job order in 6-12 months) worth winning back.
- **Phase 5:** your **candidate database**, so the system can show which of your own candidates fit each open role.

## Ask the user
1. Which ATS do you use?
2. Can you export a list of your clients (companies) to a spreadsheet or CSV? Most ATSs can: look for **Export** on the Companies or Clients list.
3. Does your ATS have a Claude connection? Check in Claude → Settings → Connectors → Browse connectors and search for your ATS's name.

## Path A: CSV export (works with every ATS, recommended for Phase 1)
1. In your ATS, open the **Companies / Clients** list.
2. Optional: filter to active clients, or all clients from the last 2 years.
3. Click **Export → CSV** (or Excel, then save as CSV).
4. Include at least the **company name** and **website**. Add **last job order date** if your ATS has it.
5. Put the file in this folder's `my-firm/` folder (or drag it into the chat) and say **"import my clients"**.

The assistant then:
- adds active clients to `my-firm/exclusions.csv` with reason `client`;
- lists clients with no job order in 6-12 months as **win-back** opportunities (they appear on hit lists labeled "Lapsed client");
- never edits your ATS.

## Path B: Claude connection
If your ATS appears in Claude's Connectors directory:
1. Connect it the same way as the other tools (Connect → sign in → Allow).
2. Start a new conversation and ask **"Test my ATS"**. The assistant only **reads** your companies list.
3. Phase 1 uses it read-only. Writing back to your ATS comes in Phase 4, and only with your permission.

## Path C: no export and no connection
Type your top clients into the chat ("my clients are Acme, Beta Corp...") and the assistant adds them to the exclusion list. Good enough to start.

## Off-limits list
Many firms promise clients they won't recruit from them. Those companies also go in `exclusions.csv`, with reason `off-limits`.
