---
name: write-outreach
description: Writes a recruiter's outreach from a chosen offer - a cold email sequence (3-4 emails), LinkedIn connection note and follow-up messages, a call opener, switchboard line and voicemail, plus a day-by-day schedule - in the right variable format for their sending tool, with a ready-to-load CSV built from the contact sheet. Also handles quick jobs - fix or rewrite an email, write a follow-up for one person, write a LinkedIn note, help answer a reply. Checks every message against the spam guard and a 12-point QA. Never sends anything. Use when the user says "write my outreach", "write the emails", "LinkedIn messages", "follow-up sequence", "write a sequence", "what should I say?", "fix my email", "make this shorter", "she replied, what do I say?", "call script", "voicemail" or /write-outreach.
argument-hint: "[optional: which offer, which channel, or paste the email to fix]"
---

# Write outreach

Read first: `system/outreach/beliefs.md` (it wins), `system/outreach/copy-playbook.md`, `system/outreach/linkedin-and-phone.md`, `system/outreach/spam-guard.md`, `system/outreach/variables.md`, `system/rules/outreach-rules.md`. Talk like `system/rules/talking-to-recruiters.md`: plain words, short replies, max 3 questions, numbered choices. Don't say "Framework A", "spintax" or "QA" to the user unless they ask how it works; say "the main version", "word options", "quality check".

**This skill writes. It never sends, schedules or queues anything** (`outreach-rules.md`).

## Step 0: What kind of job is it?
- **Full pack** ("write my outreach", "write the emails for my offer", "write a sequence", "LinkedIn messages for my contacts") → steps 1-6.
- **Quick job** → section "Quick jobs" at the end. Examples: "fix this email" (they paste one), "make it shorter", "write a follow-up for Jane at Acme", "write a LinkedIn note for Tom", "she replied 'send me info', what do I say?", "give me a voicemail for Acme".

## Step 1: Preflight (silent)
1. No profile? Run `setup` first.
2. Read the profile, including "Offers and outreach" (sending tool, channels, LinkedIn account type, signature, proof, risk reversal). Missing section? Add it from `system/templates/firm-profile.md` with `not given`.
3. Find the offer: files in `offers/` with chosen cards. One segment → use it. Several → ask which (numbered). **None** → ask:
   > "To write outreach that works, I need the offer first: what you'll give hiring managers that makes them reply. Want to:
   > 1. Build one properly (about 10 minutes, recommended)
   > 2. Let me draft a quick one from your profile and latest hit list (2 minutes)"
   Option 1 runs `build-offer`. Option 2 runs `build-offer` in quick mode. Then continue here.
4. Find the contacts: the latest contact sheet in `contacts/` that matches the segment (its `.csv`). No contact sheet? The pack is still useful with variables; offer to find contacts at the end. Read `data/contact-memory.csv` to drop anyone `do-not-contact`, `opted-out`, `left-company`, `replied` or `meeting`.
5. Read `outreach/test-log.md` if it exists: what was tested before and what won. Start from that.

## Step 2: Outreach settings (ask once, then saved)
Ask only what's missing from the profile, in one message:
1. **Where will you send emails from?** Instantly, Apollo, Lemlist, Smartlead, Email Bison, HubSpot or another CRM, or "Outlook/Gmail by hand". (This sets how names fill in.)
2. **Your sign-off:** name, job title, firm, phone (for the voicemail).
3. **LinkedIn: free or Premium account?** (Free accounts only get a few connection notes a month.)

Channels default to **email + LinkedIn + phone**. Mention it in one line ("I'll write email, LinkedIn and phone. Say if you want fewer."). Save all of it to the profile.

## Step 3: The plan (one approval)
Work out:
- **Round:** no `test-log.md` winner yet → **round 1**: test the chosen offers against each other, same copy shape and CTA. A winner on record → **round 2**: keep the winning offer word for word, test 2-3 framings.
- **Who gets what:** split the ready contacts (Verified + Likely) across the offers evenly, mixing HOT and WARM fairly. Backups start 3-4 days after the main contact at the same company.
- **Schedule:** from `linkedin-and-phone.md` section 7, adjusted to the firm type.
- **Subject lines:** 2-3 options for email 1 per offer (rules in `copy-playbook.md`).

Show it short:
> **Plan for ops managers at Columbus warehouses**
> - Testing 2 offers: **The Monday Bench** (13 contacts) vs **The 2-Profile Shortlist** (13 contacts)
> - Channels: 3 emails + LinkedIn + 2 calls over 10 working days, phone first (temp works fast)
> - Subject lines: `fyi {{firstName}}` · `2nd shift cover` · `operators for {{companyName}}`
> - Written for Instantly. 26 people ready to load; 4 left out (risky or no email)
>
> Go ahead? (yes / change something)

## Step 4: Write it
For each offer, write everything in `system/templates/outreach-pack.md`:
- **Emails:** 3 (4 if the offer has a natural information follow-up). Email 1 Framework A. Email 2 cuts it down, same thread. Email 3 new thread, different benefit, easier ask. Rotate the benefit (covered / time back / money kept).
- **LinkedIn:** connection note under 200 characters (or a "no note" plan for free accounts), DM 1-3.
- **Phone:** call opener, 3 short handlers, switchboard line, voicemail under 20 seconds.
- Variables in the **user's tool format** (`variables.md`), each with a tested fallback.

Before showing anything, run on **every** message: the 12-point QA (`copy-playbook.md` section 6), the spam guard final check (`spam-guard.md` section 6), the reject-on-sight test (`beliefs.md` section 7), and the honesty rules (`outreach-rules.md` section 3). Fix every failure. Only 10-12/12 ships. If a claim in the offer can't be backed (a candidate count, a start date), ask the user rather than write it.

## Step 5: Show it and refine (one approval)
In chat, show only the core per offer (the rest is in the file):
> **The Monday Bench**
> **Email 1** · subject `fyi {{firstName}}` · 31 words · quality 12/12
> ```
> {{firstName}}, I've lined up 3 forklift operators who could cover 2nd shift at your {{city}} site from Monday, all certified and happy with nights. Want me to send their details?
>
> Sam
> ```
> **LinkedIn note** (96 characters): `{{firstName}}, I place warehouse and production staff around Columbus. Would be good to be connected.`
> **Call opener:** "Have I caught you at a bad time? I've got 3 certified operators who could cover your 2nd shift from Monday. Would it help if I sent their details?"

Then: "The full pack has all the follow-ups, LinkedIn messages and the voicemail. Anything to change? (Say 'shorter', 'more casual', or point at a line.)"

Apply changes. Re-run the checks on anything changed. If the user asks for something the beliefs or spam guard reject (a calendar link in email 1, "Hi" before the name, a long intro about the firm), say why in one line and offer the closest version that passes. If they insist, it's their call: write it their way and add a one-line note on the pack.

## Step 6: Save and hand over
1. Write `outreach/<YYYY-MM-DD>-<segment-slug>.md` (the pack) and `outreach/<YYYY-MM-DD>-<segment-slug>.csv` (ready-to-load, format in `variables.md` section 3). No contacts → skip the CSV and say so.
2. Add a line to `outreach/test-log.md` (create it with the header below if missing):
   `date,segment,round,offers_tested,contacts_per_offer,channels,result,notes` with `result` = `waiting`.
3. Present:
> **Your outreach pack is ready.**
> 2 offers · 3 emails, 3 LinkedIn messages, a call opener and a voicemail each · 26 people ready to load
> - Read and edit: `outreach/2026-12-14-columbus-warehouse-ops.md`
> - Load into Instantly: `outreach/2026-12-14-columbus-warehouse-ops.csv` (the column names match the variables)
>
> Before you send: read each message once, send yourself a test, and switch on the unsubscribe link in Instantly. [One-line outreach-law heads-up if the territory is outside the US: `outreach-rules.md` section 5.]

Then the **booking line** from `system/rules/outreach-rules.md` (once).

Then next steps:
1. Show me the whole pack here
2. When replies come in, tell me ("Jane at Acme said send them") and I'll help you answer
3. Find contacts for more companies

## Status updates and results
- "Sent the emails" / "launched it" → mark those contacts `contacted` in `data/contact-memory.csv` (and the companies in `data/company-memory.csv`).
- A reply on a person → update their status (`replied`, `meeting`, `not-now`, `opted-out`) and help with the answer (quick job).
- Results ("Monday Bench got 4 yeses, the shortlist got 1") → update `result` in `outreach/test-log.md`. When one offer clearly wins, say so and offer round 2 (framings of the winner).

## Quick jobs
Do them straight away, in the chat, following the same beliefs, spam guard, QA and honesty rules. Save nothing unless they ask, except status changes.

- **Fix or rewrite their email:** keep their facts and their offer; change the words. Show the new version, then 2-3 plain-English reasons ("cut the intro about your firm: the first line is now what they get"). Never add facts they didn't give. If the real issue is a weak offer, say so in one line and offer `build-offer`.
- **A message for one person** ("follow-up to Jane at Acme"): pull Jane's record from the contact sheet and the company's from the hit list. Use only facts on record. If she's `opted-out` or `do-not-contact`, don't write it; say why.
- **Reply help** ("she said send me info, what do I say?"): use the reply moves in `copy-playbook.md` section 8. Short. If it's "remove me", write the one-line reply and mark them `opted-out`.
- **A single channel** ("just a LinkedIn note for Tom", "a voicemail for Acme"): follow `linkedin-and-phone.md`.
- **No offer yet and they want one message now:** write it from the best real facts (the role, the signal pack angle, the firm's proof), then offer: "Want me to build a proper offer so the whole sequence is stronger?"

## Never
- Send, schedule or queue anything, or log into anything to do it.
- Invent candidates, placements, clients, numbers or facts about the prospect.
- Write for anyone marked `do-not-contact`, `opted-out` or `left-company`.
- Put days open, scores or "I noticed you're hiring" in the copy.
