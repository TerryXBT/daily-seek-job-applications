# Architecture

This project is intentionally simple. It is a workflow template, not a large software system.

## Main Components

### 1. Search layer

The agent loads SEEK search results pages with `quickapply=true` to reduce noise from external ATS roles.

### 2. Extraction layer

The workflow uses a single page script call to extract:

- job title
- company
- location
- listing date
- job ID

For each selected role, a second page script call extracts a compact job detail payload for filtering.

### 3. Decision layer

Each job is routed into one of three buckets:

- `skip`
- `review_first`
- `auto_apply`

The decision is based on explicit rules, not a weighted scoring model.

### 4. Submission layer

Only SEEK internal Quick Apply flows are submitted automatically.

External ATS flows are recorded and sent to `Review First`.

### 5. Memory layer

Local files are used to track:

- previously applied companies
- application logs
- daily run summaries

This keeps the workflow inspectable and easy to debug.

### 6. Sync layer

Optional Notion sync mirrors the run results into a structured database for review and reporting.

## Design Principles

- Prefer transparency over cleverness
- Prefer deterministic rules over subjective ranking
- Prefer review over risky submission
- Prefer narrow scope over fragile platform coverage
