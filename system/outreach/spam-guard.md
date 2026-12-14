# Spam guard

Always on. Every subject line, email, LinkedIn note, DM, call opener and voicemail is checked against this file before the user sees it. It's the **only** banned-words list in the system; if a word needs banning, add it here.

When a tool, a deliverability checker or the user flags a word, add it to the right list below. When in doubt, choose the plainer rewrite.

**Recruiting edition.** Cold-email spam lists ban some everyday recruiting words ("open", "new", "sales", "medical"). Banning them outright makes recruiting copy impossible, so those sit in a **caution** list with clear rules instead. The firm can move any caution word into the hard-ban list.

---

## 1. Hard ban: never use, in any channel

### Single words
`cash`, `bank`, `credit`, `billing`, `deal`, `invoice`, `purchase`, `mortgage`, `extra`, `urgent`, `freedom`, `friend`, `investment`, `diagnostics`, `claims`, `soon`, `earn`, `discount`, `bonus`, `promise`, `profits`, `quote`, `trial` (say "a first shift" or "one week" instead), `click`, `winner`, `amazing`, `fantastic`, `wonderful`, `unbelievable`, `unlimited`, `immediately`, `today`, `thousands`, `giveaway`, `bargain`

### Follow-up and filler phrases
`following up`, `just following up`, `following up here`, `just checking in`, `circle back`, `circling back`, `bumping this`, `just bumping this up`, `one more quick follow-up`, `last note from me`, `keep this open`, `compare notes`, `off chance`, `one time`, `all good`, `great fit`, `appreciate the reply`, `did you see my last email`, `as I mentioned`, `I hope this finds you well`, `I came across your profile`, `I'd love to add you to my network`, `quick call to discuss`, `are you the right person`

### Promotional and pressure wording
`$$$`, `100% guaranteed`, `100% free`, `100% satisfied`, `act fast`, `act now`, `action required`, `apply now`, `apply here`, `best deal`, `best offer`, `best price`, `best rates`, `buy now`, `call now`, `can't live without`, `claim now`, `click here`, `click below`, `contact us immediately`, `don't delete`, `double your`, `exclusive deal`, `expires today`, `extra income`, `final call`, `for free`, `free access`, `free consultation`, `free gift`, `free quote`, `free trial`, `full refund`, `get it now`, `get started now`, `great news`, `guaranteed results`, `hurry`, `important information`, `increase revenue`, `increase sales`, `incredible`, `join millions`, `limited time`, `lowest price`, `make money`, `money-back guarantee`, `must read`, `no catch`, `no cost`, `no obligation`, `no strings attached`, `once in a lifetime`, `only $`, `order now`, `please read`, `risk-free`, `satisfaction guaranteed`, `save big`, `save up to`, `sign up free`, `special invitation`, `special offer`, `special promotion`, `supplies are limited`, `take action now`, `the best`, `this won't last`, `time limited`, `what are you waiting for`, `while supplies last`, `why pay more`, `you will not believe`

### Phishing and security language
`access your account`, `account update`, `activate now`, `change password`, `click to verify`, `confirm your details`, `confidential information`, `data breach`, `download now`, `final notice`, `immediate action required`, `install now`, `last warning`, `log in now`, `password reset`, `payment details`, `security alert`, `security update`, `update account`, `verify identity`

### Recruiting clichés (they don't trip filters, they trip the reader)
`top talent`, `best candidates`, `A-players`, `rockstar`, `ninja`, `talent solutions`, `staffing solutions`, `your staffing needs`, `partner with you`, `partnership opportunity`, `dedicated account manager`, `large database`, `pool of candidates`, `fill your pipeline`

## 2. Caution words: everyday recruiting words with rules

`get`, `new`, `now`, `open`, `compare`, `access`, `problem`, `performance`, `free`, `sales`, `marketing`, `medical`, `finance`, `financial`, `insurance`, `home`, `life`, `guarantee`

Rules:
1. **Never in a subject line.**
2. **Avoid in the first sentence.** Rewrite (table below).
3. **In the body, at most one caution word per email**, and only when there's no natural alternative.
4. **Job titles and industries are the exception.** "Sales Manager", "Medical Assistant", "Home Health Aide", "Finance Director" stay as written when they're the role the buyer is hiring for or the buyer's own industry. Prefer the variable (`{role}`) so the word comes from their posting, and use the short form when one exists (AE, MA, HHA, FD).

### Recruiting rewrites

| Instead of | Write |
|---|---|
| "open role", "open position" | "the {role} search", "the role you're filling", "the {role} seat" |
| "new hire" | "your next hire" |
| "new site", "new facility" | "the {city} site", "the {month} opening" |
| "now hiring", "hiring now" | leave it out; it's their ad, not our line |
| "get you candidates" | "send you 2 candidates", "line up 3 people" |
| "free profiles" | "profiles, no paperwork to see them", "no PSL needed" |
| "we guarantee" | "the replacement is on us", "if either leaves in 90 days, we replace them" |
| "sales roles" (in fixed text) | "your team", "the {role} role" |
| "compare" | "set against", "next to" |
| "problem" | name the real thing: "the 2nd-shift gap", "no-shows" |

## 3. Token tricks don't work

- Punctuation, hyphens, splitting or joining don't make a banned word safe. `cash-flow` is still `cash`; `extra-shift` is still `extra`.
- Close variants count when the root is obvious (`bonuses`, `discounted`).

## 4. Company names

If a banned word is inside a company name used in copy, keep the reference and rewrite the name:
- First choice: drop the banned word if the rest still reads clearly (`Buckeye Insurance` → `Buckeye`; `Calcon Mutual Mortgage` → `Calcon Mutual`).
- Otherwise abbreviate (`Access Brand Communications` → `AB Communications`).
- Always drop legal endings: Inc, LLC, Ltd, Corp, GmbH, Pty Ltd.
- Use the short name people say out loud (`Acme Logistics Group, Inc.` → `Acme`).

## 5. Formatting bans

- No em or en dashes.
- No `$` signs. Write "60-70K" or "sixty an hour".
- No ALL CAPS words. No more than one exclamation mark anywhere, and none in cold copy.
- No "Hi", "Hello" or "Hey" before the first name in cold email (fine on the phone and in LinkedIn DMs after they accept).
- No third-person brag: "[Firm] offers…", "[Firm] helps…".
- No links in email 1 or DM 1. No attachments in cold email.
- No fake urgency, no misleading subject lines ("Re:" or "Fwd:" on a first email).

## 6. Final check (every message)

1. Subject: no hard-ban or caution words, 2-4 words, lowercase.
2. Body: no hard-ban words or phrases, including hyphenated or joined forms.
3. Caution words: none in the first sentence, at most one in the body (job titles excepted).
4. Hype or pressure rewritten into plain words.
5. Formatting rules followed.
6. Still sounds like one person writing to another.
