# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-18 · **Jobs tracked:** 1337 · **Open to Kenya:** 140 ·
**New today:** 23 (0 open to Kenya)

**By role:** General Software: 426 · Data & AI: 170 · Backend: 125 · Engineering Leadership: 124 · Full-stack: 116 · QA & Testing: 91 · Solutions & Integrations: 88 · DevOps & Cloud: 77 · Mobile: 48 · Frontend: 43 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18"]
    y-axis "New jobs" 0 --> 83
    bar [32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23]
    line [0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-18 | [Senior Backend Engineer (Python), AI Platform: AI Model Services](https://jobicy.com/jobs/169739-senior-backend-engineer-python-ai-platform-ai-model-services) | DevOps & Cloud | GitLab | Poland,  UK |  |
| 2026-12-18 | [Engineering Manager, Architecture Engineering](https://jobicy.com/jobs/169737-engineering-manager-architecture-engineering) | Engineering Leadership | GitLab | UK |  |
| 2026-12-18 | [Associate Backend Engineer](https://jobicy.com/jobs/169734-associate-backend-engineer) | Backend | GitLab | UK |  |
| 2026-12-18 | [Software Engineering Internship, Remote Vehicle Assistance (RVA)](https://jobicy.com/jobs/169715-software-engineering-internship-remote-vehicle-assistance-rva) | General Software | Motional | Singapore |  |
| 2026-12-18 | [Sr. Software Integration Engineer](https://jobicy.com/jobs/169677-sr-software-integration-engineer) | Solutions & Integrations | Ultima Genomics | USA |  |
| 2026-12-17 | [Senior Backend Engineer: Product Application Team](https://jobicy.com/jobs/169669-senior-backend-engineer-product-application-team) | Backend | Logz.io | Poland |  |
| 2026-12-17 | [Full-Stack Engineer (Mid-Level): Product Application Team](https://jobicy.com/jobs/169664-full-stack-engineer-mid-level-product-application-team) | Full-stack | Logz.io | Poland |  |
| 2026-12-17 | [Senior Software Engineer, Agentic Customer Platform (Poland, Remote, B2B)](https://jobicy.com/jobs/169658-senior-software-engineer-agentic-customer-platform-poland-remote-b2b-3) | DevOps & Cloud | Samsara | Poland |  |
| 2026-12-17 | [Senior Software Engineer, Containers](https://jobicy.com/jobs/169649-senior-software-engineer-containers-2) | General Software | Chainguard | Canada,  Germany,  UK,  USA |  |
| 2026-12-17 | [Sr. Software Engineer](https://jobicy.com/jobs/169620-sr-software-engineer-7) | General Software | Felix Health | Canada |  |
| 2026-12-17 | [Staff Software Engineer, Provider](https://jobicy.com/jobs/169609-staff-software-engineer-provider) | General Software | Headway.co | USA |  |
| 2026-12-17 | [Bellatrix: Spanish > Portuguese (BR) Lyric Translation Reviewer](https://jobicy.com/jobs/169604-bellatrix-spanish-portuguese-br-lyric-translation-reviewer) | General Software | Welo Global | Brazil |  |
| 2026-12-17 | [Web Automation Test Engineer](https://jobicy.com/jobs/169603-web-automation-test-engineer-3) | QA & Testing | Caylent | Mexico |  |
| 2026-12-17 | [GTM AI Systems, Revenue Ops](https://jobicy.com/jobs/169602-gtm-ai-systems-revenue-ops) | Data & AI | TRM Labs | Argentina,  Brazil |  |
| 2026-12-17 | [QA Engineer](https://jobicy.com/jobs/169599-qa-engineer-7) | QA & Testing | Newsweek | Argentina |  |
| 2026-12-17 | [Associate Quality Analyst - Generative AI Data Quality](https://jobicy.com/jobs/169593-associate-quality-analyst-generative-ai-data-quality) | Data & AI | Welo Global | Mexico |  |
| 2026-12-17 | [Senior Engineering Manager, CV Platform](https://jobicy.com/jobs/169566-senior-engineering-manager-cv-platform) | Engineering Leadership | Instacart | Israel |  |
| 2026-12-17 | [Automation Engineer](https://jobicy.com/jobs/169562-automation-engineer-2) | General Software | Kasada | Australia |  |
| 2026-12-17 | [Senior Software Developer](https://jobicy.com/jobs/169551-senior-software-developer-4) | General Software | Lightspeed Commerce | Canada |  |
| 2026-12-17 | [Software Development Manager](https://jobicy.com/jobs/169545-software-development-manager-3) | General Software | Lightspeed Commerce | Canada |  |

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
