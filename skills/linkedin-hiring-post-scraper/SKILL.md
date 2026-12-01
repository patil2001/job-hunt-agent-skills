---
name: linkedin-hiring-post-scraper
description: Find "we're hiring" posts in the LinkedIn feed and post search (not formal job listings) for the user's target role and location, extract role, company, experience, contact method (email, form, DM, comment) and posting time, score them for fit, and save them to Excel. Many roles are shared this way days before or instead of a job listing. Use when the user says "linkedin hiring posts", "find hiring posts", "jobs posted in linkedin feed", or "hidden linkedin jobs".
---

# LinkedIn Hiring Post Scraper

## Inputs
- Signed-in LinkedIn session in the browser.
- Role keywords, experience band, cities. Default: Java / Spring Boot backend, 2-4 years, India.

## Workflow
1. Open a dedicated tab. Run LinkedIn post search (Content filter, "Past 24 hours" or "Past week", sorted Latest) for each query:
   - `hiring java developer`, `hiring "spring boot"`, `#hiring java backend`, `looking for java developer <city>`, `immediate joiner java`.
2. Scroll each result page in steps (max ~50 posts per query). For each post capture: author, author title, company, post time, text, links, and email addresses written in the post.
3. **Parse**: role title, experience ("2-4 yrs"), location/remote, stack keywords, how to apply (email / Google Form / careers link / "DM me" / "comment interested").
4. **Filter**: drop posts that are reposts older than the window, require 5+ years, are for other stacks, or are from job-fee or training-institute accounts (scam/spam markers: "pay", "registration fee", "training + placement").
5. **Score 0-100**: stack match 35, experience fit 25, freshness 20, location fit 10, direct contact (email/author is hiring manager) 10.
6. Save to `~/Downloads/linkedin_hiring_posts_<date>.xlsx` sorted by score, with post URL.
7. Hand off: email contacts can go to recruiter-cold-email (approval-gated); "DM me" posts to linkedin-recruiter-connect-outreach. This skill sends nothing.

## Notes
- Scroll slowly and stop on any LinkedIn verification prompt; tell the user.
- Emails in posts are public business contacts; still use them only for this one application.
