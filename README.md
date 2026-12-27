# Week 6 Capstone: Integrated Data Science Project for Logistics Efficiency Improvement

An end-to-end Python pipeline combining **data cleaning, exploratory data analysis (EDA), late-delivery risk modeling (`scikit-learn`), and Linear Programming optimization (`scipy.optimize.linprog`)** to cut freight + SLA penalty costs across a multi-hub regional logistics network (3 Hubs × 5 Zones × 3 Carriers, 12,000 monthly shipments).

## Integrated Workflow Summary
1. **Data Cleaning:** Audited 4,000 raw shipment logs down to **3,902 clean records** (80 duplicates removed, 18 negative transit times dropped, 12 weight typos fixed, 107 missing values imputed via group medians).
2. **EDA:** Revealed that Economy Carrier C (40.9% of historical volume) delivers only **51.3% 48-hour On-Time SLA**, while the long-haul East Zone suffers a **36.9% late rate**.
3. **Predictive Modeling:** Trained `HistGradientBoostingClassifier` (**ROC-AUC 0.869, PR-AUC 0.747, F1 0.713**) to predict lane-level late-delivery probabilities `P(Late > 48h)`.
4. **LP Optimization (SciPy HiGHS):** Minimized `Base Freight + ₹160 × P(Late)` across all 45 Hub–Zone–Carrier lanes subject to zone demand, hub/carrier capacity caps, and a `>= 88.0%` On-Time SLA floor.

## Current vs. LP Optimized Impact (12,000 Shipments / Month)
| Metric | Current Historical Mix | LP Optimized Mix | Net Impact |
| :--- | :---: | :---: | :---: |
| **Base Freight Cost** | ₹30.90 Lakhs | ₹26.33 Lakhs | **−₹4.57L (−14.8%)** |
| **Late SLA Penalty (₹160/late)** | ₹5.69 Lakhs | ₹2.30 Lakhs | **−₹3.39L (−59.6%)** |
| **Total Monthly Cost** | ₹36.59 Lakhs | **₹28.64 Lakhs** | **−₹7.95L/mo (−21.7%)** |
| **Cost per Shipment** | ₹304.90 | **₹238.64** | **−₹66.26 / order** |
| **48-Hour On-Time SLA** | 70.38% | **88.00%** | **+17.62 pts** |

## Repository Contents
- `Week6_Integrated_Logistics_Efficiency_Project_Vaibhav_Pratap_Singh.docx` — Complete 6-page capstone report with pipeline diagram, EDA charts, ML benchmark & permutation importance, LP cost/SLA impact visuals, actionable operational recommendations, and annotated Python code.

## Tech Stack
- Python, NumPy, Pandas, scikit-learn, SciPy (`linprog` / HiGHS), Matplotlib, Seaborn
