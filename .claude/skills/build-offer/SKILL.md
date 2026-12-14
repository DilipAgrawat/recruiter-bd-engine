---
name: build-offer
description: Helps a recruiter create a cold-outreach offer for one group of buyers (for example "ops managers at Columbus warehouses"), through a short conversation. Uses the firm profile, the hit lists and the signal pack, adds light research on the buyers' own words, then writes 3 named offer cards (value proposition, free front-end offer, timeline, outcome, proof, risk reversal, buyer worldviews, copy variables), scores them and asks the user to pick or ask for 3 new ones. Saves offers/<segment>.md, then hands over to write-outreach for the messages. Use when the user says "help me create an offer", "build an offer", "what should I offer hiring managers?", "my pitch isn't working", "rework my offer", "new offer for nursing homes" or /build-offer.
argument-hint: "[optional: who the offer is for]"
---

# Build an offer

Read first: `system/outreach/beliefs.md` (it wins over everything else here), `system/outreach/offer-playbook.md`, `system/outreach/recruiting-offers.md`, `system/rules/outreach-rules.md`. Talk to the user the way `system/rules/talking-to-recruiters.md` says: plain words, at most 3 questions per message, numbered choices, no jargon. Don't say "value equation", "worldview" or "market sophistication" to the user unless they use those words first. Say "why they'd believe it", "what they already spend on", "how sceptical they are".

One run = **one segment**: one group of companies with the same buyer, the same problem and the same words. Different segment, new run.

## Step 0: Preflight (silent)
1. No `my-firm/firm-profile.md`? Run `setup` first.
2. Read the profile (firm type, niche, titles, territory, buyers, proof), the signal pack(s), `system/firm-types.md`, and the "Offers and outreach" section of the profile. Profiles made before this section existed don't have it: add it quietly from `system/templates/firm-profile.md`, filled with `not given`.
3. Read what we already know about the market: the latest hit list(s) in `hit-lists/` and their run files (`data/runs/<date>/scored.json`, `companies.json`), `data/company-memory.csv`, `data/role-memory.csv`. These are our best research.
4. Check `offers/` for earlier offers. If this segment has a file, you're adding a new round to it, not starting over.

## Step 1: Pick the segment (one message)
If the user named one, confirm it in one line. If not, suggest 2-3 from their data and profile, biggest or hottest first:
> "From your last two hit lists, three groups stand out:
> 1. **Ops and site managers at warehouses around Columbus**: 14 companies, mostly 2nd-shift roles, 6 open over a month
> 2. **Plant managers at food manufacturers in Ohio**: 7 companies, maintenance techs and machine operators
> 3. **HR managers at 500+ staff distribution centers**: 5 companies, volume hiring
> Which one should this offer be for? (Or describe another.)"

## Step 2: Fill the gaps (one message, max 3 questions)
Ask **only** what the profile and earlier offers don't already answer. Give an example or a default for each, and say "skip" is fine:
1. **What will you do for free to earn a reply?** Offer 2-3 options from `recruiting-offers.md` that suit their firm type, e.g. "send 2-3 blind profiles of people available now", "a list of operators who can start Monday", "rewrite the job ad that's not working". (This decides everything. If they'll do nothing free, use an information offer: a market-rate check or a talent map.)
2. **One real result** you can mention without naming the client: before, after, how fast. ("Filled 40 seasonal pickers for a 3PL in 10 days.") None? Fine: "work done up front" becomes the proof.
3. **Any promise you stand behind?** For example a longer replacement period, or no-show cover for temps. ("None" is fine.)

Also, only if unclear: the buyers. Suggest them from `recruiting-offers.md` section 4 and the signal pack's "Who to ask for"; ask the user to confirm.

Save the answers to the profile's "Offers and outreach" section, so they're never asked again.

## Step 3: Research (tell them: "Doing some quick research on these buyers. About 2-3 minutes.")
1. **Our own data first** (free). From the hit lists and memory files, pull facts with dates: how many companies and roles in this segment, which titles, how long roles stay open, urgency words, sign-on bonuses, pay ranges if posted, how many already use an agency or say "no agencies". **The job postings are the buyers' own words**: quote phrases from them.
2. **The buyers' words and worries** (free web search first; Firecrawl only within budget). 3-6 searches, recent sources only, for example: forum and Reddit threads where these buyers talk about hiring ("warehouse manager no shows second shift", "plant manager can't find maintenance techs"), trade press on hiring in this sector and region, and what they already spend money on (bonuses, job boards, hiring events, agencies). Quote, don't paraphrase. Keep sources.
3. **The firm's own site** (only if a web-reading tool is connected and the profile's proof is thin): about, services and case-study pages, a few credits at most.

Budget: built-in web search is free. Firecrawl at most 20 credits for an offer; ask before going over. Never use Apollo or Clay credits for offer research.

Write the research summary into the offers file (template: `system/templates/offers.md`). Don't paste it into the chat: give the user 3 lines on what you found.

## Step 4: Write 3 offer cards
Use `offer-playbook.md` and `recruiting-offers.md`. Each card:
- targets a **different** pain or angle from the research (e.g. coverage, quality of hire, time saved)
- has a **name** that sounds like a product and implies the outcome ("The Monday Bench", not "temp staffing")
- has a **value proposition** of 1-2 lines, outcome first: *[thing] that gets [result] without [the thing they hate]*
- has a **front-end offer** the firm confirmed it will do, a **timeline** in numbers, and **one outcome**
- has **proof** that is real (from the profile or this conversation) or "work done up front"
- has a **risk reversal** only if the firm offers one and it answers a known objection; otherwise "none" and why
- fills every field of the card in `system/templates/offers.md`, including a worldview row per buyer and the copy **variables with fallbacks** (`system/outreach/variables.md`)

Then score each card **silently**: the 7 psychology checks (5+ to pass), the three tests (close to money, low friction, proof) and the "get on the phone" test. Fix what fails before showing it. Note rewrites on the card.

**Never:** invent results, candidates or numbers; promise what the firm didn't confirm; suggest fees or discounts; put a guarantee at the centre of the offer.

Optional: if the firm has a natural next step, add one **bridge** and one **core** card (for the sales call only).

## Step 5: Show the cards and ask (the review gate)
Save the round to `offers/<segment-slug>.md` (new file, or a new dated round below the last one; never overwrite). Then show a short version in chat:

> **3 offers for ops managers at Columbus warehouses**
>
> **1. The Monday Bench**
> "3 certified operators who can cover your 2nd shift from Monday, without another hiring event."
> Free: blind profiles within 48 hours · Proof: 40 pickers for a 3PL in 10 days · P.S.: no-show cover on the first week
> _Why: 6 of these 14 sites have had 2nd-shift roles open over a month, and 4 are already paying sign-on bonuses._
>
> **2. …**
>
> Full cards with research and sources: `offers/columbus-warehouse-ops.md`
>
> What next?
> 1. Use these (tell me which: one, two or all three to test)
> 2. Give me 3 new ones, different angles
> 3. Change one ("make card 2 less work for us")

- **New ones:** 3 entirely new angles, no recycled wording. Show the gate again.
- **Change one:** change only the words asked for; keep the delivery unless they change it.
- **Chosen:** mark them in the file's "Chosen" section with the date and status `chosen`.

## Step 6: Next step
> "Locked in. Next I can write the outreach for it: emails, LinkedIn messages, a call opener and a voicemail, ready for [their sending tool or 'you to send']."
> 1. Write the outreach now: "write the outreach"
> 2. Find the contacts first: "find the contacts"
> 3. Build an offer for another group

No booking line here.

## Quick mode (when `write-outreach` asks for an offer fast)
Skip steps 1-3 questions you can't answer from data. Use the profile and the latest hit list only, no web research, and write **one** intro card. Show it in 4 lines and ask "Use this, or build a proper one?" Save it with status `quick` in the offers file.
