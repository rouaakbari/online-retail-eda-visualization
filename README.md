# Online Retail Data Analysis & Visualization

## 📊 Project Overview
Conducted an in-depth Exploratory Data Analysis (EDA) on 391,023 transactions to understand the structural dynamics of an online retail business. The project utilizes data visualization to uncover geographic concentration, product dominance, extreme seasonality, and pricing behaviors, providing a clear picture of operational risks and growth opportunities.

## 🛠️ Tools Used
*   **Python:** Data manipulation and visualization (pandas, matplotlib, seaborn).
*   **EDA Techniques:** Distribution analysis, correlation matrices, time-series seasonality, and outlier detection.

## 💡 Key Insights
*   **Geographic & Product Concentration:** The UK dominates revenue (82.9%), and Home Décor accounts for 76.3% of total sales. While profitable, this dual concentration creates significant strategic risk. Western Europe (Netherlands, Germany, EIRE) is the only notable secondary market.
*   **Seasonality:** Sales are structurally seasonal. Revenue remains flat (~£0.5M) for Q1–Q3 but surges in Q4, peaking in November at £1.13M. The September inflection point shows early-bird holiday shopping begins 8-10 weeks before the peak.
*   **Pricing Dynamics:** The business operates a high-volume, low-price model (median unit price is £1.95). However, scatter plot analysis reveals that bulk B2B buyers pay the same unit price as retail consumers—there is no tiered volume discounting currently in place.

## 🎯 Business Recommendations
*   **Geographic Expansion:** Reallocate marketing budgets away from unproven regions (Americas/Asia) and focus on penetrating proven Western European markets (Germany, Netherlands, France).
*   **Pricing Formalization:** Investigate recurring bulk buyers and introduce tiered volume discounts to formalize the B2B pricing model.
*   **Seasonal Marketing:** Launch Q4 holiday campaigns in early September to capture early-bird shoppers and smooth out warehouse/logistics strain.
*   **Data Infrastructure:** Audit the database pipeline to fix the December data tracking failure (which truncated the dataset) and integrate true Cost of Goods Sold (COGS) to replace the estimated 20% profit margin.

*   📄 **[Click here to view the full EDA & Visualization Report](YOUR_PDF_FILE_NAME.pdf)**

