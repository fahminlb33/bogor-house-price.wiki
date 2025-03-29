The predictive modelling process are comprised of 3 parts,

1. Feature engineering
2. Hyperparameter tuning
3. Building and evaluating the final model

Before running the scripts, you need to have the `data/curated/marts_downstream_houses.parquet` file, this file is produced after you run the ETL process as described in the previous guide. Also, you would need a running MLflow server if you want to run the hyperparameter tuning process.

You can follow the [MLflow Quickstart](https://mlflow.org/docs/latest/getting-started/intro-quickstart/) to get started.

```bash
# start a local mlflow server
mlflow server --host localhost --port 8009
```

Also a side note, the best hyperparameters are already set in the modelling notebook, so it is optional to run the hyperparameter tuning script.

## Feature Enginnering

The feature engineering is also quite a straightforward process, since you only need to run all the cells in the `train-feature-engineering.ipynb` notebook.

There are 3 major parts in the notebook,

1. Feature construction
2. Cross-validation & hold-out test
3. Feature selection

The feature construction consist of a outlier removal, log-transforming the house price, and constructing some new features. The cross-validation is then used to test the constructed features and measure the model performance.

Finally, a feature selection using a modified version of Boruta algorithm is performed. The selected feature on the notebook is the following:

- subdistrict
- kamar_mandi
- kamar_pembantu
- luas_tanah
- luas_bangunan
- jumlah_lantai
- tahun_dibangun
- daya_listrik
- land_building_ratio
- total_beds
- total_baths
- building_area_floor_ratio
- vehicle_accessibility

These features are then used in the hyperparameter tuning step.

## Hyperparameter Tuning

The hyperparameter tuning uses the `optuna` package with `AutoSampler` strategy for 200 iterations. The tuning process can take up to 2 hours. You can also monitor the experiment results in the MLflow dashboard.

```bash
# cd to scripts
cd scripts

# run the tuning script
python tune.py \
    --experiment-name rumah-lightgbm \
    --dataset ../data/curated/marts_downstream_houses.parquet \
    --tracking-url http://10.20.20.102:8009 \
    --n-trials 200
```

## Building and Evaluating the Final Model

After you get the best parameters, copy it from the MLflow UI to the `train-eval.ipynb` notebook, the cell below Evaluation heading.

Run all the cells and you will get the `rumah-regressor.txt` file representing your final LightGBM model. This file will be used in the RAG chat app and the MCP server.

You can also see the evaluation metrics and plots in the notebook. Here's my results:

- R2 = 0.9074768463135218
- MAE = 0.22786744184679
- MSE = 0.11588904108221583
- MAPE = 0.010887681332577642
- sMAPE = 0.010865832277358226

Don't forget that the metrics above are for the log-transformed price values.
