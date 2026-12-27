# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-27 · **Jobs tracked:** 1623 · **Open to Kenya:** 151 ·
**New today:** 40 (1 open to Kenya)

**By role:** General Software: 525 · Data & AI: 208 · Engineering Leadership: 158 · Backend: 143 · Full-stack: 135 · QA & Testing: 113 · Solutions & Integrations: 102 · DevOps & Cloud: 97 · Mobile: 63 · Frontend: 47 · Embedded & Systems: 32

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27"]
    y-axis "New jobs" 0 --> 83
    bar [83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40]
    line [27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-27 | [Acumatica Solutions Developer Lead](https://jobicy.com/jobs/172097-acumatica-solutions-developer-lead) | Solutions & Integrations | Pine Services Group | USA |  |
| 2026-12-27 | [Lead Software Systems Engineer - GPU Performance](https://jobicy.com/jobs/172078-lead-software-systems-engineer-gpu-performance) | General Software | Nebius | USA |  |
| 2026-12-27 | [Backend Engineer - senior hire](https://jobicy.com/jobs/172077-backend-engineer-senior-hire-2) | Backend | Kovo | USA |  |
| 2026-12-27 | [Safety Engineer (Backend Leaning)](https://jobicy.com/jobs/172060-safety-engineer-backend-leaning-2) | Backend | Elevenlabs | Hungary,  Ireland,  Poland,  Spain,  Switzerland,  UK,  USA |  |
| 2026-12-27 | [GTM Systems Architect - APAC](https://jobicy.com/jobs/172059-gtm-systems-architect-apac) | Solutions & Integrations | Elevenlabs | Australia |  |
| 2026-12-27 | [Full-Stack Engineer](https://jobicy.com/jobs/172057-full-stack-engineer-15) | Full-stack | Elevenlabs | Bulgaria,  Germany,  Ireland,  Netherlands,  Spain,  UK,  USA |  |
| 2026-12-27 | [Senior Data Engineer, Datacraft team](https://jobicy.com/jobs/172052-senior-data-engineer-datacraft-team-2) | Data & AI | Bloomreach | Slovakia |  |
| 2026-12-27 | [Staff Software Engineer, Performance- Weights & Biases](https://jobicy.com/jobs/172040-staff-software-engineer-performance-weights-biases-2) | General Software | CoreWeave | USA |  |
| 2026-12-27 | [Staff Business Systems Engineer – Tax Technology](https://jobicy.com/jobs/172037-staff-business-systems-engineer-tax-technology-2) | Solutions & Integrations | CoreWeave | USA |  |
| 2026-12-27 | [Software Engineer](https://jobicy.com/jobs/172036-software-engineer-22) | General Software | PolicyMe | Canada |  |
| 2026-12-27 | [Senior Forward Deployed Engineer — Full Stack & AI](https://jobicy.com/jobs/172027-senior-forward-deployed-engineer-full-stack-ai-2) | Full-stack | Oowlish Technology | Argentina,  Brazil |  |
| 2026-12-27 | [Full Stack Web Engineer (Python & React)](https://jobicy.com/jobs/172018-full-stack-web-engineer-python-react-3) | Full-stack | Oowlish Technology | Argentina,  Brazil,  Mexico |  |
| 2026-12-26 | [Senior Software Engineer](https://jobicy.com/jobs/171980-senior-software-engineer-45) | General Software | Episode Six | USA |  |
| 2026-12-26 | [Staff Applied AI Engineer](https://jobicy.com/jobs/171976-staff-applied-ai-engineer-3) | Data & AI | Playlab | USA |  |
| 2026-12-26 | [Engineering Lead](https://jobicy.com/jobs/171972-engineering-lead) | General Software | BJAK | China |  |
| 2026-12-26 | [System Engineer (Token Factory)](https://jobicy.com/jobs/171965-system-engineer-token-factory-2) | Engineering Leadership | Nebius | Europe,  USA |  |
| 2026-12-26 | [Software Engineer in Network Infrastructure](https://jobicy.com/jobs/171964-software-engineer-in-network-infrastructure-3) | DevOps & Cloud | Nebius | Europe |  |
| 2026-12-26 | [Senior System Engineer (Storage Virtualization Team)](https://jobicy.com/jobs/171907-senior-system-engineer-storage-virtualization-team) | General Software | Nebius | Europe |  |
| 2026-12-26 | [Senior Software Engineer (Repository team)](https://jobicy.com/jobs/171905-senior-software-engineer-repository-team) | General Software | Nebius | Europe |  |
| 2026-12-26 | [Senior Software Engineer (Internal Developer Platform team)](https://jobicy.com/jobs/171904-senior-software-engineer-internal-developer-platform-team) | DevOps & Cloud | Nebius | Europe |  |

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
