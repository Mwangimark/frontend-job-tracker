# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-31 · **Jobs tracked:** 1789 · **Open to Kenya:** 154 ·
**New today:** 44 (2 open to Kenya)

**By role:** General Software: 590 · Data & AI: 238 · Engineering Leadership: 164 · Backend: 160 · Full-stack: 148 · QA & Testing: 121 · Solutions & Integrations: 115 · DevOps & Cloud: 104 · Mobile: 66 · Frontend: 50 · Embedded & Systems: 33

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31"]
    y-axis "New jobs" 0 --> 65
    bar [25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40, 32, 43, 47, 44]
    line [1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1, 1, 0, 0, 2]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-31 | [Senior Software Engineer, Ad Platform](https://jobicy.com/jobs/173801-senior-software-engineer-ad-platform) | DevOps & Cloud | Wurl | USA |  |
| 2026-12-31 | [Staff Software Engineer, Tech Lead - NetBox Core](https://jobicy.com/jobs/173795-staff-software-engineer-tech-lead-netbox-core-2) | General Software | NetBox Labs | USA |  |
| 2026-12-31 | [Golang Software Engineer, Commercial Systems](https://jobicy.com/jobs/173786-golang-software-engineer-commercial-systems-2) | Backend | Canonical | EMEA | ✅ |
| 2026-12-31 | [Clinical Database Programmer](https://jobicy.com/jobs/173783-clinical-database-programmer-2) | Data & AI | Alimentiv | Canada,  Europe,  USA |  |
| 2026-12-31 | [Senior Software Engineer, Privacy](https://jobicy.com/jobs/173754-senior-software-engineer-privacy-2) | General Software | Mozilla | Finland |  |
| 2026-12-31 | [Ads Quality Rater - Thai (Thailand)](https://jobicy.com/jobs/173753-ads-quality-rater-thai-thailand-2) | Data & AI | Welo Global | Thailand |  |
| 2026-12-31 | [Ads Quality Rater - Malay (Malaysia)](https://jobicy.com/jobs/173752-ads-quality-rater-malay-malaysia-2) | QA & Testing | Welo Global | Malaysia |  |
| 2026-12-31 | [Engineering Manager - Mission Critical Systems Integration](https://jobicy.com/jobs/173733-engineering-manager-mission-critical-systems-integration) | Engineering Leadership | Upchurch | USA |  |
| 2026-12-31 | [Senior Kafka/AWS Integration Engineer](https://jobicy.com/jobs/173719-senior-kafka-aws-integration-engineer-2) | Solutions & Integrations | Oowlish Technology | Argentina,  Brazil,  Mexico |  |
| 2026-12-31 | [Principal Software Engineer](https://jobicy.com/jobs/173698-principal-software-engineer-2) | General Software | NetDocuments | USA |  |
| 2026-12-31 | [Senior Full Stack Software Engineer, Chef Marketing](https://jobicy.com/jobs/173695-senior-full-stack-software-engineer-chef-marketing-2) | Full-stack | CookUnity | Argentina |  |
| 2026-12-31 | [AI Application Engineer, APJ](https://jobicy.com/jobs/173686-ai-application-engineer-apj-2) | Data & AI | Arize AI | Singapore |  |
| 2026-12-31 | [Software Engineer- Agentic AI & Integrations](https://jobicy.com/jobs/173681-software-engineer-agentic-ai-integrations-2) | Data & AI | WIN Home Inspection | APAC |  |
| 2026-12-31 | [Software Engineer / Senior Software Engineer](https://jobicy.com/jobs/173668-software-engineer-senior-software-engineer) | General Software | Leadership Connect | Canada |  |
| 2026-12-31 | [Senior Backend Engineer, Core DevOps](https://jobicy.com/jobs/173660-senior-backend-engineer-core-devops-2) | DevOps & Cloud | GitLab | UK |  |
| 2026-12-31 | [Backend Engineer, Source Code: Repository Services (Ruby)](https://jobicy.com/jobs/173655-backend-engineer-source-code-repository-services-ruby) | Backend | GitLab | UK |  |
| 2026-12-30 | [Software Engineer](https://jobicy.com/jobs/173648-software-engineer) | General Software | webAI | USA |  |
| 2026-12-30 | [Autonomy Integration Engineer](https://jobicy.com/jobs/173645-autonomy-integration-engineer) | Solutions & Integrations | webAI | USA |  |
| 2026-12-30 | [Mission Integration Engineer](https://jobicy.com/jobs/173636-mission-integration-engineer) | Solutions & Integrations | webAI | USA |  |
| 2026-12-30 | [Graph Engineer](https://jobicy.com/jobs/173625-graph-engineer) | General Software | MKS2 Technologies | USA |  |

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
