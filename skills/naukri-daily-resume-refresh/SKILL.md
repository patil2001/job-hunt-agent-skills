---
name: naukri-daily-resume-refresh
description: Keep a Naukri.com profile at the top of recruiter Resdex searches by re-uploading a keyword-aligned resume PDF every day. Before each upload it checks the PDF against the live Naukri profile (headline, key skills, IT skills) and current Naukri JDs, flags mismatches, and only uploads a version consistent with the profile. Use when the user says "refresh my naukri resume", "upload resume to naukri daily", "naukri daily update", "keep naukri profile active", or schedules a daily Naukri refresh.
---

# Naukri Daily Resume Refresh

Naukri ranks recently updated profiles higher in Resdex ("Active in last 1 day"). Re-uploading the resume is the cheapest daily update. A resume that disagrees with the profile hurts more than it helps, so every run checks first.

## Inputs
- Resume PDF: newest `*.pdf` in `~/Downloads/` whose name contains "resume" or the user's name (ask once if ambiguous, remember the choice).
- Live profile: `https://www.naukri.com/mnjuser/profile` in a browser the user is already signed in to. Never sign in, sign out or change credentials for the user.
- Optional: keyword list from `naukri-profile-optimizer` or `jobhunt scrape --sites naukri --keywords-report`.

## Workflow
1. **Isolate.** Open a new tab for this run; never reuse a tab you did not create.
2. **Read the profile.** Capture resume headline, key skills, IT skills, total experience, notice period, current designation, and the "Profile last updated" date.
3. **Read the PDF.** Extract text. Pull title line, years of experience, skills list, current company/designation.
4. **Consistency check (hard gate).** Do not upload if:
   - Experience in PDF differs from profile by more than 6 months.
   - Current designation/company differs.
   - Any of the top 10 profile key skills is absent from the PDF.
   - PDF > 2 MB or not PDF/DOC/DOCX (Naukri limit).
   Report the mismatch and the exact fix ("add 'Kafka' to Skills line"). Never add invented skills to the PDF; if the user keeps a LaTeX/DOCX master, propose the edit there and regenerate.
5. **Freshness keyword check (advisory).** Compare PDF skills with the top 20 Naukri JD keywords for the target role. List keywords that appear in JDs and in the user's real experience but are missing from the PDF.
6. **Upload.** On the profile page locate the resume section's "Update resume" file input with `find` (never pixel clicks) and upload the PDF. Naukri saves immediately; confirm the new file name and "Uploaded on <today>".
7. **Optional micro-update.** If the user opted in, re-save the resume headline unchanged (counts as a profile update). Never change wording without approval.
8. **Log.** Append to `~/naukri_refresh_log.csv`: date, file name, checks passed/failed, keywords missing, upload status.

## Schedule
Run once each morning (recruiters search heavily 9-11 AM IST), e.g. Claude Code `/schedule` at 08:30 IST. Unattended runs still obey the consistency gate: if it fails, do not upload; report.

## Safety
- Uploading replaces the resume recruiters download. On the very first run show the file name and ask for a yes.
- Never fabricate experience, skills or metrics. Never touch salary, notice period or contact fields.
