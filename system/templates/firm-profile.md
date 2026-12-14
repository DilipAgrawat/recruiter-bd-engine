# Firm profile: {{firm_name}}

_Last updated: {{date}} · Created by the setup interview. The user can change anything by saying "update my profile"._

## About the firm
- **Contact name:** {{first_name}} {{last_name}}
- **Role:** {{role}}  <!-- owner / MD / BD lead / recruiter -->
- **Firm:** {{firm_name}}
- **Website:** {{website}}
- **Team size:** {{recruiter_count}} recruiters / {{total_staff}} total staff

## How they work
- **Firm type (main):** {{temp-volume | contract | contingent-perm | boutique | retained-search | healthcare-staffing | rpo-project | international}}  <!-- see system/firm-types.md -->
- **Firm type (second, optional):** {{type and rough split, e.g. "contingent-perm 30%"}}
- **Model in their words:** {{e.g. "13-week travel contracts, some perm", "retained, thirds"}}

## What they place
- **Main signal pack:** {{industrial | it-tech | engineering | healthcare | life-sciences | finance-accounting | legal | sales-marketing | executive-search | construction-trades | office-support | education | hospitality-retail | general}}
- **Second signal pack (optional):** {{pack name or none}}
- **Niche in their words:** {{niche_description}}
- **Core job titles (most placed first):**
  1. {{title_1}}
  2. {{title_2}}
  3. {{title_3}}
  4. {{title_4}}
  5. {{title_5}}
- **Typical pay range of placed roles:** {{pay_range}}
- **Fee / markup (optional):** {{fee}}
- **Seniority:** {{entry | mid | senior | executive}}

## Who they sell to
- **Countries:** {{countries}}  <!-- decides the job boards: system/sources/job-sources.md section D -->
- **Territory (core):** {{cities_states_regions}}
- **Wider radius they'll also cover:** {{radius_or_extra_areas}}
- **Places remote roles?** {{yes/no}}
- **Client industries:** {{industries}}
- **Client size sweet spot:** {{employee_range}} employees
- **Who usually signs off on hiring at their clients:** {{buyer_titles}}
- **Dream clients:** see `target-accounts.csv` ({{count}} companies)
- **Never contact:** see `exclusions.csv` ({{count}} companies)

## Proof (keeps the one-line angle on each card honest)
- **Best recent wins:** {{wins}}
- **What makes them different:** {{differentiator}}

## Contact preferences (Phase 2)
- **Contacts per company:** {{2, default: main contact + backup}}
- **Phone numbers:** {{off, default; only on request for a specific person}}

## Offers and outreach (Phase 3)
_Filled by `build-offer` and `write-outreach` the first time they run. Asked once, then reused._
- **Free work they'll do to earn a reply:** {{e.g. "2-3 blind profiles within 48 hours", "a ready-to-start bench list", "rewrite a stalled job ad", or "information only: market-rate check"}}
- **Promise they stand behind (risk reversal):** {{e.g. "90-day replacement", "no-show cover on temps", or none}}
- **Proof they're happy to mention (anonymized):** {{from "Best recent wins", confirmed for use in copy}}
- **Clients they may name in copy:** {{none, default}}
- **Sends email from:** {{Instantly | Apollo | Lemlist | Smartlead | Email Bison | HubSpot | other CRM | Outlook/Gmail by hand}}
- **Channels:** {{email + LinkedIn + phone, default}}
- **LinkedIn account:** {{free | Premium | Sales Navigator | Recruiter}}
- **Sign-off:** {{name}}, {{job title}}, {{firm}}, {{phone}}
- **Answer when asked about fees:** {{e.g. "18% of first-year salary, 90-day replacement", or "prefer to discuss on a call"}}

## Hit list preferences
- **Companies per list:** {{list_size, default 25; 15 for boutique and retained-search}}
- **Extra job boards they use or trust (optional):** {{e.g. "Nurse.com", "CV-Library", "our local Chamber jobs page"}}
- **How often:** {{daily | 2-3x per week | weekly}}
- **Deliver to:** {{this folder only | Airtable | other CRM name}}

## Notes
{{anything else the user said that matters}}
