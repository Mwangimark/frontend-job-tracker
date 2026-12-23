# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-23 · **Jobs tracked:** 1455 · **Open to Kenya:** 143 ·
**New today:** 33 (0 open to Kenya)

**By role:** General Software: 469 · Data & AI: 193 · Engineering Leadership: 136 · Backend: 130 · Full-stack: 124 · QA & Testing: 101 · Solutions & Integrations: 95 · DevOps & Cloud: 80 · Mobile: 54 · Frontend: 44 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23"]
    y-axis "New jobs" 0 --> 83
    bar [26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33]
    line [4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-23 | [Lead Software Engineer (YDB Team)](https://jobicy.com/jobs/170804-lead-software-engineer-ydb-team) | General Software | Nebius | Europe |  |
| 2026-12-23 | [Senior Engineer (Product)](https://jobicy.com/jobs/170799-senior-engineer-product) | General Software | Later | Canada,  USA |  |
| 2026-12-23 | [Senior Engineer (Platform)](https://jobicy.com/jobs/170795-senior-engineer-platform) | DevOps & Cloud | Later | Canada,  USA |  |
| 2026-12-23 | [Integrations Developer](https://jobicy.com/jobs/170788-integrations-developer) | Solutions & Integrations | StackAdapt | Canada,  USA |  |
| 2026-12-23 | [Application Integration Developer](https://jobicy.com/jobs/170786-application-integration-developer-3) | Solutions & Integrations | Nebius | Europe |  |
| 2026-12-23 | [Engineering Manager I, Creatives AI](https://jobicy.com/jobs/170781-engineering-manager-i-creatives-ai) | Engineering Leadership | StackAdapt | Canada,  USA |  |
| 2026-12-23 | [Salesforce Technical Lead Engineer](https://jobicy.com/jobs/170731-salesforce-technical-lead-engineer) | Solutions & Integrations | Tekion | USA |  |
| 2026-12-23 | [Senior Software Engineer II, Mobile - On App Ads (AI Native)](https://jobicy.com/jobs/170728-senior-software-engineer-ii-mobile-on-app-ads-ai-native) | Mobile | Life360 | Canada,  USA |  |
| 2026-12-23 | [Database Developer, PL/SQL](https://jobicy.com/jobs/170712-database-developer-pl-sql) | Data & AI | Banyan Software | Canada |  |
| 2026-12-23 | [Staff Software Engineer, Developer Experience](https://jobicy.com/jobs/170652-staff-software-engineer-developer-experience) | General Software | Instacart | Canada |  |
| 2026-12-23 | [Staff Software Engineer, Ads Data Platform](https://jobicy.com/jobs/170649-staff-software-engineer-ads-data-platform) | DevOps & Cloud | Instacart | Canada |  |
| 2026-12-23 | [Senior Software Engineer II, Marketing Enablement & Technology](https://jobicy.com/jobs/170643-senior-software-engineer-ii-marketing-enablement-technology) | General Software | Instacart | Canada |  |
| 2026-12-23 | [Senior Software Engineer II - Ads Data Solutions Engineering](https://jobicy.com/jobs/170640-senior-software-engineer-ii-ads-data-solutions-engineering) | Data & AI | Instacart | Canada |  |
| 2026-12-23 | [Senior Software Engineer, Enterprise AI](https://jobicy.com/jobs/170637-senior-software-engineer-enterprise-ai-2) | Data & AI | Instacart | Canada |  |
| 2026-12-23 | [Senior AI Applications Engineer, Finance](https://jobicy.com/jobs/170608-senior-ai-applications-engineer-finance) | Data & AI | Instacart | Canada |  |
| 2026-12-23 | [Staff Software Development Engineer](https://jobicy.com/jobs/170566-staff-software-development-engineer) | General Software | GoDaddy | Canada |  |
| 2026-12-23 | [Senior Software Engineer, GTM Engineering](https://jobicy.com/jobs/170556-senior-software-engineer-gtm-engineering) | Solutions & Integrations | Mattermost | Canada |  |
| 2026-12-23 | [Software Development Engineer](https://jobicy.com/jobs/170555-software-development-engineer-2) | General Software | GoDaddy | Canada |  |
| 2026-12-23 | [Staff Software Engineer, Backend](https://jobicy.com/jobs/170554-staff-software-engineer-backend-4) | Backend | Cresta | Canada |  |
| 2026-12-23 | [Engineering Manager, MapMyFitness](https://jobicy.com/jobs/170552-engineering-manager-mapmyfitness) | Engineering Leadership | Outside | Canada,  USA |  |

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
