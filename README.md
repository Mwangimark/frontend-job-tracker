# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-06 · **Jobs tracked:** 1042 · **Open to Kenya:** 117 ·
**New today:** 52 (7 open to Kenya)

**By role:** General Software: 314 · Data & AI: 138 · Engineering Leadership: 96 · Backend: 93 · Full-stack: 87 · QA & Testing: 79 · Solutions & Integrations: 72 · DevOps & Cloud: 56 · Mobile: 42 · Frontend: 37 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-06 | [System Engineer (Compute Node)](https://jobicy.com/jobs/167767-system-engineer-compute-node-2) | Backend | Nebius | Europe |  |
| 2026-12-06 | [Forward Deployed Engineer](https://jobicy.com/jobs/167765-forward-deployed-engineer-18) | Solutions & Integrations | FieldAI | Japan,  South Korea |  |
| 2026-12-06 | [Senior Mobile Software Engineer - Android & iOS](https://jobicy.com/jobs/167756-senior-mobile-software-engineer-android-ios) | Mobile | Cresta | Canada,  USA |  |
| 2026-12-06 | [Senior Full Stack Engineer - Conversation Intelligence](https://jobicy.com/jobs/167740-senior-full-stack-engineer-conversation-intelligence) | Full-stack | Cresta | Canada,  USA |  |
| 2026-12-06 | [Marketing Engineer (AI Agents)](https://jobicy.com/jobs/167736-marketing-engineer-ai-agents) | Data & AI | Cresta | USA |  |
| 2026-12-06 | [Senior Quality Assurance Engineer](https://jobicy.com/jobs/167730-senior-quality-assurance-engineer) | QA & Testing | Trading 212 | Poland,  Romania,  Spain |  |
| 2026-12-06 | [AI/ML Engineer](https://jobicy.com/jobs/167718-ai-ml-engineer) | Data & AI | Melotech | Germany,  UK,  USA |  |
| 2026-12-06 | [AI Product Engineer](https://jobicy.com/jobs/167714-ai-product-engineer-2) | Data & AI | Finary | Europe |  |
| 2026-12-06 | [Forward Deployed Engineer](https://jobicy.com/jobs/167713-forward-deployed-engineer-17) | Solutions & Integrations | Databricks | Brazil |  |
| 2026-12-06 | [Associate Forward Deployed Engineer (FDE)](https://jobicy.com/jobs/167702-associate-forward-deployed-engineer-fde) | Solutions & Integrations | Databricks | Brazil |  |
| 2026-12-06 | [Full-Stack Developer, Music & Audio](https://jobicy.com/jobs/167690-full-stack-developer-music-audio) | Full-stack | Melotech | Germany,  UK,  USA |  |
| 2026-12-06 | [Research Engineer: Clinical Simulation & Agent Evals](https://jobicy.com/jobs/167679-research-engineer-clinical-simulation-agent-evals) | General Software | League | Canada,  USA |  |
| 2026-12-06 | [English to Bosnian Review Lead for UI, Marketing & Product Content](https://jobicy.com/jobs/167676-english-to-bosnian-review-lead-for-ui-marketing-product-content) | General Software | Welo Global | Argentina,  Australia,  Austria,  Belgium,  Brazil,  Bulgaria,  Canada,  China,  Costa Rica,  Croatia,  Czechia,  Denmark,  Finland,  France,  Germany,  Greece,  Hong Kong,  Hungary,  Ireland,  Israel,  Italy,  Japan,  Lithuania,  Malaysia,  Mexico,  Netherlands,  New Zealand,  Norway,  Philippines,  Poland,  Portugal,  Romania,  Singapore,  South Korea,  Spain,  Sweden,  Switzerland,  Thailand,  Türkiye,  UAE,  UK,  USA,  Vietnam |  |
| 2026-12-06 | [Senior Rust Engineer](https://jobicy.com/jobs/167675-senior-rust-engineer) | General Software | Polygon Labs | APAC,  EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-06 | [AI Platform Engineer](https://jobicy.com/jobs/167674-ai-platform-engineer-2) | DevOps & Cloud | Polygon Labs | EMEA,  USA | ✅ |
| 2026-12-06 | [Senior QA Engineer - LATAM](https://jobicy.com/jobs/167671-senior-qa-engineer-latam) | QA & Testing | Lifted | LATAM |  |
| 2026-12-06 | [Senior Software Engineer - Javascript- AD TECH EXPERIENCE REQUIRED (Remote- US only)](https://jobicy.com/jobs/167647-senior-software-engineer-javascript-ad-tech-experience-required-remote-us-only) | Frontend | Freestar | USA |  |
| 2026-12-06 | [Freelance Senior iOS Developer](https://jobicy.com/jobs/167637-freelance-senior-ios-developer) | Mobile | Beyond Sports | Hungary |  |
| 2026-12-06 | [Staff Software Engineer](https://jobicy.com/jobs/167627-staff-software-engineer-21) | General Software | Fluxon | Argentina |  |
| 2026-12-06 | [Tech Lead](https://jobicy.com/jobs/167626-tech-lead-4) | General Software | Amplemarket | EMEA,  LATAM,  Canada,  USA | ✅ |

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
