# Market & Macro Intelligence System (market-intel-system)

90-Day Forge Flagship Project (Start: 28 Des 2026) — **AI & Data Systems Builder**.

## Arsitektur
- sql/ — Skema SQLite (schema.sql) & query analisis (nalysis_queries.sql)
- src/ — Ingestion Python (yfinance + makro), isk_engine.py (Monte Carlo VaR 95% & Max Drawdown), & i_analyst.py (LLM structured output + guardrails)
- data/ — Penyimpanan lokal market.db (SQLite)
- docs/ — Catatan ekonomi, ERD, & dokumentasi
