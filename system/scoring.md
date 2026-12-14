# Scoring: how companies are ranked

Every company gets a score out of 100:
- **Fit** (0-50): is this the kind of client the firm can serve and wants?
- **Intent** (0-50): how strong and fresh is the reason to call **now**?

Show both numbers on the hit list, so the recruiter understands why a company ranks where it does.

## Step 1: Hard exclusions (remove from the list)
Remove the company and record the reason if any of these is true:
1. It's in `my-firm/exclusions.csv` (current client, off-limits, do-not-contact). Match on domain or normalized name.
2. It's a staffing, recruiting or search agency (see `system/rules/data-honesty.md`).
3. It's outside the territory in the firm profile (and the role isn't remote, or the firm doesn't place remote).
4. None of its open roles or signals match the firm's niche.
5. News in the last 90 days shows a hiring freeze, mass layoffs or closure at this company.

## Step 2: Fit (0-50)

| Part | Points | How |
|---|---|---|
| Niche match | 0-15 | 15 = roles are core titles from the profile. 10 = closely related. 5 = loosely related. |
| Location | 0-10 | 10 = inside the core territory. 6 = within the wider radius. 3 = remote and the firm places remote. |
| Company size | 0-10 | 10 = inside the firm's sweet spot. 5 = just outside it. 2 = unknown. 0 = far outside it. |
| Role value | 0-10 | 10 = pay or seniority fits the firm's fee or markup model well. 5 = okay. 2 = unknown. 0 = too low to be worth it. |
| Agency friendliness | 0-5 | 5 = no warning signs. 2 = already uses an agency (`uses_agency`). 0 = `no_agencies = true`. |

If `no_agencies = true`, also cap the total score at 59, so the company can never rank Hot.

## Step 3: Intent (0-50)

1. **Base points:** take the single strongest signal.

| Signal | Points |
|---|---|
| Role open 30+ days or reposted (A1) | 25 |
| Volume or multiple openings, 3+ roles (A2) | 22 |
| Project-driven or contract demand (A4) | 20 |
| **B · growth** in the signal pack: new facility, site, unit, office or school; expansion; contract, project or grant award | 20 |
| **B · people/money** in the signal pack: funding round, new leader, leadership departure, acquisition, merger, IPO | 18 |
| Same role posted on 3+ boards (A5) | 15 |
| Single fresh posting, under 30 days, no other signal | 10 |

2. **Firm-type adjustment** (`system/firm-types.md`): +5 if the strongest signal is one of the firm type's **top signals**, −5 if it's one of its **weak signals**.
3. **Stacking bonus:** +5 for each additional **different** signal type at the same company, up to +15.
4. **Urgency bonus:** +5 if urgency language or a pay rise appears (A3).
5. **Freshness bonus:** +5 if the newest signal is 14 days old or less.
6. **Relationship bonus:** +5 if the company is in `my-firm/target-accounts.csv` (dream client) or in `my-firm/lapsed-clients.csv` (a past client hiring again: they already know the firm).

Cap intent at 50.

**Confirmed open:** if a company's roles were all checked on its own career page and **none** are still open, drop the A1/A2/A5 points for those roles (the company may have filled them). Note it in `excluded_reason` if this pushes the company below 45.

## Step 4: Tiers

| Total | Tier | Meaning for the recruiter |
|---|---|---|
| 75-100 | **HOT** | Call this week. Strong fit and a clear reason now. |
| 60-74 | **WARM** | Worth reaching out. Add to this week's BD block. |
| 45-59 | **WATCH** | Not yet. Keep it in memory; it may heat up. |
| Under 45 | Dropped | Not shown on the list. Still saved in memory. |

## Step 5: Ranking and list size
- Sort by total score. On a tie, the higher intent score wins.
- Show HOT and WARM companies, up to the list size in the firm profile (default 25; 15 for boutique and retained-search firms).
- If fewer than 10 companies make HOT or WARM, add the best WATCH companies up to 10, clearly labeled WATCH.
- Never show more than 3 companies from the same parent group.
