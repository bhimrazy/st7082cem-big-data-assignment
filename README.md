# Predicting mortgage denial in the United States

A PySpark and Tableau study of the 2025 Home Mortgage Disclosure Act (HMDA) data: 13.5 million records, 99 columns, 5.11 GB. It asks how well public data can predict a mortgage denial, what the prediction rests on, and for whom it is wrong.

Coursework for ST7082CEM Big Data Management and Data Visualisation, Softwarica College of IT & E-Commerce and Coventry University.

![Model results dashboard](tableau/images/26-model-results-overview.png)

## Results

Scores on 1,257,627 test applications, 20.6% of them denied:

| Model | PR-AUC | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Rule: debt-to-income ≥ 50% or loan-to-value > 100% | 0.315 | 0.647 | 0.466 | 0.418 | 0.441 |
| Logistic regression | 0.684 | 0.845 | 0.612 | 0.603 | 0.607 |
| Decision tree | 0.742 | 0.868 | 0.744 | 0.607 | 0.668 |
| Random forest | 0.744 | 0.874 | 0.699 | 0.633 | 0.664 |
| **Gradient-boosted trees** | **0.782** | **0.887** | **0.754** | **0.638** | **0.691** |

- About a ninth of the best model's gain over guessing comes from traces of how the lender handled the file, not from the applicant.
- Denials of Black applicants exceed the prediction by 3.7 points. HMDA has no credit score, so the data can show this gap but not explain it.
- A logistic regression written by hand reaches the same solution as Spark's MLlib, but about 15 times more slowly.

The rule's PR-AUC is its average precision, because a yes-or-no rule has no curve.

## What is here

| Folder or file | Contents |
|---|---|
| [`notebooks/`](notebooks) | Six PySpark notebooks, saved with their outputs |
| [`outputs/`](outputs) | The result tables that the notebooks write, one folder per notebook |
| [`tableau/`](tableau) | Two Tableau workbooks, images of every chart, and a [guide](tableau/chart-guide.md) to each one |
| [`docker/`](docker), [`compose.yaml`](compose.yaml), [`spark-defaults.conf`](spark-defaults.conf) | The Spark and JupyterLab setup |
| [`data/`](data) | Where the dataset goes; it is too large to store here |

| Notebook | What it does |
|---|---|
| [`01-ingest-and-profile`](notebooks/01-ingest-and-profile.ipynb) | Reads the CSV, saves it as Parquet and profiles every column |
| [`02-clean-and-type`](notebooks/02-clean-and-type.ipynb) | Gives each column its type, marks missing values and checks the result |
| [`03-explore-and-export`](notebooks/03-explore-and-export.ipynb) | Calculates the denial rates that Tableau draws |
| [`04-features-and-split`](notebooks/04-features-and-split.ipynb) | Prepares the inputs, splits the data and scans for leakage |
| [`05-classification`](notebooks/05-classification.ipynb) | Tunes and tests four models, removes inputs one group at a time and compares errors between groups |
| [`06-own-model-and-scaling`](notebooks/06-own-model-and-scaling.ipynb) | Logistic regression by hand, learning curves, and timings on 1, 2 and 4 cores |

## Run it

You need Docker Desktop with 5 GB of memory, and about 15 GB of free disk space.

1. Download the dataset as described in [`data/README.md`](data/README.md) and save it as `data/raw/HMDA_year_2025.csv`.
2. Start the container:

   ```bash
   docker compose up -d --build
   ```

3. Open <http://127.0.0.1:8888> and run notebooks 01 to 06 in order. On an 8 GB Apple M2 laptop, notebook 05 takes about 1 hour 50 minutes and notebook 06 about 1 hour 30 minutes. Spark's own pages are at <http://127.0.0.1:4040> while a notebook runs.
4. Stop the container with `docker compose down`.

## See the charts

Open [`mortgage-data-exploration.twbx`](tableau/mortgage-data-exploration.twbx) and [`mortgage-model-results.twbx`](tableau/mortgage-model-results.twbx) in [Tableau Public](https://public.tableau.com/app/discover), which is free. Each workbook holds its own data. The same charts are in [`tableau/images/`](tableau/images).

![Exploration dashboard](tableau/images/25-exploration-overview.png)

## Data

[2025 HMDA Nationwide Mortgage Lending Dataset](https://www.kaggle.com/datasets/jaykalbi/2025-hmda-nationwide-mortgage-lending-dataset), Kaggle, a copy of the national file published by US regulators. Base maps: Mapbox and OpenStreetMap.
