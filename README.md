<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# OptiChain AI (Copy)

A compact, full-stack prototype for inventory forecasting, probability-of-sell (ESR), allocation optimization, and what-if simulation — combining Python supply-chain engines with a TypeScript React frontend and GenAI-driven narratives.

---

## 🔍 Project Overview

Key features:

- ML Forecasting & Feature store ideas (LightGBM/XGBoost-ready) — per-SKU × store forecasts with uncertainty and explainability.
- ESR (Sell-Through Probability) model to estimate P(sell within horizon).
- MEIO (Multi-Echelon Inventory Optimization) — safety-stock recommendations and policy outputs.
- Allocation Engine — MIP-based optimizer (PuLP) to generate allocation recommendations.
- What-If Simulator — discrete-event scenario runner (Monte Carlo-ready).
- Core web UI (Vite + React + TypeScript) for dashboards, allocations, forecasting, and simulation.

---

## 🧩 Tech Stack

- Frontend: React, TypeScript, Vite, Recharts, lucide-react
- Backend/Engines: Python scripts (MEIO, ESR, Allocation, Data Seeder)
- Data & Auth: Supabase (Postgres)
- GenAI: Google GenAI client (optional, for narrative generation)

---

## 🚀 Quickstart — Local Development

Prerequisites:
- Node.js (>=18)
- Python (>=3.10)
- A Supabase project with the expected tables (see Schema below)

1) Frontend

```bash
# from repo root
npm install
npm run dev
```

Open http://localhost:5173 (Vite default).

2) Backend / Python engines

Create a virtual environment and install Python dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pandas numpy scipy supabase python-dotenv pulp
```

3) Environment variables

Create a `.env` file (or use OS env vars) with:

```
SUPABASE_URL=your-supabase-url
SUPABASE_KEY=your-supabase-key
GEMINI_API_KEY=your-google-genai-key  # optional, for narratives
```

> ⚠️ Security note: The repo contains examples with hard-coded Supabase keys in some scripts (`allocationEngine.py`, `esr.py`) — **do not** commit real keys. Move keys into `.env` and update the scripts to read from environment variables.

4) Seed sample data (optional)

```bash
python data_seeder.py
```

5) Run engine examples

```bash
python meio_engine.py   # safety stock recommendations
python esr.py           # sell-through probabilities
python allocationEngine.py  # allocation optimizer (writes 'allocations' table)
```

---

## 📁 Expected Supabase Tables & Key Columns

- `locations`: id, name, type, parent_location_id
- `skus`: id, name, cost_price
- `inventory_params`: sku_id, location_id, avg_daily_demand, std_dev_demand, lead_time_days, service_level_target
- `meio_results`: sku_id, location_id, safety_stock_recommendation, narrative_status
- `allocations`: run_id, created_at, sku_id, location_id, allocated_quantity, safety_stock_target, current_inventory, status

These are inferred from the Python scripts; adjust schema to match your Supabase setup.

---

## 🛠 Development Notes

- Frontend routes: `Dashboard`, `Forecasting`, `Allocation`, `Simulation` are implemented in `components/` and orchestrated by `App.tsx`.
- Python engines are intentionally simple and illustrative — replace the mocked/simulated portions with your production data pipelines.
- Use `supabase` Python client to interact with the DB; consider adding tests and CI for critical pieces.

---

## ♻️ Contributing

Contributions are welcome. Please open issues or PRs. If adding features that interact with external credentials, add guidance for `.env` and mock/test credentials.

---

## 📜 License

This repository includes a `LICENSE` file. Review it for usage and distribution terms.

---

> 💡 Tip: Add a `requirements.txt` and a `make` or PowerShell script to standardize dev setup. Consider rotating any exposed keys and adding a `.env.example` to document required env variables.

---

Maintainer: The project is a work-in-progress prototype — issues and improvements welcome. ❤️
