---
name: daily-seek-job-applications
description: Run a rule-based SEEK Quick Apply workflow for PM and Data roles, with local logging and optional Notion sync.
---

This skill is a reusable template. Replace all placeholder values with your own profile and storage paths before using it.

## Operating Mode

- Work autonomously where possible
- Only take write actions when the workflow explicitly calls for them
- Prefer `Review First` over risky or ambiguous submission
- Do not fabricate information
- Do not auto-complete external ATS applications

## Profile Placeholders

Use your own values for:

- `{{FULL_NAME}}`
- `{{PREFERRED_NAME}}`
- `{{SEEK_ACCOUNT_NAME}}`
- `{{EMAIL}}`
- `{{PHONE}}`
- `{{ADDRESS}}`
- `{{VISA_STATUS}}`
- `{{WORK_RIGHTS_ANSWER}}`
- `{{SPONSORSHIP_ANSWER}}`
- `{{PM_RESUME_NAME}}`
- `{{DATA_RESUME_NAME}}`

## Goal

- Data track: aim for 7 submitted applications
- PM track: aim for at least 3 submitted applications where market volume allows
- Use broad, rule-based filtering rather than subjective scoring

## Tracks

### PM Track

Priority search terms:

- project coordinator
- project manager
- project support officer
- project administrator
- delivery coordinator
- implementation coordinator
- pmo analyst
- project officer
- operations coordinator

Fallback search terms:

- junior project manager
- project analyst
- program coordinator
- service delivery coordinator

Hard title excludes:

- construction
- electrical
- civil
- site manager
- registered builder
- clinical project manager
- senior
- principal
- head of
- director

### Data Track

Priority search terms:

- data analyst
- reporting analyst
- data scientist
- insights analyst
- business analyst
- operations analyst
- analytics analyst
- machine learning
- research analyst
- bi analyst

Fallback search terms:

- junior data scientist
- junior analyst
- data reporting
- dashboard analyst
- analytics consultant

Hard title excludes:

- actuary
- quant
- trader
- phd required
- senior ml engineer
- senior
- staff
- principal
- lead data scientist
- research scientist

## Decision Tree

### Skip

Skip immediately if any of the following is true:

1. The job description requires citizenship, permanent residency, or security clearance.
2. The title matches the track's excluded keywords.
3. The same company was already applied to in the same track within the last 7 days.
4. The role requires key selection criteria.

### Review First

Route to `Review First` if any of the following is true:

1. The role is not SEEK internal Quick Apply.
2. The employer questions exceed 5.
3. The correct resume track is unclear.

### Auto Apply

If the role passes all skip and review checks, submit it.

## Hard Filter Regex

```regex
/citizen(?:ship)?|must be (?:an )?australian|permanent resident|PR only|security clearance|AGSVA|NV1|NV2|defence clearance/i
```

Ignore common wording such as:

- full working rights
- unrestricted working rights
- no sponsorship

## Resume Routing

- PM track: `{{PM_RESUME_NAME}}`
- Data track: `{{DATA_RESUME_NAME}}`
- Ambiguous role: `Review First`

## Cover Letter Handling

Always clear any existing SEEK cover letter content before injecting new text. Do not append to stale content.

If a role does not require a cover letter, choose the option to skip it.

Use the templates in:

- [cover_letter_pm.txt](../templates/cover_letter_pm.txt)
- [cover_letter_data.txt](../templates/cover_letter_data.txt)

## Employer Questions

Default answers should come from a user-maintained answer bank. See:

- [quick_answer_bank.md](../templates/quick_answer_bank.md)

If a role asks for citizenship, PR, or security clearance, skip it.

## Local Storage

Expected local files:

- `{{APPLICATIONS_LOG_PATH}}`
- `{{APPLIED_COMPANIES_PATH}}`
- `{{DAILY_SUMMARY_DIR}}/YYYY-MM-DD.md`

## Notion Sync

Optional. If enabled, write every processed role, including submitted, skipped, review-first, and failed jobs. Use the schema documented in [notion-schema.md](../docs/notion-schema.md).

## Standard Execution Order

1. Confirm SEEK login state.
2. Load the applied-companies memory file.
3. Search the Data track first.
4. Search the PM track second.
5. Use fallback search terms only when targets are not met.
6. Sync to Notion after processing is complete.
7. Write the daily summary.
8. Return a plain-language report.
