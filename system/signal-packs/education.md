# Signal pack: Education

**For:** firms placing K-12 staff (substitute teachers, special education teachers, paraprofessionals, speech-language pathologists, school psychologists, school nurses), higher education staff (faculty, administration, IT), early childhood staff, and edtech talent.
**Why this vertical:** special education and related-services roles are hard to fill in many districts, demand follows the school calendar, and districts post their vacancies and board decisions in public.
**Firm types this suits best:** 1. Temp and high-volume staffing (subs and paras), 6. Healthcare staffing (school-based SLPs, OTs, nurses, psychologists), 3. Contingent perm agency (higher ed admin, edtech), 5. Retained executive search (superintendents, presidents, deans), 8. International (teachers from abroad).

## Job titles to watch
Use the titles in the firm profile first. If it lists fewer than 5, add from this list:
- Substitute teacher (daily and long-term), classroom teacher in shortage areas (math, science, ESL/bilingual, CTE)
- Special education teacher, intervention specialist, paraprofessional, instructional aide, behavior technician (RBT)
- Speech-language pathologist (SLP), SLP assistant, occupational therapist, physical therapist, BCBA
- School psychologist, school counselor, school social worker, school nurse
- Higher ed: adjunct and full-time faculty, admissions counselor, financial aid officer, registrar, academic advisor, campus IT
- Early childhood: preschool teacher, lead teacher, assistant teacher, center director
- Edtech: implementation specialist, customer success manager, instructional designer, curriculum developer

## Signals

| Code | Signal | How to spot it | Tier |
|---|---|---|---|
| A1 | **Stale or reposted role** | A role open 30+ days, or reposted. Mid-year SPED, SLP and psychologist roles often stay open all year | A |
| A2 | **Volume or pool hiring** | 3+ openings in the firm's titles at one district, school or college, or a "pool" or "continuous" posting for subs or paras | A |
| A3 | **Urgency language** | "immediate opening", "long-term sub", "mid-year vacancy", "start ASAP", "emergency certification considered", "hard-to-fill stipend", "signing bonus", "contracted providers welcome" | A |
| A4 | **Funding-driven demand** | Postings paid by a grant or program: "grant-funded position", "Title I", "IDEA funded", "tutoring program", "one-year position", or catch-up services owed to students | A |
| B1 | **New school or center opening** | New school, charter, campus, early learning center or program opening in the territory | B · growth |
| B2 | **Bond, levy or budget win** | Voters pass a bond or levy, or the board approves a bigger budget or new positions | B · growth |
| B3 | **Grant or funding award** | Federal or state grants, special education funding increases, pre-K expansion, or relief funds similar to ESSER reaching the district | B · growth |
| B4 | **Term-start peak** | Hiring for fall (May-Sep), mid-year gaps (Dec-Jan) and summer school. Districts with many open roles two weeks before school starts | B · growth |
| B5 | **New leader** | New superintendent, special education director, HR director, president, provost or dean | B · people/money |
| B6 | **Edtech funding or merger** | Edtech company raised money or was acquired; colleges merging | B · people/money |
| C1 | **Target account activity** | Any of the above at a district or company in `my-firm/target-accounts.csv` | C (bonus) |
| C2 | **Lapsed client hiring again** | Any A or B signal at a district or company in `my-firm/lapsed-clients.csv` | C (bonus) |

## Where to look

**Job boards**
- Big boards: per country, follow `system/sources/job-sources.md` sections A and D. Districts post less on LinkedIn; Indeed and Google Jobs catch more.
- K-12 (US): SchoolSpring, K12JobSpot, EdJoin (California). Web search `site:schoolspring.com`, `site:k12jobspot.com`, `site:edjoin.org`.
- Higher ed: HigherEdJobs (`site:higheredjobs.com`), The Chronicle of Higher Education (`site:jobs.chronicle.com`), Inside Higher Ed (`site:careers.insidehighered.com`).
- SLPs: ASHA Career Center, web search `site:careers.asha.org`.
- Military-base schools (DoDEA): USAJOBS, `usajobs-gov` library reader.
- UK: Tes (`site:tes.com/jobs`) and Eteach (`site:eteach.com`). Canada: Apply to Education (`site:applytoeducation.com`).
- Edtech: Built In and Wellfound library readers (`builtin-com`, `wellfound-com`).

**Company career pages**
- District job boards. Many US districts use Frontline (AppliTrack): web search `site:applitrack.com` [district or state] [title]. Others post on `site:governmentjobs.com`.
- State department of education job boards: web search `[state] department of education job board` once, then note it in the profile.
- Universities and charter networks: Workday, PeopleAdmin or their own pages; use route B in `job-sources.md`.

**Search recipes**
- Title × territory. No date filter.
- Search shortage titles with "contract" or "contracted services" to find districts that already use outside providers.
- In late summer and December, search "long-term substitute" and "immediate opening" with the territory.
- Count all open certified roles on a district's own job board. That number tells you more than one posting.

**News and other signals** (last 30-90 days)
- `"new school" OR "charter school" opening [state] 2027`
- `"bond" OR "levy" passes school district [county]`
- `"teacher shortage" OR "special education shortage" [state] OR [district]`
- `"names" OR "appoints" superintendent OR "special education director" [state]`
- `"request for proposals" "special education" OR "speech therapy" OR "substitute" services [state]`
- `site:go.boarddocs.com "contracted services" speech OR "special education" [state]`
- `"grant" awarded school district [state] tutoring OR "special education" OR pre-K`
- Public data (see `system/sources/signal-sources.md`): government contract awards and district RFPs for staffing services, leadership changes, and layoff news. School board agendas and minutes are public and often list contracted-services approvals and vacancies.

## Who to ask for (decision-maker titles)
1. Districts, for SPED and related services: Director of Special Education or Student Services, Director of Related Services
2. Districts, for subs, teachers and paras: Assistant Superintendent for Human Resources, HR Director, then Principal
3. Small districts and charters: Superintendent, Executive Director, Head of School
4. Contracts at larger districts: Business Manager, Purchasing or Procurement
5. Higher ed: Dean or Department Chair (faculty), HR Director, CIO (campus IT)
6. Early childhood: Center Director, Regional Director, Owner
7. Edtech: VP Customer Success, Head of Implementation, CTO

## Firm-type notes
- **Temp and high-volume:** subs and paras. Lead with A2 and B4; time outreach before each term starts. Many districts must approve a vendor first, so ask about the process early.
- **Healthcare staffing:** school-based SLPs, OTs, psychologists and nurses. Weight A1, A3 ("contracted providers") and board agendas approving contracted services.
- **Contingent perm:** higher ed admin and edtech. Weight A1 and B5.
- **Retained executive search:** superintendent and president searches follow departures and board decisions. Use `executive-search.md` too.

## Red flags
- Posted by an education staffing agency or sub-management company (competitor).
- "Apply through [agency]" or an existing contracted-services vendor: mark `uses_agency = true`. "No agencies": mark `no_agencies = true`.
- Hiring freeze, budget cuts, reduction in force (RIF), school closures or consolidation, falling enrollment.
- District can only use approved vendors, or the union contract limits outside staff. Still a lead, but the route is an RFP or vendor approval, not a cold call.
- Licence or certification the firm can't source in that state.
- Adjunct roles with very low pay. Rarely worth a fee.

## Angle ideas (one line, for the card)
- Volume: "Your district still lists 6 SPED openings. Would contracted teachers through June help cover IEP services?"
- New school: "Congrats on the new [school] opening next fall. When do you start hiring the founding staff?"
- Stale role: "Your SLP role has been open since August. Would a contracted SLP for the rest of the year help?"
