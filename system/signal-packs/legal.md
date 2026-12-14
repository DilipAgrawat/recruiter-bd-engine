# Signal pack: Legal

**For:** firms placing attorneys (lawyers, solicitors), paralegals, legal secretaries and assistants, in-house counsel, compliance and contracts staff, and legal operations, at law firms and in-house legal teams, on contract, temp or perm.
**Firm types this suits best:** Contingent perm agency, Boutique specialist (associates, lateral partners, in-house counsel), Contract staffing (contract attorneys and document review), Temp and high-volume staffing (legal secretaries, paralegals). For General Counsel search, use `executive-search.md` alongside this pack.
**Why this vertical:** legal hiring follows public events (law firm mergers, office openings, lateral partner moves, big cases, funding and IPOs) that the legal press and company announcements report.

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Associate attorney by practice (corporate/M&A, litigation, IP/patent, real estate, labor & employment, tax, finance), senior associate, counsel, lateral partner
- UK: solicitor (NQ to partner, by PQE), chartered legal executive
- Paralegal, litigation support specialist, e-discovery specialist, legal assistant, legal secretary, docketing clerk
- In-house: General Counsel, Deputy GC, Corporate Counsel, Legal Counsel, Head of Legal, privacy counsel
- Compliance: Compliance Officer or Manager, privacy / data protection officer, AML/KYC
- Contracts: Contract Manager, Contracts Administrator, commercial counsel
- Legal operations: Legal Operations Manager, e-billing, contract lifecycle (CLM) administrator; contract and document review attorney

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | An associate, counsel, paralegal or in-house role open 30+ days, or reposted | A |
| A2 | **Multiple legal openings** | 3+ legal roles at one firm or company, or the same practice group hiring in several offices | A |
| A3 | **Urgency language** | "immediate start", "ASAP", "urgent", "leave cover", "maternity cover" (UK), "temp-to-perm", "trial support", or higher pay or bonus on a repost | A |
| A4 | **Project and contract demand** | "document review", "contract attorney", "project-based", "e-discovery", "second request", "litigation support", "contract remediation", "regulatory remediation", "CLM implementation" | A |
| B1 | **New office or practice group** | A law firm opens an office or launches a practice group in the territory; a company opens a regional legal hub | B · growth |
| B2 | **Big litigation or regulatory event** | Major lawsuit or class action, antitrust second request, government investigation, large bankruptcy filing. Big matters need review teams and paralegals | B · growth |
| B3 | **New regulation for the client's industry** | A privacy, AI, financial-services or other rule coming into force for the company's sector. Brings compliance and counsel hiring | B · growth |
| B4 | **Law firm merger** | Two firms combine. Integration brings hires in some offices and gaps in others | B · people/money |
| B5 | **Lateral partner or team move** | A partner or group joins (associates and staff often follow) or leaves (gaps open behind them) | B · people/money |
| B6 | **In-house build after funding or IPO prep** | Series B+ funding, IPO plans or acquisitions. Often the first GC, then counsel and contracts staff | B · people/money |
| B7 | **New General Counsel or CLO** | A new legal leader in the last 90 days. New GCs often reshape the team | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any of the above at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards:** the big boards for the firm's countries (`system/sources/job-sources.md`, sections A and D). Then the niche boards:
- LawCrossing: web search `site:lawcrossing.com`
- ABA Career Center: web search `site:careercenter.americanbar.org`
- ACC JobLine (in-house roles, Association of Corporate Counsel): web search `site:jobline.acc.com`
- State and local bar association job boards (US): web search `"bar association" career center [state]`
- TotallyLegal (UK): web search `site:totallylegal.com`
- Law Gazette Jobs (UK): web search `site:jobs.lawgazette.co.uk`

**Company career pages** (route B): mid-size and regional law firms (no big recruiting team), the careers pages of larger firms (to count openings by office and practice), and in-house legal teams at companies that just raised money, announced an acquisition or plan an IPO. Check the firm's "news" or "people" page too: new partners and new offices show up there first.

**Search recipes:**
- Title × city × practice area: "litigation paralegal" [city], "corporate associate" [city]. No date filter.
- Law firms often post by experience or class year ("2-4 years", "mid-level"). UK: "solicitor" + "PQE" + city.
- In-house: "Corporate Counsel", "Legal Counsel", "Head of Legal", "Contracts Manager". Filter out law firms by company type.
- Doc review: "document review attorney", "contract attorney", "e-discovery" + city or bar admission state.

**News and other signals** (last 30-60 days):
- `law firm merger OR "to combine" [city or state]`
- `law firm "opens" office [city]`
- `partner "joins" law firm [city] [practice area]`
- `"names" OR "appoints" "General Counsel" OR "Chief Legal Officer" [industry]`
- `"class action" OR "antitrust investigation" OR "second request" [industry]`
- `"files for Chapter 11" [state]`
- `law firm "launches" practice [practice area] [city]`
- Legal press (Law.com, Law360, Bloomberg Law) is mostly paywalled, but headlines show in search results. SEC 8-K Item 5.02 (officer changes, including GCs at public companies) through the `sec-gov` reader in the Firecrawl data library. Funding, M&A and layoffs: see `system/sources/signal-sources.md`.

## Who to ask for (decision-maker titles)
1. Small and mid-size law firms: Managing Partner, practice group leader, Firm Administrator or Director of Administration
2. Large law firms: Director of Legal Recruiting or Attorney Recruiting Manager (lawyers), HR Director (secretaries and paralegals), Director of Litigation Support (doc review)
3. In-house: General Counsel, Deputy GC or Head of Legal, Chief Compliance Officer, Legal Operations Director, then TA
4. Companies with no legal team yet: CEO, CFO or COO (they usually own the first legal hire)

## Firm-type notes
- **Contract and doc review:** big matters (B2) and project language (A4). Ask the litigation partner or the litigation support manager.
- **Temp:** legal secretaries and paralegals for leave cover, trials and busy periods (A3).
- **Perm and boutique:** office openings (B1), mergers (B4) and lateral moves (B5), plus stale associate and counsel roles (A1). A newly arrived partner often needs associates.
- **Retained:** GC and CLO search after funding or ahead of an IPO. Use `executive-search.md`.

## Red flags
- Posted by a recruiting agency (competitor). Legal names include Major, Lindsey & Africa, Robert Half (legal), Special Counsel and Hays, plus many small legal search firms ("our client, a top law firm").
- Document review vendors and alternative legal service providers (for example Epiq, KLDiscovery, Consilio, Axiom). Their postings are competitor activity for doc review and contract attorney desks, not leads.
- "No agencies", "direct applicants only". Common at large firms. Mark `no_agencies = true`.
- Large firms hire junior associates mainly through campus recruiting. Weak lead for junior associate desks.
- Firm dissolution, partner exodus, layoffs or deferred start dates in the last 90 days.

## Angle ideas (one line, for the card)
- New office: "Congrats on the new office. If you're staffing up paralegals and associates there, happy to send a couple of profiles."
- Stale role: "Your Corporate Counsel role has been open 7 weeks. Would it help to see two in-house lawyers with commercial contracts experience?"
- Big matter: "Saw the news on the investigation. If a contract review team is needed, could we talk about availability?"
