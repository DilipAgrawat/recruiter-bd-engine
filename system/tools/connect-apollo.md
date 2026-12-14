# Connect Apollo

**What it does for you:**
- **Contacts (recommended):** finds the decision-makers at your best companies, with verified work emails. Looking people up is free, and each email found costs 1 credit. You always see the cost first.
- **Hit lists (optional):** looks up company size and industry, so the scoring knows whether a company fits your sweet spot.

## Step 1: Create an account (skip if you have one)
1. Go to **apollo.io** and sign up.
2. Apollo says its Claude connection works on its paid plans. If you're on the free plan and it won't connect, that's why. Without Apollo, Clay or Firecrawl can find contacts instead.

## Step 2: Connect it to Claude
1. In Claude, open **Settings → Connectors** (or **Customize → Connectors**).
2. Click **Browse connectors**, search **Apollo.io**, and click **Connect**.
3. Review the access request and click **Authorize**.
4. Come back here and start a new conversation, or type `/reload-plugins`.

**Terminal option:**
```
claude mcp add --transport http apollo https://mcp.apollo.io/mcp
```
Then type `/mcp`, choose **apollo**, and sign in.

## Step 3: Test it
Ask: **"Test Apollo"**. The assistant checks your account and shows your credit balance. Nothing is spent.

## Credits
Apollo shows the credit cost of actions. This system only looks up contacts at your top companies (30 at most, 2 people each, unless you change the limit). It shows you the names first, then asks before revealing any emails. Phone numbers are off unless you ask for one.
