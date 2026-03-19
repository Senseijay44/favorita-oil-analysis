## 📊 Retail Sales & Promotion Effectiveness Analysis
### Overview

This project explores how promotional activity impacts retail sales using the NYC-style transactional dataset. The goal is to move beyond simple correlations and identify:
- How promotions influence sales volume
- Whether diminishing returns exist
- When promotions are most effective (temporal strategy)

### Key Questions
- Do more promotions always increase sales?
- Is there a saturation point where promotions lose effectiveness?
- Are promotions equally effective across all days of the week?

### Dataset

- Source: Kaggle Retail / NYC-style dataset
- Features used:
    - sales
    - onpromotion
    - date
    - derived features: day_of_week, month

### Methodology
1. Feature Engineering
- Extracted:
    - Day of week (DOW)
    - Promotion buckets (0, 1–5, 6–20, etc.)
2. Aggregation Analysis
- Grouped sales by:
    - Promotion count
    - Day of week
3. Normalization
- Calculated lift:
    Lift = Sales / Baseline (no promotion)
4. Marginal Analysis
- Measured incremental gain per additional promotion

### Key Findings
1. Promotions Strongly Impact Sales
- Correlation with sales: ~0.80
- Promotions are the dominant driver compared to time-based features
2. Diminishing Returns Exist
- Early promotions produce large gains
- After ~50–70 promotions:
    - Gains flatten
    - Efficiency drops sharply
3. Promotion Efficiency Declines
- Sales per promotion decreases as promotion count increases
- Indicates saturation effect
4. Day-of-Week Matters
- Weekends:
    - Higher baseline sales
    - Lower relative lift from promotions
- Midweek:
    - Lower baseline
    - Higher relative lift
👉 Promotions are more efficient during low-demand periods

### Strategic Insight
Promotions should be treated as a targeted optimization lever, not a blanket growth tool.

Optimal strategy:
- Use promotions to boost weak demand periods
- Avoid over-saturating already strong days
- Cap promotions near the diminishing returns threshold

### Visualizations
- Sales vs Promotions
- Log-scaled response curves
- Marginal gain per promotion
- Efficiency (sales per promotion)
- Day-of-week comparison curves

### Tools Used
- Python
- Pandas
- DuckDB
- Matplotlib

### Future Work
- Build predictive model (regression / tree-based)
- Add store/item segmentation
- Evaluate causal impact (uplift modeling)