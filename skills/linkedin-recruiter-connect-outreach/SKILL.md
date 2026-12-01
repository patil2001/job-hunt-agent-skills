---
name: linkedin-recruiter-connect-outreach
description: Find technical recruiters and hiring managers at companies that currently have matching LinkedIn job openings, then draft short personalized connection notes (300 characters max) tied to a specific open role. Previews the batch, sends only approved invites, respects weekly invite limits, and logs everyone contacted to avoid repeats. Use when the user says "connect with recruiters on linkedin", "linkedin outreach", "message hiring managers", or "linkedin connection notes".
---

# LinkedIn Recruiter Connect Outreach

## Inputs
- Signed-in LinkedIn session in the browser.
- Target role, cities, and a source list of open jobs (from linkedin-indeed-job-autoapply results, the job log, or a fresh LinkedIn job search).
- Resume facts (newest resume PDF in `~/Downloads/`).
- Log: `~/linkedin_outreach_log.csv`.

## Workflow
1. Open a dedicated tab. For each target company with a matching open role (max 15 companies per run):
   - Job page: note "Meet the hiring team" / job poster if shown (best contact).
   - Else People search: `"<company>" (technical recruiter OR talent acquisition OR engineering manager)` filtered to the user's country.
2. Pick at most 2 people per company: job poster first, then a technical recruiter, then the engineering manager of the relevant team. Skip anyone in the log in the last 90 days.
3. **Draft a note** (<= 300 chars) per person: role + job link context, one matching proof point with a number from the resume, one ask.
   Example: "Hi Priya, I saw the Java Backend Engineer opening at Acme. I build Spring Boot microservices at Amdocs (Kafka, AWS, 3 yrs; cut API latency 40%). Applied today - would value connecting."
4. **Preview** the batch: name, title, company, role, note. Wait for explicit approval; the user may edit any note.
5. Send approved invites one at a time with a 20-60s gap. Stop at 20 invites per day / 80 per week (LinkedIn limits) or on any "invitation limit" or verification prompt.
6. Log: date, name, profile URL, company, role, note, status. Next run: report acceptances and suggest a follow-up message (approval needed again).

## Rules
- No InMail spend, no Premium purchases, no auto-follow-ups without approval.
- Never claim skills or results not in the resume. Never message the same person twice in 90 days.
