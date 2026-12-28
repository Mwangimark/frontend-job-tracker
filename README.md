# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-28 · **Jobs tracked:** 1655 · **Open to Kenya:** 152 ·
**New today:** 32 (1 open to Kenya)

**By role:** General Software: 542 · Data & AI: 214 · Engineering Leadership: 159 · Backend: 144 · Full-stack: 137 · QA & Testing: 114 · Solutions & Integrations: 103 · DevOps & Cloud: 100 · Mobile: 63 · Frontend: 47 · Embedded & Systems: 32

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28"]
    y-axis "New jobs" 0 --> 65
    bar [27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40, 32]
    line [2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-28 | [Senior Field Engineer (Pre-Sales/Forward Deployed)](https://jobicy.com/jobs/172450-senior-field-engineer-pre-sales-forward-deployed-2) | Solutions & Integrations | Cognite | USA |  |
| 2026-12-28 | [Senior Software Engineer II](https://jobicy.com/jobs/172434-senior-software-engineer-ii) | General Software | Boulevard | USA |  |
| 2026-12-28 | [Architect, Software Engineering](https://jobicy.com/jobs/172427-architect-software-engineering) | General Software | Twilio | USA |  |
| 2026-12-28 | [Associate AI Software Engineer](https://jobicy.com/jobs/172402-associate-ai-software-engineer) | Data & AI | Evio Pharmacy Solutions | USA |  |
| 2026-12-28 | [Senior Portal Developer](https://jobicy.com/jobs/172401-senior-portal-developer) | General Software | Sylogist | USA |  |
| 2026-12-28 | [Principal Software Engineer I](https://jobicy.com/jobs/172400-principal-software-engineer-i) | General Software | Model N | USA |  |
| 2026-12-28 | [Staff Machine Learning Engineer, Recommendation Systems - Quora](https://jobicy.com/jobs/172376-staff-machine-learning-engineer-recommendation-systems-quora-2) | Data & AI | Quora | Canada,  Ireland,  USA |  |
| 2026-12-28 | [Engineering Manager - Ubuntu Core](https://jobicy.com/jobs/172371-engineering-manager-ubuntu-core-2) | Engineering Leadership | Canonical | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-28 | [Engineering Leader - UK](https://jobicy.com/jobs/172360-engineering-leader-uk) | General Software | Ashby | UK |  |
| 2026-12-28 | [Senior Software Engineer, Product Engineering (Full Stack)](https://jobicy.com/jobs/172355-senior-software-engineer-product-engineering-full-stack) | Full-stack | ClassDojo | USA |  |
| 2026-12-28 | [Senior Software Engineer, Developer Experience & AI Platform team](https://jobicy.com/jobs/172347-senior-software-engineer-developer-experience-ai-platform-team-2) | DevOps & Cloud | ClassDojo | USA |  |
| 2026-12-28 | [Solution Architect - US](https://jobicy.com/jobs/172324-solution-architect-us) | General Software | Stardog | USA |  |
| 2026-12-28 | [Senior Software Engineer](https://jobicy.com/jobs/172315-senior-software-engineer-46) | General Software | DataGrail | USA |  |
| 2026-12-27 | [Member of Technical Staff - Product Engineering](https://jobicy.com/jobs/172302-member-of-technical-staff-product-engineering) | General Software | Prime Intellect | USA |  |
| 2026-12-27 | [Senior Engineer - Perception Modeling](https://jobicy.com/jobs/172293-senior-engineer-perception-modeling) | General Software | Motional | USA |  |
| 2026-12-27 | [Senior Backend Engineer](https://jobicy.com/jobs/172292-senior-backend-engineer-23) | Backend | TeamSnap | USA |  |
| 2026-12-27 | [Safety Case Engineering Technical Lead](https://jobicy.com/jobs/172287-safety-case-engineering-technical-lead) | General Software | Motional | USA |  |
| 2026-12-27 | [Spectrum Engineer](https://jobicy.com/jobs/172285-spectrum-engineer) | General Software | Astranis | USA |  |
| 2026-12-27 | [Compiler Engineer - Machine Learning Compiler](https://jobicy.com/jobs/172283-compiler-engineer-machine-learning-compiler-2) | Data & AI | Mythic | Canada,  USA |  |
| 2026-12-27 | [VP, Software Quality Engineering](https://jobicy.com/jobs/172244-vp-software-quality-engineering) | QA & Testing | Grant Street Group | USA |  |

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
