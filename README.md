# 🌾 EuroAgri Pipeline

**The open-source data backbone for EuroAgri-Advisor, powering climate-adaptive crop intelligence.**

This repository contains the **Python notebooks and sample data** used to build, test, and validate
the EuroAgri-Advisor models for **soils, irrigation, variety selection, and disease risk**.

---

## 📂 Directory Layout
```
notebooks/
├── 01_ingest_soils_2.ipynb
├── 02_ingest_climate_2.ipynb
├── ...
└── 08_graph_export_2.ipynb
data/
└── sample/
    ├── climate_windows.parquet
    ├── disease_risk.parquet
    ├── soils.parquet
    ├── soils_v01_diagnostics.parquet
    └── recommendations.parquet
requirements.txt
```

## ⚡ Quick Setup
```bash
git clone https://github.com/Najo1on1/euroagri-pipeline.git
cd euroagri-pipeline
pip install -r requirements.txt
jupyter lab
Run the notebooks in sequence (01 → 08) using the demo data in data/sample/.
For production runs, swap in your full Parquet datasets.
```

🤝 Contributing

Pull requests are welcome fro the purposes of improvements to notebooks, documentation, or sample data.
To maintain small diffs, please use nbstripout before committing.

📜 License
Released under the MIT License
© 2025 Muwanguzi Jonathan
