# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-10 · **Jobs tracked:** 1190 · **Open to Kenya:** 138 ·
**New today:** 20 (1 open to Kenya)

**By role:** General Software: 367 · Data & AI: 158 · Backend: 112 · Engineering Leadership: 107 · Full-stack: 100 · QA & Testing: 87 · Solutions & Integrations: 77 · DevOps & Cloud: 66 · Mobile: 47 · Frontend: 41 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-10 | [Senior AI Product Engineer](https://jobicy.com/jobs/168394-senior-ai-product-engineer) | Data & AI | Zone & Co | UK |  |
| 2026-12-10 | [Engineering Manager, Rewards](https://jobicy.com/jobs/168393-engineering-manager-rewards) | Engineering Leadership | Consensys | EMEA,  USA | ✅ |
| 2026-12-10 | [Niva - Head of Engineering](https://jobicy.com/jobs/168370-niva-head-of-engineering) | Engineering Leadership | Silver.dev | Argentina,  Brazil |  |
| 2026-12-10 | [Senior Software Engineer, Backend (AI Agent)](https://jobicy.com/jobs/168353-senior-software-engineer-backend-ai-agent) | Data & AI | Cresta | USA |  |
| 2026-12-10 | [Software Engineer, Autonomous Vehicles](https://jobicy.com/jobs/168352-software-engineer-autonomous-vehicles) | General Software | Helm.ai | USA |  |
| 2026-12-10 | [Business Applications Developer II](https://jobicy.com/jobs/168341-business-applications-developer-ii) | General Software | Team Rubicon | USA |  |
| 2026-12-10 | [Backend Engineer - Decision Intelligence](https://jobicy.com/jobs/168330-backend-engineer-decision-intelligence) | Backend | Pleo | Denmark,  Netherlands,  Portugal,  Spain,  UK |  |
| 2026-12-10 | [Engineering Manager, Patient Experience](https://jobicy.com/jobs/168327-engineering-manager-patient-experience) | Engineering Leadership | Fullscript | Canada |  |
| 2026-12-10 | [Senior Engineer, Backend](https://jobicy.com/jobs/168312-senior-engineer-backend) | Backend | Launch Potato | Brazil |  |
| 2026-12-10 | [Forward Deployed Engineer](https://jobicy.com/jobs/168299-forward-deployed-engineer-19) | Solutions & Integrations | Neon | South Korea |  |
| 2026-12-10 | [Manager - Software Engineering (Salesforce Engineering)](https://jobicy.com/jobs/168298-manager-software-engineering-salesforce-engineering) | Solutions & Integrations | Mom’s Meals | USA |  |
| 2026-12-10 | [Full-Stack Engineer, AI Platform](https://jobicy.com/jobs/168297-full-stack-engineer-ai-platform-2) | Full-stack | Thumbtack | USA |  |
| 2026-12-10 | [Software Engineer, Observability - Logging (Japan, Singapore)](https://jobicy.com/jobs/168288-software-engineer-observability-logging-japan-singapore) | General Software | Supabase | Japan,  Singapore |  |
| 2026-12-10 | [GTM Engineer](https://jobicy.com/jobs/168283-gtm-engineer-7) | Solutions & Integrations | Tailscale | UK |  |
| 2026-12-10 | [Software Engineer](https://jobicy.com/jobs/168276-software-engineer-18) | General Software | Cloudbeds | Thailand |  |
| 2026-12-10 | [Software Engineering Manager (Hands-On, Frontend)](https://jobicy.com/jobs/168268-software-engineering-manager-hands-on-frontend) | Engineering Leadership | Pigment | UK |  |
| 2026-12-10 | [Senior GenAI Engineer (UK)](https://jobicy.com/jobs/168266-senior-genai-engineer-uk) | Data & AI | Pigment | UK |  |
| 2026-12-10 | [Senior GenAI Engineer - AI Backbone Community (UK)](https://jobicy.com/jobs/168261-senior-genai-engineer-ai-backbone-community-uk) | Data & AI | Pigment | UK |  |
| 2026-12-10 | [Senior Product Engineer](https://jobicy.com/jobs/168254-senior-product-engineer-4) | General Software | Cresta | USA |  |
| 2026-12-10 | [Korean Metadata Specialist in Japan](https://jobicy.com/jobs/159536-korean-metadata-specialist-in-japan) | Data & AI | Welo Global | Japan |  |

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
