# Signal pack: IT and tech (contract and perm)

**For:** firms placing software, data, cloud, cybersecurity, ERP/CRM and IT infrastructure talent, on contract or permanent.
**Why this vertical:** tech roles stay hard to fill outside big tech, and funding, leadership and project news tells you who will hire before the postings go up.
**Firm types this suits best:** 2. Contract staffing (main), 3. Contingent perm agency, 4. Boutique specialist (one stack or skill), 8. International and cross-border (visa-sponsored roles).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Software engineer (Java, .NET, Python, full stack), front-end developer
- Data engineer, data analyst, BI developer
- DevOps / cloud engineer (AWS, Azure, GCP), site reliability engineer
- Cybersecurity analyst / engineer, network engineer, systems administrator
- ERP/CRM consultant: SAP, Salesforce, Workday, Microsoft Dynamics, NetSuite
- IT project manager, business analyst, QA / test engineer, help desk / desktop support

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A tech role open 30+ days, or reposted | A |
| A2 | **Tech hiring at a non-tech company** | 3+ tech roles at a manufacturer, hospital, retailer, bank and so on. They rarely have a specialist tech recruiter in-house | A |
| A3 | **Contract signals** | "contract", "W2 contract", "6-month contract", "contract-to-hire", "C2C". The company already buys contractors | A |
| A4 | **Project-driven demand** | Postings mentioning a migration or implementation: "S/4HANA migration", "Salesforce implementation", "cloud migration", "ERP rollout", "Workday implementation" | A |
| B1 | **Funding round** | News: raised Seed to Series C in the last 60 days. Hiring usually follows within 30-90 days | B · people/money |
| B2 | **New tech leader** | New CTO, CIO, VP Engineering or Head of Data in the last 90 days. New leaders tend to build their teams | B · people/money |
| B3 | **Expansion** | New office or tech hub, new product launch, or a government IT contract win | B · growth |
| B4 | **Acquisition or merger** | The company bought or merged with another. Systems integration work and new team leads follow | B · people/money |
| C1 | **Target account activity** | Any of the above at a company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D (Indeed, LinkedIn, Glassdoor, ZipRecruiter, Google Jobs, plus the country boards).
- Dice (the main US tech board, heavy on contract roles): Apify `solidcode/dice-scraper` → `shahidirfan/Dice-Job-Scraper`.
- Built In (tech companies by city): `builtin-com` library reader, or web search `site:builtin.com/job`.
- Wellfound (startups): `wellfound-com` library reader, or Apify `clearpath/wellfound-api-ppe`.
- Y Combinator startups: `ycombinator-com` library reader.
- Remote boards (only if the firm places remote): Himalayas and Remotive library readers (`himalayas-app`, `remotive-com`); We Work Remotely by web search `site:weworkremotely.com`.
- Hacker News "Who is hiring" monthly thread (startups, often direct from founders): web search `site:news.ycombinator.com "who is hiring"`.
- Cleared IT (only if the firm can source clearances): ClearanceJobs, web search `site:clearancejobs.com`.
- UK: add CWJobs (tech board) by web search `site:cwjobs.co.uk` on top of Reed and Totaljobs.

**Company career pages**
- Startups and scale-ups: Greenhouse, Lever and Ashby readers (route B). These show every open role, including ones never sent to boards.
- Non-tech companies with tech teams (banks, insurers, hospitals, manufacturers, retailers): Workday and iCIMS readers. Count the tech roles to test A2.
- Every company with a B signal: check the career page to see if hiring has started.

**Search recipes**
- Title × territory (and "remote" if the firm places remote roles). No date filter.
- Add contract words to the query for contract desks: "contract", "contract to hire", "W2".
- Search by tool or platform, not only by title: "Snowflake", "ServiceNow", "S/4HANA", "Workday HCM", "Terraform". Niche skills find the hard-to-fill roles.
- Firecrawl job search with `group_by` = "employer" shows which non-tech companies are posting several tech roles.

**News and other signals** (last 30-60 days)
- `"raises" "Series A" OR "Series B" [industry or city]`
- `"appoints" OR "names" "Chief Technology Officer" OR "CIO" [state or industry]`
- `"opens" "tech hub" OR "engineering office" [city]`
- `"selects SAP" OR "Salesforce implementation" OR "ERP implementation" [industry]`
- `"go-live" OR "digital transformation" program [industry] [state]`
- `"awarded" IT contract OR "IT modernization" [agency or state]`
- `"acquires" software OR SaaS [city or industry]`
- Public data (see `system/sources/signal-sources.md`): funding data, leadership changes, government IT contract awards (SAM.gov, USASpending, UK Contracts Finder), and **US H-1B LCA filings** from the Department of Labor. A company filing fresh LCAs for your titles is hiring for them, and sponsors visas.

## Who to ask for (decision-maker titles)
1. CTO, VP Engineering, Engineering Manager, Head of Data, IT Director, CIO
2. For ERP/CRM: Director of Business Systems, ERP Program Manager
3. For larger companies: Talent Acquisition Manager (Tech), then vendor management or procurement for contractor spend

## Firm-type notes
- **Contract staffing:** A3 and A4 are the leads. Ask for the manager who owns the project, not HR.
- **Contingent perm:** focus on A1 and A2 at non-tech companies with no tech recruiter in-house.
- **Boutique specialist:** search by tool or platform keyword and keep only exact matches.
- **International:** use the H-1B LCA data and "visa sponsorship" in postings to find employers who already sponsor.

## Red flags
- Posted by an agency or an IT consultancy (body shop) on behalf of a client.
- Big tech companies with huge in-house recruiting teams.
- Layoffs in the last 90 days.
- "No third-party recruiters" or "no C2C" (the second matters only if the firm works C2C). Mark `no_agencies = true` for the first.
- "Apply through our vendor" or MSP language: mark `uses_agency = true`.
- Remote roles open to the whole world. Hard to win unless the firm is set up for it.

## Angle ideas (one line, for the card)
- Stale role: "Your Senior Data Engineer role has been open 6 weeks. I have two with Snowflake + dbt, available in 2 weeks."
- Funding: "Congrats on the Series B. If you're scaling engineering this quarter, we can take some of the hiring load."
- Project: "Saw the S/4HANA migration roles. We place SAP contractors who've done 3+ migrations."
