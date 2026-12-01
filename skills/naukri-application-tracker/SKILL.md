---
name: naukri-application-tracker
description: Track every Naukri.com application end to end. Reads the "Applied jobs" / application status pages, records each job's status changes (applied, viewed by recruiter, shortlisted, rejected, no response), keeps one Excel log shared with the auto-apply skills, and lists which applications need a follow-up or are stale. Use when the user says "naukri application status", "track my naukri applications", "which naukri jobs viewed my application", or wants a weekly job-search report.
---

# Naukri Application Tracker

## Inputs
- Signed-in Naukri session in the browser.
- Log: `~/Downloads/job_autoapply_log.xlsx` (shared with naukri-job-autoapply and linkedin-indeed-job-autoapply). Created with columns if missing: Date Applied, Platform, Job Title, Company, Job Link, Status, Status Date, Recruiter, Next Action.

## Workflow
1. Open a dedicated tab at Naukri's applied-jobs / application status page (find by visible text, e.g. "Applies", "Application status").
2. For each application from the last 60 days collect: title, company, applied date, current status text (Applied / Application viewed / Recruiter actions / Not shortlisted / Shortlisted), link.
3. **Merge into the log**: match on job link (fallback company + title). Add new rows; when the status changed, update Status + Status Date and keep the old status in a "History" column.
4. **Next action** rules:
   - Viewed, no update in 5+ days: follow-up candidate (find recruiter via message thread or company page).
   - Shortlisted: prepare with interview-prep skills; flag top of report.
   - Applied 21+ days, never viewed: mark stale.
   - Rejected: record, no action.
5. **Report**: counts by status, view rate (viewed / applied), shortlist rate, top 5 follow-ups with links, stale count. Compare with last report if present.

## Notes
- Read-only on Naukri. Messaging recruiters is done by naukri-recruiter-inbox-triage with approval.
- Close the Excel file before writing; if locked, write `job_autoapply_log.pending.xlsx` and say so.
