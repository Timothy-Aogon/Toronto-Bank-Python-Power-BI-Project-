# Toronto Bank - Loan Approval Analysis

## Business Question

A Toronto bank wanted to understand what's driving loan approval decisions across its
applicant pool, partly to make sure the process is fair and consistent, and partly to
see if the bank is being too conservative (rejecting people who'd likely repay) or too
loose (approving risky applicants) in specific segments.

**Core question:** What factors most strongly predict loan approval, and are there any
applicant segments where the bank might be over- or under-approving relative to their
actual risk profile?

This was explored through four sub-questions:
1. What's the baseline approval rate?
2. Does credit score meaningfully predict approval?
3. Does income matter independently of credit score?
4. Does loan purpose affect approval, and does prior default history still matter for
   applicants who currently look creditworthy?

---

## Data & Cleaning

The dataset contained 512 loan applications across 14 fields (credit score, income,
employment status, loan purpose, previous default history, approval outcome, and more).
Cleaning addressed several real-world data quality issues:

- **Inconsistent formatting**: currency columns (`AnnualIncome`, `LoanAmount`) mixed
  `$`/comma-formatted text with plain numbers; text fields had inconsistent casing
  (`Employed` vs. `employed` vs. `EMPLOYED`)
- **Hidden missing values**: several columns recorded "no data" inconsistently — as a
  true blank, or as literal text like `"unknown"`, `"-"`. Standardizing these more than
  doubled the visible missing-value count in some columns (e.g. `AnnualIncome`: 15 → 25),
  since pandas doesn't recognize arbitrary text as missing by default.
- **Overlapping categories**: `LoanPurpose` had `"car loan"` and `"auto loan"` recorded
  as separate categories for the same thing; `Province` had `"on"` and `"ontario"`.
  Both were merged.
- **Invalid values**: `Age` (-1, 130) and `CreditScore` (0, 999) contained
  data-entry errors outside any realistic range. These were treated as missing rather
  than capped or guessed at, since there was no reliable way to infer the true value.
- **Hidden duplicates**: 12 applications were exact duplicates of other applications,
  but each had a unique `ApplicantID` — meaning a naive duplicate check (comparing all
  columns, ID included) would have missed them entirely. Removing IDs from the
  comparison surfaced them; 512 rows → 500 after deduplication.
- **Mixed date formats**: `ApplicationDate` mixed three different formats
  (`YYYY-MM-DD`, `MM/DD/YYYY`, `DD-Mon-YYYY`) in the same column, resolved using
  pandas' `format="mixed"` parsing.

---

## Insights

### 1. Credit score strongly predicts approval
Denial rate nearly **doubles** for applicants with credit scores below 600 (29.6%)
compared to those above 700 (16.4%), while approval rises steadily from 51.9% to 66.2%
across the same range. This is the single clearest, most consistent driver of approval
outcomes in the dataset, a consistent rise throughout all three credit tiers, not just a
weak correlation, even though a majority of applicants are approved in every tier.

### 2. Income adds a smaller, less consistent effect
Within the mid credit tier (600-700), applicants earning $50k-80k had a notably higher
approval rate (71.4%, n=84) than those earning under $50k (53.6%, n=97). This suggests that
income does provide some lift beyond credit score alone. However, this gap narrows
substantially in the top credit tier (700+), where income appears to matter much less
once an applicant's credit is already strong. The high-income bracket ($80k+) had too
few applicants per credit tier (11-15) to draw reliable conclusions about high earners
specifically. This limitation is worth flagging rather than over-interpreting.

### 3. Prior default history matters most in the middle — and appears to reverse at the top
Applicants with a prior default in the 600-700 credit tier are approved noticeably less
often (47.8%) than those without one (62.0%), which is the expected pattern. But in the 700+
tier, the relationship flips: applicants *with* a prior default were approved more often
(78.6%) than those without (64.2%). This suggests the bank's current process may already
be implicitly "forgiving" past defaults for applicants who have since rebuilt strong
credit. This is an interesting finding worth validating with more data, given the smaller
sample size (n=28) in that segment.

### 4. Loan purpose affects approval — and not just in the direction you'd expect
Wedding loans are denied at the highest rate of any category (31.6%), a real outlier
compared to every other purpose, which cluster around 19-21% denial. Medical loans, by
contrast, have the highest approval rate (70.8%) and by far the lowest pending rate
(7.6%), suggesting these applications may be processed with more urgency or treated as
lower-risk, essential borrowing. Because loan purpose isn't a direct measure of
repayment risk the way credit score is, this pattern is worth a closer look from the
bank's risk team — is it backed by real repayment data, or is it more of an assumption
built into the process?

---

## Recommendations

- **Investigate the credit-score-default interaction further.** Since prior default
  appears to be forgiven at high credit tiers but heavily penalized at mid tiers, the
  bank should confirm whether this is an intentional part of its underwriting policy or
  an unintended side effect — and gather more data on the 700+/prior-default segment
  (currently only 28 applicants) before treating it as a confirmed pattern.

- **Review why wedding loans are denied at a higher rate than other discretionary
  purposes.** If this isn't backed by actual repayment/default data specific to loan
  purpose, it may reflect an assumption baked into the process rather than a
  risk-justified policy, thus worth a fairness review.

- **Consider whether income should carry more weight in the mid credit tier**, where it
  shows a real, defensible effect on approval, while avoiding overcorrecting based on
  the high-income segment, where the sample size is currently too small to act on with
  confidence.

---

## Methodology Notes

- Analysis performed in Python (pandas) for cleaning and exploration, with the cleaned
  dataset visualized in Power BI.
- Percentages are reported alongside sample sizes throughout this analysis, since small
  subgroups (particularly under n≈20) can produce misleadingly large percentage swings.
  Any finding based on a small sample is explicitly flagged rather than presented at
  face value.
- This is exploratory/diagnostic analysis — it identifies associations between factors
  and approval outcomes, not causal proof of *why* the bank's process behaves this way.

## Files
- `cleaned_loan_applications.csv` — cleaned dataset
- `Toronto_Bank_Dashboard.pbix` — Power BI dashboard
- Analysis notebook — full step-by-step cleaning and exploration process
