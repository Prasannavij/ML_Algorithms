# ML Algorithms Practice

One Jupyter notebook per algorithm, grouped by the **4 types of machine learning**.
Each notebook uses a real dataset and walks through the full workflow:
theory → EDA → preprocessing → train/test split → training → evaluation → tuning → interpretation → exercises.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Datasets are not stored in git. Download each one into `data/` using the links in [data/README.md](data/README.md).

## Project structure

```
ml_algorithm/
├── data/                       datasets (downloaded, git-ignored) + README with links
├── 1_supervised/
│   ├── regression/
│   ├── classification/
│   └── ensembles/
├── 2_unsupervised/
│   ├── clustering/
│   ├── dimensionality_reduction/
│   ├── anomaly_detection/
│   └── association_rules/
├── 3_semi_supervised/
└── 4_reinforcement/
```

## Progress

| Type | Notebook | Dataset | Status |
|---|---|---|---|
| Supervised → Regression | [Linear_Regression.ipynb](1_supervised/regression/Linear_Regression.ipynb) | California Housing | ✅ |
