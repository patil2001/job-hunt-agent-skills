---
name: naukri-job-alert-manager
description: Create, audit and prune Naukri.com job alerts so the daily alert emails only contain roles that fit the user's target (role keywords, experience band, cities, salary, freshness). Removes noisy or duplicate alerts, creates tight ones, and reports what each alert will match. Use when the user says "set up naukri job alerts", "naukri alerts are spam", "clean my naukri alerts", or "naukri email digest".
---

# Naukri Job Alert Manager

## Inputs
- Signed-in Naukri session in the browser.
- Target: role keywords, experience (e.g. 2-4 years), up to 5 cities + remote, minimum salary, industries to exclude.

## Workflow
1. Open a dedicated tab at the job-alerts page (Naukri settings / "Job alerts"; find by visible text).
2. **Audit existing alerts**: keywords, location, experience, salary, frequency. Flag: duplicates, too broad (single generic word like "developer"), experience band that excludes the user, off-target roles.
3. **Propose a tight set** (3-5 alerts), one per distinct search intent, e.g.:
   - "Java Spring Boot Developer" | 2-4 yrs | Pune, Bangalore, Hyderabad | daily
   - "Backend Developer Java Microservices" | 2-4 yrs | Remote | daily
   - "Java Kafka AWS" | 2-5 yrs | top cities | daily
4. **Preview**: for each proposed alert, run the equivalent Naukri search (last 1 day) and show count + 5 sample titles so the user sees the signal quality.
5. On approval: delete flagged alerts and create the new ones. Never change account email, notification channels or privacy settings.
6. Report the final alert list and expected daily volume.

## Rules
- Changing alerts is a settings change: show the full before/after list and wait for a yes.
- Keep total alerts small; more alerts = more noise, not more callbacks.
