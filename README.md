# daily-seek-job-applications

English | [简体中文](README.zh-CN.md)

Help early-career job seekers save time on repetitive SEEK applications with a rule-based AI workflow template.

A rule-based SEEK job application workflow template for AI agents such as Claude Code, OpenAI-based agents, or similar browser automation setups.

This repository turns a personal SEEK application process into a reusable open-source template. It focuses on clear rules, controlled submission, local logging, and optional Notion sync instead of opaque "apply everywhere" behavior.

The most practical framing is simple: this is a tool that can help early-career job seekers save time on repetitive application work.

The core rule is simple:

**If a role passes the filter tree, apply. If it requires too much manual work or leaves too much ambiguity, send it to review first.**

## Why This Exists

Manual job applications have a lot of repetitive steps:

- searching the same job board every day
- checking the same eligibility conditions
- choosing the right resume
- answering the same employer questions
- keeping records of what was submitted

This project packages those repetitive decisions into a workflow that is easier to inspect, reuse, and improve.

## What You Get

- A reusable skill template for SEEK Quick Apply workflows
- A documented rule set for PM and Data job tracks
- A pattern for combining browser actions, local memory, and Notion logging
- A reference project for people building personal automation with AI agents

## Who This Is For

- early-career or graduate job seekers who want to reduce repetitive application work
- people experimenting with AI-assisted job search workflows
- users of Claude Code, OpenAI-based agents, or similar browser-capable tools
- builders interested in personal automation, agent workflows, or career operations

## What This Is Not

- Not a hidden black-box bot
- Not a bypass for external ATS systems
- Not a guarantee of platform compatibility over time
- Not a substitute for truthful application materials or user judgment

## Core Features

- Rule-based filtering instead of subjective scoring
- Separate PM and Data tracks with resume routing
- Quick Apply focused handling
- External ATS detection and review-first routing
- Cover letter template injection
- Standard employer question handling
- Local CSV and markdown logging
- Duplicate-company protection
- Optional Notion sync for application tracking

## Safe Defaults

- Internal SEEK Quick Apply only for automatic submission
- External ATS roles are routed to `Review First`
- Citizenship, PR-only, and clearance-only roles are skipped
- Key selection criteria roles are skipped
- Ambiguous resume routing is not auto-submitted

## Current Scope

The current public version is intentionally SEEK-first.

That is the right place to start:

- it is the only platform this workflow has been designed and tested around
- the rules, page handling, and examples are all written for SEEK
- it is easier to explain one solid workflow than to overclaim multi-platform support

The design can be adapted to other job platforms later, but that should be described as future extension, not current support.

## Workflow Overview

1. Search SEEK result pages with `quickapply=true`
2. Extract jobs in batch from the results page
3. Filter out excluded titles, duplicates, and blocked roles
4. Read each job description with a single page script call
5. Decide `skip`, `review_first`, or `auto_apply`
6. Submit internal SEEK Quick Apply jobs only
7. Log all processed jobs locally
8. Sync processed jobs to Notion
9. Write a daily summary

## Included in This Repo

- [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md): the public reusable skill template
- [docs/configuration.md](docs/configuration.md): what must be customized before use
- [docs/usage.md](docs/usage.md): the simplest way for other users to adopt and run it
- [docs/repo-metadata.md](docs/repo-metadata.md): ready-to-use GitHub description, topics, and launch copy
- [docs/community-post.md](docs/community-post.md): post drafts for launch and sharing
- [docs/github-publishing.md](docs/github-publishing.md): GitHub setup and publishing steps
- [templates](templates): cover letter and answer-bank templates
- [examples](examples): example profile, daily report, and log output

## Repository Structure

```text
daily-seek-job-applications/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── DISCLAIMER.md
├── skill/
│   └── daily-seek-job-applications.md
├── docs/
│   ├── architecture.md
│   ├── configuration.md
│   ├── notion-schema.md
│   ├── examples.md
│   ├── usage.md
│   ├── repo-metadata.md
│   ├── community-post.md
│   ├── github-publishing.md
│   ├── launch-checklist.md
│   └── safety-and-limitations.md
├── templates/
│   ├── cover_letter_pm.txt
│   ├── cover_letter_data.txt
│   └── quick_answer_bank.md
└── examples/
    ├── profile.example.md
    ├── daily-report-example.md
    └── applications_log_example.csv
```

## Configuration

Before using this workflow, replace the placeholders with your own data and review the rules carefully.

Typical values you will need to configure:

- Contact details
- Visa and work rights wording
- Salary expectations by track
- Resume file names
- Job title include and exclude keywords
- Log file paths
- Notion database ID
- Duplicate-company window

See [docs/configuration.md](docs/configuration.md) for the full setup checklist.

## What Users Need To Provide

Anyone adapting this workflow will need to fill in their own:

- name and contact details
- work rights and visa wording
- salary expectations
- resume names
- target role keywords
- skip rules and duplicate window
- local log paths
- optional Notion database details

They should also review all employer-question defaults and cover letter templates before submitting anything.

## Getting Started

1. Read [docs/configuration.md](docs/configuration.md) and replace the placeholders with your own details in a private working copy.
2. Review the public skill template in [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md).
3. Update the answer bank and cover letter templates under [templates](templates).
4. Dry-run the workflow before you enable any submission steps.
5. Keep your real personal data and live credentials out of the public repository.

See [docs/usage.md](docs/usage.md) for a practical explanation of how someone should use this repo with tools like Claude Code or similar agents.

## Open Source Positioning

The strongest way to present this project publicly is as an **AI workflow template for structured job search execution**, not as a blind mass-application bot.

The public skill file in [skill/daily-seek-job-applications.md](skill/daily-seek-job-applications.md) is intentionally templated. Personal details have been replaced with placeholders so the repository can be shared safely and adapted by others.

## Safety and Responsible Use

This repository is for personal workflow automation and experimentation. Anyone using it is responsible for:

- obeying SEEK platform rules and local law
- submitting truthful information
- reviewing their own filtering logic
- deciding whether unattended automation is appropriate

The workflow is intentionally conservative:

- It only auto-submits SEEK internal Quick Apply flows
- It sends external ATS roles to review instead of forcing automation
- It skips roles that require citizenship, permanent residency, or security clearance

See [docs/safety-and-limitations.md](docs/safety-and-limitations.md) and [DISCLAIMER.md](DISCLAIMER.md).

## Open Source Launch Pack

If you want to publish or promote this project, these docs are included:

- [docs/community-post.md](docs/community-post.md) for launch-post drafts
- [docs/repo-metadata.md](docs/repo-metadata.md) for GitHub description and topics
- [docs/github-publishing.md](docs/github-publishing.md) for repo publishing steps
- [docs/launch-checklist.md](docs/launch-checklist.md) for a final pre-publish pass
- [CHANGELOG.md](CHANGELOG.md) for the first release summary

## Roadmap

- Move profile data into a dedicated config file
- Add multi-city and multi-track support
- Improve duplicate detection across related company entities
- Add optional approval mode before submission
- Support more logging targets beyond Notion

## License

MIT. See [LICENSE](LICENSE).
