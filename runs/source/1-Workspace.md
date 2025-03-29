
### From Source

If you're going to run this project from source, you will need to follow this overall steps,

1. Create new virtual environment (using `venv` or `conda`)
2. Clone this repository
3. Run the scraping script to build the house price dataset
4. Run the OSM downloader script to download OSM amenities dataset
5. Download Bogor shapefile
6. Run the ETL pipeline to preprocess the raw dataset and create a ready to use dataset for training the machine learning model
7. (optional) Run the training baseline to pick the best algorithm
8. (optional) Run the tuning script to optimize the hyperparameters for random tree or CatBoost models
9. Run the training script to produce a final model
10. Copy the curated dataset and model to `app` directory so the web app can use it (for now the web app only uses the CatBoost model)


#### Preparing the Workspace

The first steps are creating new virtual environment, cloning the repository, and installing the required dependencies.

> Warning: You will also need a X11 server if you are running the modelling script because it uses Matplotlib to create feature importance plot. This is only required if you are running this project in WSL, if you're running this project in Windows or regular Linux, you can ignore this warning.

```bash
# clone repository
git clone https://github.com/fahminlb33/bogor-house-price.git

# create working directories
mkdir -p dataset/shp
mkdir -p dataset/osm
mkdir -p dataset/house
mkdir -p dataset/curated

# option 1: create new conda environment (you can use mamba too)
conda env create -f conda-env.yml
conda activate rumah

# option 2: create new venv
python -m venv env
source env/bin/activate
pip install -r requirements.txt

# export OpenAI key
export OPENAI_API_KEY=sk-xxx
```
