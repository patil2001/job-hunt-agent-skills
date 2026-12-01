---
name: linkedin-content-planner
description: Plan and draft LinkedIn posts that raise a job seeker's profile views and recruiter search appearances. Mines the user's real projects and resume for post topics, checks what technical posts in the target niche get engagement, produces a 2-4 week calendar with drafts (hooks, structure, hashtags), and publishes only approved posts. Use when the user says "linkedin posts", "what should I post on linkedin", "linkedin content plan", "grow my linkedin", or "personal branding for job search".
---

# LinkedIn Content Planner

## Inputs
- Resume PDF and any project READMEs / GitHub repos the user points to.
- Target role (e.g. Java backend) and audience (recruiters, engineering managers).
- Signed-in LinkedIn session for research and optional publishing.

## Workflow
1. **Topic mine**: list 10-15 post ideas only from real work: a bug and its fix, a performance win with numbers, an architecture decision, a tool learned, an open-source contribution, a lesson from interviews. Tag each with the keywords recruiters search (Spring Boot, Kafka, Microservices, AWS).
2. **Niche research**: LinkedIn post search for the target topics (past month, top match). Note formats that work: short story + lesson, numbered lessons, code snippet image, before/after metrics. Note typical length and hashtag count.
3. **Calendar**: 2-3 posts per week for 2-4 weeks, Tue-Thu 8-10 AM IST. Mix: 50% technical lesson, 25% project/result, 25% learning/community.
4. **Draft** each post: hook line (<= 12 words), 4-8 short lines, one concrete number or code detail, a question to close, 3-5 hashtags. 120-250 words. No invented achievements, no employer confidential details.
5. **Profile alignment**: suggest Featured section items and headline tweaks that match the posts' keywords.
6. **Publish (optional)**: only with explicit approval per post, at the scheduled time; confirm the live post URL.
7. After 7 days, read impressions/profile views for each post and update the plan toward what worked.

## Rules
- Publishing is public: always preview the exact text and wait for a yes.
- Never post about the current employer's internal systems, clients or numbers without the user confirming it is allowed.
