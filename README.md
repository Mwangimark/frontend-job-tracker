# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-11-29 · **Jobs tracked:** 761 · **Open to Kenya:** 66 ·
**New today:** 50 (0 open to Kenya)

**By role:** General Software: 234 · Data & AI: 101 · Engineering Leadership: 68 · Full-stack: 66 · Backend: 63 · Solutions & Integrations: 60 · QA & Testing: 56 · Mobile: 34 · DevOps & Cloud: 29 · Frontend: 27 · Embedded & Systems: 23

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-11-29 | [Sterrennacht Catalan - Audio Transcription Adjudicator](https://jobicy.com/jobs/164876-sterrennacht-catalan-audio-transcription-adjudicator) | General Software | Welo Global | Spain |  |
| 2026-11-29 | [MSR Project - Chinese Culture Expert](https://jobicy.com/jobs/164872-msr-project-chinese-culture-expert) | General Software | Welo Global | Australia |  |
| 2026-11-29 | [English to Serbian (Cyrillic) Review Lead for UI, Marketing & Product Content](https://jobicy.com/jobs/164870-english-to-serbian-cyrillic-review-lead-for-ui-marketing-product-content-2) | General Software | Welo Global | Argentina,  Australia,  Austria,  Belgium,  Brazil,  Bulgaria,  Canada,  China,  Costa Rica,  Croatia,  Czechia,  Denmark,  Finland,  France,  Germany,  Greece,  Hong Kong,  Hungary,  Ireland,  Israel,  Italy,  Japan,  Lithuania,  Malaysia,  Mexico,  Netherlands,  New Zealand,  Norway,  Philippines,  Poland,  Portugal,  Romania,  Singapore,  South Korea,  Spain,  Sweden,  Switzerland,  Thailand,  Türkiye,  UAE,  UK,  USA,  Vietnam |  |
| 2026-11-29 | [Ads Quality Rater - Bulgarian (Bulgaria)](https://jobicy.com/jobs/164869-ads-quality-rater-bulgarian-bulgaria-3) | QA & Testing | Welo Global | Bulgaria |  |
| 2026-11-29 | [Staff AI Engineer](https://jobicy.com/jobs/164866-staff-ai-engineer-3) | Data & AI | Nextiva | USA |  |
| 2026-11-29 | [Manager Software Test Automation](https://jobicy.com/jobs/164860-manager-software-test-automation-2) | QA & Testing | Veracyte | USA |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - UK)](https://jobicy.com/jobs/164858-llm-engineer-post-training-remote-uk) | Data & AI | EverAI | Portugal,  UK |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Netherlands)](https://jobicy.com/jobs/164846-llm-engineer-post-training-remote-netherlands) | Data & AI | EverAI | Netherlands,  Portugal |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Poland)](https://jobicy.com/jobs/164844-llm-engineer-post-training-remote-poland) | Data & AI | EverAI | Poland,  Portugal |  |
| 2026-11-29 | [Senior System Engineer (CloudGate)](https://jobicy.com/jobs/164843-senior-system-engineer-cloudgate-2) | DevOps & Cloud | Nebius | Europe |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Germany)](https://jobicy.com/jobs/164842-llm-engineer-post-training-remote-germany) | Data & AI | EverAI | Germany,  Portugal |  |
| 2026-11-29 | [Senior Software Engineer (YDB Team)](https://jobicy.com/jobs/164841-senior-software-engineer-ydb-team-2) | General Software | Nebius | Europe |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - France)](https://jobicy.com/jobs/164840-llm-engineer-post-training-remote-france) | Data & AI | EverAI | France,  Portugal |  |
| 2026-11-29 | [Senior Software Engineer (Agentic Search) – Web Rendering (Chromium)](https://jobicy.com/jobs/164839-senior-software-engineer-agentic-search-web-rendering-chromium-2) | General Software | Nebius | Europe,  Israel |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Italy)](https://jobicy.com/jobs/164838-llm-engineer-post-training-remote-italy) | Data & AI | EverAI | Italy,  Portugal |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Portugal)](https://jobicy.com/jobs/164835-llm-engineer-post-training-remote-portugal) | Data & AI | EverAI | Portugal,  Spain |  |
| 2026-11-29 | [Engineering Manager (BR based only)](https://jobicy.com/jobs/164832-engineering-manager-br-based-only) | Engineering Leadership | Double | Brazil |  |
| 2026-11-29 | [LLM Engineer — Post-Training (Remote - Spain)](https://jobicy.com/jobs/164831-llm-engineer-post-training-remote-spain) | Data & AI | EverAI | Spain |  |
| 2026-11-29 | [Staff Software Engineer, AI Automation and Workflows](https://jobicy.com/jobs/164821-staff-software-engineer-ai-automation-and-workflows) | Data & AI | AppOmni | USA |  |
| 2026-11-29 | [Vice President of Engineering](https://jobicy.com/jobs/164820-vice-president-of-engineering) | General Software | Vantage | Canada |  |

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
