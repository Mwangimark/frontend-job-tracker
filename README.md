# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-01 · **Jobs tracked:** 850 · **Open to Kenya:** 73 ·
**New today:** 64 (6 open to Kenya)

**By role:** General Software: 267 · Data & AI: 111 · Engineering Leadership: 78 · Backend: 73 · Full-stack: 71 · Solutions & Integrations: 64 · QA & Testing: 60 · DevOps & Cloud: 39 · Mobile: 36 · Frontend: 28 · Embedded & Systems: 23

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-01 | [Staff Product Engineer, Client Marketing - US](https://jobicy.com/jobs/165325-staff-product-engineer-client-marketing-us) | General Software | Luxury Presence | USA |  |
| 2026-12-01 | [Staff Product Engineer, Client Marketing - CANADA](https://jobicy.com/jobs/165317-staff-product-engineer-client-marketing-canada) | General Software | Luxury Presence | Canada |  |
| 2026-12-01 | [Backend Engineer (Go), Primitives: Workflow Engine](https://jobicy.com/jobs/165300-backend-engineer-go-primitives-workflow-engine) | Backend | GitLab | UK |  |
| 2026-12-01 | [Lead Engineer (South Korea)](https://jobicy.com/jobs/165291-lead-engineer-south-korea) | General Software | BJAK | South Korea |  |
| 2026-12-01 | [Lead Engineer (Vietnam)](https://jobicy.com/jobs/165290-lead-engineer-vietnam) | General Software | BJAK | Vietnam |  |
| 2026-12-01 | [Lead Engineer (Thailand)](https://jobicy.com/jobs/165289-lead-engineer-thailand) | General Software | BJAK | Thailand |  |
| 2026-12-01 | [Lead Engineer (China)](https://jobicy.com/jobs/165288-lead-engineer-china) | General Software | BJAK | China |  |
| 2026-12-01 | [Lead Engineer (Singapore)](https://jobicy.com/jobs/165287-lead-engineer-singapore) | General Software | BJAK | Singapore |  |
| 2026-12-01 | [Lead Engineer (Hong Kong)](https://jobicy.com/jobs/165286-lead-engineer-hong-kong) | General Software | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - AI Payments App](https://jobicy.com/jobs/165285-lead-engineer-ai-payments-app) | Data & AI | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - Travel FX App](https://jobicy.com/jobs/165284-lead-engineer-travel-fx-app) | General Software | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - Wealth Management App](https://jobicy.com/jobs/165283-lead-engineer-wealth-management-app) | General Software | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - Stock Trading App](https://jobicy.com/jobs/165282-lead-engineer-stock-trading-app) | General Software | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - Wealth Management Apps](https://jobicy.com/jobs/165281-lead-engineer-wealth-management-apps) | General Software | BJAK | China |  |
| 2026-12-01 | [Engineering Manager](https://jobicy.com/jobs/165280-engineering-manager-18) | Engineering Leadership | BJAK | Hong Kong |  |
| 2026-12-01 | [Engineering Manager - AI Payments App](https://jobicy.com/jobs/165279-engineering-manager-ai-payments-app) | Engineering Leadership | BJAK | Hong Kong |  |
| 2026-12-01 | [Engineering Manager - Travel FX App](https://jobicy.com/jobs/165278-engineering-manager-travel-fx-app) | Engineering Leadership | BJAK | Hong Kong |  |
| 2026-12-01 | [Lead Engineer - AI-Native Email App](https://jobicy.com/jobs/165277-lead-engineer-ai-native-email-app) | Data & AI | BJAK | Hong Kong |  |
| 2026-12-01 | [Engineering Manager - Wealth Management App](https://jobicy.com/jobs/165276-engineering-manager-wealth-management-app) | Engineering Leadership | BJAK | Hong Kong |  |
| 2026-12-01 | [Engineering Manager - Stock Trading App](https://jobicy.com/jobs/165275-engineering-manager-stock-trading-app) | Engineering Leadership | BJAK | Hong Kong |  |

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
