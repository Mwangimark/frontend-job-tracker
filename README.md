# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-14 · **Jobs tracked:** 1269 · **Open to Kenya:** 140 ·
**New today:** 21 (1 open to Kenya)

**By role:** General Software: 397 · Data & AI: 166 · Backend: 121 · Engineering Leadership: 115 · Full-stack: 108 · QA & Testing: 89 · Solutions & Integrations: 82 · DevOps & Cloud: 73 · Mobile: 47 · Frontend: 42 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14"]
    y-axis "New jobs" 0 --> 83
    bar [56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21]
    line [7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-14 | [Niva - Software Engineer](https://jobicy.com/jobs/169050-niva-software-engineer) | General Software | Silver.dev | Argentina,  Brazil |  |
| 2026-12-14 | [Frontend Software Engineer](https://jobicy.com/jobs/169047-frontend-software-engineer-3) | Frontend | Newsweek | Argentina |  |
| 2026-12-14 | [Stardex - Full Stack Engineer](https://jobicy.com/jobs/169043-stardex-full-stack-engineer) | Full-stack | Silver.dev | Argentina |  |
| 2026-12-14 | [Backend (Java) Engineer - 1 Year Contract (Fully Remote)](https://jobicy.com/jobs/168984-backend-java-engineer-1-year-contract-fully-remote) | Backend | Binance | Brazil |  |
| 2026-12-14 | [Principal Cloud Software Architect](https://jobicy.com/jobs/168979-principal-cloud-software-architect-2) | DevOps & Cloud | Caylent | Mexico |  |
| 2026-12-14 | [Staff Software Engineer](https://jobicy.com/jobs/168958-staff-software-engineer-22) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Staff Product Engineer](https://jobicy.com/jobs/168954-staff-product-engineer-3) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Solutions Architect](https://jobicy.com/jobs/168950-sr-solutions-architect-3) | Solutions & Integrations | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Software Engineer (payments)](https://jobicy.com/jobs/168945-sr-software-engineer-payments) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Sr. Software Engineer - DevEx](https://jobicy.com/jobs/168941-sr-software-engineer-devex) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [AI Principal Technical Consultant, AI Services](https://jobicy.com/jobs/168938-ai-principal-technical-consultant-ai-services) | Data & AI | AHEAD | USA |  |
| 2026-12-14 | [Sr. Software Engineer](https://jobicy.com/jobs/168937-sr-software-engineer-6) | General Software | VGS | Canada,  USA |  |
| 2026-12-14 | [Senior Software Engineer, Product/AI](https://jobicy.com/jobs/168905-senior-software-engineer-product-ai-2) | Data & AI | Customer.io | LATAM,  Canada,  USA |  |
| 2026-12-14 | [Senior Software Engineer, Backend](https://jobicy.com/jobs/168904-senior-software-engineer-backend-6) | Backend | Customer.io | LATAM,  Canada,  USA |  |
| 2026-12-14 | [Senior IBM Business Automation Workflow (BAW) Developer](https://jobicy.com/jobs/168903-senior-ibm-business-automation-workflow-baw-developer-2) | General Software | Oowlish Technology | Argentina,  Brazil |  |
| 2026-12-14 | [Senior Full Stack Engineer, Premium](https://jobicy.com/jobs/168898-senior-full-stack-engineer-premium) | Full-stack | Rocket Money | USA |  |
| 2026-12-14 | [GNC and Astrodynamics Engineering Intern (Summer 2027)](https://jobicy.com/jobs/168896-gnc-and-astrodynamics-engineering-intern-summer-2027) | General Software | Scout Space | USA |  |
| 2026-12-14 | [Machine Learning Engineer](https://jobicy.com/jobs/168895-machine-learning-engineer-10) | Data & AI | Helm.ai | USA |  |
| 2026-12-14 | [Electrical Engineer III](https://jobicy.com/jobs/168894-electrical-engineer-iii) | General Software | CannonDesign | USA |  |
| 2026-12-14 | [Software Engineer - Turso](https://jobicy.com/jobs/168883-software-engineer-turso) | General Software | Supabase | Anywhere | ✅ |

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
