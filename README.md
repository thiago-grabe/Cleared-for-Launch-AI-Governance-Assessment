# Cleared for Launch: AI Governance Assessment

Comprehensive AI governance assessment for **ClinicalCompanion v1.0** — a generative AI clinical decision support system prepared for EU market launch evaluation.

**Conclusion:** ClinicalCompanion is a **HIGH-RISK AI System** under EU AI Act Article 6(1) (MDR 2017/745, Class IIa). Governance readiness is ~**49%**. Launch on the September 2025 target is not recommended — a 6-month delay to March 2026 is advised to close critical gaps (hallucination rate 3.4% vs <2.0% target, CE marking, GDPR DPIA).

## Repository Structure

```
.
├── README.md
├── LICENSE.md
├── CODEOWNERS
├── requirements.txt
├── governance_assessment.ipynb   ← Analysis notebook (Steps 0–8)
├── governance_workbook.xlsx      ← Written assessment (6 sheets)
├── data/                         ← Input datasets (do not modify)
│   ├── system_spec.json
│   ├── training_data_summary.csv
│   ├── performance_metrics.csv
│   ├── risk_register.csv
│   ├── vendor_assessment.csv
│   ├── vendor_profile.json
│   ├── eu_ai_act_requirements.csv
│   ├── monitoring_kpis.csv
│   ├── incident_types.csv
│   └── severity_levels.csv
└── results/                      ← Generated visualizations
    ├── risk_heatmap.png
    ├── risk_mitigation_comparison.png
    ├── vendor_evaluation_chart.png
    ├── model_card_performance.png
    ├── monitoring_dashboard.png
    └── executive_dashboard.png
```

## Governance Areas

| # | Area | Notebook Output | Workbook Sheet |
|---|---|---|---|
| 1 | EU AI Act Classification | Compliance gap analysis — 1 Critical, 6 High, 7 Medium, 2 Low | Classification reasoning + remediation plans |
| 2 | Risk Register | NIST AI RMF heatmap + mitigation comparison | 8 risks with mitigations and residual scores |
| 3 | Vendor Evaluation | Scorecard bar chart + radar (FoundationHealth 65.2%) | Conditional approval + 5 contractual requirements |
| 4 | Model Card | Disaggregated Top-3 accuracy across 10 subgroups | Fairness analysis, ethical considerations, limitations |
| 5 | Monitoring & Incidents | 4-panel dashboard (KPI, incidents, SLAs, coverage) | Escalation procedures + Article 62 notification plan |
| 6 | Executive Summary | Readiness gauge (~49%) + 6-area compliance bars | Board recommendation: DO NOT LAUNCH Sept 2025 |

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook governance_assessment.ipynb
```

All notebook cells run end-to-end from the repo root and regenerate the 6 PNG files in `results/`.

## Stack

- Python 3.8+ · pandas · numpy · matplotlib · seaborn · jupyter · openpyxl

## License

[LICENSE.md](LICENSE.md)
