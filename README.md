# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-09 · **Jobs tracked:** 1170 · **Open to Kenya:** 137 ·
**New today:** 40 (1 open to Kenya)

**By role:** General Software: 362 · Data & AI: 153 · Backend: 110 · Engineering Leadership: 103 · Full-stack: 99 · QA & Testing: 87 · Solutions & Integrations: 74 · DevOps & Cloud: 66 · Mobile: 47 · Frontend: 41 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-09 | [Graphics Engineer - NBA 2K](https://jobicy.com/jobs/168232-graphics-engineer-nba-2k-2) | General Software | 2K | USA |  |
| 2026-12-09 | [Senior Backend Software Engineer](https://jobicy.com/jobs/168222-senior-backend-software-engineer-3) | Backend | Fin | USA |  |
| 2026-12-09 | [Senior Software Engineer](https://jobicy.com/jobs/168215-senior-software-engineer-36) | General Software | Doximity | LATAM,  Canada,  USA |  |
| 2026-12-09 | [Backend Developer (Lead/Senior) - Fullstack](https://jobicy.com/jobs/168198-backend-developer-lead-senior-fullstack) | Full-stack | Lingaro | Mexico |  |
| 2026-12-09 | [Freelance Senior Android Developer](https://jobicy.com/jobs/168179-freelance-senior-android-developer) | Mobile | Beyond Sports | Hungary |  |
| 2026-12-09 | [Lead ML/AI Platform Engineer (EU, EMEA Remote)](https://jobicy.com/jobs/168136-lead-ml-ai-platform-engineer-eu-emea-remote) | DevOps & Cloud | SavvyMoney | EMEA,  Europe | ✅ |
| 2026-12-09 | [Forward Deployed Engineer](https://jobicy.com/jobs/159734-forward-deployed-engineer-9) | Solutions & Integrations | Caylent | Mexico |  |
| 2026-12-09 | [Growth Operations Engineer](https://jobicy.com/jobs/159712-growth-operations-engineer) | General Software | Peerspace | USA |  |
| 2026-12-09 | [Implementation Engineer - Technology Industry](https://jobicy.com/jobs/159722-implementation-engineer-technology-industry) | General Software | Truelogic | Mexico |  |
| 2026-12-09 | [Director, Engineering (Platform)](https://jobicy.com/jobs/159720-director-engineering-platform-2) | Engineering Leadership | Juniper Square | Canada,  USA |  |
| 2026-12-09 | [Senior Engineer I](https://jobicy.com/jobs/159715-senior-engineer-i) | General Software | CoreWeave | USA |  |
| 2026-12-09 | [Maps Personalization Relevance Rater - German (Munich - Germany)](https://jobicy.com/jobs/159703-maps-personalization-relevance-rater-german-munich-germany) | General Software | Welo Global | Germany |  |
| 2026-12-09 | [Maps Personalization Relevance Rater - French (Paris - France)](https://jobicy.com/jobs/159702-maps-personalization-relevance-rater-french-paris-france) | General Software | Welo Global | France |  |
| 2026-12-09 | [Maps Personalization Relevance Rater - Italian (Milan - Italy)](https://jobicy.com/jobs/159701-maps-personalization-relevance-rater-italian-milan-italy) | General Software | Welo Global | Italy |  |
| 2026-12-09 | [Staff Software Engineer, Product/AI](https://jobicy.com/jobs/159706-staff-software-engineer-product-ai) | Data & AI | Customer.io | LATAM,  Canada,  USA |  |
| 2026-12-09 | [Full Stack Engineer](https://jobicy.com/jobs/159681-full-stack-engineer-8) | Full-stack | infisical | Brazil,  Canada,  Europe,  USA |  |
| 2026-12-09 | [Senior Full Stack Engineer](https://jobicy.com/jobs/159679-senior-full-stack-engineer-10) | Full-stack | infisical | Brazil,  Canada,  Europe,  USA |  |
| 2026-12-09 | [Senior Software Engineer](https://jobicy.com/jobs/159655-senior-software-engineer-22) | General Software | Goodleap | USA |  |
| 2026-12-09 | [Senior Software Engineer - Backend/Kotlin](https://jobicy.com/jobs/154857-senior-software-engineer-backend-kotlin) | Mobile | Fanatics | USA |  |
| 2026-12-09 | [Senior AI Engineer, Voice Platform](https://jobicy.com/jobs/152648-senior-ai-engineer-voice-platform) | DevOps & Cloud | ClickUp | USA |  |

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
