# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-24 · **Jobs tracked:** 1488 · **Open to Kenya:** 143 ·
**New today:** 33 (0 open to Kenya)

**By role:** General Software: 480 · Data & AI: 197 · Engineering Leadership: 141 · Backend: 131 · Full-stack: 126 · QA & Testing: 102 · Solutions & Integrations: 96 · DevOps & Cloud: 85 · Mobile: 54 · Frontend: 46 · Embedded & Systems: 30

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24"]
    y-axis "New jobs" 0 --> 83
    bar [47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33]
    line [2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-24 | [Director of Engineering (Law Firm Software)](https://jobicy.com/jobs/171107-director-of-engineering-law-firm-software) | Engineering Leadership | Litify | USA |  |
| 2026-12-24 | [Senior Software Engineer - Javascript- AD TECH EXPERIENCE REQUIRED (Remote- US only)](https://jobicy.com/jobs/171105-senior-software-engineer-javascript-ad-tech-experience-required-remote-us-only-2) | Frontend | Freestar | USA |  |
| 2026-12-24 | [Associate Technical Architect (AI Agents)](https://jobicy.com/jobs/171104-associate-technical-architect-ai-agents) | Data & AI | Litify | USA |  |
| 2026-12-24 | [Staff Software Engineer](https://jobicy.com/jobs/171093-staff-software-engineer-24) | General Software | Focus Consulting LLC | USA |  |
| 2026-12-24 | [Senior Software Engineer](https://jobicy.com/jobs/171087-senior-software-engineer-42) | General Software | Focus Consulting LLC | USA |  |
| 2026-12-24 | [Principal Software Engineer / MLI](https://jobicy.com/jobs/171086-principal-software-engineer-mli) | General Software | ExtraHop | USA |  |
| 2026-12-24 | [Full-Stack Software Engineer, Signals](https://jobicy.com/jobs/171054-full-stack-software-engineer-signals) | Full-stack | Reddit | USA |  |
| 2026-12-24 | [Front End Software Engineer, Consumer Engineering](https://jobicy.com/jobs/171053-front-end-software-engineer-consumer-engineering-2) | Frontend | Reddit | USA |  |
| 2026-12-24 | [Engineering Manager, Reddit Perspectives](https://jobicy.com/jobs/171052-engineering-manager-reddit-perspectives) | Engineering Leadership | Reddit | USA |  |
| 2026-12-24 | [Engineering Manager, Brand Safety & Verification](https://jobicy.com/jobs/171051-engineering-manager-brand-safety-verification) | Engineering Leadership | Reddit | USA |  |
| 2026-12-24 | [Engineering Manager, Ad Formats Foundation](https://jobicy.com/jobs/171050-engineering-manager-ad-formats-foundation) | Engineering Leadership | Reddit | USA |  |
| 2026-12-24 | [Backend Engineer III, User Safety](https://jobicy.com/jobs/171049-backend-engineer-iii-user-safety) | Backend | Reddit | USA |  |
| 2026-12-24 | [Field Journeyman Site Acceptance Technician](https://jobicy.com/jobs/171019-field-journeyman-site-acceptance-technician) | General Software | Crusoe | USA |  |
| 2026-12-24 | [Senior AI Platform Developer](https://jobicy.com/jobs/171017-senior-ai-platform-developer) | DevOps & Cloud | MaintainX | Canada |  |
| 2026-12-24 | [Software Development Manager - ShareGate](https://jobicy.com/jobs/170999-software-development-manager-sharegate) | General Software | Workleap | Canada |  |
| 2026-12-24 | [Software Engineer, Digital Operations](https://jobicy.com/jobs/170997-software-engineer-digital-operations) | General Software | BETA Technologies | Canada,  USA |  |
| 2026-12-24 | [Full Stack Developer - Java & React (f/m/d)](https://jobicy.com/jobs/170993-full-stack-developer-java-react-f-m-d-5) | Full-stack | ecosio | Austria,  Croatia,  Germany,  Hungary,  Italy,  Portugal,  Spain,  UK |  |
| 2026-12-24 | [Data Platform Engineer, Digital Operations](https://jobicy.com/jobs/170991-data-platform-engineer-digital-operations) | DevOps & Cloud | BETA Technologies | USA |  |
| 2026-12-23 | [QA Engineer](https://jobicy.com/jobs/170967-qa-engineer-8) | QA & Testing | Zencastr | USA |  |
| 2026-12-23 | [Data Engineering Intern](https://jobicy.com/jobs/170963-data-engineering-intern-2) | Data & AI | ANGI | USA |  |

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
