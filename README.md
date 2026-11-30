# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-11-30 · **Jobs tracked:** 786 · **Open to Kenya:** 67 ·
**New today:** 25 (1 open to Kenya)

**By role:** General Software: 241 · Data & AI: 104 · Engineering Leadership: 70 · Full-stack: 69 · Backend: 65 · Solutions & Integrations: 61 · QA & Testing: 59 · Mobile: 35 · DevOps & Cloud: 32 · Frontend: 27 · Embedded & Systems: 23

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-11-30 | [Temporary - B2B Transaction Review Specialist](https://jobicy.com/jobs/164986-temporary-b2b-transaction-review-specialist) | General Software | CookUnity | LATAM |  |
| 2026-11-30 | [Senior / Staff AI Engineer](https://jobicy.com/jobs/164931-senior-staff-ai-engineer) | Data & AI | Homebound | USA |  |
| 2026-11-30 | [Fullstack Engineer, Source Code: Repository Services (Ruby)](https://jobicy.com/jobs/164909-fullstack-engineer-source-code-repository-services-ruby) | Full-stack | GitLab | UK |  |
| 2026-11-30 | [Senior Full Stack Software Engineer, Chef Marketing](https://jobicy.com/jobs/164905-senior-full-stack-software-engineer-chef-marketing) | Full-stack | CookUnity | Argentina |  |
| 2026-11-30 | [Golang Software Engineer, Commercial Systems](https://jobicy.com/jobs/157772-golang-software-engineer-commercial-systems) | Backend | Canonical | EMEA | ✅ |
| 2026-11-30 | [Senior Kafka/AWS Integration Engineer](https://jobicy.com/jobs/158065-senior-kafka-aws-integration-engineer) | Solutions & Integrations | Oowlish Technology | Argentina,  Brazil,  Mexico |  |
| 2026-11-30 | [Senior Fullstack Engineer (BE-leaning)](https://jobicy.com/jobs/158129-senior-fullstack-engineer-be-leaning) | Full-stack | TeamSnap | USA |  |
| 2026-11-30 | [Principal Cloud Software Architect](https://jobicy.com/jobs/158072-principal-cloud-software-architect) | DevOps & Cloud | Caylent | Argentina |  |
| 2026-11-30 | [Senior Backend Engineer, Core DevOps](https://jobicy.com/jobs/158061-senior-backend-engineer-core-devops) | DevOps & Cloud | GitLab | UK |  |
| 2026-11-30 | [Ads Quality Rater - Malay (Malaysia)](https://jobicy.com/jobs/157984-ads-quality-rater-malay-malaysia) | QA & Testing | Welo Global | Malaysia |  |
| 2026-11-30 | [Senior React Native Engineer (Expo & TypeScript)](https://jobicy.com/jobs/158070-senior-react-native-engineer-expo-typescript) | Mobile | Oowlish Technology | Argentina,  Brazil,  Mexico |  |
| 2026-11-30 | [Clinical Database Programmer](https://jobicy.com/jobs/157989-clinical-database-programmer) | Data & AI | Alimentiv | Bulgaria,  Hungary,  Ireland,  Poland,  Portugal,  Romania,  Slovenia,  UK |  |
| 2026-11-30 | [Ads Quality Rater - Korean](https://jobicy.com/jobs/157980-ads-quality-rater-korean) | QA & Testing | Welo Global | South Korea |  |
| 2026-11-30 | [Senior Software Engineer, Platform](https://jobicy.com/jobs/158069-senior-software-engineer-platform-4) | DevOps & Cloud | Juniper Square | Canada,  USA |  |
| 2026-11-30 | [Director, Engineering - Care](https://jobicy.com/jobs/158050-director-engineering-care) | Engineering Leadership | hims & hers | USA |  |
| 2026-11-30 | [Ads Quality Rater - Thai (Thailand)](https://jobicy.com/jobs/157987-ads-quality-rater-thai-thailand) | Data & AI | Welo Global | Thailand |  |
| 2026-11-30 | [Engineering Manager](https://jobicy.com/jobs/157960-engineering-manager-15) | Engineering Leadership | infisical | Canada,  USA |  |
| 2026-11-30 | [Overhead Line (OHL) Design engineer](https://jobicy.com/jobs/143438-overhead-line-ohl-design-engineer) | General Software | WSP | Sweden |  |
| 2026-11-30 | [Senior Software Engineer - (Home Energy)](https://jobicy.com/jobs/149734-senior-software-engineer-home-energy) | General Software | Enode | Europe,  Norway |  |
| 2026-11-30 | [Senior Software Engineer, Product Engineering, EU](https://jobicy.com/jobs/142468-senior-software-engineer-product-engineering-eu) | General Software | Ashby | Europe |  |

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
