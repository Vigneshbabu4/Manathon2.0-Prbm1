# UC05 – Telecom Customer Plan Fit and Retention

**Author:** G.Vignesh babu
**Project:** NovaLink Mobile (fictional) – find customers who may churn in the next 30 days and build a limited review queue.
**Status:** Analysis complete. A few data-cleaning issues are still open (see [Known issues](#known-issues)).

---

## 1. Overview

NovaLink Mobile wants to find subscribers whose plan or network experience may not suit them. This project takes a large, deliberately messy JSONL file and works through:

1. Data intake and duplicate removal
2. Data-quality checks and cleaning
3. SQL practice, EDA and KPIs
4. Statistics (confidence interval, two-proportion test)
5. Churn classification and data-usage regression
6. KMeans segmentation
7. A Keras MLP
8. An 8% review queue with simulated costs
9. Error analysis

> **Scope:** This is a review aid only. It does not send offers and it does **not** show that contacting a customer prevents churn. No treatment or experiment data exists.

## 2. Dataset

| Item | Value |
|---|---|
| File | `UC05_Telecom_Plan_Fit_Unclean_600k.jsonl` |
| Raw records | 600,000 |
| Exact duplicates removed | 7,200 |
| Records analysed | 592,800 |
| Period | January – December 2025 |
| Record | One subscriber snapshot per row, 20 fields |
| Targets | `churn_next_30d` (classification), `next_month_data_gb` (regression) |
| Data status | Fictional, simulated, pseudonymous |

The raw file is never edited. All cleaning is done on a copy.

## 3. Repository contents

```
.
├── Vigneshbabu_UC05_Telecom.ipynb      # main notebook (run top to bottom)
├── UC05_Project_Walkthrough.html       # interactive single-page walkthrough
├── README.md
└── outputs/
    └── cleaned_data/
        ├── telecom_deduplicated.jsonl  # 592,800 rows, created by the notebook
        ├── telecom_clean.csv.gz        # cleaned data
        └── missing_values_table.csv
```

## 4. How to run

**Requirements:** Python 3.11, Jupyter Notebook (VS Code works well)

```bash
pip install pandas numpy scipy scikit-learn matplotlib requests tensorflow
```

1. Put `UC05_Telecom_Plan_Fit_Unclean_600k.jsonl` in the same folder as the notebook (or paste the download link into `DATA_URL`).
2. Open `Vigneshbabu_UC05_Telecom.ipynb`.
3. Restart the kernel and **Run All**.

## 5. Method

| Step | What was done |
|---|---|
| Duplicates | SHA-256 hash of each line; only exact copies removed; saved file recounted (592,800). No customer ID appeared with different content. |
| Cleaning | Text numbers converted with `to_numeric`, failures counted; out-of-range values set to NaN in the copy; category labels standardised; unknown churn labels kept as missing (never 0). |
| Features | 12 numeric + 4 categorical. `customer_id`, `ingest_batch_id`, month and outcome columns excluded. |
| Split | Train Jan–Aug, validation Sep–Oct, test Nov–Dec (used once at the end). |
| Pipeline | Median imputation (with missing indicator) + scaling for numbers; most-frequent imputation + one-hot for categories; fitted on training data only. |
| Models | Logistic regression (baseline), random forest, gradient boosting, Keras MLP. Chosen on validation PR-AUC. |
| Queue | Top 8% of eligible customers by score. |

## 6. Results

**Overall churn rate:** 16.92 % (95 % CI 16.82 – 17.01 %), based on 582,576 labelled customers (98.3 %).

### Churn models (test months, Nov–Dec)

| Model | ROC-AUC | PR-AUC | F1 @0.5 | Precision top 8% | Recall top 8% |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 0.7428 | 0.4049 | 0.4261 | 0.5185 | 0.2423 |
| Random forest | 0.7394 | 0.4023 | 0.4249 | 0.5098 | 0.2382 |
| Gradient boosting | 0.7430 | 0.4121 | 0.2232 | 0.5178 | 0.2419 |
| **Keras MLP** (selected) | 0.7429 | 0.4124 | 0.4275 | 0.5213 | 0.2436 |

A random ranking would score a PR-AUC of about 0.17. The four models are within 0.01 of each other.

### Review queue (MLP, 8% limit)

- Queue: **8,411 of 105,144** eligible customers
- Churners caught: **4,385 of 18,002** (precision 52.1 %, recall 24.4 %, about 3.1× the base rate)
- Simulated cost: 1,390,241 vs 1,800,200 with no outreach (scenario units 100 / 5 / 1)

### Regression: next-month data usage (validation)

| Model | MAE (GB) | RMSE (GB) | R² |
|---|---:|---:|---:|
| Same as this month | 4.134 | 7.407 | 0.959 |
| Ridge | 4.452 | 8.600 | 0.945 |
| Gradient boosting | 4.269 | 7.982 | 0.952 |

### Main findings

- Churn rises sharply with **support contacts** (12.8 % → 35.4 %) and **dropped-call rate** (10.1 % → 28.1 %).
- **Plan type** (Basic vs Premium: p = 0.108) and **usage vs allowance** do not separate churners.
- KMeans (k = 2) splits heavy and light users, but churn is almost the same in both (17.05 % vs 16.85 %).
- Model scores rank well: churn goes from 3.8 % in the lowest score decile to 49.1 % in the highest.
- Recall differs by contract: 28.3 % for month-to-month vs 15.7 % for two-year.

## 7. Known issues

- `Basic Plan`, `Standard Plan` and `Premium Plan` are still separate from `Basic`, `Standard` and `Premium` (10,319 rows). Strip the word "Plan" and rerun.
- `source_channel` is missing for 493,081 rows after mapping. The mapping dictionary does not cover most raw spellings.
- The validation metrics table shows NaN for F1, precision and recall for the first three models.
- The summary cell reports a 22.77 % "cost saving". This counts every caught churner as saved, which assumes outreach works. Treat it as scenario accounting only.

## 8. Limitations

1. Associations only. There is no experiment, so nothing shows that outreach prevents churn.
2. Costs (100 / 5 / 1) are classroom assumptions, not real company figures.
3. Only 24.4 % of churners fall inside the 8% queue.
4. Moderate ranking power (ROC-AUC about 0.74). Class-weighted scores are not true probabilities.
5. Fictional data from one year, with no seasonality or competitor effects.
6. Unresolved plan-name variants and a mostly empty channel column.
7. About 1.7 % of churn labels are unknown; missing and out-of-range values were imputed from training data.
8. Model differences are tiny, so the choice of MLP over logistic regression is not meaningful.
9. Recall varies by customer group, so the queue may under-serve some.
10. The usage regression does not beat the simple same-as-this-month baseline.

## 9. Recommended next steps

- Fix the plan-name and channel mappings and rerun everything.
- Run a small controlled outreach pilot on a random part of the queue to measure real retention impact.
- Tune the decision threshold and compare group-level recall before any rollout.
- Add richer features for the usage regression.

## 10. Tech stack

Python 3.11 · Jupyter Notebook · Pandas · NumPy · SciPy · SQLite · scikit-learn · TensorFlow / Keras · Matplotlib · Requests

---

Fictional, simulated data. Review aid only.