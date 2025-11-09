# 🌿 EuroAgri Pipeline

**The open-source data backbone for EuroAgri-Advisor — enabling transparent, climate-adaptive agronomy recommendations across Europe.**

This repository contains the **Python notebooks and data-engineering logic** that build, harmonize, and export the soil, climate, disease, and recommendation datasets forming the foundation of the EuroAgri Knowledge Graph.

---

## ⚙️ Pipeline Overview

```mermaid
graph LR
A[01_Ingest_Soils] --> B[02_Soils_Harmonization]
B --> C[03_Ingest_Climate]
C --> D[04_Disease_Risk]
D --> E[05_Build_Recommendations]
E --> F[06_Graph_Export]
F --> G[07_KG_Export]
````

**Stage Summary:**

| Stage                      | Notebook                         | Description                                                                                      |
| -------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------ |
| 🏞️ Soil Ingestion         | `01_ingest_soils_2.ipynb`        | Reads SoilGrids rasters, computes NUTS2-level soil stats (pH, OM, AWC, texture).                 |
| 🧪 Soils Harmonization     | `02_soils_harmonization_2.ipynb` | Normalizes, bounds, and imputes missing NPK data; outputs canonical `soils.parquet`.             |
| 🌦️ Climate Ingestion      | `03_ingest_climate_2.ipynb`      | Aggregates ERA5-Land climate data into monthly and seasonal windows (ET₀, rainfall, balance).    |
| 🦠 Disease Risk Modeling   | `04_disease_risk_2.ipynb`        | Generates rule-based risk indices (e.g., wheat rust, potato blight) from humidity and VPD logic. |
| 🌱 Recommendations Builder | `05_build_recommendations.ipynb` | Merges soils, climate, and variety data to compute region–crop–year plan scores.                 |
| 🧩 Graph Export            | `06_graph_export_3.ipynb`        | Converts recommendations and dependencies into visual graph structures (nodes & relations).      |
| 🕸️ Knowledge Graph Export | `07_kg_export.ipynb`             | Serializes the final Knowledge Graph (GraphML/JSON) for the Streamlit app and RAG use.           |

---

## 📦 Directory Layout

```
notebooks/
├── 01_ingest_soils_2.ipynb
├── 02_soils_harmonization_2.ipynb
├── 03_ingest_climate_2.ipynb
├── 04_disease_risk_2.ipynb
├── 05_build_recommendations.ipynb
├── 06_graph_export_3.ipynb
└── 07_kg_export.ipynb
data/
└── sample/
    ├── soils.parquet
    ├── climate_windows.parquet
    ├── disease_risk.parquet
    └── recommendations.parquet
requirements.txt
```

---

## ⚡ Quick Setup

```bash
git clone https://github.com/Najo1on1/euroagri-pipeline.git
cd euroagri-pipeline
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run the notebooks sequentially (`01` → `07`) using the demo `data/sample/` files.
For full runs, swap in complete ERA5-Land and SoilGrids datasets.

---

## 🧠 Technology Stack

* **Data Processing:** `pandas`, `numpy`, `geopandas`, `rasterio`
* **Visualization:** `matplotlib`, `plotly`, `seaborn`
* **Graph Export:** `networkx`, `pyarrow`
* **Reproducibility:** versioned Parquet outputs + consistent NUTS2 schema

---

## 🤝 Contributing

Pull requests are welcome for improvements to notebooks, documentation, or example data.
Please use `nbstripout` to keep diffs clean before committing.

---

## 📜 License

Released under the **MIT License**
© 2025 **Muwanguzi Jonathan**