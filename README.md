# AI-Powered Smart Inventory & Demand Forecasting System

A team data science project that predicts daily product demand for fresh-retail stores, so stock can be planned with less waste and fewer stockouts.

**Dataset:** [Dingdong-Inc/FreshRetailNet-50K](https://huggingface.co/datasets/Dingdong-Inc/FreshRetailNet-50K) (Hugging Face): 4.85 million store-product-day rows (898 stores, 865 products, 18 cities), with hourly sales, hourly stock status, discount, holiday and weather. Only pandas, NumPy, scikit-learn and Matplotlib are used.

## Team and notebooks

| Phase | Notebook | Owner |
|---|---|---|
| 1. Data understanding | `Phase1_Data_Understanding` | Keerthi M Lal |
| 2. Cleaning and preprocessing | `Phase2_Cleaning_Preprocessing` | Praphuldev J |
| 3. Exploratory data analysis | `Phase3_EDA` | Lejan A S |
| 4. Data loading and ML-ready data | `Phase4_Data_Loading` | Lejan A S |
| 5. Baselines and Linear Regression | `Phase5_Baseline_and_Linear_Model` | Keerthi M Lal |
| 6. Random Forest and Gradient Boosting | `Phase6_Tree_Models` | Praphuldev J |
| 7. Model evaluation | `Phase7_Model_Evaluation` | Lejan A S |
| 8. Ensemble model | `Phase8_Ensemble_Model` | Keerthi M Lal |

Run the notebooks in order, 1 to 8. Phase 7 and 8 load the models saved by Phases 5 and 6.

## Results

Error is measured with WAPE (mistake as a % of total sales; lower is better), on a test week the models never saw. Data is split by date: train up to 18 June, validation 19 to 25 June, test 26 June to 2 July.

| Model | Validation WAPE % | Test WAPE % |
|---|---|---|
| Yesterday's sales (baseline) | 40.7 | 42.3 |
| Last 7-day average (baseline) | 33.6 | 34.6 |
| Linear Regression | 33.2 | 33.3 |
| Random Forest | 32.6 | 33.2 |
| Gradient Boosting | 32.5 | 33.6 |
| **Ensemble (average of the three)** | **32.3** | **32.8** |

Error falls when sales are added up, because small daily mistakes cancel out:

| Level (ensemble, test week) | WAPE % |
|---|---|
| Store, product, day | 32.8 |
| Product, day (all stores) | 15.3 |
| Store, product, whole week | 13.9 |

**Findings**
- Recent sales (the 7-day average) are by far the strongest input, followed by discount.
- Models beat the 7-day average by only about 1 to 2 points. Daily sales per store are small and random.
- About 60% of rows have a stockout hour, so recorded sales understate demand. Error is higher on those days (36.5% against 30.4%).
- Extra inputs, other loss functions and training only on in-stock days did not help. Only averaging the models did.
- Settings were fixed by hand. A full tuning search has not been done.

## Project structure

```
Main-Project/
├── data/
│   ├── raw/          train.parquet, eval.parquet (stored with Git LFS)
│   ├── interim/      created by the notebooks (not in Git)
│   └── processed/    clean and ML-ready files (not in Git)
├── notebooks/        Phase 1 to Phase 8 notebooks
├── models/           saved models (.joblib)
├── reports/          result files (p1 to p8 .json) and figures/
├── requirements.txt
└── README.md
```

## How to run

1. Install [Git](https://git-scm.com) and [Git LFS](https://git-lfs.com), then clone:
   ```bash
   git lfs install
   git clone https://github.com/lejan392/Main-Project.git
   cd Main-Project
   ```
2. Create and activate a virtual environment, then install the packages:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # Windows (Mac/Linux: source .venv/bin/activate)
   python -m pip install -r requirements.txt
   ```
3. Check that `data/raw/` holds `train.parquet` and `eval.parquet`. If it does not, run `git lfs pull`.
4. Open the `notebooks` folder in VS Code or Jupyter, select the `.venv` kernel, and run Phase 1 to Phase 8 in order. About 8 GB of RAM is recommended.

## Team workflow
Each member keeps to their own notebooks and pushes them separately:
```bash
git pull
git add notebooks models reports
git commit -m "Describe your change"
git pull --rebase
git push
```
Do not commit `.venv`, `data/interim` or `data/processed`.

## Next steps
Estimate hidden demand during stockouts, tune the models, turn forecasts into stock recommendations, and build a Streamlit dashboard.
