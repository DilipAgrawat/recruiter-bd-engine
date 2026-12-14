# Connect Airtable

**What it does for you:** keeps every hit list in one table where you track status (Called, Meeting booked, Job order won...). The system reads your updates back, so it never re-pitches companies you've marked "Not a fit".

**Don't use Airtable?** Hit lists are always saved as files too (`.csv` opens in Excel or Google Sheets). Or use your own CRM: see "Other CRMs" in `system/templates/crm-schema.md`.

## Step 1: Create an account (skip if you have one)
Go to **airtable.com** and sign up. The free plan is fine.

## Step 2: Connect it to Claude
1. In Claude, open **Settings → Connectors** (or **Customize → Connectors**).
2. Click **Browse connectors**, search **Airtable**, and click **Connect**.
3. Sign in to Airtable and choose which workspace or bases Claude can access. Include the workspace where your BD base will live.
4. Come back here and start a new conversation, or type `/reload-plugins`.

**Terminal option:** follow Airtable's official Claude Code guide at airtable.com/developers/agents/mcp/claude-code.

## Step 3: Test it and create your BD table
Ask: **"Test Airtable"**. The assistant lists your bases, then asks whether it may create a base called **"BD Engine - [your firm]"** with a **Hit List** table. It creates it only after you say yes.

## If it doesn't work
- **"Permission" errors:** you need Creator or Owner access in that Airtable workspace.
- **Your company's Airtable is managed by an admin:** they may need to allow the Claude integration.
- **To change which bases Claude can see:** in Airtable, click your profile → **Integrations** → **Third-party integrations**.
