# F1 Race Strategy Intelligence: Fuel-Corrected Tyre Degradation and Pit-Stop Optimisation

**Name:** Nathania Nadhine Djoenarko · **NIM:** 2802419080 · **Class:** LA18
**Course:** Enterprise Analytics (ISYS6933003)

## Summary

A Formula 1 race strategist must decide when to pit and which tyre compound to fit. Every stop costs 19–35 s in the pit lane, and every lap on an ageing tyre is slower. Raw lap times hide tyre wear, because the car gets faster as fuel burns off. This project uses 78,007 valid laps from 90 dry races (2022–2025) for three tasks. First, it measures fuel-corrected degradation: SOFT +0.059, MEDIUM +0.037 and HARD +0.031 s per lap of tyre age. Second, it predicts lap pace with Linear Regression, with a test MAE in 2025 of 0.63 s against a baseline of 0.95 s. Third, it simulates pit strategies. For the 2025 Bahrain winner, a one-stop MEDIUM → HARD plan with the stop on lap 28 is 18.3 s faster than the two-stop plan used, under the model's assumptions. A robustness test on the 2026 regulation era shows that the model must be retrained after about 12 races.

## Dataset

|||
|-|-|
|Source|TracingInsights F1 data archive: https://tracinginsights.com/data/ (repositories https://github.com/TracingInsights/2022, /2023, /2024, /2025, /2026; files `<Grand Prix>/Race/session\_laptimes.json` and `session\_info.json`)|
|Original data|Official Formula 1 live timing processed with FastF1 (https://github.com/theOehrly/Fast-F1)|
|Licence|MIT (2022–2024 repositories), Apache-2.0 (2025 repository). Underlying data © Formula 1, used for non-commercial education; TracingInsights and FastF1 are not affiliated with Formula 1.|
|Size|Raw: 101,297 laps × 30 columns, 92 races. After preprocessing: 78,007 laps, 90 races. The 2026 data (23 races) is used only for the robustness test.|

Why not FastF1 directly? Since October 2026, uncached FastF1 sessions need a paid F1 TV subscription (HTTP 401), so the notebook would not be reproducible. The TracingInsights archive publishes the same FastF1 lap tables publicly.

## Key questions

||Type|Question|
|-|-|-|
|KQ1|Descriptive|How many seconds per lap do SOFT, MEDIUM and HARD tyres lose as they age once the fuel effect is removed, and how does this differ by circuit?|
|KQ2|Predictive|How accurately can we predict a lap's time relative to the race median from race progress, compound, tyre age, track temperature and team strength?|
|KQ3|Prescriptive|Which pit-stop plan (stops, pit laps, compounds) gives the lowest predicted total race time, and how sensitive is it to the pit-loss and degradation assumptions?|

## Dashboard

* **Public link (no login):** https://nnadhine.github.io/uas-2802419080-f1-pitstrategy/dashboard/dashboard.html
* **File in this repository:** [`dashboard/dashboard.html`](dashboard/dashboard.html). This is one self-contained HTML file. Download it and open it in any browser; no internet connection is needed.
* Contents: 6 KPI cards, season and circuit filters, 5 charts, and an interactive pit-stop simulator that covers 21 races from 2025. Screenshots are in [`dashboard/screenshots/`](dashboard/screenshots/).

## Repository structure

```
uas-2802419080-f1-pitstrategy/
├── README.md
├── report/Report\_Enterprise Analytics - Final Report - 2802419080.pdf   final report (+ figures/ used in the report)
├── notebook/2802419080\_analysis.ipynb      Steps 1–5, outputs saved
├── dashboard/dashboard.html                built by the notebook (Step 5)
├── dashboard/template.html                 dashboard layout; the notebook inserts the data
├── dashboard/screenshots/
├── data/raw/tracinginsights/<year>/<GP>/   JSON as downloaded (cache)
├── data/processed/                         13 CSV tables produced by the notebook
├── pipeline/data\_pipeline.png
└── requirements.txt
```

## How to run the notebook

**Google Colab (recommended)**

1. Open the notebook directly in Colab: https://colab.research.google.com/github/nnadhine/uas-2802419080-f1-pitstrategy/blob/main/notebook/2802419080\_analysis.ipynb
2. Choose **Runtime → Restart and run all**. The first cell clones this repository into `/content` and switches to its `notebook/` folder, so all relative paths and the dashboard template work.

**Local**

```
git clone https://github.com/nnadhine/uas-2802419080-f1-pitstrategy.git
cd uas-2802419080-f1-pitstrategy
pip install -r requirements.txt
cd notebook
jupyter notebook 2802419080\_analysis.ipynb   # then Kernel → Restart \& Run All
```

Notes:

* All paths are relative (`../data/...`), and the random seed is fixed at 42.
* If `data/raw/` is empty, the notebook downloads the JSON files from GitHub automatically (about 40 MB) and caches them.
* A full run takes about 1–2 minutes.
* The last cell rebuilds `dashboard/dashboard.html` from `dashboard/template.html`.

## Use of AI tools

I used ChatGPT (OpenAI) and Claude (Anthropic) to discuss the project's feasibility, identify potential analytical approaches, and explore relevant aspects of Formula 1 data. Claude assisted with writing and explaining the Python notebook code, developing the HTML dashboard, and drafting the report. ChatGPT was used to review and correct the report's grammar and spelling. I independently reran the notebook and verified the reported results. Further details and example prompts are provided in the Appendix.
