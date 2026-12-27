# Supplier Diversity Analysis (2025)

A reproducible Python review of 2025 California hospital vendor filings built around the six CRISP-DM stages.

## Contents
- Scope
- Layout
- Six Stages
- Charts
- Local Setup
- Takeaways

## Scope
California hospitals submit annual spending across four main vendor groups—Minority, Women, LGBT, and Disabled Veteran firms—split into direct (Tier I) and subcontracted (Tier II) totals. This project turns the raw Excel workbook into clean metrics by ownership, rural status, and purchasing group.

## Layout
Three notebooks cover initial profiling (`data_understanding.ipynb`) and follow-up statistical checks (`stats001.ipynb`, `stats002.ipynb`), backed by three directories (`data/`, `charts/`, `src/`) and `uv` environment files (`pyproject.toml`, `uv.lock`).

## Six Stages

### 1. Business Goals
Our aim is to Measure diverse spending share across ownership categories, compare rural and urban hospitals, and track volume tied to major purchasing groups by answering the following questions. 

1. Ownership & Geographic Patterns: How does diverse procurement vary by hospital ownership (Type_Control) and Urban vs. Rural setting?
2. GPO Influence: Which Group Purchasing Organizations (Third_Party_Name) account for the largest volume of diverse hospital spend?
3. Scale vs. Share: Does higher total hospital procurement translate proportionally into diverse supplier spend, or do smaller community hospitals outperform on percentage share?

### 2. Initial Audit
Inspecting all 80 columns exposed empty Tier II cells, inconsistent purchasing-group names, extra spaces in facility names, and zero-spend rows where parent health systems file consolidated totals.

### 3. Cleaning & Features
Deduplicated records on `HCAI_ID`, mapped the `Rural` indicator to `Urban` or `Rural`, merged spelling variants into `Vizient`, `HealthTrust (HPG)`, and `Premier`, replaced blank spend fields with `0.0`, and guarded percentage ratios against zero denominators.

### 4. Exploration & Stats
Aggregated totals across ownership, setting, and purchasing groups, then compared facility scale against diverse dollars using a log-log scatter plot.

### 5. Checks
Confirmed unique facility identifiers, zero missing numbers across spend columns, Tier I plus Tier II alignment with combined totals after multi-certification adjustments, and narrative notes explaining consolidated filings.

### 6. Output
Saved the cleaned `.xlsx` workbook inside `data/`, exported high-resolution PNG figures into `charts/`, and pushed the notebooks to GitHub.

## Charts
- `charts/procurement_vs_diverse_scatter.png` — Log-log view of total spending against diverse spending, highlighting urban versus rural clusters and high-share community hospitals.
- `charts/diverse_spend_by_ownership.png` — Horizontal bars ranking total diverse dollars across hospital control types.

## Local Setup
```bash
git clone https://github.com/MLM-47/hospital_supplier_diversity
cd hospital_supplier_diversity
uv sync
uv run jupyter lab
```

## Takeaways
1. Exclude zero-spend parent-rolled rows before computing median or mean shares.
2. Pair raw dollar totals with share percentages so smaller community hospitals with strong ratios stay visible.
3. Replace free-text purchasing-group fields with dropdown choices and default empty Tier II entries to `0`.

## Author
- GitHub: [@MLM-47](https://github.com)
- Medium:Cleaning and Analyzing California’s 2025 Hospital Supplier Diversity(https://medium.com/@mlevix23/cleaning-and-analyzing-californias-2025-hospital-supplier-diversity-data-using-python-pandas-7e2f61c899b9)



