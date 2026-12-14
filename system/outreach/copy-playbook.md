# Copy playbook: cold email

How the `write-outreach` skill writes email. LinkedIn and phone are in `linkedin-and-phone.md`. `beliefs.md` wins where anything here disagrees; `spam-guard.md` is the only banned-words list.

Variables below are written as `{first_name}`, `{role}`, `{city}`. In the final pack they're converted to the user's sending tool (`variables.md`).

---

## 1. The numbers every email must hit

| Part | Rule |
|---|---|
| Body | 25-69 words, hard limit. Aim for about 30-50. Shorter usually wins. |
| Subject | 2-4 words, lowercase, no punctuation, at most one variable. Default: `fyi {first_name}`. Looks like an internal note, not an ad. |
| CTA | Exactly one question, 3-8 words, answerable with "yes". No calendar links, no "15 minutes this week?" in email 1. |
| Reader vs sender | At least 3 sentences about the reader (their shift, their role, what they get) for every 1 about the firm. Never open with "We are X, we do Y." |
| Reading level | About 8th grade. Read it out loud: if it sounds written, rewrite it. |
| Standalone | Every email makes sense on its own. No "as I mentioned", "following up on my last note". |

## 2. Framework A (the default)

One value line plus a soft ask. The shape is fixed; what goes in it flexes.

```
{first_name}, I've [lined up / put together / found] [the valuable thing] that [gets them the result]
without [the thing they hate].
[soft ask]

[signature]
P.S. [optional: proof, or a risk reversal aimed at a known objection]
```

- **The valuable thing** changes with the offer: blind profiles, a bench, a talent map, a ramp plan, a rewritten ad, a market-rate check.
- **The soft ask** changes with the offer: "want me to send them?", "worth sending over?", "worth a look?", "want a copy?".
- No warm-up opener in front of it. The value line is the email.

**Examples**

> {first_name}, I've lined up 3 forklift operators who could cover 2nd shift at your {city} site from Monday, all certified and happy with nights. Want me to send their details?

> {first_name}, I found 2 controllers who've run NetSuite month-end at companies your size, both looking quietly. Blind profiles, no names, no paperwork to see them. Worth sending over?

**Variation to test (best for free-work offers): the work split in brackets**

> {first_name}, if we could put 2 screened CNC machinists in front of you this week (we'd source them, test them on a Haas setup and check references, you'd just pick who to meet), would that be worth a look?

The brackets make the value-for-effort obvious at a glance. Use a comma inside, never a dash. Test it; don't force it.

## 3. Framework B (secondary, use sparingly)

A "what if" question, then straight to the offer. It hints at the pain, so it runs against the default. Use it as a second test, not the lead.

```
{first_name}, [what if / how would next month look if] [the positive outcome]?
[Happy to send / Want me to send] [the specific free thing] to show how?
```

> {first_name}, how would peak look with 2nd shift fully covered? Happy to send profiles of 4 operators who could start next week. Want them?

## 4. The sequence

Three emails by default, a fourth only if the offer has a natural information follow-up. Most replies come from emails 1 and 2; each later email pulls roughly half the replies of the one before.

| Email | Day | Move | Thread |
|---|---|---|---|
| 1 | 1 | The offer, Framework A | New |
| 2 | 3-4 | **Cut and simplify**: the same offer in fewer words, value easier to see | Reply in the same thread |
| 3 | 7-8 | **Switch the angle and lower the ask**: a different benefit (time instead of coverage, or quality instead of speed) and an even easier CTA | New thread |
| 4 (optional) | 11-14 | **Redirect**: a light information offer (market-rate check, ad rewrite) for people not feeling the pain yet | New thread |

Rotate the benefit so no two emails in a row sell the same thing:
- **Covered** (the seat or the shift filled, work getting done)
- **Time back** (fewer CVs to read, fewer interviews, no hiring events)
- **Money kept** (less overtime, fewer early leavers, no wasted ad spend)

**Follow-up examples** (same offer as email 1 above):

> Email 2: {first_name}, short version: 3 certified operators for 2nd shift, ready Monday. Want their details?

> Email 3 (new thread): {first_name}, most site managers I talk to don't want a pile of CVs, they want the 2 people who'll actually turn up. Happy to send those 2 for {company}. Worth it?

> Email 4 (new thread): {first_name}, I put together what warehouse roles pay around {city} this month, and what operators are turning down. Want a copy? No call needed.

Never: "just following up", "circling back", "bumping this", "did you see my last email".

## 5. Writing rules (recruiting edition)

- **Concrete, visual words** beat abstract ones. "Your 2nd shift", "Monday", "the Haas line", "3 people" instead of "staffing needs", "solutions", "talent", "resources".
- **The role is part of the offer**, not an observation. Good: "2 machinists for your night shift". Bad: "I noticed you're hiring machinists".
- **Days open stay out of the copy.** "Your role has been open 41 days" reads as a dig. That fact decides who gets which offer, and it's for the recruiter's call prep.
- **Proof goes in the P.S.**, short and anonymized: "P.S. Filled 40 seasonal roles for a 3PL in {city} in 10 days last year." Only real wins from the firm profile.
- **Risk reversal goes in the P.S.**, only if the firm offers it: "P.S. If either leaves in the first 90 days, the replacement is on us."
- **Spin words, not psychology.** Variants ("lined up / found / have") must all carry the same promise.

## 6. QA score (run on every email before showing it)

| # | Check |
|---|---|
| 1 | The offer is in the first line. No warm-up opener. |
| 2 | Every fact is real: no invented candidates, numbers, clients or details about the prospect. |
| 3 | Variables in the user's tool format, each with a fallback. |
| 4 | Passes `spam-guard.md`. |
| 5 | At least 3 lines about the reader for every 1 about the firm. |
| 6 | 25-69 words. |
| 7 | One question CTA, 3-8 words. |
| 8 | Reads naturally out loud. |
| 9 | No em or en dashes, no emojis, no "Hi/Hello/Hey" before the name, no ALL CAPS. |
| 10 | Subject works on its own: 2-4 words, lowercase, no punctuation. |
| 11 | Concrete, visual words instead of abstract ones. |
| 12 | Stands alone: no reference to earlier emails. |

**10-12:** ship it. **7-9:** fix the failed checks first. **Under 7:** rewrite from scratch. Don't show the score table to the user unless they ask; show "QA 11/12" next to each email.

## 7. Testing

- **Round 1, test offers.** 2-3 offers side by side, same copy shape, same CTA. The only thing that changes is the offer.
- **Round 2, test framing.** Keep the winning offer word for word. Change only the angle, the opening or the buyer frame.
- Never test the offer and the framing at the same time. Change one thing per test.
- **Small lists are normal for recruiters.** A signal-based list of 25-50 companies won't give statistics. Read the replies: which offer gets "yes, send them", which gets "who is this". Compare the offers against each other, not against an industry number. Give each offer at least 100 contacts before calling a winner when the list allows it.
- Write down what was tested and what happened in `outreach/test-log.md`, so the next pack starts from what worked.

## 8. Handling replies

Keep replies as short as the cold email. Move fast: a positive reply should get the promised thing the same day.

| They say | Reply move |
|---|---|
| "Yes, send them" | Thank them in 3 words, deliver the front-end offer, ask one question that moves towards a call ("which of these would you want to meet?") |
| "Send me info" | Send the one thing (profiles, map, plan), not a brochure. One question at the end. |
| "What are your fees?" | Give the straight answer the firm wants given (from the profile), then bring it back to the offer. |
| "We already use agencies" | "Makes sense. No need to change anything: just these 2 profiles, and if they're not better than what you have, no harm done." |
| "Not now" | Ask permission and a date: "Understood. Worth me checking back in [month], when [peak / the new site] starts?" |
| "Wrong person" | Thank them, ask who owns the role. Never pester. |
| "Remove me" / "Not interested, stop" | One line: "Understood, I won't contact you again." Mark them `opted-out` in contact memory. No further messages, ever. |
