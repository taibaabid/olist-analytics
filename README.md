# Olist End-to-End Analytics Project

Introduction to Data Science, Assignment 3+4 | Taiba Abid Jahangir (03-134241-056) | Track 3: Business / Data Analyst

**Business question:** where should Olist act first to cut late deliveries and protect customer reviews?

**Answer:** late orders score 2.57 stars against 4.29 for on-time orders (gap -1.73, 95% CI -1.77 to -1.69, Cliff's delta -0.55). Fixing delivery in Rio de Janeiro and Bahia first would remove about 1,255 late orders and, if the link is causal, up to about 563 one- or two-star reviews.

## Data
Brazilian E-Commerce Public Dataset by Olist (Kaggle: `olistbr/brazilian-ecommerce`). The CSVs are not stored in this repo; download them from Kaggle.

## Architecture
Microsoft Fabric workspace `Olist_Analytics_TaibaAbid`, lakehouse `olist_lakehouse`: Bronze (raw Delta tables) -> Silver (cleaned, 10 quality checks) -> Gold (star schema: 1 fact, 4 dimensions) -> Direct Lake semantic model -> Power BI report.

## Repository structure
- `notebooks/` Python notebooks, run in order with PySpark and `olist_lakehouse` attached:
  00 bronze validation, 01 silver cleaning, 02 Great Expectations, 03 gold star schema, 04 analysis, 05 model optimisation, 06 Track 3
- `powerbi/` Power BI report (`olist_report.pbix`), live connected to the model `olist_semantic_model`
- `docs/` memo, technical appendix, deck, VertiPaq metrics (before/after), performance exports
- `screenshots/` process and optimisation evidence

## Results in brief
- Model size 35.71 MiB -> 13.36 MiB (-62.6%); Best Practice Analyzer 130 -> 48 objects; query time unchanged (memory gain only)
- GMV $13.59M, 98,666 orders, AOV $137.75, 8.1% of delivered orders late
- Track 3: OTIF proxy 90.7%, NPS proxy 34.8, 3.0% repeat customers, freight what-if +10% = +$225K

## Limitations
Association, not causation; self-selected reviews; no cost or margin data; OTIF is a proxy; data ends in 2018. Dataflow Gen2 file upload was blocked by a licence issue, so tables were loaded with Load to Tables and a Spark notebook.

## AI-use note
I used Claude (Anthropic) for guidance, code scaffolding, DAX and draft text. I ran and verified every step and edited all documents.

## Reproduce
Install `requirements.txt`, download the CSVs from Kaggle, load them into a Fabric lakehouse, then run notebooks 00 to 06 in order.
