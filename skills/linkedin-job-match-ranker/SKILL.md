---
name: linkedin-job-match-ranker
description: Rank LinkedIn job search results by how likely the user is to get a callback, directly in the browser. Collects fresh listings for the target search, reads each job description, and scores freshness, skill match, experience fit, seniority, Easy Apply, applicant count and salary shown, then outputs a ranked Excel shortlist to apply to first. Use when the user says "rank linkedin jobs", "which linkedin jobs should I apply to", "best matching jobs on linkedin", or before an auto-apply run.
---

# LinkedIn Job Match Ranker

Same callback model as the `jobhunt` CLI in this repo, run inside a signed-in LinkedIn session.

## Inputs
- Signed-in LinkedIn session.
- Search: role keywords, location, date window (default past 24h), Easy Apply on/off.
- Profile: skills list and years of experience (from the resume PDF if not given).

## Workflow
1. Open a dedicated tab. Run the LinkedIn job search with the filters. Collect up to 100 listings (title, company, location, posted time, applicant count, Easy Apply flag, job ID).
2. For each job read the description (job view page). Extract required years (first "N+ years" / "N-M years"), skills mentioned, salary if shown.
3. **Score (max 100 + 5)**:
   | Signal | Points |
   |---|---|
   | Posted < 24h (72h: 20, 7d: 10) | 30 |
   | Share of the user's skills found (word-bounded match) | 30 |
   | Min years <= user years (+1: 8, else 0) | 15 |
   | Title not Senior/Lead/Principal/Staff/Architect | 10 |
   | Easy Apply | 5 |
   | Salary shown | 5 |
   | Under 50 applicants (bonus) | 5 |
4. Drop jobs already in `~/Downloads/job_autoapply_log.xlsx`.
5. Save `~/Downloads/linkedin_ranked_<date>.xlsx` sorted by score with matched skills, missing skills and the per-signal breakdown. Print the top 15.
6. Hand the shortlist to linkedin-indeed-job-autoapply; this skill applies to nothing.

## Notes
- Read pages at a human pace; stop on any verification prompt.
- Missing-skill counts across the top 30 are a learning list: report the 5 most common gaps.
