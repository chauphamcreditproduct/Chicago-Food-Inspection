# Predicting Chicago Restaurant Inspection Outcomes

Chloe Pham and Sian Phillips
DATA 400, Dickinson College

We predict whether a Chicago restaurant passes or fails a health inspection, using logistic regression and XGBoost. We use SHAP values to see which variables matter most. The project follows Okumus, Mugaloglu, and Kocak (2027), and we compare our results with theirs.

## What is in this repository

| File | What it is |
| --- | --- |
| `ChicagoLogisticCat.ipynb` | All of the analysis: cleaning, models, metrics, SHAP |
| `data/food_inspections.csv.gz` | The data the notebook reads |
| `make_small_data.py` | Makes that data file from the full download |
| `requirements.txt` | Package versions |
| `report/report.pdf` | Written report |
| `poster/poster.pdf` | Poster |
| `presentation/` | Slides used in class |
| `AI_DISCLOSURE.md` | How we used generative AI |

## Data

The data is the [Food Inspections](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5) dataset from the Chicago Data Portal. Our download is named `Food_Inspections_20261022.csv` and has 317,495 rows.

The full file is too large for GitHub, so we include a smaller copy. It has every row, but only the 10 columns the notebook uses. No rows were removed or changed. The portal is updated often, so a new download will give slightly different numbers.

| Column | Use |
| --- | --- |
| Inspection ID | Row index |
| Results | Outcome: Pass and Pass w/ Conditions = 1, Fail = 0 |
| Inspection Type | Grouped into four types, plus a 0/1 re-inspection variable |
| Risk | Predictor |
| Inspection Date | Gives year, month, and day of the week |
| Facility Type | Used to keep restaurants only |
| License #, Zip, Latitude, Longitude | Correlation heatmap only |

After cleaning, 181,811 inspections are left.

## How to run it

You need Python 3.11. The package versions are in `requirements.txt`.

1. Download the repository and open a terminal in its folder.
2. Create an environment and install the packages:

   ```
   python3.11 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

   On Windows, the second line is `venv\Scripts\activate`. On a Mac, if XGBoost gives an error about `libomp`, run `brew install libomp`.

3. Start Jupyter and open the notebook:

   ```
   jupyter notebook ChicagoLogisticCat.ipynb
   ```

4. Choose **Kernel > Restart & Run All**. It should take a few minutes at most.

The first cell also checks for the packages and installs any that are missing. The train/test split uses a fixed seed (`random_state=42`), so the results should match the table below.

To rebuild the small data file from the full download:

```
python make_small_data.py path/to/Food_Inspections_20261022.csv
```

## Results

Test set of 36,363 inspections. Precision and recall are for the Pass class.

| Metric | Logistic regression | XGBoost |
| --- | --- | --- |
| Accuracy | 0.512 | 0.549 |
| Precision | 0.881 | 0.871 |
| Recall | 0.436 | 0.498 |
| ROC-AUC | 0.654 | 0.665 |
| Log loss | 0.655 | 0.647 |
| Brier score | 0.233 | 0.230 |
| MAE | 0.462 | 0.456 |
| RMSE | 0.483 | 0.479 |

## Reference

Okumus, B., Mugaloglu, E., & Kocak, E. (2027). Pass or fail? Modeling restaurant inspection outcomes through interpretable machine learning. *International Journal of Hospitality Management, 140*, 104810. https://doi.org/10.1016/j.ijhm.2026.104810
