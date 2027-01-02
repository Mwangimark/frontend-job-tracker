# Remote Software Job Tracker

Tracks remote **software development** jobs every day, sorts them by role (frontend, backend,
full-stack, mobile and more), and flags the ones open to candidates in Kenya. A GitHub Actions workflow runs a Python script on a schedule, fetches listings
from the [Remotive](https://remotive.com) and [Jobicy](https://jobicy.com) public APIs, deduplicates them, and commits the updated data.

**Live site:** https://mwangimark.github.io/frontend-job-tracker/ (Angular app in `site/`, redeployed after every update)

**Last updated:** 2027-01-02 · **Jobs tracked:** 1866 · **Open to Kenya:** 154 ·
**New today:** 33 (0 open to Kenya)

**By role:** General Software: 622 · Data & AI: 248 · Engineering Leadership: 178 · Backend: 164 · Full-stack: 151 · QA & Testing: 124 · Solutions & Integrations: 119 · DevOps & Cloud: 107 · Mobile: 69 · Frontend: 51 · Embedded & Systems: 33

## New jobs per day (last 30 days)

```mermaid
xychart-beta
    x-axis ["12-03", "12-04", "12-05", "12-06", "12-07", "12-08", "12-09", "12-10", "12-11", "12-12", "12-13", "12-14", "12-16", "12-17", "12-18", "12-19", "12-20", "12-21", "12-22", "12-23", "12-24", "12-25", "12-26", "12-27", "12-28", "12-29", "12-30", "12-31", "01-01", "01-02"]
    y-axis "New jobs" 0 --> 65
    bar [25, 50, 65, 52, 56, 32, 40, 20, 14, 22, 22, 21, 42, 3, 23, 21, 18, 12, 34, 33, 33, 43, 52, 40, 32, 43, 47, 44, 44, 33]
    line [1, 4, 32, 7, 7, 12, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 6, 1, 1, 1, 0, 0, 2, 0, 0]
```
Bars: all new jobs. Line: new jobs open to Kenya.

## Latest 20 jobs

| Published | Job | Role | Company | Location | Open to Kenya |
|---|---|---|---|---|---|
| 2027-01-02 | [Engineering Manager - Bank Accounts](https://jobicy.com/jobs/174621-engineering-manager-bank-accounts-2) | Engineering Leadership | Mercury | Canada,  USA |  |
| 2027-01-02 | [Senior, ML Engineer - Tracking](https://jobicy.com/jobs/174590-senior-ml-engineer-tracking) | Data & AI | Torc Robotics | USA |  |
| 2027-01-02 | [Sr. Systems Engineer – Flight Management System (FMS)](https://jobicy.com/jobs/174589-sr-systems-engineer-flight-management-system-fms) | General Software | Quest Defense Systems & Solutions, Inc. | USA |  |
| 2027-01-02 | [Senior Nuclear Systems Engineer – I&C / BWR](https://jobicy.com/jobs/174586-senior-nuclear-systems-engineer-i-c-bwr) | General Software | Quest Defense Systems & Solutions, Inc. | USA |  |
| 2027-01-02 | [HiL V&V Manager](https://jobicy.com/jobs/174582-hil-v-v-manager) | General Software | Torc Robotics | USA |  |
| 2027-01-02 | [Senior Quality Assurance Engineer](https://jobicy.com/jobs/174576-senior-quality-assurance-engineer-2) | QA & Testing | Hudl | USA |  |
| 2027-01-02 | [Engineering Manager](https://jobicy.com/jobs/174551-engineering-manager-4) | Engineering Leadership | Hudl | USA |  |
| 2027-01-02 | [Senior Software Engineer](https://jobicy.com/jobs/174528-senior-software-engineer-5) | General Software | 3Y Health | Canada |  |
| 2027-01-02 | [Ads Quality Rater - Vietnamese (Vietnam)](https://jobicy.com/jobs/174526-ads-quality-rater-vietnamese-vietnam-2) | QA & Testing | Welo Global | Vietnam |  |
| 2027-01-02 | [Software Engineer in Hardware Infrastructure](https://jobicy.com/jobs/174525-software-engineer-in-hardware-infrastructure) | DevOps & Cloud | Nebius | Europe |  |
| 2027-01-02 | [Member of Technical Staff](https://jobicy.com/jobs/174509-member-of-technical-staff) | General Software | 3Y Health | Canada |  |
| 2027-01-02 | [Founding Product Engineer - Listen Labs](https://jobicy.com/jobs/174508-founding-product-engineer-listen-labs) | General Software | Pear VC | USA |  |
| 2027-01-02 | [Product Engineer](https://jobicy.com/jobs/174485-product-engineer-5) | General Software | GovSignals | USA |  |
| 2027-01-02 | [Software Engineer - Mobile iOS (Remote Eligible in Bulgaria)](https://jobicy.com/jobs/174470-software-engineer-mobile-ios-remote-eligible-in-bulgaria-2) | Mobile | Smartsheet | Bulgaria |  |
| 2027-01-02 | [Staff Software Engineer, Test Systems & Tooling](https://jobicy.com/jobs/174464-staff-software-engineer-test-systems-tooling) | QA & Testing | Temporal Technologies | USA |  |
| 2027-01-01 | [Senior PCBA Design Engineer](https://jobicy.com/jobs/174434-senior-pcba-design-engineer) | General Software | Apptronik | USA |  |
| 2027-01-01 | [Principal Engineering Manager, AI Care](https://jobicy.com/jobs/174404-principal-engineering-manager-ai-care-2) | Engineering Leadership | Pair Team | USA |  |
| 2027-01-01 | [Senior AI/ML Engineer](https://jobicy.com/jobs/174399-senior-ai-ml-engineer-3) | Data & AI | Limbic | Canada |  |
| 2027-01-01 | [Senior Fullstack Engineer, FanX AI](https://jobicy.com/jobs/174383-senior-fullstack-engineer-fanx-ai) | Full-stack | SeatGeek | USA |  |
| 2027-01-01 | [Staff Forward Deployed Engineer](https://jobicy.com/jobs/174365-staff-forward-deployed-engineer-2) | Solutions & Integrations | hims & hers | USA |  |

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
