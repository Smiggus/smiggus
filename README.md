<h1 align="center">Miguel Palanca</h1>

<p align="center"><b>Finance and technology</b> · Madrid</p>

<p align="center">
  <a href="https://miguelpalanca.com"><img src="https://img.shields.io/badge/miguelpalanca.com-0B1F3A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/miguelpalanca"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://dash.mpholdings.co/Meridian"><img src="https://img.shields.io/badge/Meridian_dashboard-0066CC?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Meridian dashboard"></a>
  <a href="mailto:contactme@miguelpalanca.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I have two master's degrees, one in finance and one in data science:

- **MSc Applied Finance**, Singapore Management University
- **Master in Business Analytics and Data Science: Advanced AI**, IE University (Advanced Tech Track, finishing 2027)

**Finance.** I interned on ING's Strategic Equity Transactions desk in Singapore, working on total return swap and margin loan deals, pricing swaps with the traders and writing credit packs with the coverage and risk teams. Before that: Natixis Investment Managers, Brown Brothers Harriman and Arrowstreet Capital in Boston, and Chinabank Capital in Manila.

**Technology.** I have run Linux servers since 2017. In 2020 I started automating my own trading strategies on QuantConnect, and that grew into the platform below, which runs on my own Kubernetes clusters.

---

## The Platform

A trading platform I built and run myself, from market data through to broker orders. The public repos are trimmed copies of private code, with no data or strategies included.

| | What it does | Stack |
| --- | --- | --- |
| **[Data Platform](https://github.com/Smiggus/lean-data-platform)** | Point-in-time market data: vendor ingestion, fundamentals keyed on filing date, split- and dividend-adjusted returns, a survivorship-free universe and about 80 data-quality checks, with results stored in ClickHouse. Publishes to Parquet and Iceberg. | Dagster, TimescaleDB, ClickHouse, Iceberg |
| **[Meridian](https://github.com/Smiggus/meridian-factor-platform)** | Daily factor scores for US equities, served over an API. Statistical and ML models, including a factor risk model (market, 10 sectors, 7 styles) that blends EWMA with per-stock GARCH(1,1). Volatility and direction forecasting in progress. | Python, FastAPI, DuckDB |
| **[Argus](https://github.com/Smiggus/argus-execution)** | Turns strategy targets into orders: nets sleeves into one book, applies risk limits last, sends orders through safety checks and reconciles fills with the broker. Paper account. | Python, PostgreSQL, IBKR, LEAN |
| **Datamart** *(private)* | One dbt project that publishes every dataset to a shared schema. Each producer adds its models through merge requests. | dbt, PostgreSQL, Dagster |
| **PortDash** *(private)* | Dashboard for the platform: NAV, factor scores, backtests and risk. | React, TypeScript, FastAPI |
| **Cluster** *(private)* | Started as one Ubuntu box. Now k3s clusters on my own hardware, deployed from a self-hosted GitLab. A shared CI pipeline sets the version number of every release. | Proxmox, k3s, ArgoCD, GitLab CI |

More detail on [miguelpalanca.com/projects](https://miguelpalanca.com/projects/).

---

## IE Projects

Group projects from IE, and the versions I kept building on my own after the course.

| Course | Group project (IE) | My extensions |
| --- | --- | --- |
| Machine Learning II | **[ML II](https://github.com/IE-MBDS-Group-2/2.7-ML)**: ML fair value for US corporate bonds on TRACE data, tested against dealer-style matrix pricing. My idea: I built a solo pilot first ([Parallax Bond Pricer](https://github.com/Smiggus/Parallax-Bond-Pricer/tree/feat/initial-pricer)), then led most of the group work. | **[Credit Spread Decomposition](https://github.com/Smiggus/Credit-Spread-Decomp-ML)**: splits bond spreads into default, liquidity and risk premium parts. Stage 1 of 9 done: XGBoost spread model with a SHAP split by input group, 15.3 bp average error in IG and 50.3 bp in HY out of sample. |
| Modern Data Architectures II | NiFi, Kafka and Spark streaming pipeline that sized haircuts from volatility and ADV, floored at Basel minimums, and tracked seven loans through an LTV ladder. | **[Margin Loan Monitor](https://github.com/Smiggus/Margin-Loan-Monitor)**: maps real share pledges from SEC filings as a graph in Spark GraphFrames. 540 pledges, $251bn, 361 issuers, 47 lenders in 2024-2025 filings.<br><br>**[Margin Call Early Warning](https://github.com/Smiggus/margin-call-early-warning)** *(in progress)*: chance that each margin loan is called within five trading days, shipped only if it clears recall and precision thresholds. |
| MLOps | **[ML Ops](https://github.com/IE-MBDS-Group-2/2.6-ML-Ops)**: weekly rebalancing of a five-ETF portfolio after costs, released only if it beats a drawdown gate. Tests run in GitHub Actions on every pull request. It has not passed the gate yet. | **[Ballast Portfolio Tool](https://github.com/Smiggus/Ballast-Portfolio-Tool)**: my own copy, to keep building on after the course. |
| Python for Data Analytics | **[Weather Insights](https://github.com/IE-MBDS-Group-2/2.2_PDA_GA)**: Streamlit app that tells a traveller what they can do in a city today, and the best day to go. | **[Weather Boy](https://github.com/Smiggus/Weather-Boy)** *(in progress)*: my continuation, starting with a rain radar overlay. It becomes the Rider Weather App for the Advanced Tech Track: motorcycle trip features, packaged in Docker with Dagster and SQL Server, released automatically by CI/CD. |

---

## Credit and Structured Equity

All four are in progress.

| Project | What it does |
| --- | --- |
| **Stressed credit case and IC memo** | Builds an Excel model from public filings (base, downside and stress cases, liquidity runway, covenant headroom, recovery by tranche) and writes an investment committee memo. Adding a company means a new config file. First company: Aston Martin Lagonda. |
| **ABS credit model** | Loan-level model for auto loan ABS: competing default and prepayment risks, pool cash flows and the waterfall. |
| **Structured equity pricer** | Preferred equity and PIK holdco notes in a sponsor-backed company, with MOIC and IRR across scenarios next to common equity and senior debt. |
| **Stressed-company screener** | Dagster and DuckDB pipeline on company filings that flags leverage, interest cover, maturity walls and going-concern notes. UK first, then EU. |

---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Iceberg](https://img.shields.io/badge/Iceberg-2C3E50?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![QuantConnect LEAN](https://img.shields.io/badge/QuantConnect_LEAN-00B5FF?style=flat-square)
![Interactive Brokers](https://img.shields.io/badge/Interactive_Brokers-D71920?style=flat-square)

---

<details>
<summary><b>Earlier work</b></summary>

<br>

- [Meridian_QuantConnect](https://github.com/Smiggus/Meridian_QuantConnect): a Meridian strategy on QuantConnect.
- [LEAN_External_DataVendors](https://github.com/Smiggus/LEAN_External_DataVendors): connects QuantConnect LEAN to outside data vendors.
- [PairsTrading](https://github.com/Smiggus/PairsTrading): pairs trading backtester from SMU coursework.
- [OptionsAnalyzer](https://github.com/Smiggus/OptionsAnalyzer), [XGBoost](https://github.com/Smiggus/XGBoost), [EMA crossover with put hedge](https://github.com/Smiggus/200-to-50-EMA-Cross-Over-V4-PutHedge): early strategy and modelling work.

</details>
