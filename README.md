# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-22 · **Jobs tracked:** 1422 · **Open to Kenya:** 143 ·
**New today:** 34 (0 open to Kenya)

**By role:** General Software: 457 · Data & AI: 187 · Engineering Leadership: 132 · Backend: 129 · Full-stack: 124 · QA & Testing: 99 · Solutions & Integrations: 91 · DevOps & Cloud: 78 · Mobile: 52 · Frontend: 44 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22"]
    y-axis "New jobs" 0 --> 83
    bar [46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34]
    line [0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-22 | [Staff Backend Engineer (Go), Application Lifecycle](https://jobicy.com/jobs/170436-staff-backend-engineer-go-application-lifecycle) | Backend | GitLab | UK |  |
| 2026-12-22 | [Senior Software Engineer (Go), Security Platform: Secrets Manager](https://jobicy.com/jobs/170423-senior-software-engineer-go-security-platform-secrets-manager) | DevOps & Cloud | GitLab | Poland |  |
| 2026-12-22 | [Senior AI Engineer - Talent](https://jobicy.com/jobs/170403-senior-ai-engineer-talent) | Data & AI | TRM Labs | Brazil,  USA |  |
| 2026-12-22 | [Engineering Manager, Machine Learning – LiDAR Perception](https://jobicy.com/jobs/170378-engineering-manager-machine-learning-lidar-perception) | Engineering Leadership | Torc Robotics | USA |  |
| 2026-12-22 | [Engineer II - Systems and Software Quality](https://jobicy.com/jobs/170375-engineer-ii-systems-and-software-quality) | QA & Testing | Torc Robotics | USA |  |
| 2026-12-22 | [Principal Engineer Motion Planning](https://jobicy.com/jobs/170374-principal-engineer-motion-planning) | General Software | Motional | USA |  |
| 2026-12-22 | [Staff Software Engineer](https://jobicy.com/jobs/170373-staff-software-engineer-23) | General Software | Spark Advisors | USA |  |
| 2026-12-22 | [Staff Software Engineer, Identity and Authorization](https://jobicy.com/jobs/170372-staff-software-engineer-identity-and-authorization-2) | General Software | Domino Data Lab | USA |  |
| 2026-12-22 | [Principal Engineer, Autonomy Systems Engineering, ODD Definition & Risk](https://jobicy.com/jobs/170369-principal-engineer-autonomy-systems-engineering-odd-definition-risk) | General Software | Motional | USA |  |
| 2026-12-22 | [Director, Software Engineering](https://jobicy.com/jobs/170361-director-software-engineering-2) | Engineering Leadership | Spark Advisors | USA |  |
| 2026-12-22 | [Application Integration Engineer 1](https://jobicy.com/jobs/170358-application-integration-engineer-1) | Solutions & Integrations | Torc Robotics | USA |  |
| 2026-12-22 | [Director of Autonomy Verification and Validation](https://jobicy.com/jobs/170355-director-of-autonomy-verification-and-validation) | Engineering Leadership | Motional | USA |  |
| 2026-12-22 | [Senior Software Engineer, Design Systems](https://jobicy.com/jobs/170343-senior-software-engineer-design-systems) | General Software | Thumbtack | USA |  |
| 2026-12-22 | [Senior Full Stack Engineer, People Products](https://jobicy.com/jobs/170339-senior-full-stack-engineer-people-products) | Full-stack | Thumbtack | USA |  |
| 2026-12-22 | [Senior Software Engineer](https://jobicy.com/jobs/170333-senior-software-engineer-41) | General Software | Two Six Technologies | USA |  |
| 2026-12-21 | [Staff Software Engineer, Safety Foundations](https://jobicy.com/jobs/170301-staff-software-engineer-safety-foundations) | General Software | Discord | USA |  |
| 2026-12-21 | [QA Automation Engineer, Oracle ERP](https://jobicy.com/jobs/170297-qa-automation-engineer-oracle-erp) | QA & Testing | Discord | USA |  |
| 2026-12-21 | [SDET, Agentic AI (Desktop Apps)](https://jobicy.com/jobs/170290-sdet-agentic-ai-desktop-apps) | Data & AI | Deepgram | USA |  |
| 2026-12-21 | [Staff Software Engineer - M365](https://jobicy.com/jobs/170286-staff-software-engineer-m365) | General Software | NetDocuments | USA |  |
| 2026-12-21 | [Senior/Staff Software Engineer, Frontier Research](https://jobicy.com/jobs/170283-senior-staff-software-engineer-frontier-research) | General Software | Deepgram | USA |  |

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
