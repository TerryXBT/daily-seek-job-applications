# GitHub Publishing Guide

## 1. Prepare the Repository

Make sure these basics exist:

- `README.md`
- `LICENSE`
- `CONTRIBUTING.md`
- `DISCLAIMER.md`
- the `skill/`, `docs/`, `templates/`, and `examples/` folders

Before publishing, double-check that no real phone numbers, addresses, emails, tokens, or resume files are committed.

## 2. Initialize Git Locally

```bash
git init
git add .
git commit -m "Initial commit"
```

## 3. Create the GitHub Repository

On GitHub:

1. Click `New repository`
2. Choose a public repo name such as `daily-seek-job-applications`
3. Do not pre-create a README if you already have one locally
4. Create the repository

## 4. Push the Local Repository

```bash
git remote add origin https://github.com/<your-username>/daily-seek-job-applications.git
git branch -M main
git push -u origin main
```

## 5. Fill Out the Repo Metadata

Suggested description:

`A rule-based SEEK job application workflow template for AI agents.`

Suggested topics:

- `job-search`
- `seek`
- `automation`
- `ai-agents`
- `claude-code`
- `openai`
- `career-ops`
- `workflow-automation`

## 6. Recommended First Release Checklist

- replace placeholders in your private copy only
- keep the public repo templated
- add one screenshot or simple diagram later if helpful
- test the README links after pushing
- pin a launch post if you share it publicly
