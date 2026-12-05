# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2026-12-05 · **Jobs tracked:** 990 · **Open to Kenya:** 110 ·
**New today:** 65 (32 open to Kenya)

**By role:** General Software: 301 · Data & AI: 130 · Engineering Leadership: 96 · Backend: 88 · Full-stack: 82 · QA & Testing: 72 · Solutions & Integrations: 68 · DevOps & Cloud: 52 · Mobile: 38 · Frontend: 35 · Embedded & Systems: 28

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["11-12", "11-13", "11-14", "11-15", "11-16", "11-17", "11-18", "11-19", "11-20", "11-21", "11-22", "11-23", "11-24", "11-26", "11-27", "11-28", "11-29", "11-30", "12-01", "12-03", "12-04", "12-05"]
    y-axis "New jobs" 0 --> 106
    bar [106, 56, 47, 10, 32, 24, 35, 62, 46, 26, 47, 47, 33, 83, 27, 30, 50, 25, 64, 25, 50, 65]
    line [7, 7, 1, 1, 0, 0, 2, 2, 0, 4, 2, 10, 0, 27, 2, 1, 0, 1, 6, 1, 4, 32]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2026-12-05 | [Fullstack Software Engineer](https://jobicy.com/jobs/167520-fullstack-software-engineer) | Full-stack | Amplemarket | EMEA,  LATAM | ✅ |
| 2026-12-05 | [Lead Software Engineer (Active SC)](https://jobicy.com/jobs/167507-lead-software-engineer-active-sc) | General Software | Aker Systems | UK |  |
| 2026-12-05 | [Lead QA Engineer](https://jobicy.com/jobs/167506-lead-qa-engineer) | QA & Testing | Aker Systems | UK |  |
| 2026-12-05 | [Lead Data Platform Engineer - SC cleared](https://jobicy.com/jobs/167504-lead-data-platform-engineer-sc-cleared) | DevOps & Cloud | Aker Systems | UK |  |
| 2026-12-05 | [Research Engineer - Distributed Training](https://jobicy.com/jobs/167492-research-engineer-distributed-training) | General Software | Prime Intellect | USA |  |
| 2026-12-05 | [Tech Lead](https://jobicy.com/jobs/159001-tech-lead) | General Software | Enumerate | LATAM |  |
| 2026-12-05 | [Staff Software Engineer, Tools & Systems](https://jobicy.com/jobs/158995-staff-software-engineer-tools-systems) | General Software | Mozilla | Spain |  |
| 2026-12-05 | [Staff Software Engineer, Firefox Enterprise](https://jobicy.com/jobs/158985-staff-software-engineer-firefox-enterprise) | General Software | Mozilla | Germany |  |
| 2026-12-05 | [English to Maltese Review Lead for UI, Marketing & Product Content](https://jobicy.com/jobs/158982-english-to-maltese-review-lead-for-ui-marketing-product-content) | General Software | Welo Global | Anywhere | ✅ |
| 2026-12-05 | [English to Lao Review Lead for UI, Marketing & Product Content](https://jobicy.com/jobs/158980-english-to-lao-review-lead-for-ui-marketing-product-content) | General Software | Welo Global | Anywhere | ✅ |
| 2026-12-05 | [Senior Software Engineer, Backend](https://jobicy.com/jobs/158960-senior-software-engineer-backend-2) | Backend | Flex | Brazil |  |
| 2026-12-05 | [Python Software Engineer - Ubuntu Hardware Certification Team](https://jobicy.com/jobs/158954-python-software-engineer-ubuntu-hardware-certification-team) | Embedded & Systems | Canonical | EMEA | ✅ |
| 2026-12-05 | [Python Software Engineer, Commercial Systems](https://jobicy.com/jobs/158952-python-software-engineer-commercial-systems) | Backend | Canonical | EMEA | ✅ |
| 2026-12-05 | [Observability Engineering Manager](https://jobicy.com/jobs/158930-observability-engineering-manager) | Engineering Leadership | Canonical | EMEA,  Canada,  USA | ✅ |
| 2026-12-05 | [Senior Forward Deployed Engineer (Full-Stack)](https://jobicy.com/jobs/158877-senior-forward-deployed-engineer-full-stack) | Full-stack | dscout | USA |  |
| 2026-12-05 | [Solutions Architect for Automotive](https://jobicy.com/jobs/154514-solutions-architect-for-automotive) | Solutions & Integrations | Canonical | Anywhere | ✅ |
| 2026-12-05 | [Software Engineer - Data Infrastructure - Kafka](https://jobicy.com/jobs/149988-software-engineer-data-infrastructure-kafka) | DevOps & Cloud | Canonical | EMEA | ✅ |
| 2026-12-05 | [Engineering Manager - Public Cloud, Python, Golang](https://jobicy.com/jobs/149985-engineering-manager-public-cloud-python-golang) | Engineering Leadership | Canonical | EMEA,  LATAM,  Canada,  USA | ✅ |
| 2026-12-05 | [1775 RPG/AS400 & JD Edwards EnterpriseOne Developer](https://jobicy.com/jobs/150052-1775-rpg-as400-jd-edwards-enterpriseone-developer) | General Software | Softgic | Anywhere | ✅ |
| 2026-12-05 | [Software Engineer - Data Infrastructure - OpenSearch/ElasticSearch](https://jobicy.com/jobs/149994-software-engineer-data-infrastructure-opensearch-elasticsearch) | DevOps & Cloud | Canonical | EMEA | ✅ |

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
