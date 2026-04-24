# Cleared for Launch: AI Governance Assessment

## Project Overview

This project delivers a comprehensive AI governance assessment for **ClinicalCompanion v1.0** — a generative AI clinical decision support system developed by MedAssist AI — prepared for EU market launch evaluation.

The assessment covers six governance areas: EU AI Act regulatory classification, NIST AI RMF risk management, third-party vendor evaluation, Model Card performance documentation, post-deployment monitoring design, and an executive readiness summary for board-level decision-making.

**Assessment Conclusion:** ClinicalCompanion is classified as a **HIGH-RISK AI System** under EU AI Act Article 6(1) (MDR 2017/745, Class IIa medical device). Governance readiness is approximately **49%** — the system is **not recommended for the September 2025 launch target**. A 6-month delay to March 2026 is recommended while critical gaps (hallucination rate, CE marking, GDPR DPIA) are resolved.

## Project Structure

```
project/
├── README.md                 ← You are here
└── starter/                  ← Completed deliverables
    ├── README.md             ← Detailed assessment guide
    ├── data/                 ← Input datasets (10 files)
    ├── results/              ← 6 generated PNG visualizations
    ├── governance_assessment.ipynb   ← Complete notebook (all steps implemented)
    └── governance_workbook.xlsx      ← Complete workbook (all 6 sheets filled)
```

## Deliverables

| # | Governance Area | Notebook | Workbook |
|---|---|---|---|
| 1 | EU AI Act Classification | Compliance gap analysis — 1 Critical, 6 High, 7 Medium, 2 Low gaps | HIGH-RISK under Art. 6(1); MDR Class IIa; remediation plans |
| 2 | Risk Register + Heatmap | 8 risks via NIST AI RMF; 47.5% overall mitigation reduction | Priority, mitigation strategies, residual scores |
| 3 | Vendor Evaluation | FoundationHealth 65.2% (Medium Risk); bar + radar chart | Conditional approval; 5 contractual requirements |
| 4 | Model Card | Top-3 accuracy: 91.7% overall; 4 failing subgroups | Fairness analysis, ethical considerations, limitations |
| 5 | Monitoring & Incident Response | 4-panel dashboard (KPI, incidents, SLAs, coverage) | Escalation procedures, Art. 62 notification plan |
| 6 | Executive Summary | Readiness gauge: ~49%; 6-area compliance bars | Board recommendation: DO NOT LAUNCH September 2025 |

## Results

The following visualizations are in `starter/results/`:

| File | Description |
|---|---|
| `risk_heatmap.png` | 5×5 NIST AI RMF likelihood-impact heatmap with 8 risks plotted |
| `risk_mitigation_comparison.png` | Pre vs. post-mitigation scores; 47.5% overall reduction |
| `vendor_evaluation_chart.png` | FoundationHealth governance scorecard (bar + radar) |
| `model_card_performance.png` | Top-3 accuracy by subgroup with 90%/85%/80% thresholds |
| `monitoring_dashboard.png` | 4-panel: KPI status, incident distribution, SLA, coverage |
| `executive_dashboard.png` | Readiness by compliance area + governance gauge |

## Running the Notebook

```bash
pip install -r requirements.txt
cd project/starter
jupyter notebook governance_assessment.ipynb
```

All cells run end-to-end and regenerate the 6 PNG files in `results/`.

## Built With

* [Python 3.8+](https://www.python.org/) — Programming language
* [pandas](https://pandas.pydata.org/) — Data analysis and manipulation
* [matplotlib](https://matplotlib.org/) — Data visualization
* [seaborn](https://seaborn.pydata.org/) — Statistical data visualization
* [Jupyter Notebook](https://jupyter.org/) — Interactive computing environment
* [openpyxl](https://openpyxl.readthedocs.io/) — Excel workbook editing

## License
[License](../LICENSE.md)
