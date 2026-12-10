# Hi, I'm Gui 👋

Data analyst with 5+ years in AI-driven and operational environments — now building a public portfolio that reflects what I do daily: SQL, Python, experimentation, and data quality at scale.

Currently working as a **Data Quality Analyst (GenAI Specialist)** at Wipro, where I analyse large-scale LLM outputs for accuracy and bias. Previously led a Trust & Safety team of 20+ at Accenture, where most of my data work happened without the job title to match it. Fixing that now.

📍 Dublin, Ireland &nbsp;|&nbsp; 🎓 PgD Data Analytics — NCI Dublin &nbsp;|&nbsp; 🔗 [LinkedIn](https://linkedin.com/in/guilhermearpi)

---

## Featured: the Olist data portfolio

One Brazilian e-commerce dataset (~100k real orders) taken end to end, the way a data team would: a tested data
model, governance that fails the build when the data is wrong, then a business case and product analytics on top.
Every number traces back to one source of truth.

**[→ Start at the overview page](https://guiarpi.github.io/olist-portfolio/)**

```mermaid
flowchart LR
    raw[Olist raw CSVs] --> p1["1 · Data platform<br/>dbt + DuckDB marts"]
    p1 --> p3["3 · Business case<br/>SQL, deck, dashboard"]
    p1 --> p4["4 · Product analytics<br/>segments, A/B design"]
    p1 --> p5["5 · Power BI<br/>(in progress)"]
    p2["2 · Governance<br/>contracts in CI"] -. checks .-> p1
```

| Part | Project | What it shows | Stack |
|---|---|---|---|
| 1 | [olist-data-platform](https://github.com/guiarpi/olist-data-platform) | ELT pipeline and 3-layer dbt model building tested order, seller and customer marts | dbt · DuckDB · SQL · GitHub Actions |
| 2 | [olist-data-governance](https://github.com/guiarpi/olist-data-governance) | Data contracts enforced in CI, generated dictionary, [quality scorecard](https://guiarpi.github.io/olist-data-governance/docs/scorecard.html), LGPD notes | Python · YAML · DuckDB |
| 3 | [olist-business-case](https://github.com/guiarpi/olist-business-case) | Seller growth strategy: SQL, findings deck, one-page summary, [live dashboard](https://guiarpi.github.io/olist-business-case/deck/dashboard.html) | SQL · Python · Chart.js |
| 4 | [olist-product-analytics](https://github.com/guiarpi/olist-product-analytics) | Customer segments, cohort retention, A/B test design with power analysis, regional delivery | Jupyter · pandas · statsmodels |
| 5 | Power BI dashboard | Self-serve reporting on the same marts | Power BI · DAX (in progress) |
| 6 | [olist-portfolio](https://guiarpi.github.io/olist-portfolio/) | Overview page: how it fits together and what it found | GitHub Pages |

---

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [📊 GA4 Product Analytics](https://github.com/guiarpi/ga4-product-analytics) | Funnel, cohort retention and device segmentation on Google's public GA4 export, with an [interactive dashboard](https://guiarpi.github.io/ga4-product-analytics/dashboard.html) and an LLM-written product brief checked against the computed results | SQL (BigQuery) · Python · SciPy · LLM APIs |
| [📉 Customer Churn Prediction](https://github.com/guiarpi/customer-churn-prediction) | Who churns, when, and who is worth keeping: cost-sensitive classifiers, stratified Cox survival and expected-value retention targeting, with a save-rate experiment design and an [interactive dashboard](https://guiarpi.github.io/customer-churn-prediction/) | Python · lifelines · scikit-learn · DuckDB |
| [🤖 Data Quality AI Framework](https://github.com/guiarpi/data-quality-agent) | Agentic data quality framework combining deterministic validation with LLM-based anomaly interpretation | Python · LLM APIs · Prompt Engineering |
| [🕵️ Fraud Detection](https://github.com/guiarpi/cost-sensitive-fraud-detection) | Rule-based + ML fraud detection pipeline with automated email alerts and stored procedures | Python · PostgreSQL · scikit-learn |

---

## Stack

**Languages** &nbsp; Python · SQL · R  
**Analytics** &nbsp; Pandas · NumPy · scikit-learn · SciPy  
**BI & Viz** &nbsp; Power BI · Tableau · Matplotlib · Seaborn  
**Data Engineering** &nbsp; dbt · DuckDB · PostgreSQL · ETL/ELT  
**AI & Automation** &nbsp; LLM APIs · Prompt Engineering · Agentic workflows  
**Tools** &nbsp; Git · GitHub Actions · Jupyter · Excel · Google Sheets

---

## Currently building

- **Olist Power BI dashboard** (part 5 of the Olist portfolio): a star schema and DAX measures on the same marts, validated against the platform's numbers

---

*All projects are reproducible — clone, install requirements, run. No black boxes.*
