# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-07 · **Jobs tracked:** 1098 · **Open to Kenya:** 124 ·
**New today:** 56 (7 open to Kenya)

**By role:** General Software: 329 · Data & AI: 143 · Backend: 104 · Engineering Leadership: 102 · Full-stack: 95 · QA & Testing: 83 · Solutions & Integrations: 72 · DevOps & Cloud: 58 · Mobile: 45 · Frontend: 39 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-07 | [Engineering Manager - Frontend (UK)](https://jobicy.com/jobs/167942-engineering-manager-frontend-uk) | Engineering Leadership | Pigment | UK |  |
| 2026-12-07 | [Senior Engineering Manager, DC Buying](https://jobicy.com/jobs/167935-senior-engineering-manager-dc-buying) | Engineering Leadership | Afresh | USA |  |
| 2026-12-07 | [Machine Learning Engineer 2](https://jobicy.com/jobs/167933-machine-learning-engineer-2-2) | Data & AI | Twilio | USA |  |
| 2026-12-07 | [Software Engineer (AWS / Python)](https://jobicy.com/jobs/167931-software-engineer-aws-python) | Backend | Evio Pharmacy Solutions | USA |  |
| 2026-12-07 | [Senior Backend Engineer - Performance - UK](https://jobicy.com/jobs/167891-senior-backend-engineer-performance-uk) | Backend | Teleport | UK |  |
| 2026-12-07 | [Backend Software Engineer](https://jobicy.com/jobs/167885-backend-software-engineer-4) | Backend | Newsweek | UK |  |
| 2026-12-07 | [Senior Software Engineer, Remote Vehicle Assistance](https://jobicy.com/jobs/167883-senior-software-engineer-remote-vehicle-assistance) | General Software | Motional | Singapore |  |
| 2026-12-07 | [Senior Backend Engineer - Performance - Ireland](https://jobicy.com/jobs/167879-senior-backend-engineer-performance-ireland) | Backend | Teleport | Ireland |  |
| 2026-12-07 | [AI Engineer, Customer Success](https://jobicy.com/jobs/167872-ai-engineer-customer-success-2) | Data & AI | Samsara | USA |  |
| 2026-12-07 | [Principal AI Solutions Architect](https://jobicy.com/jobs/167871-principal-ai-solutions-architect) | Data & AI | Neo4j | USA |  |
| 2026-12-07 | [Consulting Engineer](https://jobicy.com/jobs/167860-consulting-engineer) | General Software | Neo4j | USA |  |
| 2026-12-07 | [AI Engineer](https://jobicy.com/jobs/167856-ai-engineer-7) | Data & AI | Newsweek | Argentina |  |
| 2026-12-07 | [Senior Engineering Manager - Agentic Products](https://jobicy.com/jobs/167845-senior-engineering-manager-agentic-products) | Engineering Leadership | Spotify | Canada,  USA |  |
| 2026-12-07 | [Member of Technical Staff - Training Platform](https://jobicy.com/jobs/167827-member-of-technical-staff-training-platform) | DevOps & Cloud | Prime Intellect | USA |  |
| 2026-12-07 | [Software Engineer / Software Developer](https://jobicy.com/jobs/167820-software-engineer-software-developer) | General Software | Foundry for Good | Philippines |  |
| 2026-12-07 | [Lead Software Engineer](https://jobicy.com/jobs/167812-lead-software-engineer-3) | General Software | saas.group | Europe |  |
| 2026-12-07 | [Engineering Manager - Authentication & Authorisation *remote* (m/f/d)](https://jobicy.com/jobs/167811-engineering-manager-authentication-authorisation-remote-m-f-d) | Engineering Leadership | Pliant | Europe |  |
| 2026-12-07 | [Full-Stack Engineer](https://jobicy.com/jobs/167800-full-stack-engineer-13) | Full-stack | saas.group | Europe |  |
| 2026-12-07 | [AI Builder](https://jobicy.com/jobs/167797-ai-builder) | Data & AI | Wellhub | Brazil |  |
| 2026-12-07 | [Senior Full Stack Engineer](https://jobicy.com/jobs/167795-senior-full-stack-engineer-13) | Full-stack | Teleport | UK,  USA |  |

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
