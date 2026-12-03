# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-03 · **Jobs tracked:** 875 · **Open to Kenya:** 74 ·
**New today:** 25 (1 open to Kenya)

**By role:** General Software: 275 · Data & AI: 113 · Engineering Leadership: 80 · Backend: 77 · Full-stack: 71 · Solutions & Integrations: 65 · QA & Testing: 61 · DevOps & Cloud: 44 · Mobile: 37 · Frontend: 29 · Embedded & Systems: 23

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-02 | [Senior Engineering Manager, Platform](https://jobicy.com/jobs/165508-senior-engineering-manager-platform) | Engineering Leadership | Fieldguide | USA |  |
| 2026-12-02 | [1208 - .Net Developer](https://jobicy.com/jobs/165500-1208-net-developer) | Backend | GoFasti | Mexico |  |
| 2026-12-02 | [1207 - QA Automation](https://jobicy.com/jobs/165497-1207-qa-automation) | QA & Testing | GoFasti | LATAM |  |
| 2026-12-02 | [Staff Software Engineer, Applied AI (Remote, US)](https://jobicy.com/jobs/165486-staff-software-engineer-applied-ai-remote-us) | Data & AI | Sayari | USA |  |
| 2026-12-02 | [Commissioning Engineer, Renewables](https://jobicy.com/jobs/165480-commissioning-engineer-renewables) | General Software | Aypa Power | USA |  |
| 2026-12-02 | [Senior Manager, Software Engineering](https://jobicy.com/jobs/165458-senior-manager-software-engineering) | General Software | Palmetto Clean Technology | USA |  |
| 2026-12-02 | [Principal AI Software Engineer, Platform](https://jobicy.com/jobs/165454-principal-ai-software-engineer-platform) | DevOps & Cloud | brightwheel | USA |  |
| 2026-12-02 | [Software Engineer - Mobile iOS (Remote Eligible in Bulgaria)](https://jobicy.com/jobs/165447-software-engineer-mobile-ios-remote-eligible-in-bulgaria) | Mobile | Smartsheet | Bulgaria |  |
| 2026-12-02 | [Senior Software Engineer - Databases SRE / Sweden / Remote](https://jobicy.com/jobs/165438-senior-software-engineer-databases-sre-sweden-remote) | DevOps & Cloud | Grafana Labs | Germany,  Ireland,  Spain,  Sweden,  UK |  |
| 2026-12-02 | [Technical Systems Developer](https://jobicy.com/jobs/165411-technical-systems-developer) | General Software | Clipboard | LATAM |  |
| 2026-12-02 | [Electrical Design Engineer](https://jobicy.com/jobs/165396-electrical-design-engineer) | General Software | Armada | USA |  |
| 2026-12-02 | [.NET Devs Services - Remote (Only Mexico)](https://jobicy.com/jobs/165373-net-devs-services-remote-only-mexico) | Backend | Orion Innovation | Mexico |  |
| 2026-12-02 | [Software Engineer in Hardware Infrastructure](https://jobicy.com/jobs/165361-software-engineer-in-hardware-infrastructure-2) | DevOps & Cloud | Nebius | Europe |  |
| 2026-12-02 | [Backend Engineer, Trusted Agentic Development](https://jobicy.com/jobs/165355-backend-engineer-trusted-agentic-development) | Backend | GitLab | Poland |  |
| 2026-12-02 | [Senior Software Engineer](https://jobicy.com/jobs/158394-senior-software-engineer-19) | General Software | Spotify | Canada |  |
| 2026-12-02 | [Senior Software Engineer - Enterprise AI](https://jobicy.com/jobs/158399-senior-software-engineer-enterprise-ai) | Data & AI | Spotify | USA |  |
| 2026-12-02 | [Forward Deployed Engineer - Software Engineer - United Kingdom](https://jobicy.com/jobs/158357-forward-deployed-engineer-software-engineer-united-kingdom) | Solutions & Integrations | Elevenlabs | UK |  |
| 2026-12-02 | [Senior AI Engineer, Agentic Platform](https://jobicy.com/jobs/158318-senior-ai-engineer-agentic-platform) | DevOps & Cloud | WorkWave | UK |  |
| 2026-12-02 | [Golang System Software Engineer - Containers / Virtualisation](https://jobicy.com/jobs/158296-golang-system-software-engineer-containers-virtualisation) | Backend | Canonical | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-02 | [Product Engineer](https://jobicy.com/jobs/158270-product-engineer) | General Software | Roboflow | USA |  |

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
