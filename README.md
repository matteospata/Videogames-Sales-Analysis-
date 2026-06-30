# 🎮 HighScore Analytics — Cloud & Big Data Insights from 40 Years of Video Game Sales

> *Cloud Computing & Big Data Exam Project — 2026*
> **Author:** Matteo Spata

A full end-to-end data pipeline that takes the classic **Video Game Sales** dataset from raw CSV to cloud storage, SQL analytics, distributed Spark processing, machine learning, and an interactive dashboard — exploring four decades of the gaming industry, from the Atari era to the Wii Sports phenomenon.

---

## 📋 Table of Contents

1. [Overview](#-overview)
2. [Tech Stack](#-tech-stack)
3. [Project Architecture](#-project-architecture)
4. [Dataset](#-dataset)
5. [Cloud Setup](#-cloud-setup)
6. [Analytics: The Five Business Questions](#-analytics-the-five-business-questions)
7. [Apache Spark Analysis](#-apache-spark-analysis)
8. [Machine Learning: Hit-or-Flop Predictor](#-machine-learning-hit-or-flop-predictor)
9. [Dashboard](#-dashboard)
10. [Key Findings](#-key-findings)
11. [Limitations & Future Work](#-limitations--future-work)

---

## 🕹️ Overview

Every video game ever made leaves a trail of numbers behind it — units sold, regions conquered, platforms outlived. This project turns that trail into a structured, cloud-native analytics pipeline built around a single question: **what made a game a hit, and why?**

Starting from a public Kaggle dataset of over 16,000 game releases, the project ingests, queries, and models the data twice — once in **Google BigQuery** with pure SQL, and once in **Apache Spark** with both SQL and DataFrame APIs — before training a classifier to predict commercial success and surfacing everything in an interactive dashboard.

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Cloud Platform | Google Cloud Platform |
| Storage | Google Cloud Storage (GCS) |
| Data Warehouse / SQL Engine | Google BigQuery + BigQuery ML |
| Distributed Processing | Apache Spark (PySpark, via Google Colab / Managed Spark) |
| Machine Learning | Spark MLlib (Random Forest Classifier) |
| Visualization | Matplotlib, Looker Studio |
| Notebook Environment | Google Colab / Jupyter |
| Language | Python, SQL |

## 🏗️ Project Architecture

```
Kaggle CSV ──upload──▶ Cloud Storage Bucket ──load──▶ BigQuery Table
                              │                              │
                              │                         SQL Analytics (5 queries)
                              ▼                              │
                     Apache Spark (Colab) ◀──────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                            ▼
        Spark SQL / DataFrame         Spark MLlib (Random Forest)
           (same 5 queries)             Hit / Flop Predictor
                              │
                              ▼
                    Looker Studio Dashboard
```

The same five analytical questions are answered **twice** — once in BigQuery SQL and once in Spark, using both the SQL interface and native DataFrame operators — to compare syntax, performance, and developer ergonomics across a managed data warehouse and a distributed compute engine.

## 📊 Dataset

**Source:** [Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales) (Kaggle, scraped from VGChartz)

The dataset contains sales figures for video games that sold over 100,000 copies, spanning **1980–2020** across platforms, genres, and publishers.

| Column | Type | Description |
|---|---|---|
| `Rank` | Integer | Ranking based on global sales |
| `Name` | String | Title of the video game |
| `Platform` | String | Release platform (e.g. PS4, NES, PC) |
| `Year` | Float | Year of release |
| `Genre` | String | Game genre (Action, Sports, RPG, etc.) |
| `Publisher` | String | Publisher of the game |
| `NA_Sales` | Float | North America sales (millions of units) |
| `EU_Sales` | Float | Europe sales (millions of units) |
| `JP_Sales` | Float | Japan sales (millions of units) |
| `Other_Sales` | Float | Rest of world sales (millions of units) |
| `Global_Sales` | Float | Total worldwide sales (millions of units) |

## ☁️ Cloud Setup

A dedicated GCP project, **`ccbd-exam-2026`**, hosts the entire pipeline. The raw CSV and all query exports live in a Cloud Storage bucket:

| Resource | Value |
|---|---|
| Project ID | `ccbd-exam-2026` |
| Bucket | `ccbd-exam-2026-spatamatteo-bucket` |
| Region | `us-central1` |
| Storage class | Standard |

The dataset was uploaded via Cloud Shell with `gsutil`, then loaded into a BigQuery dataset (`videogame_sale_us`, table `vg_ml_features`) for SQL analysis. All query result sets are exported back to the bucket under `risultati_query/`.

## 🔍 Analytics: The Five Business Questions

Each query below was run in the **BigQuery Web Console** and via a Jupyter notebook interfacing BigQuery, with results visualized as charts.

| # | Question | What it reveals |
|---|---|---|
| **Q1** | Which publishers had the highest average sales? | Top publishers (≥ 50 games released) ranked by average sales per game, paired with their best-selling title. |
| **Q2** | What are the best-selling genres per country? | Yearly market share (%) of the five major genres — Action, Platform, Sports, Role-Playing, Adventure. |
| **Q3** | Which platform has been active the longest? | Lifespan (first-to-last release year) and total sales of every platform with 100+ titles. |
| **Q4** | What are the best-selling video games of all time? | Top 10 titles by aggregated global sales across all platforms. |
| **Q5** | When was the golden age of each console? | The single best-selling year ("golden year") for each platform. |

Each question is implemented with window functions, CTEs, and aggregate queries — for example, Q1 uses a `ROW_NUMBER()` window function to attach each publisher's best-selling title to its aggregate stats in a single pass.

## ⚡ Apache Spark Analysis

The same five questions are re-implemented in a Google Colab notebook connected to **Google Cloud's Managed Service for Apache Spark**, each one solved with **two parallel approaches**:

- **Spark SQL** — the BigQuery queries translated almost directly into `spark.sql()` calls against a temp view.
- **Spark DataFrame operators** — the equivalent logic expressed with `groupBy`, `agg`, `Window`, and column expressions.

This side-by-side implementation highlights how declarative SQL and the programmatic DataFrame API converge on identical results through very different code shapes, and each result is paired with a Matplotlib visualization (bar charts, pie charts, time series).

## 🤖 Machine Learning: Hit-or-Flop Predictor

The central modeling question: **can a game's success be predicted before it's even released, from nothing but its genre, platform, publisher, and year?**

A game is labeled a **"hit"** if its global sales reach ≥ 1 million units, and a **"flop"** otherwise. The classifier was trained twice:

1. **BigQuery ML** — a `random_forest_classifier` model (100 trees, max depth 10) trained directly in SQL with `CREATE MODEL`.
2. **Spark MLlib** — an equivalent pipeline (`StringIndexer` → `VectorAssembler` → `RandomForestClassifier`, 100 trees, max depth 10) trained and evaluated on an 80/20 split.

**Results (Spark MLlib):**

| Metric | Score |
|---|---|
| ROC-AUC | ≈ 0.78 |
| Strongest predictor | Publisher |

A confusion matrix and feature-importance chart accompany the evaluation, confirming that **publisher identity** carries more predictive signal than genre, platform, or release year alone.

## 📈 Dashboard

All query results feed into an interactive **[Looker Studio dashboard](https://datastudio.google.com/s/p0SgBpXp4JA)** connected live to the BigQuery dataset `ccbd-exam-2026.videogame_sale_us`, while the chart-by-chart breakdown for each query lives alongside the Spark analysis in the notebook itself.

## 🏆 Key Findings

| # | Query | Key Insight |
|---|---|---|
| Q1 | Top Publishers | **Nintendo** leads with 1,813M total units sold, driven by Wii Sports |
| Q2 | Genre Trends | **Action** games dominate from 2000 onward; Platform genre peaked in the 80s–90s |
| Q3 | Platform Lifespan | **PC** and **DS** have the longest lifespans (30+ years); **PS2** leads in total sales |
| Q4 | Best-Selling Games | **Wii Sports** is #1 with 82.74M units sold globally |
| Q5 | Golden Era | **PS2** peaked in 2004; **Wii** in 2009; **Xbox 360** in 2011 |
| ML | Hit/Flop Predictor | Random Forest achieves **ROC-AUC ≈ 0.78** — Publisher is the strongest predictor |

## ⚠️ Limitations & Future Work

**Current limitations:**

- The dataset only covers releases through 2020, missing the most recent console generation entirely (no *Elden Ring*, *Hogwarts Legacy*, *God of War Ragnarok*, etc.).
- The mobile gaming boom is not represented.
- Sales figures count physical copies only — digital sales are excluded.
- The hit/flop classes are significantly imbalanced.
- No time-series forecasting is currently performed.

**Planned improvements:**

- Class balancing techniques (SMOTE or class weighting) for the Random Forest model.
- Gradient boosting models (XGBoost, LightGBM) to better handle class imbalance.
- Refreshing the dataset with more recent releases.
- Time-series forecasting of sales trends by genre and platform.
- NLP-based sentiment analysis on game reviews to identify which qualitative factors (story, gameplay, graphics, multiplayer) most influence sales.

---

*Built with Google Cloud Platform, BigQuery, and Apache Spark as part of the Cloud Computing & Big Data exam, 2026.*
