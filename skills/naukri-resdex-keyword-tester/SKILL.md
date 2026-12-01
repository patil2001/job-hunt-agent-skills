---
name: naukri-resdex-keyword-tester
description: Test how a Naukri.com profile ranks for the keywords recruiters actually search. Runs the target keyword combinations through Naukri job search and the profile's own "search appearances" data, compares them with the profile headline and key skills, and reports which keywords are covered, weak or missing, with exact headline and key-skill edits. Use when the user says "naukri keyword test", "why am I not showing up on naukri", "resdex ranking", "which keywords should my naukri profile have", or before running naukri-profile-optimizer.
---

# Naukri Resdex Keyword Tester

Recruiters find candidates in Resdex by typing keyword strings ("java spring boot microservices", "backend developer kafka"). The candidate cannot run Resdex, but can measure the keyword demand and check their own coverage.

## Inputs
- Signed-in Naukri session in the browser (user signs in; never handle credentials).
- Target role, years of experience, cities (default: read from the profile's career section).

## Workflow
1. Open a dedicated tab. Read the profile: resume headline, key skills, IT skills, profile summary, designation.
2. **Build the keyword set** (20-40 strings): role titles (Java Developer, Backend Developer, Spring Boot Developer, Software Engineer Java), stack combos (Java + Spring Boot + Microservices, + Kafka, + AWS), and seniority words used at the user's level. Add the "searched for" keywords shown on the Naukri homepage performance card if available.
3. **Measure demand**: for each string, run Naukri job search filtered to the user's experience and cities, last 7 days; record result count. High posting count = high recruiter search volume.
4. **Measure coverage** per string: exact phrase in headline (3 pts), in key skills (2), in summary or employment text (1). Max 6.
5. **Score**: priority = demand rank x (6 - coverage). Sort descending.
6. **Report** a table: keyword, postings (7d), coverage, priority, and the fix ("add 'Microservices' to headline; add 'Spring Boot Microservices' as key skill"). Only suggest keywords the resume backs up; list the rest as skill gaps.
7. Hand approved edits to `naukri-profile-optimizer`; this skill does not edit the profile.

## Notes
- Use Naukri's canonical skill spellings from the key-skill autocomplete.
- Re-run weekly; keyword demand shifts.
