<div align="center">

# 🏦 Toronto Bank
### Loan Approval Analysis

**What actually drives loan approval, and is the bank too strict or too loose in certain segments?**
A Python and Power BI analysis of 500 loan applications.

![Python](https://img.shields.io/badge/Python-pandas-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

[Dashboard](#-dashboard) · [Insights](#-insights) · [Recommendations](#-recommendations) · [Data Cleaning](#-data--cleaning) · [Repository](#-repository-structure)

</div>

---

## 📊 Dashboard

![Toronto Bank dashboard](images/dashboard.png)

> A PDF export is in [`Toronto_Bank_Dashboard.pdf`](Toronto%20Bank%20Project/Toronto_Bank_Dashboard.pdf), and the Power BI template is [`Toronto_Bank_Dashboard.pbit`](Toronto%20Bank%20Project/Toronto_Bank_Dashboard.pbit).

## 🎯 At a Glance

| Applications | Approval rate | Approval rate (excl. pending) |
|:---:|:---:|:---:|
| **500** | **61.40%** | **74.88%** |

## ❓ Business Question

A Toronto bank wanted to understand what drives loan approval decisions across its applicant pool. The aim was partly to make sure the process is fair and consistent, and partly to see whether the bank is too conservative (rejecting people who would likely repay) or too loose (approving risky applicants) in specific segments.

**Core question:** What factors most strongly predict loan approval, and are there applicant segments where the bank may be over- or under-approving relative to their actual risk profile?

This was explored through four sub-questions:

1. What is the baseline approval rate?
2. Does credit score meaningfully predict approval?
3. Does income matter independently of credit score?
4. Does loan purpose affect approval, and does prior default history still matter for applicants who currently look creditworthy?

## 💡 Insights

### 1. Credit score strongly predicts approval
Denial rate nearly **doubles** for applicants with credit scores below 600 (29.6%) compared to those above 700 (16.4%), while approval rises steadily from 51.9% to 66.2% across the same range. It is the single clearest and most consistent driver of approval in the dataset, with a steady rise across all three credit tiers.

### 2. Income adds a smaller, less consistent effect
Within the mid credit tier (600–700), applicants earning $50k–80k had a notably higher approval rate (71.4%, n=84) than those earning under $50k (53.6%, n=97), so income gives some lift beyond credit score. The gap narrows substantially in the 700+ tier. The $80k+ bracket had too few applicants per tier (11–15) to draw reliable conclusions, so that limitation is flagged rather than over-interpreted.

### 3. Prior default matters most in the middle, and appears to reverse at the top
In the 600–700 tier, applicants with a prior default are approved less often (47.8%) than those without (62.0%), as expected. In the 700+ tier the pattern flips: applicants *with* a prior default were approved more often (78.6%) than those without (64.2%). The bank may already be implicitly forgiving past defaults for applicants who have rebuilt strong credit. The sample is small (n=28), so this is worth validating.

### 4. Loan purpose affects approval
Wedding loans are denied at the highest rate (31.6%), an outlier against other purposes, which cluster around 19–21% denial. Medical loans have the highest approval rate (70.8%) and by far the lowest pending rate (7.6%). Because purpose is not a direct measure of repayment risk the way credit score is, the bank's risk team should check whether this is backed by real repayment data or is an assumption built into the process.

## ✅ Recommendations

1. **Investigate the credit score and prior default interaction.** Confirm whether forgiving defaults at high credit tiers is intentional underwriting policy or an unintended side effect, and gather more data on the 700+ prior-default segment (currently 28 applicants).
2. **Review why wedding loans are denied more often** than other discretionary purposes. If it isn't supported by purpose-specific repayment data, it may be a process assumption that deserves a fairness review.
3. **Consider giving income more weight in the mid credit tier**, where the effect is real and defensible, without overcorrecting on the high-income segment, where the sample is too small to act on.

## 🧹 Data & Cleaning

The raw dataset had 512 loan applications across 14 fields (credit score, income, employment status, loan purpose, previous default history, approval outcome and more). Cleaning addressed several real-world data quality issues:

| Issue | What was done |
|-------|---------------|
| **Inconsistent formatting** | `AnnualIncome` and `LoanAmount` mixed `$`/comma text with plain numbers, and text fields had mixed casing (`Employed` / `employed` / `EMPLOYED`). Both were standardized. |
| **Hidden missing values** | "No data" appeared as blanks and as text like `"unknown"` or `"-"`. Standardizing them more than doubled the visible missing count in some columns (e.g. `AnnualIncome`: 15 → 25). |
| **Overlapping categories** | `"car loan"` / `"auto loan"` and `"on"` / `"ontario"` were merged. |
| **Invalid values** | `Age` (-1, 130) and `CreditScore` (0, 999) were entry errors, treated as missing rather than capped or guessed. |
| **Hidden duplicates** | 12 applications duplicated others but had unique `ApplicantID`s. Comparing rows without the ID surfaced them: 512 → 500 rows. |
| **Mixed date formats** | `ApplicationDate` mixed three formats, resolved with pandas `format="mixed"`. |

## 🔬 Methodology

- Cleaning and exploration were done in Python (pandas). The cleaned dataset was visualized in Power BI.
- Percentages are reported alongside sample sizes, since small subgroups (under n≈20) can produce misleading swings. Findings on small samples are flagged.
- This is exploratory analysis. It identifies associations with approval outcomes, not causal proof of why the bank's process behaves this way.

## 📁 Repository Structure

```text
.
├── README.md
├── images/
│   └── dashboard.png                  # Dashboard preview
└── Toronto Bank Project/
    ├── Project_Analysis.ipynb         # Cleaning and exploration notebook
    ├── cleaned_loan_applications.csv  # Cleaned dataset (500 rows)
    ├── Toronto_Bank_Dashboard.pbit    # Power BI template
    └── Toronto_Bank_Dashboard.pdf     # Dashboard PDF export
```

## ▶️ Run it yourself

```bash
git clone https://github.com/Timothy-Aogon/Toronto-Bank-Python-Power-BI-Project-.git
cd Toronto-Bank-Python-Power-BI-Project-
pip install pandas jupyter
jupyter notebook "Toronto Bank Project/Project_Analysis.ipynb"
```

To explore the dashboard, open the `.pbit` template in Power BI Desktop and point it to `cleaned_loan_applications.csv` when prompted.

---

<div align="center">

Built by [Timothy Aogon](https://github.com/Timothy-Aogon)

</div>
