# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-04 · **Jobs tracked:** 925 · **Open to Kenya:** 78 ·
**New today:** 50 (4 open to Kenya)

**By role:** General Software: 284 · Data & AI: 125 · Engineering Leadership: 84 · Backend: 82 · Full-stack: 78 · QA & Testing: 67 · Solutions & Integrations: 66 · DevOps & Cloud: 47 · Mobile: 37 · Frontend: 31 · Embedded & Systems: 24

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-03 | [Frontend Software Engineer](https://jobicy.com/jobs/166705-frontend-software-engineer-2) | Frontend | Amplemarket | EMEA,  LATAM | ✅ |
| 2026-12-03 | [Engineering Manager](https://jobicy.com/jobs/166702-engineering-manager-19) | Engineering Leadership | Amplemarket | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-03 | [Senior Python Backend Engineer, Financial Systems](https://jobicy.com/jobs/166693-senior-python-backend-engineer-financial-systems) | Backend | BriteCore | Argentina,  Brazil |  |
| 2026-12-03 | [Senior Python Backend Engineer](https://jobicy.com/jobs/166691-senior-python-backend-engineer) | Backend | BriteCore | Argentina,  Brazil |  |
| 2026-12-03 | [Senior Forward Deployed Engineer](https://jobicy.com/jobs/166687-senior-forward-deployed-engineer-4) | Solutions & Integrations | BriteCore | Argentina,  Brazil |  |
| 2026-12-03 | [Senior Staff Engineer, Design Systems](https://jobicy.com/jobs/166466-senior-staff-engineer-design-systems) | General Software | Amplify | USA |  |
| 2026-12-03 | [Engineering Team Lead](https://jobicy.com/jobs/166453-engineering-team-lead) | General Software | AWeber | USA |  |
| 2026-12-03 | [Ramp - Software Engineer](https://jobicy.com/jobs/166441-ramp-software-engineer) | General Software | Silver.dev | Argentina |  |
| 2026-12-03 | [ShareCare - AI Engineer](https://jobicy.com/jobs/166438-sharecare-ai-engineer) | Data & AI | Silver.dev | Argentina |  |
| 2026-12-03 | [Tech Lead, Backend - GraphAware Hume](https://jobicy.com/jobs/166435-tech-lead-backend-graphaware-hume) | Backend | Neo4j | Czechia,  Italy,  UK |  |
| 2026-12-03 | [Senior Software Engineer - GraphAware Hume](https://jobicy.com/jobs/166431-senior-software-engineer-graphaware-hume) | General Software | Neo4j | Czechia,  Italy,  UK |  |
| 2026-12-03 | [Fullstack Engineers who want to move to SF](https://jobicy.com/jobs/166426-fullstack-engineers-who-want-to-move-to-sf) | Full-stack | Silver.dev | Argentina |  |
| 2026-12-03 | [Director, GraphAware Engineering](https://jobicy.com/jobs/166420-director-graphaware-engineering) | Engineering Leadership | Neo4j | Czechia,  Italy,  UK |  |
| 2026-12-03 | [Senior SDET - Real Estate](https://jobicy.com/jobs/166415-senior-sdet-real-estate) | QA & Testing | Truelogic | Brazil |  |
| 2026-12-03 | [Backend Engineer - Data Infrastructure](https://jobicy.com/jobs/166197-backend-engineer-data-infrastructure) | DevOps & Cloud | Spotify | USA |  |
| 2026-12-03 | [Functional Software Engineer](https://jobicy.com/jobs/165992-functional-software-engineer) | General Software | Obsidian Systems | Canada,  UK,  USA |  |
| 2026-12-03 | [Staff AI Engineer - Grafana AI/ML / Sweden / Remote](https://jobicy.com/jobs/165981-staff-ai-engineer-grafana-ai-ml-sweden-remote) | Data & AI | Grafana Labs | Sweden |  |
| 2026-12-03 | [Staff AI Engineer - Grafana AI/ML / Spain / Remote](https://jobicy.com/jobs/165980-staff-ai-engineer-grafana-ai-ml-spain-remote) | Data & AI | Grafana Labs | Spain |  |
| 2026-12-03 | [Staff AI Engineer - Grafana AI/ML / Ireland / Remote](https://jobicy.com/jobs/165979-staff-ai-engineer-grafana-ai-ml-ireland-remote) | Data & AI | Grafana Labs | Ireland |  |
| 2026-12-03 | [Staff AI Engineer - Grafana AI/ML / Germany / Remote](https://jobicy.com/jobs/165978-staff-ai-engineer-grafana-ai-ml-germany-remote) | Data & AI | Grafana Labs | Germany |  |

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
