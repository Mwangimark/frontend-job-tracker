# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-25 · **Jobs tracked:** 1531 · **Open to Kenya:** 149 ·
**New today:** 43 (6 open to Kenya)

**By role:** General Software: 496 · Data & AI: 201 · Engineering Leadership: 149 · Backend: 135 · Full-stack: 127 · QA & Testing: 104 · Solutions & Integrations: 97 · DevOps & Cloud: 88 · Mobile: 58 · Frontend: 46 · Embedded & Systems: 30

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25"]
    y-axis "New jobs" 0 --> 83
    bar [47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43]
    line [10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-25 | [Engineering Manager - Distributed Systems, Python / Go](https://jobicy.com/jobs/171455-engineering-manager-distributed-systems-python-go-2) | Engineering Leadership | Canonical | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-25 | [Engineering Manager, Commercial Systems](https://jobicy.com/jobs/171454-engineering-manager-commercial-systems-2) | Engineering Leadership | Canonical | EMEA | ✅ |
| 2026-12-25 | [Engineering Manager- Ceph & Distributed Storage](https://jobicy.com/jobs/171452-engineering-manager-ceph-distributed-storage-3) | Engineering Leadership | Canonical | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-25 | [Senior Software Engineer – Data Focused](https://jobicy.com/jobs/171442-senior-software-engineer-data-focused) | Data & AI | Attain Talent | USA |  |
| 2026-12-25 | [Mobile Application Developer](https://jobicy.com/jobs/171419-mobile-application-developer-2) | Mobile | BJAK | Austria |  |
| 2026-12-25 | [Research Engineer - Data Infrastructure](https://jobicy.com/jobs/171406-research-engineer-data-infrastructure-2) | DevOps & Cloud | Elevenlabs | Bulgaria,  Poland,  UK,  USA |  |
| 2026-12-25 | [Senior Staff Software Engineer](https://jobicy.com/jobs/171401-senior-staff-software-engineer-2) | General Software | Cision | Bulgaria,  Hungary |  |
| 2026-12-25 | [Research Engineer - Web Crawlers](https://jobicy.com/jobs/171398-research-engineer-web-crawlers-2) | General Software | Elevenlabs | Bulgaria,  Poland,  UK,  USA |  |
| 2026-12-25 | [*Scout Junior Quality Coordinator - Spanish (Mexico)](https://jobicy.com/jobs/171376-scout-junior-quality-coordinator-spanish-mexico-2) | QA & Testing | Welo Global | Mexico |  |
| 2026-12-25 | [*Scout Junior Quality Coordinator - Portuguese (Brazil)](https://jobicy.com/jobs/171373-scout-junior-quality-coordinator-portuguese-brazil-2) | QA & Testing | Welo Global | Brazil |  |
| 2026-12-25 | [Senior Manager, Solution Engineering - DocV](https://jobicy.com/jobs/171345-senior-manager-solution-engineering-docv-2) | General Software | Socure | USA |  |
| 2026-12-25 | [Senior Growth Engineer, Acquisitions](https://jobicy.com/jobs/171326-senior-growth-engineer-acquisitions) | General Software | Sanity | Canada,  Ireland,  Norway,  UK,  USA |  |
| 2026-12-24 | [Manager, Engineering (Football)](https://jobicy.com/jobs/171319-manager-engineering-football) | General Software | Teamworks | USA |  |
| 2026-12-24 | [Senior AI Software Engineer, Product](https://jobicy.com/jobs/171318-senior-ai-software-engineer-product) | Data & AI | brightwheel | USA |  |
| 2026-12-24 | [Team Leader, Engineering - Financial Connections](https://jobicy.com/jobs/171317-team-leader-engineering-financial-connections) | General Software | Rocket Money | USA |  |
| 2026-12-24 | [Computer and Information Systems Manager](https://jobicy.com/jobs/171316-computer-and-information-systems-manager) | General Software | Tubi | USA |  |
| 2026-12-24 | [Engineering Director - Commercial Systems](https://jobicy.com/jobs/171305-engineering-director-commercial-systems-2) | Engineering Leadership | Canonical | EMEA | ✅ |
| 2026-12-24 | [Staff Android Engineer](https://jobicy.com/jobs/171303-staff-android-engineer-2) | Mobile | AlphaSense | Europe |  |
| 2026-12-24 | [Engineering Director - Business Data](https://jobicy.com/jobs/171301-engineering-director-business-data-2) | Engineering Leadership | Canonical | EMEA | ✅ |
| 2026-12-24 | [Senior Staff Engineer, iOS](https://jobicy.com/jobs/171299-senior-staff-engineer-ios-2) | Mobile | AlphaSense | UK |  |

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
