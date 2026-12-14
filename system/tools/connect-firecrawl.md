# Connect Firecrawl

**What it does for you:** searches job boards and news for hiring signals and reads company websites. It's the most useful single tool in Phase 1.

## Step 1: Create an account (skip if you have one)
1. Go to **firecrawl.dev** and click **Sign up**.
2. Sign up with Google or email. The free plan is enough to test.

## Step 2: Connect it to Claude
1. In Claude, open **Settings → Connectors** (or **Customize → Connectors**).
2. Click **Browse connectors**, search **Firecrawl**, and click **Connect**.
3. Sign in to Firecrawl and click **Allow**.
4. Come back here and start a new conversation, or type `/reload-plugins`.

**Terminal option:**
```
claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp-oauth
```
Then type `/mcp`, choose **firecrawl**, and finish signing in in your browser.

## Step 3: Test it
Ask: **"Test Firecrawl"**. The assistant reads your own website's home page. That uses about 1 credit.

## If it doesn't work
- **Firecrawl isn't in the `/mcp` list:** start a new conversation. Connectors load when a conversation starts.
- **It shows "needs authentication" or 401:** type `/mcp`, choose firecrawl, and sign in again.
- **There are two Firecrawl entries:** keep one. Remove the other from Claude's Connectors page.
