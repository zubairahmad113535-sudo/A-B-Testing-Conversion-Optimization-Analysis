# A/B Testing & Conversion Rate Optimization

## Project Overview

This project focuses on analyzing an A/B testing experiment to evaluate two website versions (Variant A and Variant B) and determine which version generates better conversion performance.

Using Python and statistical hypothesis testing, I analyzed visitor behavior, conversion rates, revenue performance, novelty effects, and customer segments to identify meaningful business insights and provide data-driven recommendations.

## Business Problem

A business wants to improve its website conversion rate by testing two different website versions.

The main business questions are:

- Which website version generates a higher conversion rate?
- Is the observed improvement statistically significant?
- Does the conversion lift remain consistent over time?
- Do mobile, desktop, and tablet users respond differently?
- Do new and returning visitors respond differently?
- Which version should the business choose?

## Project Objectives

- Analyze website visitor and order data.
- Calculate conversion rates for both variants.
- Perform statistical hypothesis testing.
- Evaluate p-values and confidence intervals.
- Analyze daily conversion lift and potential novelty effects.
- Compare performance across device types and visitor segments.
- Measure revenue and revenue per visitor.
- Develop practical business recommendations.

## Tools & Technologies

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook
- Statistical Hypothesis Testing
- A/B Testing

## Project Workflow

### 1. Data Loading and Preparation
- Loaded the dataset using Pandas.
- Examined dataset structure and data types.
- Checked missing values and duplicate records.
- Prepared the data for analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyzed visitor distribution.
- Examined orders and revenue.
- Explored conversion patterns.
- Compared the distribution of visitors across variants.

### 3. Conversion Rate Analysis
Calculated conversion rates for both website versions to evaluate their performance.

### 4. Statistical Hypothesis Testing
Performed a two-proportion z-test to determine whether the difference in conversion rates was statistically significant.

- Null Hypothesis (H0): Both variants have equal conversion rates.
- Alternative Hypothesis (H1): The conversion rates of the two variants are different.
- Significance Level: 0.05

### 5. Confidence Interval Analysis
Calculated the 95% confidence interval to estimate the range of the conversion improvement.

### 6. Novelty Effect Analysis
Compared daily conversion lift and the first three days against the remaining experiment period to investigate whether the initial improvement faded over time.

### 7. Customer Segmentation
Analyzed the experiment across:
- Desktop
- Mobile
- Tablet
- New Visitors
- Returning Visitors

### 8. Revenue Analysis
Compared total revenue, conversion rates, and revenue per visitor to understand the business impact of each variant.

### 9. Final Business Recommendation
Combined statistical findings and business performance to recommend an appropriate course of action.

## Key Results & Findings

### Overall Performance

| Metric | Variant A | Variant B |
|---|---:|---:|
| Visitors | 17,534 | 17,461 |
| Orders | 1,902 | 2,091 |
| Conversion Rate | 10.85% | 11.98% |
| Revenue (INR) | 3,098,098 | 3,341,809 |
| Revenue per Visitor (INR) | 176.69 | 191.39 |

### Statistical Test Results

| Metric | Result |
|---|---:|
| Z-test P-value | 0.000907 |
| Significance Level | 0.05 |
| 95% CI Lower Bound | +0.462 percentage points |
| 95% CI Upper Bound | +1.794 percentage points |
| Statistical Decision | Significant |

The results indicate that Variant B achieved a statistically significant improvement in conversion performance.

### Segment Analysis

**Device Performance**

- Mobile: Conversion improved from 10.19% to 11.49%. Statistically significant.
- Desktop: Conversion improved from 12.22% to 13.24%. Not statistically significant.
- Tablet: Conversion decreased slightly from 10.19% to 9.93%. Not statistically significant.

**Visitor Type Performance**

- New Visitors: Conversion improved from 9.89% to 11.06%. Statistically significant.
- Returning Visitors: Conversion improved from 13.31% to 14.33%. Not statistically significant.

### Novelty Analysis

| Period | Conversion Lift |
|---|---:|
| First Three Days | +1.87 percentage points |
| Remaining Days | +1.01 percentage points |

The initial improvement decreased over time but remained positive, suggesting a possible novelty effect.

## Business Recommendations

1. Prefer Variant B based on the overall statistically significant result.
2. Prioritize mobile users because they showed a statistically significant conversion improvement.
3. Consider the positive results among new visitors when planning future experiments.
4. Continue monitoring conversion performance after implementation.
5. Investigate tablet performance and conduct further experiments.
6. Monitor long-term performance to determine whether the conversion improvement remains consistent.

## Final Conclusion

The A/B testing analysis demonstrated that Variant B outperformed Variant A in overall conversion performance.

Variant B achieved a conversion rate of 11.98%, compared with 10.85% for Variant A. The statistical test produced a p-value of 0.000907, below the 0.05 significance threshold, indicating a statistically significant difference.

Segment analysis revealed particularly promising results among mobile users and new visitors. The novelty analysis also suggested that the initial conversion lift decreased over time but remained positive.

Based on the overall statistical evidence and business performance, Variant B is the preferred version.

This project demonstrates how statistical analysis, customer segmentation, and business metrics can support evidence-based decision-making.

## Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis
- Data Aggregation and Grouping
- Conversion Rate Optimization
- A/B Testing
- Hypothesis Testing
- Two-Proportion Z-Test
- P-value Interpretation
- Confidence Interval Analysis
- Customer Segmentation
- Revenue Analysis
- Business Insights and Recommendations

## Author

**Zubair Ahmad**

Aspiring Data Analyst

- GitHub: [zubairahmad113535-sudo](https://github.com/zubairahmad113535-sudo)
- LinkedIn: [Zubair Ahmad](https://www.linkedin.com/in/zubair-ahmad-a5a1b241/)

---

*This project was developed as a practical exercise in applying statistical methods and Python-based data analysis to real-world business decision-making.*
