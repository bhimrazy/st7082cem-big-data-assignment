# Data

The dataset is not stored in this repository (about 5 GB).

Download the 2025 HMDA nationwide mortgage lending file from Kaggle:

<https://www.kaggle.com/api/v1/datasets/download/jaykalbi/2025-hmda-nationwide-mortgage-lending-dataset/HMDA_year_2025.csv>

Save it as `data/raw/HMDA_year_2025.csv`. Notebook 01 converts it to Parquet under `data/parquet/`;
later notebooks write their intermediate Parquet tables there too.
