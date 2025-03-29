In previous guide we have have transformed the data and built the price prediction model using LightGBM. BUT, before we continue with running the web app, I decided to change the input features to the following features.

- subdistrict
- luas_tanah
- luas_bangunan
- jumlah_lantai
- tahun_dibangun
- daya_listrik
- land_building_ratio
- total_bedrooms
- total_bathrooms
- building_area_floor_ratio

Why you asked? I imagine that using `vehicle_accessibility` as an input feature would be hard for end user to input, so I decided to remove it from the input features. Just run the model training notebook again and replace the old regression model.

Now we're ready to run the data indexing pipeline. Make sure you have the downstream parquet file and images ready to index. Also make sure you have the postgres database running to store the embedding data.

## Data Indexing for Hybrid Retrieval

This script will read all the property listing in the downstream parquet file and embed it using the `nomic-ai/nomic-embed-text-v1.5` model. For the images, it will use the `nomic-ai/nomic-embed-vision-v1.5` to embed it. Now it is a great time to have a good GPU to speed up the indexing process. I use RTX 3060 16 GB and it works beautifully.

```bash
# cd to scripts
cd scripts

# run indexing
python index-data.py \
    --dataset-path ../data/marts_houses_downstream.parquet \
    --images-path ../data/rumah123/images \
    --database-uri dbname=rumah-db user=rumah-user password=rumah-password host=localhost port=5432 \
    --template-path ./templates \
    --template-name document_v3.jinja2
```

## Running the Streamlit app

```bash
# cd to streamlit project
cd src/streamlit-rumah

# run the app
streamlit run Beranda.py
```

## The `llm-chat.ipynb`

This is the experimental version of the RAG chat app. If you want to tinker with the tools or data, you can do it here.
