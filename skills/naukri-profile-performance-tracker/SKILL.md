---
name: naukri-profile-performance-tracker
description: Track how a Naukri.com profile performs over time - search appearances, recruiter actions (views, resume downloads, messages), profile completeness and last-updated date. Logs a daily snapshot, shows the trend, and ties changes to profile edits so the user sees which headline, key-skill or resume change actually raised recruiter interest. Use when the user says "naukri profile stats", "naukri search appearances", "is my naukri profile working", "track naukri performance", or after running naukri-profile-optimizer.
---

# Naukri Profile Performance Tracker

Read-only: never edits the profile. Edits go through `naukri-profile-optimizer`, uploads through `naukri-daily-resume-refresh`.

## Inputs
- Signed-in Naukri session in the browser.
- Log: `~/naukri_performance.csv` (created on first run).
- Edit history: `~/naukri_refresh_log.csv` and notes from optimizer runs.

## Workflow
1. Open a dedicated tab at `https://www.naukri.com/mnjuser/homepage`. With `find` / page text, read the profile performance card: search appearances, recruiter actions, and the detail view if offered (companies and keywords recruiters searched).
2. Also read profile completeness %, "Last updated" date, current resume file name, resume headline, count of key skills.
3. Capture "searched for" keywords recruiters used to find the profile when Naukri shows them. These are the highest-signal keywords: keep them in headline and key skills.
4. Append one row per day to `~/naukri_performance.csv`: date, appearances, recruiter_actions, completeness, last_updated, headline_hash, key_skill_count, resume_file, top_search_keywords.
5. **Attribution**: when headline_hash, key_skill_count or resume_file changes, mark an edit event. Report the 7-day average of appearances and actions before vs after each edit.
6. **Report**: today's numbers, 7/30-day trend, best and worst edit by effect, and 3 concrete suggestions (e.g. "recruiters searched 'Spring Boot Microservices' 14 times; headline lacks 'Microservices'").
7. Optional: chart the trend with matplotlib to `~/naukri_performance.png`.

## Notes
- Naukri numbers lag up to a day and windows differ; compare like with like.
- Needs 7+ daily rows before attribution means anything; say so instead of over-reading noise.
