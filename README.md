# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-16 · **Jobs tracked:** 1279 · **Open to Kenya:** 140 ·
**New today:** 10 (0 open to Kenya)

**By role:** General Software: 398 · Data & AI: 167 · Backend: 121 · Engineering Leadership: 119 · Full-stack: 108 · QA & Testing: 89 · Solutions & Integrations: 84 · DevOps & Cloud: 73 · Mobile: 48 · Frontend: 43 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16"]
    y-axis "New jobs" 0 --> 83
    bar [47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 10]
    line [1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-15 | [Senior Engineering Manager – Payments (100% Remote within Spain)](https://jobicy.com/jobs/169232-senior-engineering-manager-payments-100-remote-within-spain) | Engineering Leadership | Docplanner | Spain |  |
| 2026-12-15 | [Fuse - AI Engineer, People Operations](https://jobicy.com/jobs/169229-fuse-ai-engineer-people-operations) | Data & AI | Silver.dev | LATAM |  |
| 2026-12-15 | [Senior Engineering Manager – Payments (100% Remote within Poland)](https://jobicy.com/jobs/169226-senior-engineering-manager-payments-100-remote-within-poland) | Engineering Leadership | Docplanner | Poland |  |
| 2026-12-15 | [Fuse - Forward Deployed Engineer, Business Optimization](https://jobicy.com/jobs/169223-fuse-forward-deployed-engineer-business-optimization) | Solutions & Integrations | Silver.dev | LATAM |  |
| 2026-12-15 | [The Mobile First Company - Senior/Staff Mobile Engineer](https://jobicy.com/jobs/169213-the-mobile-first-company-senior-staff-mobile-engineer) | Mobile | Silver.dev | Argentina |  |
| 2026-12-15 | [Senior Engineering Manager, Data Platform](https://jobicy.com/jobs/169193-senior-engineering-manager-data-platform) | Engineering Leadership | brightwheel | USA |  |
| 2026-12-15 | [Senior Serverless Architect (AWS)](https://jobicy.com/jobs/169183-senior-serverless-architect-aws) | General Software | Dev Technology Group, Inc. | USA |  |
| 2026-12-15 | [Senior AWS Solutions Architect – Technical Lead](https://jobicy.com/jobs/169173-senior-aws-solutions-architect-technical-lead) | Solutions & Integrations | Dev Technology Group, Inc. | USA |  |
| 2026-12-15 | [Senior Frontend Developer (React) - ShareGate](https://jobicy.com/jobs/169164-senior-frontend-developer-react-sharegate) | Frontend | Workleap | Canada |  |
| 2026-12-15 | [Senior Director of Forward Deployed Engineering](https://jobicy.com/jobs/169115-senior-director-of-forward-deployed-engineering) | Engineering Leadership | BriteCore | USA |  |
| 2026-12-14 | [Niva - Software Engineer](https://jobicy.com/jobs/169050-niva-software-engineer) | General Software | Silver.dev | Argentina,  Brazil |  |
| 2026-12-14 | [Frontend Software Engineer](https://jobicy.com/jobs/169047-frontend-software-engineer-3) | Frontend | Newsweek | Argentina |  |
| 2026-12-14 | [Stardex - Full Stack Engineer](https://jobicy.com/jobs/169043-stardex-full-stack-engineer) | Full-stack | Silver.dev | Argentina |  |
| 2026-12-14 | [Backend (Java) Engineer - 1 Year Contract (Fully Remote)](https://jobicy.com/jobs/168984-backend-java-engineer-1-year-contract-fully-remote) | Backend | Binance | Brazil |  |
| 2026-12-14 | [Principal Cloud Software Architect](https://jobicy.com/jobs/168979-principal-cloud-software-architect-2) | DevOps & Cloud | Caylent | Mexico |  |
| 2026-12-14 | [Staff Software Engineer](https://jobicy.com/jobs/168958-staff-software-engineer-22) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Staff Product Engineer](https://jobicy.com/jobs/168954-staff-product-engineer-3) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Solutions Architect](https://jobicy.com/jobs/168950-sr-solutions-architect-3) | Solutions & Integrations | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Software Engineer (payments)](https://jobicy.com/jobs/168945-sr-software-engineer-payments) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Software Engineer - DevEx](https://jobicy.com/jobs/168941-sr-software-engineer-devex) | General Software | VGS | Canada,  USA |  |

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
