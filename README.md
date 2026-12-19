# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-19 · **Jobs tracked:** 1358 · **Open to Kenya:** 140 ·
**New today:** 21 (0 open to Kenya)

**By role:** General Software: 436 · Data & AI: 170 · Backend: 126 · Engineering Leadership: 126 · Full-stack: 116 · QA & Testing: 96 · Solutions & Integrations: 89 · DevOps & Cloud: 77 · Mobile: 50 · Frontend: 43 · Embedded & Systems: 29

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19"]
    y-axis "New jobs" 0 --> 83
    bar [24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21]
    line [0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-19 | [Senior iOS Software Engineer - Brazil](https://jobicy.com/jobs/169953-senior-ios-software-engineer-brazil-2) | Mobile | Housecall Pro | Brazil |  |
| 2026-12-18 | [Senior Software Engineer - XTM One](https://jobicy.com/jobs/169921-senior-software-engineer-xtm-one) | General Software | Filigran | France |  |
| 2026-12-18 | [Forward Deployed Engineer](https://jobicy.com/jobs/169920-forward-deployed-engineer-21) | Solutions & Integrations | Twilio | Japan |  |
| 2026-12-18 | [1202 - IT Technical Lead .Net](https://jobicy.com/jobs/169908-1202-it-technical-lead-net) | Backend | GoFasti | LATAM |  |
| 2026-12-18 | [Developer Relations Engineer - USA](https://jobicy.com/jobs/169904-developer-relations-engineer-usa) | General Software | Storyblok | USA |  |
| 2026-12-18 | [Staff Software Engineer, Android](https://jobicy.com/jobs/169903-staff-software-engineer-android-2) | Mobile | Butterfly Network, Inc. | USA |  |
| 2026-12-18 | [Senior Engineering Manager, Data & AI](https://jobicy.com/jobs/169893-senior-engineering-manager-data-ai) | Engineering Leadership | Alvys | USA |  |
| 2026-12-18 | [MSR Project - Spanish (Spain) Culture Expert (V2)](https://jobicy.com/jobs/169849-msr-project-spanish-spain-culture-expert-v2) | General Software | Welo Global | Spain |  |
| 2026-12-18 | [MSR Project - Korean Culture Expert (V2)](https://jobicy.com/jobs/169847-msr-project-korean-culture-expert-v2) | General Software | Welo Global | South Korea |  |
| 2026-12-18 | [MSR Project - German Quality Control](https://jobicy.com/jobs/169845-msr-project-german-quality-control) | QA & Testing | Welo Global | Germany |  |
| 2026-12-18 | [MSR Project - German Culture Expert (V2)](https://jobicy.com/jobs/169843-msr-project-german-culture-expert-v2) | General Software | Welo Global | Germany |  |
| 2026-12-18 | [MSR Project - French (France) Culture Expert (V2)](https://jobicy.com/jobs/169841-msr-project-french-france-culture-expert-v2) | General Software | Welo Global | France |  |
| 2026-12-18 | [MSR Project - English (United Kingdom) Quality Control](https://jobicy.com/jobs/169839-msr-project-english-united-kingdom-quality-control) | QA & Testing | Welo Global | UK |  |
| 2026-12-18 | [MSR Project - English (United Kingdom) Culture Expert (V2)](https://jobicy.com/jobs/169837-msr-project-english-united-kingdom-culture-expert-v2) | General Software | Welo Global | UK |  |
| 2026-12-18 | [Lithuanian Localization QA Tester / Proofreader](https://jobicy.com/jobs/169835-lithuanian-localization-qa-tester-proofreader) | QA & Testing | Welo Global | France,  Germany,  Greece,  Romania,  Spain |  |
| 2026-12-18 | [Kazakh Localization QA Tester / Proofreader](https://jobicy.com/jobs/169831-kazakh-localization-qa-tester-proofreader-2) | QA & Testing | Welo Global | France,  Germany,  Greece,  Ireland,  Italy,  Romania,  Spain,  UK |  |
| 2026-12-18 | [Bulgarian Localization QA Tester / Proofreader](https://jobicy.com/jobs/169814-bulgarian-localization-qa-tester-proofreader-2) | QA & Testing | Welo Global | France,  Germany,  Greece,  Romania,  Spain |  |
| 2026-12-18 | [Bellatrix: Japanese > Simplified Chinese Lyric Translation Reviewer](https://jobicy.com/jobs/169812-bellatrix-japanese-simplified-chinese-lyric-translation-reviewer) | General Software | Welo Global | China |  |
| 2026-12-18 | [Engineering Manager, SupportX](https://jobicy.com/jobs/169781-engineering-manager-supportx-3) | Engineering Leadership | SeatGeek | USA |  |
| 2026-12-18 | [Software Engineer (Contract)](https://jobicy.com/jobs/169772-software-engineer-contract) | General Software | Civis Analytics | USA |  |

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
