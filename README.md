# ⚡ UrjaPulse AI: Smart Energy Consumption Monitoring & Optimization System

> A software-only smart energy platform that simulates a BIS IS 16444 smart meter, bills usage under Indian DISCOM Time-of-Use tariffs, automatically shifts loads to cut costs, flags faults in real time, and forecasts consumption with machine learning that trains in your browser.

[![Deploy on Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render&logoColor=white)](https://dashboard.render.com)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS%20%7C%20Canvas-10b981)
![Dependencies](https://img.shields.io/badge/dependencies-none-38bdf8)

## Overview

Households and small businesses in India face rising electricity bills driven by progressive slab pricing, peak-hour surcharges and wasted standby load. **UrjaPulse AI** shows how software alone can address this. It streams realistic meter data, calculates the bill the way a distribution company (DISCOM) would, applies automatic optimization rules, detects abnormal consumption, and predicts future demand.

It runs entirely client-side as a single static page. There is no backend, database or build step, so it deploys in under a minute and works offline once loaded.

## Key Features

| # | Module | What it does |
|---|--------|--------------|
| 1 | **Virtual Smart Meter** | Streams 15-minute interval telemetry (BIS IS 16444 style) across 6 circuits: 1.5T inverter AC, EV Level-2 charger, storage geyser, induction kitchen, base load, and a 3.0 kWp rooftop solar PV system. |
| 2 | **Indian ToU and Slab Billing Engine** | Supports **DERC Delhi, MERC Maharashtra, BESCOM Karnataka and UPPCL Noida**. Applies telescopic slabs, Solar Hours (−20%), Off-Peak (−10%) and Evening Peak (+25%) multipliers, plus fixed load charges, FPPAS and electricity duty. |
| 3 | **Closed-Loop Optimization** | Automatic rules for peak-hour AC eco-setback, solar-surplus EV and geyser scheduling, slab-jump guardrails, and midnight standby cutoff. |
| 4 | **Anomaly Lab** | Inject faults such as AC compressor stall, stuck geyser thermostat, grid voltage sag and neutral-bypass tampering, then watch rolling Z-score (\|z\| > 2.8σ) and Isolation Forest scoring catch them. |
| 5 | **ML Forecasting Arena** | Trains a multivariate **Ridge Regression (L2)** and a 12-tree bootstrapped **Random Forest Regressor** directly in JavaScript. Reports RMSE, MAE, R² and feature importance. |
| 6 | **Analytics and Export** | 30-day grid-import vs solar charts, appliance share doughnut, and one-click CSV audit download. |

## How It Works

```
 Virtual Smart Meter ──► ToU + Slab Billing Engine ──► Optimization Rules
 (15-min telemetry,        (DISCOM tariffs, FPPAS,       (load shifting,
  6 circuits + solar)       duty, fixed charges)          slab guardrails)
          │                                                     │
          └──────────► Anomaly Detection ◄──────────────────────┘
                       (Z-score + Isolation Forest)
          │
          └──────────► ML Forecasting (Ridge vs Random Forest) ──► Dashboard + CSV
```

## Tech Stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript (no frameworks)
- **Visualization:** HTML5 Canvas charts (no charting libraries)
- **ML:** Ridge Regression and Random Forest implemented from scratch in JavaScript
- **Hosting:** Any static host (Render, GitHub Pages, Netlify, Vercel)

## Getting Started

**Run locally**

```bash
git clone https://github.com/<your-username>/urjapulse-ai.git
cd urjapulse-ai
# open index.html in your browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

**Deploy on Render (free static site)**

1. Push this repository to GitHub.
2. In the [Render Dashboard](https://dashboard.render.com), choose **New + → Static Site** and connect the repo.
3. Leave **Build Command** empty and set **Publish Directory** to `.`
4. Click **Create Static Site**. The included `render.yaml` can also be used as a Blueprint.

## Project Structure

```
├── index.html     # Complete application (UI, simulation, billing, anomaly, ML)
├── render.yaml    # Render static-site blueprint
└── README.md
```

## Use Cases

- Academic capstone and final-year project showcase
- Demonstrating ToU tariff impact and load-shifting savings
- Teaching applied ML (regression, ensembles) and anomaly detection
- Prototype for a home energy management system (HEMS)

## Roadmap

- Connect to real smart-meter or IoT data over MQTT/REST APIs
- Live weather and solar-irradiance API integration
- Additional DISCOM tariffs and states
- Gradient Boosting and SVM models in the forecasting arena
- Persistent history with a backend and database

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss major changes.

## License

Released under the [MIT License](LICENSE). Add a `LICENSE` file before publishing.
