# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-11 · **Jobs tracked:** 1204 · **Open to Kenya:** 139 ·
**New today:** 14 (1 open to Kenya)

**By role:** General Software: 373 · Data & AI: 159 · Backend: 114 · Engineering Leadership: 108 · Full-stack: 102 · QA & Testing: 87 · Solutions & Integrations: 77 · DevOps & Cloud: 68 · Mobile: 47 · Frontend: 41 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-11 | [Senior Software Engineer, Internal Tools & AI Automation](https://jobicy.com/jobs/168527-senior-software-engineer-internal-tools-ai-automation) | Data & AI | TRM Labs | Brazil,  Canada,  USA |  |
| 2026-12-11 | [Senior Software Engineer, Growth](https://jobicy.com/jobs/168510-senior-software-engineer-growth-4) | General Software | Mural | Canada |  |
| 2026-12-11 | [Software Engineer](https://jobicy.com/jobs/168504-software-engineer-19) | General Software | Carrot | Anywhere | ✅ |
| 2026-12-11 | [Senior Backend Product Software Engineer](https://jobicy.com/jobs/168489-senior-backend-product-software-engineer) | Backend | Dropbox | Poland |  |
| 2026-12-11 | [Senior Staff Research Scientist — Quantum Algorithms & Fault-Tolerant Applications](https://jobicy.com/jobs/168471-senior-staff-research-scientist-quantum-algorithms-fault-tolerant-applications) | General Software | Q-CTRL | USA |  |
| 2026-12-11 | [Mid/Senior Backend Engineer (Banking)](https://jobicy.com/jobs/168467-mid-senior-backend-engineer-banking) | Backend | Solidgate | Europe |  |
| 2026-12-11 | [Senior Software Engineer, Cloud Growth](https://jobicy.com/jobs/168455-senior-software-engineer-cloud-growth) | DevOps & Cloud | Temporal Technologies | USA |  |
| 2026-12-11 | [Staff Software Engineer, Traffic](https://jobicy.com/jobs/168453-staff-software-engineer-traffic) | General Software | Temporal Technologies | USA |  |
| 2026-12-11 | [Senior Professional Services Engineer](https://jobicy.com/jobs/168449-senior-professional-services-engineer-2) | General Software | Temporal Technologies | USA |  |
| 2026-12-11 | [Staff Software Engineer, Cloud Data Storage](https://jobicy.com/jobs/168441-staff-software-engineer-cloud-data-storage) | DevOps & Cloud | Temporal Technologies | USA |  |
| 2026-12-11 | [Senior Software Engineer, Open Source Server](https://jobicy.com/jobs/168438-senior-software-engineer-open-source-server) | General Software | Temporal Technologies | USA |  |
| 2026-12-11 | [Senior Fullstack Engineer](https://jobicy.com/jobs/168431-senior-fullstack-engineer-6) | Full-stack | Zencastr | USA |  |
| 2026-12-11 | [VP of Engineering](https://jobicy.com/jobs/168429-vp-of-engineering-3) | Engineering Leadership | Dispatch | USA |  |
| 2026-12-11 | [Senior Full-Stack Software Engineer](https://jobicy.com/jobs/168406-senior-full-stack-software-engineer-3) | Full-stack | Fin | USA |  |
| 2026-12-10 | [Senior AI Product Engineer](https://jobicy.com/jobs/168394-senior-ai-product-engineer) | Data & AI | Zone & Co | UK |  |
| 2026-12-10 | [Engineering Manager, Rewards](https://jobicy.com/jobs/168393-engineering-manager-rewards) | Engineering Leadership | Consensys | EMEA,  USA | ✅ |
| 2026-12-10 | [Niva - Head of Engineering](https://jobicy.com/jobs/168370-niva-head-of-engineering) | Engineering Leadership | Silver.dev | Argentina,  Brazil |  |
| 2026-12-10 | [Senior Software Engineer, Backend (AI Agent)](https://jobicy.com/jobs/168353-senior-software-engineer-backend-ai-agent) | Data & AI | Cresta | USA |  |
| 2026-12-10 | [Software Engineer, Autonomous Vehicles](https://jobicy.com/jobs/168352-software-engineer-autonomous-vehicles) | General Software | Helm.ai | USA |  |
| 2026-12-10 | [Business Applications Developer II](https://jobicy.com/jobs/168341-business-applications-developer-ii) | General Software | Team Rubicon | USA |  |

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
