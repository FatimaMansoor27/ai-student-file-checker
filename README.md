# AI Student File Checker

An n8n prototype that checks a student's documents before a study visa case is submitted. A counselor approves every message before it reaches the student.

## How it works

Form upload → Split files → Gemini reads each PDF → Python rules → Google Sheet record → Counselor approval → Email to student

## Checks

- Name on passport, certificate and bank statement
- Date of birth on passport and certificate
- Passport validity
- Bank balance and statement dates

Each check is marked **Passed**, **Issue Found** or **Needs Review**.

## Tech stack

n8n, Python, Google Gemini, Gmail, Google Sheets

## Files

- `student-file-checker.json`: main workflow
- `file-checker-errors.json`: error alert workflow

## Setup

1. In n8n, import both JSON files.
2. Add your own Gemini, Gmail and Google Sheets credentials.
3. Create a private Google Sheet with the columns `date`, `student_name`, `student_email`, `report`, `message`, and select it in `Save Record`.
4. Set the counselor email in `Counselor Approval` and your own email in the error workflow.
5. Choose the error workflow in the main workflow's settings.
6. Turn on Basic Auth on the form, then publish.

## Limitations

- Tested only with fictional documents.
- The rule values are examples, not real visa requirements.
- Name matching is strict: different spellings are flagged or sent for review.
- It does not verify that a document is genuine and does not predict visa outcomes.
- Do not use real student files on a free AI plan.
