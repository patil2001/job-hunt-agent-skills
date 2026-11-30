---
name: naukri-recruiter-inbox-triage
description: Triage Naukri.com recruiter messages, NVites (job invites) and recruiter actions in one pass. Scores each invite against the user's target role, experience, location and salary, drafts short replies for the good ones, and lists the rest to ignore. Sends nothing without approval. Use when the user says "check naukri messages", "naukri recruiter inbox", "naukri nvites", "reply to naukri recruiters", or wants a daily summary of Naukri recruiter interest.
---

# Naukri Recruiter Inbox Triage

## Inputs
- Signed-in browser session on naukri.com (the user signs in; never handle credentials).
- Target: role keywords, experience, preferred cities, expected CTC, notice period (read from the Naukri profile's career section if not given).
- Resume facts from the newest resume PDF in `~/Downloads/`.

## Where things live on Naukri
- Recruiter messages: `https://www.naukri.com/mnjuser/inbox`
- Job invites (NVites): inbox "Invites" filter or recommended-jobs page.
- Recruiter actions (profile views, resume downloads): profile/homepage "Recruiter actions".
Layouts change; locate sections with `find` by visible text, not fixed selectors.

## Workflow
1. Open a dedicated tab. Collect every unread message/invite from the last 7 days: recruiter, company or consultancy, role, location, experience range, CTC if shown, message text, link.
2. **Score 0-100**: role keyword match 35, experience range contains user YOE 25, location preferred or remote 15, direct employer (not consultancy) 10, CTC shown and at or above expected 10, sent < 48h 5.
3. **Bucket**: Reply (70+), Maybe (50-69), Ignore (< 50 or role mismatch, e.g. frontend/support for a backend profile).
4. **Draft replies** for Reply, 60-90 words, only from resume facts: interest line, 2 matching skills with one metric, YOE, notice period, current location, ask for JD/CTC range if missing.
5. **Present** a table (company, role, score, bucket, link) plus drafts. Wait for explicit approval per message before sending.
6. **Send** approved replies from the Naukri message box; confirm each shows as sent.
7. Log to `~/naukri_inbox_log.csv` (date, company, role, score, bucket, replied) and skip logged messages next run.

## Rules
- Never share phone/email in a reply unless the user approves that specific message.
- Never accept interview slots, salary numbers or notice-period terms on the user's behalf.
- Flag likely scams (fees, "registration charge", WhatsApp/Telegram-only contact, personal Gmail with no company) as Ignore with the reason.
