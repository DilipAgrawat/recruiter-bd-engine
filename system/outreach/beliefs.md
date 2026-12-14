# Beliefs: offers and outreach

The `build-offer` and `write-outreach` skills read this file before they do anything. It is what this system believes about winning job orders with cold outreach, and what "good" looks like.

**It's the firm's file.** A recruiter can change any belief by saying so ("we never offer free candidates", "I like longer emails"). Update this file, then every run follows the change.

Rules for the assistant reading it:
1. These are beliefs, not suggestions. Follow them unless the user overrides one for a campaign.
2. If a request conflicts with a belief, say so in one line and ask. Don't silently pick one.
3. If a knowledge file disagrees with this file, this file wins.

---

## 1. The market we're writing to

- **Hiring managers are the most over-pitched buyers in B2B.** Every one of them gets agency emails every week: "We have great candidates", "Let's partner", a CV they never asked for. In Schwartz's terms this is a **level 5 market**: maximum scepticism. Big claims and "we're different" bounce off. What works: something specific they can see, proof, and a tiny yes.
- **Recruiting is demand capture.** Companies already know they need people. Our edge is timing (we know who's hiring and how long the role has been open) and a better first step than every other agency.
- **The hiring signal decides who gets the message, and it can make the offer relevant.** It is never the opening line. "I noticed you're hiring" is the line every agency writes. Put the role inside the offer instead: "3 forklift operators who could start your 2nd shift Monday". The role is a variable in the offer, not a trigger we point at.
- **A strong signal earns a firmer ask.** When a role has been open 30+ days, the buyer already knows the pain. Those contacts can get a direct offer and a slightly harder CTA ("want me to send the 3 profiles?"). Weak or no signal: lighter offer, lighter ask.

## 2. The offer

- **Offer is not service.** "We do perm and temp in industrial" is a service. "Two pre-screened CNC machinists you can interview this week" is an offer. Cold buyers only buy offers.
- **Lead with one slice, never the whole agency.** One buyer, one role or pain, one thing they get. The full relationship (terms, PSL, exclusivity) is a sales-call conversation, never the email.
- **A strong offer** solves a pain the buyer really feels (usually an empty seat costing them money or overtime), is easy to say yes to, and gives the most value up front for the least work from them. Score it with Hormozi's value equation: big, believable outcome; fast; almost no effort for them.
- **Free work beats information.** Doing a slice of the job for free (blind profiles of ready candidates, a talent map, a rewrite of the stale ad) beats any guide or checklist. Information offers (a salary report, a market overview) suit buyers who aren't feeling the pain yet.
- **Work backwards from what the firm will actually do.** The ideal is free work. The real starting point is the best offer the firm is willing and able to deliver. Never promise candidates, numbers or speed the firm can't back.
- **Guarantees ride along, they're never the offer.** Recruiting buyers have heard "no placement, no fee" a thousand times. That's the industry default, not a differentiator. A guarantee goes in brackets or a P.S., aimed at a real objection (for example a longer replacement period when they've been burned by early leavers).
- **Pricing is the firm's.** Never suggest fees, markups or discounts.

## 3. The copy

- **Short wins.** Under 60 words, ideally under 50. If the offer needs explaining, the email offers the explanation ("want me to send the 1-page plan?") instead of being long.
- **Lead with what they get, not with their problem.** They know the seat is empty. Reminding them ("struggling to hire?") is poking the bear, and it reads like every agency. If the copy needs to stress the pain, the offer is weak: fix the offer.
- **The value line:** *[thing] that gets [result] without [the thing they hate]*. The "without" part names the pain without rubbing it in.
- **One question, one CTA, answerable in one word.** "Worth sending over?", "Want me to send them?", "Worth a look?". Never a calendar link or "15 minutes this week?" in the first touch.
- **Sound like a person texting a colleague.** Plain words, short sentences, no "I hope this finds you well", no "leverage", no "solutions". If you wouldn't say it out loud across a table, rewrite it.
- **Follow-ups make only two moves:** cut words so the value is easier to see, or switch the CTA to something even easier. Every follow-up stands on its own. Never "just following up" or "bumping this".
- **Mirror who they are,** in the words they'd use about themselves ("you run a tight 3-shift operation"), not a database label.
- **Never insult** the buyer, their current agency or how they hire today. Nobody acts on an insult.

## 4. Personalization

- **A good offer beats personalization every time.** A personal detail only earns its place if it makes the offer more relevant (the role, the site, the shift).
- **Personalized first lines are a crutch.** "Loved your post about…" is not a reason to reach out.
- **Variables are filled from real data only:** the role title, the city, the shift. Every variable has a fallback line for when it's empty. An empty or made-up variable never ships.

## 5. Proof

- **Never name a client** in copy unless the firm says that client agreed. Anonymize: "a 3PL in Columbus", plus the number.
- **Never invent** a placement, a fill time, a candidate or a result. No proof yet? Use the proof you can always make: work done up front ("I've already found 3 people who fit").
- **Candidates are people.** A "blind profile" means no name, no current employer, nothing that identifies them. Share real candidate details only with the candidate's OK.

## 6. Style rules (hard)

- No em dashes or en dashes. Use commas, colons or a new sentence.
- No emojis, no hashtags, no ALL CAPS, no exclamation marks in cold copy.
- No "Hi", "Hello" or "Hey" before the first name in cold email.
- No dollar figures unless they are part of the offer.
- Passes the spam guard (`system/outreach/spam-guard.md`). That file is the only banned-words list.

## 7. The reject-on-sight test

Any one of these kills a message before it ships:
1. **Hidden value.** If the reader has to work to find what they get, it's dead.
2. **Lazy follow-up.** "Just following up", "circling back", "bumping this".
3. **Anything rude.** Including digs at their current agency or hiring team.

## 8. We are students of the market

Every campaign is a test that pulls information out of the market. Launch 2-3 offers side by side, keep the copy otherwise the same, and let replies pick the winner. Then test framings of the winner. Never test the offer and the framing at the same time.

## 9. Where a human signs off

- The offer, before any copy is written.
- Every message, before it's sent. This system writes; the recruiter sends.
