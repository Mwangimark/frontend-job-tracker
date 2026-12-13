# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-13 · **Jobs tracked:** 1248 · **Open to Kenya:** 139 ·
**New today:** 22 (0 open to Kenya)

**By role:** General Software: 386 · Data & AI: 163 · Backend: 119 · Engineering Leadership: 115 · Full-stack: 106 · QA & Testing: 89 · Solutions & Integrations: 81 · DevOps & Cloud: 72 · Mobile: 47 · Frontend: 41 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-13 | [Staff Backend Engineer, Trusted Agentic Development](https://jobicy.com/jobs/168844-staff-backend-engineer-trusted-agentic-development) | Backend | GitLab | Poland |  |
| 2026-12-13 | [Staff Backend Engineer, SF Extensibility and Ecosystem](https://jobicy.com/jobs/168843-staff-backend-engineer-sf-extensibility-and-ecosystem) | Backend | GitLab | UK |  |
| 2026-12-13 | [Senior Backend Engineer, GitLab Orbit](https://jobicy.com/jobs/168838-senior-backend-engineer-gitlab-orbit) | Backend | GitLab | UK |  |
| 2026-12-13 | [Senior Backend Engineer](https://jobicy.com/jobs/168836-senior-backend-engineer-21) | Backend | GitLab | UK |  |
| 2026-12-13 | [Intermediate Backend Engineer](https://jobicy.com/jobs/168830-intermediate-backend-engineer) | Backend | GitLab | Poland |  |
| 2026-12-13 | [Engineering Manager, Switchboard](https://jobicy.com/jobs/168824-engineering-manager-switchboard-2) | Engineering Leadership | GitLab | UK |  |
| 2026-12-13 | [Perception Engineer](https://jobicy.com/jobs/168807-perception-engineer) | General Software | Motional | USA |  |
| 2026-12-13 | [Senior Software Engineer - Machine Learning (Remote US)](https://jobicy.com/jobs/168805-senior-software-engineer-machine-learning-remote-us) | Data & AI | Legion Intelligence | USA |  |
| 2026-12-13 | [Staff Physical Design Engineer](https://jobicy.com/jobs/168801-staff-physical-design-engineer) | General Software | EnCharge AI | Canada,  USA |  |
| 2026-12-13 | [Documentation Platform Engineer](https://jobicy.com/jobs/168800-documentation-platform-engineer) | DevOps & Cloud | Tailscale | USA |  |
| 2026-12-13 | [Director, Onboard Core Software](https://jobicy.com/jobs/168798-director-onboard-core-software) | Engineering Leadership | Motional | USA |  |
| 2026-12-13 | [Senior RUST Developer / Senior Software Engineer - Platform (Remote US)](https://jobicy.com/jobs/168796-senior-rust-developer-senior-software-engineer-platform-remote-us) | DevOps & Cloud | Legion Intelligence | USA |  |
| 2026-12-13 | [Principal Solutions Engineer](https://jobicy.com/jobs/168792-principal-solutions-engineer) | Solutions & Integrations | EnCharge AI | USA |  |
| 2026-12-13 | [Principal Software Engineer / Rust Programmer - Platform (Remote US)](https://jobicy.com/jobs/168781-principal-software-engineer-rust-programmer-platform-remote-us) | DevOps & Cloud | Legion Intelligence | USA |  |
| 2026-12-13 | [Lead DFT Engineer](https://jobicy.com/jobs/168776-lead-dft-engineer) | General Software | EnCharge AI | Canada,  USA |  |
| 2026-12-13 | [Senior Staff Engineer - Business Spend](https://jobicy.com/jobs/168774-senior-staff-engineer-business-spend) | General Software | Pleo | Denmark,  Netherlands,  Portugal,  Spain,  UK |  |
| 2026-12-13 | [Staff Software Engineer, Tools & Systems](https://jobicy.com/jobs/168750-staff-software-engineer-tools-systems-2) | General Software | Mozilla | UK |  |
| 2026-12-13 | [Software Engineer - Spark (APAC)](https://jobicy.com/jobs/168723-software-engineer-spark-apac) | General Software | Supabase | APAC |  |
| 2026-12-13 | [Principal Software Engineer - Remote Vehicle Assistance](https://jobicy.com/jobs/168721-principal-software-engineer-remote-vehicle-assistance) | General Software | Motional | Singapore |  |
| 2026-12-13 | [Contract Staff Software Engineer-Bug Burndown, Firefox](https://jobicy.com/jobs/168720-contract-staff-software-engineer-bug-burndown-firefox) | General Software | Mozilla | UK |  |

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
