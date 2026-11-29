# SupplyChainIQ — Full Architecture, Pipeline & Build History

This document gives any incoming teammate, engineer, or auditor a complete, end-to-end understanding of how **SupplyChainIQ** was architected, built, debugged, and prepared for production deployment.

---

## 1. Executive Summary

**SupplyChainIQ** is an intelligent, real-time logistics intelligence and shipment tracking SaaS platform designed for high-density logistics corridors across India. 

The platform bridges real-time vehicle telematics with predictive machine learning and dimensional data warehousing:
1. **Operational Visibility**: Real-time GPS waypoint tracking along major Indian transport corridors with live Leaflet maps, WebSockets, and operational controls.
2. **Predictive Intelligence**: Pre-trained XGBoost and Random Forest ML models predicting delay probabilities and estimating delay durations (hours) based on distance, cargo weight, weather severity, and traffic bottlenecks.
3. **Data Warehousing & BI**: A Star-Schema Data Warehouse populated via an automated, idempotent ETL pipeline, paired with an executive Streamlit analytics suite.

---

## 2. End-to-End System Pipeline & Architecture

```mermaid
flowchart TD
    subgraph UI ["User & Operational Interfaces"]
        NextJS["Next.js 14 Frontend (:3000)<br/>• Interactive Leaflet Map<br/>• Real-time Tracking Panel<br/>• Carrier SLA View<br/>• Anomaly Trigger Modal"]
        StreamlitApp["Streamlit BI Dashboard (:8501)<br/>• 6 Analytics Workspaces<br/>• Custom SQL Explorer<br/>• ML Model Comparison"]
    end

    subgraph BackendApp ["FastAPI Application Server (:8000)"]
        APIs["REST API Endpoints<br/>• /api/shipments<br/>• /api/predict/delay<br/>• /api/dashboard/kpis<br/>• /api/simulator/*"]
        WSManager["WebSocket Connection Manager<br/>• /api/ws/tracking<br/>• Real-time broadcast engine"]
        SimEngine["Telematics Simulator Loop<br/>• 9 Indian Corridor Routes<br/>• Waypoint progression<br/>• Anomaly & SLA triggers"]
    end

    subgraph MLEngine ["Machine Learning Engine"]
        XGBModel["Champion: XGBoost Classifier<br/>• Delay Risk (LOW/MED/HIGH)"]
        RFRegressor["Random Forest Regressor<br/>• Estimated Delay Hours"]
        MetaJSON["metadata.json<br/>• Multi-model comparison & metrics"]
    end

    subgraph DataStorage ["Data & Storage Layer"]
        OLTPDB[("Operational Database (PostgreSQL / SQLite)<br/>• Shipments, Events, Alerts, Carriers")]
        RedisCache[("Redis 7 Cache<br/>• Rate limiting & KPI caching")]
        RawStorage["Raw Storage Landing Zone<br/>• storage/raw/shipments/*.csv"]
    end

    subgraph WarehousePipeline ["Data Warehouse & ETL Pipeline"]
        ETL["ETL Pipeline Runner (etl/pipeline.py)<br/>• Feature Extraction & Cleaning<br/>• Surrogate Key Resolution<br/>• Idempotent Star Loading"]
        StarSchema[("Star Schema Data Warehouse<br/>• FactShipmentEvents (10k rows)<br/>• DimCarrier, DimRoute, DimTime<br/>• DimWeather, DimWarehouse, DimShipment")]
    end

    NextJS <-->|REST & WebSocket| BackendApp
    BackendApp <-->|Inference| MLEngine
    BackendApp <-->|Queries & Writes| OLTPDB
    BackendApp <-->|Cache| RedisCache
    RawStorage -->|Extract| ETL
    ETL -->|Transform & Load| StarSchema
    StreamlitApp -->|Direct Star Queries| StarSchema
    StreamlitApp -->|Metrics & Status| APIs
```

---

## 3. Core Modules Deep-Dive

### Module A: Next.js Frontend & Interactive Map (`frontend/`)
- **Tech Stack**: Next.js 14 (App Router), React 18, Tailwind CSS, Leaflet / React-Leaflet, Lucide Icons, Recharts.
- **Dynamic Configuration**: `frontend/lib/config.ts` dynamically switches between local development (`localhost:8000`) and cloud production via `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_WS_URL`.
- **Live WebSocket Synchronization**: Connects to `ws://.../api/ws/tracking`. Automatically updates shipment cards, vehicle coordinates, risk pills, and live events upon each simulation tick without page reloads.

### Module B: FastAPI Backend & Telematics Engine (`backend/`)
- **Tech Stack**: FastAPI, Uvicorn, SQLAlchemy (Async + Sync), Pydantic v2, Structlog.
- **Auto-Detecting Database**: `backend/app/core/database.py` checks for PostgreSQL on port 5432. If PostgreSQL is offline, it automatically falls back to SQLite (`backend/supplychainiq.db`) with zero downtime.
- **Indian Logistics Routes**: Real-world route coordinates and tollway nodes defined in `backend/app/services/simulator.py`:
  - `Delhi <-> Mumbai` (NH-48 via Jaipur, Ahmedabad, Vadodara, Surat, Bhiwandi)
  - `Bengaluru <-> Kolkata` (NH-44 / NH-16 via Hyderabad, Vijayawada, Visakhapatnam, Bhubaneswar)
  - `Chennai <-> Hyderabad` (NH-16 via Nellore, Ongole, Guntur)
  - `Pune <-> Ahmedabad`
  - `Delhi <-> Bengaluru` (North-South Corridor via Nagpur)
  - `Kolkata <-> Guwahati` (Siliguri Corridor)

### Module C: Machine Learning Delay Prediction Engine (`ml/`)
- **Dataset**: 10,000 synthetic shipments generated in `storage/raw/shipments/synthetic_shipments.csv`.
- **Pipeline (`ml/training/train_model.py`)**:
  - Features: Route distance, package weight, time of day, day of week, month, season, weather conditions, rainfall (mm), temperature, carrier encoding, and traffic congestion level.
  - Multi-Model Benchmarking:
    1. **Logistic Regression (Baseline)**: Accuracy: 74.8%, Precision: 0.50, Recall: 0.024, F1: 0.046
    2. **Random Forest Classifier**: Accuracy: 74.4%, Precision: 0.33, Recall: 0.016, F1: 0.031
    3. **XGBoost Classifier (Champion)**: Accuracy: 73.4%, Precision: 0.316, Recall: 0.048, F1: 0.083 (Selected for best sensitivity on delay events)
    4. **Random Forest Regressor**: Estimating delay magnitude (MAE: 14.8h, RMSE: 17.3h)
- **Serving**: Loaded lazily into FastAPI memory via `backend/app/api/predictions.py`. Served at `POST /api/predict/delay` and `GET /api/ml/model-performance`.

### Module D: Star-Schema Data Warehouse & ETL (`etl/`, `warehouse/`)
- **Architecture**: Dimensional modeling separating transactional OLTP tables from analytical queries:
  - `dim_carrier` (Carrier name, service tiers, carrier codes)
  - `dim_warehouse` (Regional distribution center metadata)
  - `dim_route` (Origin, destination, distance km)
  - `dim_weather` (Condition, traffic levels, rainfall tiers, temperature buckets)
  - `dim_time` (Full date, day, month, quarter, year, day of week, weekend indicator, season)
  - `dim_shipment` (Tracking numbers, shipment categories, package weight groups)
  - `fact_shipment_events` (10,000 grain records with delay hours, delivery duration, delayed flags, weights)
- **ETL Runner (`etl/pipeline.py`)**: Idempotent extraction, surrogate key mapping, and loading. Compatible with both PostgreSQL (`warehouse` schema) and SQLite.

### Module E: Streamlit BI Workspace (`streamlit/`)
- **Pages**:
  1. *Executive Overview*: High-level KPIs, 30-day delay volume area charts, status distribution donut, active alert feed.
  2. *Carrier Analytics*: Carrier delay rates, average delay hours, SLA compliance matrix.
  3. *Warehouse Bottlenecks*: Utilization percentages, throughput volume vs. processing delays.
  4. *Data Warehouse Explorer*: Weather vs. traffic correlation scatter plots, seasonal trends, and a live custom SQL terminal.
  5. *ML Model Benchmarks*: Side-by-side confusion matrices, 3-model benchmark bar charts, XGBoost feature importance rankings.
  6. *Route Intelligence*: Top delayed transport corridors across India, distance-delay regressions.

---

## 4. Chronological Build & Problem-Solving History

### Phase 1: Tracking Controls & Simulation Debugging
- **Step Button**: Fixed event advancement and database persistence so clicking "Step" manually advances active shipments by exactly one waypoint leg.
- **Anomaly Injection**: Resolved dropdown loading issue in `DelayAnomalyModal.tsx`, integrated realistic logistics disruption scenarios (Severe rainfall/flooding, traffic congestion, vehicle breakdown, warehouse delay, route diversion), updated risk levels, generated alerts in DB, and broadcasted updates over WebSockets.
- **Refresh & Data Persistence**: Created dedicated `POST /api/simulator/refresh` endpoint and `simulator.refresh_and_generate()` method. Preserved database records across browser and backend reboots while recycling completed shipments with new tracking numbers.

### Phase 2: Analytics Page & Navbar Integration
- Built dedicated `frontend/app/analytics/page.tsx` with KPI summary cards, carrier SLA benchmarks, ML feature importance graphs, and Indian route maps.
- Added Analytics navigation button with chart icon in `TitleBar.tsx` and cleaned up active route highlighting in `Navbar.tsx`.

### Phase 3: ML Training & Serving Pipeline
- Implemented `ml/training/train_model.py` evaluating Logistic Regression, Random Forest, and XGBoost classifiers.
- Saved models to `ml/models/` and added a multi-candidate model loader (`_get_model_dir()`) in FastAPI to locate model artifacts across any execution directory.

### Phase 4: Data Warehouse Star Schema & SQLite/Postgres ETL
- Resolved ORM schema mismatch in `etl/pipeline.py` by ensuring clean recreation and identical column definitions between SQLAlchemy models and the dimensional schema.
- Populated 10,000 synthetic historical shipment records into `fact_shipment_events` with 0 orphan foreign keys.

### Phase 5: Streamlit BI Workspace & Cloud Deployment Hardening
- Upgraded `streamlit/app.py` with 6 interactive analytics workspaces querying the star schema directly.
- Prepared multi-container Docker Compose configuration (`docker-compose.yml`, `streamlit/Dockerfile.prod`, `etl/Dockerfile`).
- Replaced hardcoded `localhost:8000` URLs across all frontend components with dynamic environment fallbacks.
- Initialized Git, configured comprehensive `.gitignore` protecting secrets and database files, and pushed cleanly to GitHub.

---

## 5. How to Run the Project (Quickstart for Teammates)

### Clone the Repository
```bash
git clone https://github.com/anoheeta1704-hue/SupplyChainIQ.git
cd SupplyChainIQ
```

### Option 1: Docker Compose (All Services Together)
```bash
# 1. Create your environment file from template
cp .env.example .env

# 2. Start PostgreSQL, Redis, Backend, Frontend, and Streamlit
docker compose up -d --build

# 3. Seed the Data Warehouse (one-shot ETL)
docker compose run --rm etl
```
- **Frontend**: http://localhost:3000
- **FastAPI Docs**: http://localhost:8000/docs
- **Streamlit BI**: http://localhost:8501

### Option 2: Local Development (Without Docker)
```bash
# Terminal 1: Backend
cd backend
python -m venv venv
venv\Scripts\activate          # On Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2: Frontend
cd frontend
npm install
npm run dev

# Terminal 3: Streamlit
cd streamlit
pip install -r requirements.txt
streamlit run app.py --server.port 8501
```

---

## 6. Accessing Raw Agent Transcripts & Conversation Logs

If your teammate wants to view the raw conversation history, tool calls, and thought processes recorded in Antigravity:
- **Conversation ID**: `f8357cbb-8a43-4e52-8900-6cda1ca72591`
- **Transcript Logs Location**:
  `C:\Users\KIIT0001\.gemini\antigravity\brain\f8357cbb-8a43-4e52-8900-6cda1ca72591\.system_generated\logs\transcript.jsonl`
- **Root Cause & Team Assessment Artifacts**:
  `C:\Users\KIIT0001\.gemini\antigravity\brain\f8357cbb-8a43-4e52-8900-6cda1ca72591\root-cause-analysis.md`
  `C:\Users\KIIT0001\.gemini\antigravity\brain\f8357cbb-8a43-4e52-8900-6cda1ca72591\team-assessment.md`
