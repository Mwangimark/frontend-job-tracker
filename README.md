# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-12 · **Jobs tracked:** 1226 · **Open to Kenya:** 139 ·
**New today:** 22 (0 open to Kenya)

**By role:** General Software: 377 · Data & AI: 162 · Backend: 114 · Engineering Leadership: 113 · Full-stack: 106 · QA & Testing: 89 · Solutions & Integrations: 79 · DevOps & Cloud: 69 · Mobile: 47 · Frontend: 41 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-12 | [Principal Engineer, Stack](https://jobicy.com/jobs/168665-principal-engineer-stack) | General Software | Parallel Wireless | USA |  |
| 2026-12-12 | [Director, Engineering](https://jobicy.com/jobs/168645-director-engineering) | Engineering Leadership | Freshpaint | USA |  |
| 2026-12-12 | [Director of Technology, Ad Tech](https://jobicy.com/jobs/168633-director-of-technology-ad-tech) | Engineering Leadership | Newsweek | Argentina |  |
| 2026-12-12 | [Full Stack Developer - Java & React (f/m/d)](https://jobicy.com/jobs/168632-full-stack-developer-java-react-f-m-d-4) | Full-stack | ecosio | Austria,  Croatia,  Germany,  Hungary,  Italy,  Portugal,  Spain,  UK |  |
| 2026-12-12 | [Test Automation Engineer](https://jobicy.com/jobs/168619-test-automation-engineer) | QA & Testing | Lingaro | Poland |  |
| 2026-12-12 | [QA Engineer (AI Voice)](https://jobicy.com/jobs/168614-qa-engineer-ai-voice) | Data & AI | Lingaro | Poland |  |
| 2026-12-12 | [ML / AI Engineer](https://jobicy.com/jobs/168612-ml-ai-engineer) | Data & AI | Lingaro | Poland |  |
| 2026-12-12 | [Lead QA Engineer (AI Voice)](https://jobicy.com/jobs/168611-lead-qa-engineer-ai-voice) | Data & AI | Lingaro | Poland |  |
| 2026-12-12 | [Fullstack Python Developer](https://jobicy.com/jobs/168605-fullstack-python-developer) | Full-stack | Lingaro | Poland |  |
| 2026-12-12 | [Fullstack Java Developer](https://jobicy.com/jobs/168604-fullstack-java-developer) | Full-stack | Lingaro | Poland |  |
| 2026-12-12 | [Junior Back-End Engineer - Management Solutions (Mexico)](https://jobicy.com/jobs/168603-junior-back-end-engineer-management-solutions-mexico) | Solutions & Integrations | Truelogic | Mexico |  |
| 2026-12-12 | [Junior Back-End Engineer - Management Solutions (Brazil)](https://jobicy.com/jobs/168602-junior-back-end-engineer-management-solutions-brazil) | Solutions & Integrations | Truelogic | Brazil |  |
| 2026-12-12 | [FDE & AI Platform Engineering Manager, Corp IT](https://jobicy.com/jobs/168588-fde-ai-platform-engineering-manager-corp-it) | Engineering Leadership | Dropbox | Mexico |  |
| 2026-12-12 | [Staff Demo Engineer](https://jobicy.com/jobs/168581-staff-demo-engineer) | General Software | 1Password | Canada,  USA |  |
| 2026-12-12 | [Director of Engineering, Agentic Engineering](https://jobicy.com/jobs/168577-director-of-engineering-agentic-engineering) | Engineering Leadership | 1Password | Canada,  USA |  |
| 2026-12-12 | [Senior QA Automation Engineer](https://jobicy.com/jobs/168575-senior-qa-automation-engineer) | QA & Testing | BTSE | Hong Kong,  Singapore |  |
| 2026-12-12 | [Developer, Device Trust Reliability](https://jobicy.com/jobs/168574-developer-device-trust-reliability) | DevOps & Cloud | 1Password | Canada,  USA |  |
| 2026-12-12 | [Senior Full Stack Engineer](https://jobicy.com/jobs/168573-senior-full-stack-engineer-14) | Full-stack | Bugcrowd | USA |  |
| 2026-12-12 | [Engineering Manager, Subledger](https://jobicy.com/jobs/168572-engineering-manager-subledger) | Engineering Leadership | Hopper | USA |  |
| 2026-12-12 | [Embedded Systems Staff Engineer](https://jobicy.com/jobs/168566-embedded-systems-staff-engineer) | Embedded & Systems | Bugcrowd | USA |  |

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
