# Configuration

Do not publish real personal details in the repository. Keep the public repo templated and fill in your own values locally.

## Replace These Placeholders

### Profile

- `{{FULL_NAME}}`
- `{{PREFERRED_NAME}}`
- `{{SEEK_ACCOUNT_NAME}}`
- `{{EMAIL}}`
- `{{PHONE}}`
- `{{ADDRESS}}`
- `{{VISA_STATUS}}`
- `{{WORK_RIGHTS_ANSWER}}`
- `{{SPONSORSHIP_ANSWER}}`

### Salary

- `{{PM_SALARY_DEFAULT}}`
- `{{PM_SALARY_FALLBACK}}`
- `{{DATA_SALARY_DEFAULT}}`
- `{{DATA_JUNIOR_SALARY_DEFAULT}}`

### Resumes

- `{{PM_RESUME_NAME}}`
- `{{DATA_RESUME_NAME}}`

### Storage

- `{{APPLICATIONS_LOG_PATH}}`
- `{{APPLIED_COMPANIES_PATH}}`
- `{{DAILY_SUMMARY_DIR}}`

### Notion

- `{{NOTION_DATABASE_ID}}`

## Recommended Local-Only Files

These are better kept outside the public repo or in ignored local files:

- real profile details
- private paths
- answer banks containing personal claims
- API keys or tokens
- live Notion IDs if you want to keep them private

## Practical Setup Order

1. Copy the public template files into a private working copy.
2. Fill in your personal profile values.
3. Check resume names exactly match what SEEK shows.
4. Set your local log file paths.
5. Confirm your Notion schema matches the documented fields.
6. Dry-run the workflow before enabling submission.

## Open Source Recommendation

If you want other people to reuse this project, add:

- one public example profile with fake data
- one private local config file ignored by Git
- clear notes on which fields must be replaced before use
