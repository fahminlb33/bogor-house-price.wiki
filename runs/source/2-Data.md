# Phase 2 - Data, Data, Data


#### Obtaining the Dataset

In this step you will build your dataset.

1. the house price dataset (using web scraping)
2. download OSM dataset
3. download Bogor shapefile
4. convert Shapefile to GeoJSON
5. run ETL pipeline
6. build embedding database

```bash
# scrape property listing from Rumah123
make scrape
mv rumah123.json dataset/house/houses-20k.json

# download data from OSM (default to dataset/osm)
python loader/download_overpass.py

# download Bogor shapefile
wget -O bogor.zip https://l.kodesiana.com/dataset-rumah-bogorshp
unzip bogor.zip -d dataset/shp

# convert Shapefile to GeoJSON (default to dataset/bogor.json)
python loader/process_geojson.py

# run ETL pipeline using DuckDB and dbt (default to dataset/curated)
make etl

# create embeddings and store to Qdrant
python ml/create_embeddings.py --dataset dataset/curated/marts_llm_houses.parquet
```

## Scraping the Rumah123.com

## Downloading Amenities Data from OSM

## ETL

## Indexing Data for Vector Search
