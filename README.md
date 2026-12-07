# Global Ads Performance & Revenue Prediction

End-to-end cross-platform digital advertising analytics and predictive modeling project using **`ads_predictions_for_bi.csv`** (1,800 records) across **Google Ads**, **Meta Ads**, and **TikTok Ads**. The workflow integrates Exploratory Data Analysis (EDA), statistical hypothesis testing, revenue and High-ROAS classification modeling in Python (Google Colab), and an interactive two-page dashboard published on **Tableau Public**.

🔗 **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/hilmi.ardiansyah/viz/GlobalAdsPerformanceRevenuePrediction/Dashboard1?publish=yes)

---

## Dashboard Previews

### Page 1: Cross-Platform Ads & Funnel Performance (2024)
![Dashboard 1 - Cross-Platform Ads & Funnel Performance](visuals/dashboard_1_funnel_overview.png)

### Page 2: A/B Test Results & Revenue Prediction Insights
![Dashboard 2 - A/B Test Results & Revenue Prediction Insights](visuals/dashboard_2_predictions_budget.png)

---

## Executive Summary & Key Findings

1. **Overall Portfolio Performance:**
   - Across 1,800 campaign records, total ad spend reached **$11,108,749**, generating **$54,183,331** in total revenue and **$43,074,582** in net profit with a **4.88x Weighted ROAS** and **$33.99 Weighted CPA**[cite: 13].
   - Funnel volume totaled **185,254,234 Impressions**, **7,132,816 Clicks**, and **326,812 Conversions**[cite: 13].

2. **Platform Efficiency Comparison:**
   - **TikTok Ads** delivered the strongest efficiency with a **7.62x Weighted ROAS** and **$21.67 Weighted CPA**, alongside the highest share of **High Potential** campaigns (**62.89%**)[cite: 1, 13].
   - **Meta Ads** ranked second with a **5.66x Weighted ROAS**, **$28.75 Weighted CPA**, and **45.24% High Potential** campaigns[cite: 1, 13].
   - **Google Ads** showed the highest acquisition cost at **$48.43 Weighted CPA**, **3.47x Weighted ROAS**, and only **24.03% High Potential** campaigns (**65.69% Low Potential**)[cite: 1, 13].

3. **Geographic & Campaign Type Hotspots:**
   - Top-performing Country × Campaign combinations include **Australia – Search (6.19x ROAS)**, **UK – Display (6.16x ROAS)**, **India – Search (6.04x ROAS)**, and **Germany – Video (5.90x ROAS)**[cite: 13].
   - Within the budget reallocation table, high-probability segments such as **Meta Ads – Search (Healthcare)** (**58.94% avg. High-ROAS probability**, **7.15x Weighted ROAS**, **$24.82 CPA**) and **Meta Ads – Display (EdTech)** (**58.79% avg. High-ROAS probability**, **6.80x Weighted ROAS**, **$28.60 CPA**) stand out for scaling[cite: 6].

---

## Actionable Budget Recommendations

- **Scale High-Potential Segments:** Reallocate incremental budget from underperforming **Google Ads – Display** segments (`< 32%` High-ROAS probability, `2.66x–3.90x` ROAS) toward **TikTok Ads** and top-performing **Meta Ads** segments (`> 55%` High-ROAS probability, `> 6.5x` ROAS)[cite: 6].
- **Prioritize High-ROAS Country × Format Pairs:** Concentrate search and video budgets in **Australia**, **UK**, **India**, and **Germany**, where ROAS consistently exceeds `5.5x`[cite: 13].
- **Guardrail Monitoring:** Use the interactive **High-ROAS Potential** filter (`High`, `Moderate`, `Low Potential`) in Dashboard 2 to flag low-probability campaigns before increasing daily spend caps[cite: 1, 14].

---

## Methodology & Tech Stack

- **Data Analysis & Hypothesis Testing (Python in Google Colab):**
  - Cleaned and validated 1,800 multi-platform campaign records using `pandas` and `numpy`.
  - Evaluated non-normal distributions using **Median** alongside weighted metrics (`Weighted ROAS`, `Weighted CPA`).
  - Applied **Two-Proportion Z-Tests** and **Mann-Whitney U Tests** (`scipy.stats`, `statsmodels`) to verify statistically significant performance differences across platforms and campaign cohorts.
- **Predictive Modeling (`scikit-learn`):**
  - Built regression and classification models to estimate **Predicted Revenue**, **Prediction Error**, and **High ROAS Probability**, categorizing campaigns into **High**, **Moderate**, and **Low Potential** risk tiers.
- **Business Intelligence & Visualization (Tableau Public):**
  - Designed a two-page interactive dashboard (`Dashboard 1` & `Dashboard 2`) with cross-worksheet dropdown filters (`Platform`, `Campaign Type`, `Country`, `Industry`) and seamless page navigation buttons[cite: 13, 14].

---

## Repository Structure

```text
global-ads-performance-analytics/
├── README.md
├── data/
│   └── ads_predictions_for_bi.csv
├── notebooks/
│   └── global_ads_eda_stats_prediction.ipynb
├── scripts/
│   └── pipeline_or_analysis.py
├── visuals/
│   ├── dashboard_1_funnel_overview.png
│   └── dashboard_2_predictions_budget.png
└── .gitignore
