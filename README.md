# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-29 · **Jobs tracked:** 1698 · **Open to Kenya:** 152 ·
**New today:** 43 (0 open to Kenya)

**By role:** General Software: 555 · Data & AI: 220 · Engineering Leadership: 160 · Backend: 152 · Full-stack: 140 · QA & Testing: 117 · Solutions & Integrations: 107 · DevOps & Cloud: 101 · Mobile: 64 · Frontend: 49 · Embedded & Systems: 33

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29"]
    y-axis "New jobs" 0 --> 65
    bar [30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40, 32, 43]
    line [1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1, 1, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-29 | [Senior Back-End Engineer (.NET/Azure) - Creative, Media & Social (Mexico)](https://jobicy.com/jobs/173068-senior-back-end-engineer-net-azure-creative-media-social-mexico-2) | Backend | Truelogic | Mexico |  |
| 2026-12-29 | [Senior Back-End Engineer (.NET/Azure) - Creative, Media & Social (Brazil)](https://jobicy.com/jobs/173066-senior-back-end-engineer-net-azure-creative-media-social-brazil-2) | Backend | Truelogic | Brazil |  |
| 2026-12-29 | [Senior Software Engineer, Autonomy Actions Sustaining](https://jobicy.com/jobs/173058-senior-software-engineer-autonomy-actions-sustaining) | General Software | Motional | USA |  |
| 2026-12-29 | [Senior Motion Planning Engineer - Safety-Layer](https://jobicy.com/jobs/173051-senior-motion-planning-engineer-safety-layer) | General Software | Motional | USA |  |
| 2026-12-29 | [Software Engineer II, Backend](https://jobicy.com/jobs/173050-software-engineer-ii-backend) | Backend | Affirm | UK |  |
| 2026-12-29 | [Senior Software Engineer - Search Infrastructure](https://jobicy.com/jobs/173040-senior-software-engineer-search-infrastructure-2) | DevOps & Cloud | Algolia | France |  |
| 2026-12-29 | [Senior Motion Planning Engineer](https://jobicy.com/jobs/173028-senior-motion-planning-engineer) | General Software | Motional | USA |  |
| 2026-12-29 | [Senior Engineer](https://jobicy.com/jobs/173025-senior-engineer-3) | General Software | Motional | USA |  |
| 2026-12-29 | [AI Engineer (Remote - Contractor)](https://jobicy.com/jobs/172997-ai-engineer-remote-contractor-2) | Engineering Leadership | Masabi | Romania |  |
| 2026-12-29 | [AI Engineer (FTC)](https://jobicy.com/jobs/172992-ai-engineer-ftc-2) | Data & AI | Masabi | UK |  |
| 2026-12-29 | [QA/Test Engineer](https://jobicy.com/jobs/172963-qa-test-engineer) | QA & Testing | Oddball | USA |  |
| 2026-12-29 | [Full Stack Engineer](https://jobicy.com/jobs/172961-full-stack-engineer-3) | Full-stack | Oddball | USA |  |
| 2026-12-29 | [Front End Accessibility Engineer](https://jobicy.com/jobs/172958-front-end-accessibility-engineer) | Frontend | Oddball | USA |  |
| 2026-12-29 | [Digital Solutions Architect](https://jobicy.com/jobs/172955-digital-solutions-architect) | Solutions & Integrations | Oddball | USA |  |
| 2026-12-29 | [Senior Software Engineer, Fullstack (Repayments UX)](https://jobicy.com/jobs/172943-senior-software-engineer-fullstack-repayments-ux) | Full-stack | Affirm | Poland |  |
| 2026-12-29 | [Senior Software Engineer, Fullstack (International Accelerator)](https://jobicy.com/jobs/172942-senior-software-engineer-fullstack-international-accelerator) | Full-stack | Affirm | Poland |  |
| 2026-12-29 | [Senior Software Engineer, Backend (International Payments)](https://jobicy.com/jobs/172940-senior-software-engineer-backend-international-payments) | Backend | Affirm | UK |  |
| 2026-12-29 | [Senior Software Engineer, Backend (Identity International)](https://jobicy.com/jobs/172938-senior-software-engineer-backend-identity-international) | Backend | Affirm | UK |  |
| 2026-12-29 | [Senior Software Engineer, Back-end, (Fraud)](https://jobicy.com/jobs/172936-senior-software-engineer-back-end-fraud) | Backend | Affirm | Spain |  |
| 2026-12-29 | [Senior Software Engineer, Back-end (Fraud)](https://jobicy.com/jobs/172934-senior-software-engineer-back-end-fraud-2) | Backend | Affirm | Poland |  |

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
