# UrjaPulse AI — Smart Energy Consumption Monitoring & Optimization System

A comprehensive, software-only smart energy monitoring, Indian DISCOM Time-of-Use (ToU) billing, automated load-shifting, anomaly detection, and predictive ML forecasting web application designed for academic capstone showcases.

## Features
1. **Virtual Smart Meter Streaming (BIS IS 16444)**: 15-minute interval telemetry simulation across 6 disaggregated residential/commercial circuits (1.5T Inverter AC, EV Level-2 Charger, Storage Geyser, Induction Kitchen, Base Load, and 3.0 kWp Rooftop Solar PV).
2. **Indian DISCOM ToU & Progressive Slab Engine**: Supports DERC Delhi, MERC Maharashtra, BESCOM Karnataka, and UPPCL Noida with Solar Hours (-20%), Off-Peak (-10%), and Evening Peak (+25%) ToU multipliers, telescopic billing slabs, Fixed Load Charges, FPPAS, and Electricity Duty.
3. **Automated Closed-Loop Optimization Rules**: Peak-hour AC eco-setback, Solar-surplus EV/Geyser scheduling, Progressive slab-jump guardrails, and midnight standby cutoff.
4. **Anomaly Injection & Detection Sandbox**: Simulates AC compressor stall, stuck geyser thermostat, grid voltage sag, and neutral bypass tampering with live rolling Z-score and Isolation Forest scoring.
5. **In-Browser ML Forecasting Arena**: Trains Multivariate Ridge Regression (L2) and a 12-tree Bootstrapped Random Forest Regressor directly in JavaScript with RMSE, MAE, R², and feature importance metrics.
6. **Daily Analytics & CSV Export**: 30-day grid import/solar charts, appliance share doughnut chart, and one-click CSV audit download.

## Deploying on Render.com (Free Static Site)
1. Push all files in this folder (`index.html`, `render.yaml`, `README.md`) to a GitHub repository.
2. Go to [Render Dashboard](https://dashboard.render.com) -> **New +** -> **Static Site**.
3. Connect your GitHub repository, leave **Build Command** empty, and set **Publish Directory** to `.` (root).
4. Click **Create Static Site**.
