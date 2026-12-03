# WTM Buildathon: Quebec benefits screener

A bilingual (FR/EN) screener that tells low-income households and newcomers in Quebec which federal and Quebec benefits they can likely get, and what to do next.

## The three focus points

- **The need:** many eligible households never claim benefits. Rules are spread across canada.ca, Revenu Québec and Québec.ca, and most depend on filing a tax return.
- **The audience:** low-income households and newcomers living in Quebec, mostly on a phone, wary of sharing personal data.
- **The solution:** 12 plain questions, 10 programs (5 federal, 5 Quebec), a Likely / Maybe / Not likely answer with the reason, and up to 3 steps to apply with the official link. No account, nothing stored.

## Run it

Open `index.html` in any browser. It is one self-contained file with no build step and no backend. The home screen has demo buttons for the three personas (Amina, Jean, Sofia).

Eligibility rules are the `P` array in the script; each program has an `ev(answers)` function returning `L`, `M` or `N` with a one-line reason in both languages.
