# Connect Apify

**What it does for you:** pulls job posts in bulk from LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, Indeed and niche or country boards (Dice, Seek, Reed and others), including when each was posted. That's how the system spots roles a company has struggled to fill for 30+ days.

## Step 1: Create an account (skip if you have one)
1. Go to **apify.com** and click **Sign up free**.
2. The free plan includes a small monthly credit, enough for several test runs. A normal hit-list run costs about $0.50-$3.

## Step 2: Connect it to Claude
1. In Claude, open **Settings → Connectors** (or **Customize → Connectors**).
2. Click **Browse connectors** and search **Apify**.
   - **If it's listed:** click **Connect**.
   - **If it isn't:** click **Add custom connector**, enter the name `Apify` and the URL `https://mcp.apify.com`, then click **Add**.
3. Sign in to Apify and click **Allow**.
4. Come back here and start a new conversation, or type `/reload-plugins`.

**Terminal option:**
```
claude mcp add apify "https://mcp.apify.com" -t http
```
Claude opens the Apify sign-in page the first time it uses Apify.

## Step 3: Test it
Ask: **"Test Apify"**. The assistant looks up the job-board scrapers it uses (LinkedIn, Glassdoor, ZipRecruiter and others) in the Apify Store. This step is free.

## Scrapers this system uses
Checked December 2026. The assistant re-checks the details before each use, because these tools change.
- **LinkedIn:** `curious_coder/linkedin-jobs-scraper`. Very widely used and well rated. About $2 per 1,000 jobs.
- **Indeed:** `valig/indeed-jobs-scraper`. Well rated and very cheap.

If one of these stops working, the assistant picks the best-rated alternative and tells you.

## If it doesn't work
- **Apify isn't in the `/mcp` list:** start a new conversation.
- **"Not enough credit":** your monthly free credit is used up. Add a payment method in Apify (Billing), or wait for the monthly reset. Meanwhile the system uses Firecrawl.
