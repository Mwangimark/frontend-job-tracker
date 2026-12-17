# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-17 · **Jobs tracked:** 1314 · **Open to Kenya:** 140 ·
**New today:** 3 (0 open to Kenya)

**By role:** General Software: 417 · Data & AI: 168 · Backend: 123 · Engineering Leadership: 120 · Full-stack: 115 · QA & Testing: 89 · Solutions & Integrations: 87 · DevOps & Cloud: 75 · Mobile: 48 · Frontend: 43 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17"]
    y-axis "New jobs" 0 --> 83
    bar [10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3]
    line [1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-17 | [Senior Engineer, AI & Data Platform](https://jobicy.com/jobs/169514-senior-engineer-ai-data-platform) | DevOps & Cloud | Vantage | Canada |  |
| 2026-12-17 | [Senior Back-End Engineer (.NET/Azure) - Creative, Media & Social (DR)](https://jobicy.com/jobs/169513-senior-back-end-engineer-net-azure-creative-media-social-dr) | Backend | Truelogic | LATAM |  |
| 2026-12-16 | [Senior Developer, Device Trust](https://jobicy.com/jobs/169486-senior-developer-device-trust) | General Software | 1Password | Canada,  USA |  |
| 2026-12-16 | [Full-Stack Engineer - Poland](https://jobicy.com/jobs/169478-full-stack-engineer-poland) | Full-stack | Elevenlabs | Poland |  |
| 2026-12-16 | [Full-Stack Engineer (Frontend Leaning) - ElevenAI](https://jobicy.com/jobs/169475-full-stack-engineer-frontend-leaning-elevenai) | Full-stack | Elevenlabs | Bulgaria,  Czechia,  Denmark,  Germany,  Hungary,  Ireland,  Sweden,  Switzerland,  UAE,  UK |  |
| 2026-12-16 | [Full-Stack Engineer (Front-End Leaning) - Poland](https://jobicy.com/jobs/169473-full-stack-engineer-front-end-leaning-poland) | Full-stack | Elevenlabs | Poland |  |
| 2026-12-16 | [Senior Java Engineer (AWS & Microservices)](https://jobicy.com/jobs/169470-senior-java-engineer-aws-microservices) | Backend | Oowlish Technology | Brazil |  |
| 2026-12-16 | [Full-Stack Engineer (Backend Leaning) - Poland](https://jobicy.com/jobs/169469-full-stack-engineer-backend-leaning-poland) | Full-stack | Elevenlabs | Poland |  |
| 2026-12-16 | [Senior Engineering Manager (Patient New Verticals)](https://jobicy.com/jobs/169438-senior-engineering-manager-patient-new-verticals) | Engineering Leadership | Headway.co | USA |  |
| 2026-12-16 | [Senior Software Engineer](https://jobicy.com/jobs/169411-senior-software-engineer-38) | General Software | PolicyMe | Canada |  |
| 2026-12-16 | [Staff Engineer - Full Stack (Java/Kotlin) REMOTE](https://jobicy.com/jobs/169399-staff-engineer-full-stack-java-kotlin-remote) | Full-stack | Fanatics | USA |  |
| 2026-12-16 | [Systems Engineer - Mission Performance](https://jobicy.com/jobs/169368-systems-engineer-mission-performance) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. Simulation Software Engineer](https://jobicy.com/jobs/169366-sr-simulation-software-engineer) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. Systems Engineer (Flight Planning and Displays Systems)](https://jobicy.com/jobs/169364-sr-systems-engineer-flight-planning-and-displays-systems) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. FPGA Engineer, Certification](https://jobicy.com/jobs/169362-sr-fpga-engineer-certification) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. Systems Engineer](https://jobicy.com/jobs/169360-sr-systems-engineer) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. FPGA Verification Engineer, Radar](https://jobicy.com/jobs/169358-sr-fpga-verification-engineer-radar) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. FPGA Design Engineer, Radar](https://jobicy.com/jobs/169356-sr-fpga-design-engineer-radar) | General Software | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Sr. Software Integration and Test Engineer](https://jobicy.com/jobs/169354-sr-software-integration-and-test-engineer) | Solutions & Integrations | Reliable Robotics Corporation | USA |  |
| 2026-12-16 | [Build Software Engineer](https://jobicy.com/jobs/169351-build-software-engineer) | General Software | Reliable Robotics Corporation | USA |  |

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
