# Notion Schema

This workflow assumes a Notion database that records every processed job, not only submitted jobs.

## Required Fields

| Field | Type | Example |
|---|---|---|
| Job Title | title | Data Analyst |
| Company | text | Example Co |
| Date Applied | date | 2026-03-29 |
| Submission Time | datetime | 2026-03-29T08:14:23+11:00 |
| Status | select | Submitted |
| Final Decision | select | auto_apply |
| Track | select | Data |
| Resume Used | select | CV for DS.pdf |
| Channel | select | SEEK |
| Complexity | select | Simple |
| Applied By | select | Manual |
| Seek Link | url | https://www.seek.com.au/job/... |
| Location | text | Melbourne |
| Experience Answer | text | 1 year |
| Salary Answer | text | 80000 |
| Work Rights Answer | text | I currently hold... |
| JD Summary | text | Reporting-focused analyst role... |
| Notes | text | External ATS |
| External ATS | checkbox | false |
| Needs Review | checkbox | false |
| Risk Flags | multi_select | [] |

## Suggested Meanings

- `Status`: operational outcome such as `Submitted`, `Review First`, `Skipped`, or `Failed`
- `Final Decision`: logic bucket such as `auto_apply`, `review_first`, or `skip`
- `Complexity`: `Simple`, `Medium`, or `Complex`
- `Applied By`: useful if you later support manual or mixed workflows

## Batch Write Guidance

- Write records after the whole run, not one by one during submission
- Limit each batch to 20 records if your integration benefits from smaller writes
- Make sure skipped and review-first jobs are included so the run is auditable
