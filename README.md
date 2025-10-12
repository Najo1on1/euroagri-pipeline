# EuroAgri Pipeline

**Climate-aware adaptive crop planning for EU regions — data & notebooks (01–08).**

This repo contains the **data-processing pipeline** behind  
[EuroAgri-Advisor Live](https://github.com/Najo1on1/euroagri-dashboard):

- 01–08 Jupyter notebooks (ingest → harmonize → disease risk → graph export)  
- `data/sample/` tiny Parquet snapshots so notebooks run out-of-the-box  
- Lightweight `requirements.txt` for reproducibility  

## 🧭 Structure
notebooks/
01_ingest_soils_2.ipynb
02_ingest_climate_2.ipynb
...
08_graph_export_2.ipynb
data/
sample/
climate_windows.parquet
disease_risk.parquet
soils.parquet
soils_v01_diagnostics.parquet
recommendations.parquet
requirements.txt

bash
Copy code

## 🚀 Quickstart
```bash
# create & activate any Python env
pip install -r requirements.txt
jupyter lab   # or: jupyter notebook
Open notebooks/01_… and run in order using the sample data.
For full datasets, keep them outside the repo and update paths in the notebooks.

📄 License
MIT — © 2025 Muwanguzi Jonathan
