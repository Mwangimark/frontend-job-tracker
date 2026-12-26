# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-26 · **Jobs tracked:** 1583 · **Open to Kenya:** 150 ·
**New today:** 52 (1 open to Kenya)

**By role:** General Software: 511 · Data & AI: 206 · Engineering Leadership: 155 · Backend: 140 · Full-stack: 131 · QA & Testing: 113 · Solutions & Integrations: 98 · DevOps & Cloud: 91 · Mobile: 61 · Frontend: 47 · Embedded & Systems: 30

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26"]
    y-axis "New jobs" 0 --> 83
    bar [33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52]
    line [0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-26 | [AI Agent Engineer - US Remote](https://jobicy.com/jobs/171786-ai-agent-engineer-us-remote) | Data & AI | TRM Labs | USA |  |
| 2026-12-26 | [Billing Engineer](https://jobicy.com/jobs/171784-billing-engineer-3) | General Software | Tailscale | USA |  |
| 2026-12-26 | [Engineering Manager, Product Engineering](https://jobicy.com/jobs/171783-engineering-manager-product-engineering-2) | Engineering Leadership | TRM Labs | USA |  |
| 2026-12-26 | [Software Engineer Intern](https://jobicy.com/jobs/171777-software-engineer-intern) | General Software | ShopBack | USA |  |
| 2026-12-26 | [Senior Backend Software Engineer / Identity Foundations](https://jobicy.com/jobs/171767-senior-backend-software-engineer-identity-foundations-2) | Backend | Wellhub | Brazil |  |
| 2026-12-26 | [Mid-level Backend Software Engineer / Professional Services](https://jobicy.com/jobs/171766-mid-level-backend-software-engineer-professional-services) | Backend | Wellhub | Brazil |  |
| 2026-12-26 | [Staff Software Engineer (Go), Security Platform: Secrets Manager](https://jobicy.com/jobs/171761-staff-software-engineer-go-security-platform-secrets-manager) | DevOps & Cloud | GitLab | Poland |  |
| 2026-12-26 | [Software Engineer, Marketing AI & Automation](https://jobicy.com/jobs/171758-software-engineer-marketing-ai-automation) | Data & AI | TRM Labs | Brazil,  USA |  |
| 2026-12-26 | [Contract Senior Software Engineer, Firefox](https://jobicy.com/jobs/171749-contract-senior-software-engineer-firefox-2) | General Software | Mozilla | France |  |
| 2026-12-26 | [Project Beid - Korean E-commerce Product Matching Annotation Reviewer](https://jobicy.com/jobs/171737-project-beid-korean-e-commerce-product-matching-annotation-reviewer-2) | General Software | Welo Global | Australia,  Canada,  China,  USA |  |
| 2026-12-26 | [MSR Project - Spanish (Spain) Quality Control](https://jobicy.com/jobs/171736-msr-project-spanish-spain-quality-control) | QA & Testing | Welo Global | Spain |  |
| 2026-12-26 | [Senior Full-Stack Software Engineer](https://jobicy.com/jobs/171727-senior-full-stack-software-engineer-4) | Full-stack | Amplify | USA |  |
| 2026-12-26 | [Staff Native Apps Engineer](https://jobicy.com/jobs/171717-staff-native-apps-engineer) | General Software | FloSports, Inc. | USA |  |
| 2026-12-26 | [MSR Project - Portuguese (Brazil) Quality Control](https://jobicy.com/jobs/171713-msr-project-portuguese-brazil-quality-control) | QA & Testing | Welo Global | Brazil |  |
| 2026-12-26 | [MSR Project - Korean Quality Control](https://jobicy.com/jobs/171712-msr-project-korean-quality-control) | QA & Testing | Welo Global | South Korea |  |
| 2026-12-26 | [MSR Project - Japanese Quality Control](https://jobicy.com/jobs/171710-msr-project-japanese-quality-control) | QA & Testing | Welo Global | Japan |  |
| 2026-12-26 | [Ads Quality Rater - Farsi (Turkey)](https://jobicy.com/jobs/171693-ads-quality-rater-farsi-turkey-2) | QA & Testing | Welo Global | Türkiye |  |
| 2026-12-26 | [Ads Quality Rater - Cantonese (Hong Kong)](https://jobicy.com/jobs/171692-ads-quality-rater-cantonese-hong-kong-2) | QA & Testing | Welo Global | Hong Kong |  |
| 2026-12-26 | [Software Developer](https://jobicy.com/jobs/171678-software-developer-3) | General Software | Tubi | USA |  |
| 2026-12-25 | [Lead Engineer (Philippines)](https://jobicy.com/jobs/171670-lead-engineer-philippines) | General Software | BJAK | Philippines |  |

## How it works

- `.github/workflows/track-jobs.yml` runs daily at 08:17 EAT (and on demand).
- `scripts/track_jobs.py` fetches the software development category, classifies each job's role from its title, merges new jobs into
  `data/jobs.csv`, appends a row to `data/daily_stats.csv`, and regenerates this README.
- Only Python's standard library is used, so the workflow needs no dependencies.
- `.github/workflows/deploy-site.yml` rebuilds the Angular site in `site/` with the new data
  and deploys it to GitHub Pages.
- `scripts/send_alerts.py` emails subscribers their matching new jobs (daily, or weekly on Mondays).
  Subscribers are stored in Supabase (`supabase/schema.sql`); emails go out through Gmail SMTP.

Job data comes from [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com); each link goes to the original listing.
