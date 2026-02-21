# How to Use the LinkedIn Cold Outreach Tool

## Requirements

This tool runs inside **Claude Code** and uses the **Playwright MCP** for browser automation. No manual installation needed — Playwright MCP is fetched automatically via `npx` when you open the project.

If you don't have Claude Code installed: https://claude.ai/code

---

## First-Time Setup

Fill in the two files in the `workspace/` folder before your first run:

1. **`credentials.md`** — Add your LinkedIn email and password
2. **`template.md`** — Customize the base outreach message with your name, school/company, role, and area of interest. Only the `[PERSONAL CONNECTION — CHANGE THIS]` block will be swapped out per recipient — everything else stays fixed.

---

## Providing Your Resume

You don't need a separate resume file. When you start a session, just **attach or drag your resume PDF** into the Claude Code chat. Claude will read it directly and use your background to find genuine common ground with your targets.

---

## Running the Bot

1. Open this project in Claude Code
2. Attach your resume PDF to the chat (drag and drop or use the attachment button)
3. Tell Claude your target — a specific person, a company, or an industry/role
4. Claude will:
   - Log into LinkedIn using your credentials from `credentials.md`
   - Find and visit the relevant profile(s)
   - Extract: name, headline, current role, past experience, education, and skills
   - Compare against your resume to surface genuine common ground
   - Draft a personalized message using `template.md` as the base, filling in only the personal connection block
5. Review the draft and approve it or request edits

---

## Example Prompts

- "Reach out to Jane Doe at Andreessen Horowitz"
- "Find VCs at Sequoia who focus on AI and draft messages for the top 3"
- "Target alumni from [your school] who work in fintech"
- "Find product managers at Stripe and draft outreach for 5 of them"

---

## Tips

- Attach your resume at the start of every session so Claude has your full background
- The more detailed your resume, the better Claude can find real connections
- Keep your template honest and concise — shorter messages get more replies
- Review every draft before sending; Claude personalizes the connection but you know your voice best
