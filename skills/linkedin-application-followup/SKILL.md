---
name: linkedin-application-followup
description: Follow up on LinkedIn job applications. Reads the applied-jobs list (and the shared job log), finds applications 3-10 days old with no response, identifies the job poster or a relevant recruiter, and drafts a short follow-up message per application. Sends only approved messages and logs them so nobody is contacted twice. Use when the user says "follow up on my applications", "linkedin follow up", "message the job poster", or after an auto-apply batch.
---

# LinkedIn Application Follow-up

## Inputs
- Signed-in LinkedIn session.
- LinkedIn "My jobs > Applied" list and `~/Downloads/job_autoapply_log.xlsx`.
- Resume facts from the newest resume PDF.
- Log: `~/linkedin_followup_log.csv`.

## Workflow
1. Open a dedicated tab at My jobs > Applied. Collect applications with applied date, status ("Application viewed", "Resume downloaded", none), job link.
2. Select candidates: applied 3-10 days ago, not rejected, not already followed up (log). Prioritize "viewed"/"downloaded" ones.
3. For each, open the job: get the job poster from "Meet the hiring team". If none, find a technical recruiter at the company (People search). If already connected, plan a message; otherwise a connection note (<= 300 chars).
4. **Draft** (<= 500 chars for messages): role + date applied, one matching resume proof point with a number, availability/notice period, polite ask. No attachments, no pressure.
5. **Preview** all drafts with job links; wait for explicit approval per message.
6. Send approved ones with 30-60s gaps, max 15 per day. Stop on any limit or verification prompt.
7. Log: date, job, person, channel, text. Update the job log's Next Action column.

## Rules
- One follow-up per application. Never message more than one person per company per week.
- Never invent experience; never share phone/email unless the user approves that message.
