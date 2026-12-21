# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-21 · **Jobs tracked:** 1388 · **Open to Kenya:** 143 ·
**New today:** 12 (2 open to Kenya)

**By role:** General Software: 447 · Data & AI: 172 · Engineering Leadership: 129 · Backend: 128 · Full-stack: 123 · QA & Testing: 97 · Solutions & Integrations: 90 · DevOps & Cloud: 77 · Mobile: 52 · Frontend: 44 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21"]
    y-axis "New jobs" 0 --> 83
    bar [62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12]
    line [2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-20 | [Senior Engineering Manager](https://jobicy.com/jobs/170195-senior-engineering-manager-4) | Engineering Leadership | FirstPrinciples | Anywhere | ✅ |
| 2026-12-20 | [Member of Technical Staff, Engineering](https://jobicy.com/jobs/170191-member-of-technical-staff-engineering) | General Software | FirstPrinciples | Canada |  |
| 2026-12-20 | [AI Engineer](https://jobicy.com/jobs/170186-ai-engineer-8) | Data & AI | Ent | Canada,  USA |  |
| 2026-12-20 | [Senior Software Engineer, Full-Stack](https://jobicy.com/jobs/170174-senior-software-engineer-full-stack-4) | Full-stack | Flipturn | USA |  |
| 2026-12-20 | [Full-Stack Engineer - Creative Agents](https://jobicy.com/jobs/170160-full-stack-engineer-creative-agents-2) | Full-stack | Elevenlabs | Europe |  |
| 2026-12-20 | [Lead Full Stack Engineer](https://jobicy.com/jobs/170154-lead-full-stack-engineer) | Full-stack | Aker Systems | UK |  |
| 2026-12-20 | [Software Engineer Supernetwork](https://jobicy.com/jobs/170153-software-engineer-supernetwork) | General Software | Twilio | Ireland |  |
| 2026-12-20 | [Full-Stack Engineer (Backend Leaning) - Payments Engineering](https://jobicy.com/jobs/170151-full-stack-engineer-backend-leaning-payments-engineering-2) | Full-stack | Elevenlabs | Europe,  USA |  |
| 2026-12-20 | [Senior Software Engineer, DOM LWS](https://jobicy.com/jobs/170149-senior-software-engineer-dom-lws) | General Software | Mozilla | Netherlands |  |
| 2026-12-20 | [Software Engineer (L2) Supernetwork](https://jobicy.com/jobs/170137-software-engineer-l2-supernetwork-2) | General Software | Twilio | Estonia |  |
| 2026-12-20 | [Principal Software Architect](https://jobicy.com/jobs/170135-principal-software-architect-3) | General Software | Testlio | EMEA,  USA | ✅ |
| 2026-12-20 | [Full-Stack Engineer (Backend Leaning) - Platform Engineering](https://jobicy.com/jobs/170131-full-stack-engineer-backend-leaning-platform-engineering-2) | Full-stack | Elevenlabs | Europe,  USA |  |
| 2026-12-20 | [Growth Engineer](https://jobicy.com/jobs/170106-growth-engineer-2) | General Software | Pika | USA |  |
| 2026-12-20 | [Senior/Staff Software Engineer, Product](https://jobicy.com/jobs/170100-senior-staff-software-engineer-product) | General Software | Pika | USA |  |
| 2026-12-20 | [Head of Engineer, Product](https://jobicy.com/jobs/170094-head-of-engineer-product) | Engineering Leadership | Pika | USA |  |
| 2026-12-20 | [Principal Software Engineer, Product](https://jobicy.com/jobs/170085-principal-software-engineer-product) | General Software | Pika | USA |  |
| 2026-12-20 | [Senior Backend Application Engineer](https://jobicy.com/jobs/170082-senior-backend-application-engineer) | Backend | Manifest Cyber | USA |  |
| 2026-12-19 | [Senior Software Engineer (Mobile)](https://jobicy.com/jobs/170043-senior-software-engineer-mobile) | Mobile | CentralReach | USA |  |
| 2026-12-19 | [Senior Software Engineer (Education)](https://jobicy.com/jobs/170036-senior-software-engineer-education) | General Software | CentralReach | USA |  |
| 2026-12-19 | [Technical Manager - Platform Services Mobile Foundations](https://jobicy.com/jobs/170033-technical-manager-platform-services-mobile-foundations-2) | Mobile | Wellhub | Brazil |  |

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
