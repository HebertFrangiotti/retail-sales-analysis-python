# Retail Sales Analysis: Python Data Visualisation and Insights

**Business question:** *How did sales perform in 2025, where is revenue coming from, and what should the business do next?*

This project validates a year of retail orders, explores it with five purpose-built charts in **Python (pandas and Matplotlib)**, and turns the findings into two concrete business recommendations.

> Coursework (CA1.2) for the *Business Analytics and Intelligence* module, Postgraduate Diploma in Business Analytics, Atlantic Technological University (ATU), 2026. The dataset is simulated teaching data.

![Monthly revenue and units sold](images/1_monthly_revenue_units.png)

## Headline numbers (2025)

| KPI | Value |
|---|---|
| Total revenue | €492,595 |
| Orders / units sold | 384 / 7,864 |
| Average order value | €1,283 (median €1,219) |
| Revenue given away in discounts | €33,652 |

## Approach

1. **Data understanding**: checked the structure, data types, the period covered and whether the regions and categories are balanced.
2. **Data quality checks**: looked for missing values, duplicate rows and IDs, invalid units, prices and discounts. I also recalculated every row's revenue against the business rule `Revenue = Units × Price × (1 − Discount)`. No issues were found.
3. **Outliers**: the IQR rule flagged 13 high-value orders (3.4%), all in Electronics. I kept them, because they are valid premium sales, and reported the median next to the mean.
4. **Visual analysis**: the five charts tell one story. *When?* (trend) → *Where?* (region) → *What?* (category mix) → *How is each category evolving?* → *Do discounts work?*

## Key insights

- **Steady growth driven by volume.** Revenue rose 33% from January to December, and units sold rose 36%. The second half of the year was 20% stronger than the first.
- **West leads, North lags.** West generated €131.4k and North €111.7k, a gap of €19.6k (18%). North is lowest in *every* category, so the problem is regional, not product-related.
- **Electronics drives revenue.** It brings in 35% of revenue with the fewest units, and it grew the fastest (+26% in H2 vs H1).
- **Discounts don't pay off.** Orders with a 15% discount were no bigger than full-price orders, and revenue per order fell by 24% (€1,424 → €1,086).

| | |
|---|---|
| ![Revenue by region](images/2_revenue_by_region.png) | ![Category mix by region](images/3_category_mix_by_region.png) |
| ![Monthly trend by category](images/4_monthly_trend_by_category.png) | ![Discount effect](images/5_discount_effect.png) |

## Recommendations

1. **Review the discount policy.** Keep high discounts for specific goals, such as clearing old stock or winning new customers. Replace blanket discounts with smaller, targeted promotions, and test them with an A/B test before rolling them out.
2. **Prioritise Electronics and close the gap in the North.** Secure stock and marketing for Electronics before the stronger second half of the year. Set a recovery target for North, for example closing half of the €19.6k gap with West, and track it monthly.

*Note: the data shows associations, not causes. Discounts may have been applied to slower products, so the discount finding should be confirmed with a controlled test.*

## Repository structure

```
├── Retail_Sales_Analysis.ipynb          # full notebook with outputs (opens on GitHub)
├── retail_sales_analysis.py             # same code as a Python script
├── CA12_Dataset.csv                     # 384 orders, 2025 (simulated)
├── report/Retail_Sales_Insights_Report.pdf
└── images/                              # charts exported from the notebook
```

## How to run

Open `Retail_Sales_Analysis.ipynb` in Google Colab or Jupyter, with `CA12_Dataset.csv` in the same folder, and run all cells. Requirements: `pandas` and `matplotlib`.

## Skills shown

Python (pandas: `groupby`, `resample`, `pivot_table`; Matplotlib: twin axes, stacked bars, small multiples, annotations) · data validation · outlier detection (IQR) · KPI design · data storytelling · business recommendations

---
**Author:** Hebert Frangiotti, Business & Data Analyst, Cork, Ireland
