# 📊 Automated SQL Trading Journal & Performance Analyzer

A financial data engineering and analytics project built to replace traditional trading journals with an automated relational database pipeline and a Python statistical engine. This tool processes historical trade logs to uncover hidden behavioral patterns, risk metrics, and time-based profitability insights.



## 🛠️ Tech Stack & Technical Skills
* **Language:** Python 3 (Jupyter Notebook)
* **Database Management:** SQL (SQLite)
* **Data Analytics & Engineering:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn

## 📈 Core Analytical Features Included
1. **Relational Database Architecture:** Programmed a robust SQL schema via `sqlite3` to ensure efficient data persistence for complex trading logs (Asset, Volume, Direction, Entry/Exit Prices, Timestamps, and Strategies).
2. **Statistical Computing Engine:** Automated the extraction of institutional risk parameters using Pandas:
   * **Win Rate (%)**
   * **Profit Factor** (Gross Profit / Gross Loss)
   * **Net Profitability ($)**
3. **Time-Series & Behavioral Analytics:** Extracted temporal components from raw SQL datetime timestamps to evaluate cross-sectional performance by days of the week and strategic market hours.
4. **Programmatic AI Feedback:** Designed automated data-driven alerts that flag structural losses and behavioral leaks on specific asset-day combinations (e.g., detecting accumulated losses on Gold on specific days).

## 📊 Performance Visualizations
The system processes relational database records to render advanced analytical dashboards:
* **Account Equity Curve:** Tracks cumulative portfolio growth, equity compounding, and drawdown recovery over time.
* **Time-Series Distributions:** Visualizes Net Profit/Loss categorized by the day of the week using Seaborn charts to pinpoint and mitigate behavioral capital leaks.

## 🚀 Project Architecture & Execution Flow
The project is completely self-contained within the environment and executes across these automated steps:
1. **Database Initialization:** Automatically compiles the local `trading_journal.db` database and structural tables.
2. **Data Ingestion (Seeding):** Generates statistically distributed, simulated multi-asset trade records to evaluate the analytics engine.
3. **Statistical Auditing:** Runs advanced Pandas aggregation pipelines to output a formal performance report to the terminal.
4. **Data Visualization:** Deploys Matplotlib and Seaborn visualization windows to map equity growth and time-series breakdowns.
