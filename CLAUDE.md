# LinkedIn Cold Outreach Tool — Instructions

## Setup Files

Before running, make sure these files in `workspace/` are filled in:
- `workspace/credentials.md` — Your LinkedIn login credentials
- `workspace/template.md` — Your outreach message template (see rules below)

The user's resume is provided directly as an attached PDF at the start of the session — read it to extract their background for finding common ground with targets.

## What to Do When Given a Target

1. Read the user's attached resume PDF to understand their background (education, experience, skills, projects)
2. Log into LinkedIn via Playwright using the credentials in `workspace/credentials.md`
3. Find and visit the relevant profile(s) based on the target the user provides
4. Extract: name, headline, current role, past experience, education, skills
5. Compare against the user's resume to identify genuine common ground
6. Fill in **only** the `[PERSONAL CONNECTION — CHANGE THIS]` section in `workspace/template.md` with a personalized 1–2 sentence connection based on what you found
7. Present the drafted message to the user for review

## Critical Rule: Do Not Modify the Template

The message in `workspace/template.md` must be used **exactly as written** — do not reword, reorder, or change any part of it **except** the `[PERSONAL CONNECTION — CHANGE THIS]` block. Replace only that placeholder with the personalized connection you found. Everything else stays verbatim.

## Example Prompts
- "Reach out to John Smith at Sequoia Capital"
- "Find VCs at a16z who focus on AI and draft messages for the top 3"
- "Target alumni from [school] who work in fintech"
- "Find product managers at Stripe and draft outreach for 5 of them"
