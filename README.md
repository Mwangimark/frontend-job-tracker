# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2027-01-01 · **Jobs tracked:** 1833 · **Open to Kenya:** 154 ·
**New today:** 44 (0 open to Kenya)

**By role:** General Software: 609 · Data & AI: 243 · Engineering Leadership: 172 · Backend: 164 · Full-stack: 150 · QA & Testing: 121 · Solutions & Integrations: 118 · DevOps & Cloud: 106 · Mobile: 66 · Frontend: 51 · Embedded & Systems: 33

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01"]
    y-axis "New jobs" 0 --> 65
    bar [64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40, 32, 43, 47, 44, 44]
    line [6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1, 1, 0, 0, 2, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2027-01-01 | [Principal Frontend Engineer](https://jobicy.com/jobs/174192-principal-frontend-engineer-2) | Frontend | ClickUp | USA |  |
| 2027-01-01 | [Senior Software Engineer, Internally Deployed Products](https://jobicy.com/jobs/174189-senior-software-engineer-internally-deployed-products-2) | General Software | ClickUp | USA |  |
| 2027-01-01 | [Lead Engineer (South Korea)](https://jobicy.com/jobs/174185-lead-engineer-south-korea-2) | General Software | BJAK | South Korea |  |
| 2027-01-01 | [Lead Engineer (Vietnam)](https://jobicy.com/jobs/174164-lead-engineer-vietnam-2) | General Software | BJAK | Vietnam |  |
| 2027-01-01 | [Lead Engineer (Thailand)](https://jobicy.com/jobs/174163-lead-engineer-thailand-2) | General Software | BJAK | Thailand |  |
| 2027-01-01 | [Lead Engineer (China)](https://jobicy.com/jobs/174162-lead-engineer-china-2) | General Software | BJAK | China |  |
| 2027-01-01 | [Lead Engineer (Singapore)](https://jobicy.com/jobs/174161-lead-engineer-singapore-2) | General Software | BJAK | Singapore |  |
| 2027-01-01 | [Lead Engineer (Hong Kong)](https://jobicy.com/jobs/174160-lead-engineer-hong-kong-2) | General Software | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - AI Payments App](https://jobicy.com/jobs/174159-lead-engineer-ai-payments-app-2) | Data & AI | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - Travel FX App](https://jobicy.com/jobs/174158-lead-engineer-travel-fx-app-2) | General Software | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - Wealth Management App](https://jobicy.com/jobs/174138-lead-engineer-wealth-management-app-2) | General Software | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - Stock Trading App](https://jobicy.com/jobs/174137-lead-engineer-stock-trading-app-2) | General Software | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - Wealth Management Apps](https://jobicy.com/jobs/174136-lead-engineer-wealth-management-apps-2) | General Software | BJAK | China |  |
| 2027-01-01 | [Engineering Manager](https://jobicy.com/jobs/174135-engineering-manager-2) | Engineering Leadership | BJAK | Hong Kong |  |
| 2027-01-01 | [Engineering Manager - AI Payments App](https://jobicy.com/jobs/174134-engineering-manager-ai-payments-app-2) | Engineering Leadership | BJAK | Hong Kong |  |
| 2027-01-01 | [Engineering Manager - Travel FX App](https://jobicy.com/jobs/174133-engineering-manager-travel-fx-app-2) | Engineering Leadership | BJAK | Hong Kong |  |
| 2027-01-01 | [Lead Engineer - AI-Native Email App](https://jobicy.com/jobs/174131-lead-engineer-ai-native-email-app-2) | Data & AI | BJAK | Hong Kong |  |
| 2027-01-01 | [Engineering Manager - Wealth Management App](https://jobicy.com/jobs/174130-engineering-manager-wealth-management-app-2) | Engineering Leadership | BJAK | Hong Kong |  |
| 2027-01-01 | [Engineering Manager - Stock Trading App](https://jobicy.com/jobs/174110-engineering-manager-stock-trading-app-2) | Engineering Leadership | BJAK | Hong Kong |  |
| 2027-01-01 | [Engineering Manager - AI-Native Email App](https://jobicy.com/jobs/174109-engineering-manager-ai-native-email-app-2) | Engineering Leadership | BJAK | Hong Kong |  |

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
