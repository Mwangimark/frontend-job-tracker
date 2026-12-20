# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-20 · **Jobs tracked:** 1376 · **Open to Kenya:** 141 ·
**New today:** 18 (1 open to Kenya)

**By role:** General Software: 442 · Data & AI: 171 · Backend: 128 · Engineering Leadership: 128 · Full-stack: 118 · QA & Testing: 97 · Solutions & Integrations: 90 · DevOps & Cloud: 77 · Mobile: 52 · Frontend: 44 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20"]
    y-axis "New jobs" 0 --> 83
    bar [35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18]
    line [2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-20 | [Growth Engineer](https://jobicy.com/jobs/170106-growth-engineer-2) | General Software | Pika | USA |  |
| 2026-12-20 | [Senior/Staff Software Engineer, Product](https://jobicy.com/jobs/170100-senior-staff-software-engineer-product) | General Software | Pika | USA |  |
| 2026-12-20 | [Head of Engineer, Product](https://jobicy.com/jobs/170094-head-of-engineer-product) | Engineering Leadership | Pika | USA |  |
| 2026-12-20 | [Principal Software Engineer, Product](https://jobicy.com/jobs/170085-principal-software-engineer-product) | General Software | Pika | USA |  |
| 2026-12-20 | [Senior Backend Application Engineer](https://jobicy.com/jobs/170082-senior-backend-application-engineer) | Backend | Manifest Cyber | USA |  |
| 2026-12-19 | [Senior Software Engineer (Mobile)](https://jobicy.com/jobs/170043-senior-software-engineer-mobile) | Mobile | CentralReach | USA |  |
| 2026-12-19 | [Senior Software Engineer (Education)](https://jobicy.com/jobs/170036-senior-software-engineer-education) | General Software | CentralReach | USA |  |
| 2026-12-19 | [Technical Manager - Platform Services Mobile Foundations](https://jobicy.com/jobs/170033-technical-manager-platform-services-mobile-foundations-2) | Mobile | Wellhub | Brazil |  |
| 2026-12-19 | [Senior Backend Software Engineer / GPS](https://jobicy.com/jobs/170027-senior-backend-software-engineer-gps) | Backend | Wellhub | Brazil |  |
| 2026-12-19 | [Process Quality Engineer, SMT and Electronics Assembly](https://jobicy.com/jobs/170017-process-quality-engineer-smt-and-electronics-assembly) | QA & Testing | Halter | Thailand |  |
| 2026-12-19 | [Frontend Software Engineer](https://jobicy.com/jobs/170012-frontend-software-engineer-4) | Frontend | Newsweek | UK |  |
| 2026-12-19 | [Senior Developer, Machine Identity](https://jobicy.com/jobs/170009-senior-developer-machine-identity) | General Software | 1Password | Canada,  UK,  USA |  |
| 2026-12-19 | [Senior Firmware Engineer II (AI Native)](https://jobicy.com/jobs/169996-senior-firmware-engineer-ii-ai-native) | Data & AI | Life360 | Canada,  USA |  |
| 2026-12-19 | [Sr. Full Stack Developer](https://jobicy.com/jobs/169990-sr-full-stack-developer) | Full-stack | hatch I.T. | USA |  |
| 2026-12-19 | [Senior Software Engineer](https://jobicy.com/jobs/169985-senior-software-engineer-40) | General Software | hatch I.T. | USA |  |
| 2026-12-19 | [Enterprise Solutions Engineer - Retail Tech](https://jobicy.com/jobs/169982-enterprise-solutions-engineer-retail-tech) | Solutions & Integrations | Simbe Robotics | USA |  |
| 2026-12-19 | [Engineering Manager - Secure Access](https://jobicy.com/jobs/169969-engineering-manager-secure-access) | Engineering Leadership | hatch I.T. | USA |  |
| 2026-12-19 | [Senior iOS Software Engineer - Brazil](https://jobicy.com/jobs/169953-senior-ios-software-engineer-brazil-2) | Mobile | Housecall Pro | Brazil |  |
| 2026-12-18 | [Senior Software Engineer - XTM One](https://jobicy.com/jobs/169921-senior-software-engineer-xtm-one) | General Software | Filigran | France |  |
| 2026-12-18 | [Forward Deployed Engineer](https://jobicy.com/jobs/169920-forward-deployed-engineer-21) | Solutions & Integrations | Twilio | Japan |  |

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
