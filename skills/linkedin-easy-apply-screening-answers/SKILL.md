---
name: linkedin-easy-apply-screening-answers
description: Build and maintain a reusable answer bank for LinkedIn Easy Apply (and Indeed/Naukri) screening questions - notice period, expected and current CTC, years of experience per skill, relocation, work authorization, onsite/hybrid, start date, portfolio/GitHub links, short "why this role" answers. Answers come from the user's resume and the user's own one-time inputs; the auto-apply skills read the bank so forms stop stalling on questions. Use when the user says "screening questions", "easy apply keeps asking salary/notice period", "set up my application answers", or when an auto-apply run left drafts because of unanswered questions.
---

# LinkedIn Easy Apply Screening Answers

Most Easy Apply forms that stall do so on the same 15-20 questions. Answer them once, truthfully, and reuse.

## Bank file
`~/.job-answers.yaml` (private, never committed or uploaded). Structure:
```yaml
profile:
  total_experience_years: 3
  notice_period_days: 30          # or "immediate"
  current_ctc_lpa: null           # user fills; null = flag instead of answer
  expected_ctc_lpa: null
  current_city: Pune
  willing_to_relocate: true
  preferred_work_mode: [hybrid, remote, onsite]
  work_authorization_india: true
  needs_sponsorship: false
  links: {github: "", portfolio: "", linkedin: ""}
skills_years:                     # from resume only
  java: 3
  spring boot: 3
  microservices: 3
  kafka: 2
  aws: 2
free_text:
  why_this_role: "<2-3 sentence template with {company} and {role}>"
  summary_60_words: "<from resume>"
policy:
  unknown_skill_years: 0          # answer 0 rather than guess
  never_answer: [gender, religion, caste, disability, date_of_birth]  # leave to user
```

## Setup workflow
1. Read the newest resume PDF in `~/Downloads/`. Prefill experience, city, skills_years (sum of dated roles that used each skill), links.
2. Ask the user once only for what the resume cannot answer: notice period, current and expected CTC, relocation, work mode. Leave null if declined.
3. Show the whole bank for confirmation, then write it.

## Harvest workflow (after an auto-apply run)
1. Open each saved-draft application LinkedIn kept (Jobs > My jobs > In progress / Saved applications).
2. Record every question text, type (number/select/text/radio) and options into `~/.job-answers-unmatched.yaml`.
3. Map each to a bank key (fuzzy match: "How many years of work experience do you have with Spring Boot?" -> skills_years["spring boot"]). Ask the user only for genuinely new keys.

## Answering rules (used by auto-apply skills)
- Numeric years: integer from skills_years; unknown skill -> policy.unknown_skill_years and flag.
- Salary fields: bank value in the unit the form asks (LPA, INR, per month). Null -> stop and flag; never invent.
- Yes/No eligibility: answer only from bank booleans.
- Free text: fill the template with company and role, max 3 sentences, no invented achievements.
- Any question in never_answer or not mappable -> leave the application as a draft and list it.
- Never click final submit; the auto-apply skill's batch approval still applies.
