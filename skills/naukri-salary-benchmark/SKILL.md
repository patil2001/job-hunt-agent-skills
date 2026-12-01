---
name: naukri-salary-benchmark
description: Benchmark salary for a role on Naukri.com using fresh postings that disclose CTC, filtered to the user's role, experience and city. Produces median and percentile ranges, splits by company type (product, service, startup, MNC), and recommends an expected-CTC value for the Naukri profile that does not hide the user from salary-filtered recruiter searches. Use when the user says "naukri salary", "what CTC should I ask", "expected salary for java developer 3 years", or "set expected salary on naukri".
---

# Naukri Salary Benchmark

## Inputs
- Role keywords, years of experience, cities. Current CTC (optional, only if the user shares it).
- Browser on naukri.com (job search works signed in or out).

## Workflow
1. Open a dedicated tab. Search the role with experience filter = user YOE (±1) per city, last 30 days, sorted by date.
2. Collect up to 200 postings that show a salary range (skip "Not disclosed"). Record min/max LPA, company, city, experience range, and company type (product / IT services / startup / GCC-MNC) from the company name or page.
3. Use the midpoint per posting. Drop outliers (top/bottom 5%).
4. **Output**:
   - P25 / median / P75 LPA overall and per city and company type.
   - Range at exactly the user's YOE.
   - Recommended expected CTC: median for the user's YOE and target company type, rounded to 0.5 LPA. If current CTC is given, also show the % hike it implies (typical switch: 30-50%).
   - Profile setting advice: keep expected CTC realistic; a very high value removes the profile from recruiter searches with a salary cap, and 0 or blank hides it from salary-filtered searches.
5. Save the table to `~/naukri_salary_<role>_<date>.csv`.

## Notes
- Disclosed ranges skew lower than real offers at product companies; say so.
- This skill gives market data, not financial advice; the user decides the number.
- Does not edit the profile; the user or naukri-profile-optimizer applies changes.
