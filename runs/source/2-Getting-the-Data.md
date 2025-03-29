This is the most time consuming process, especially the scraping part. There are 3 different data source that we need:

1. Rumah123 property listing --> scrapy
2. Public amenities --> OpenStreetMap (OSMnx)
3. Bogor shapefiles

Now, before running any of the scripts below, you can get all the data in the [data availability](https://github.com/fahminlb33/bogor-house-price/wiki/Data-Availability) page.

## Scraping Rumah123.com

Before you start the scraping process, you need to know that this process will take HOURS. Because Rumah123 uses CloudFlare anti-DDOS feature, if you run the scraping process too fast, you will get blocked. So your best bet is to run the scraping slowly, which is the default here.

Also, if you want to try other place than Bogor, edit the [rumah123.py](https://github.com/fahminlb33/bogor-house-price/blob/master/src/scrapy-rumah/rumah123/spiders/rumah123.py) file line 41 to your listing page.

```bash
# cd to the scrapy project
cd src/scrapy-rumah

# run scrape, with job for continuation capability
scrapy crawl rumah123 -s JOBDIR=crawls/rumah123
```

In my experience, this process will take up to 8 hours to scrape the first 500 pages.

### Rumah123 Image Downloader

Now you might notice there is a `download-images.py` script in the `scripts` directory. If you're running the new scraper (which it is if you clone the repo in 2025), then most likely you will not need this script at all.

This script is used to download images from the Rumah123 dataset from above IF AND ONLY IF you don't already have the images downloaded. Also reminder that you can download the images from the data avaiability page above.

```bash
# cd to scripts
cd scripts

# download images from JSON
python scripts/download-images.py --input-file ../data/rumah123/houses-20k.json --output-dir ../data/rumah123/images
```

## Downloading Amenities Data from OSM

Just like the Rumah123 scraping script, you can customize what region to search by supplying the correct relation ID in the command below. You can find the relation IDs in the [Nominatim search page](https://nominatim.openstreetmap.org/ui/search.html).

The OSM is freely available, BUT you must not use it too much since it is rate-limited. So, please don't use it on too large relation.

```bash
# cd to scripts
cd scripts

# run OSM download
python download-osm.py --rels R14745927,R14762112 --output-file ../data/osm/amenities.json
```

## Downloading Bogor Shapefiles

You can find the Shapefile online for example from [INA Geospasial](https://tanahair.indonesia.go.id/portal-web/) or even better, from the [data availability](https://github.com/fahminlb33/bogor-house-price/wiki/Data-Availability) page.

Download the shapefiles ZIP and extract it to the `shp` directory.

## Running the ETL Pipeline

Now your data directory should look like this:

![Data directory](https://github.com/fahminlb33/bogor-house-price/wiki/images/dataset-dir.png)

> Note: You can download the `norm_district.json` file from the data availability page. This file is a mapping from Rumah123 addresses to Shapefile address. I produced it myself after some EDA.

After you have all the raw data, you can proceed to the ETL process. This step will result in a new `rumah.duckdb` in the `data` directory.

```bash
# cd to dbt project
cd src/dbt-rumah

# run dbt
dbt run
```

Now we can load the transformed data into the postgres database so we can use it for Power BI dashboard and RAG chat app. Before that, start the `postgres` container first.

```bash
# start postgres container only
docker compose up -d postgres

# cd to scripts
cd scripts

# load from DuckDB to Postgres and curated dir
python load-duckdb.py \
    --duckdb-path ../data/rumah.duckdb \
    --output-path ../data/curated \
    --pg-uri dbname=rumah-db user=rumah-user password=rumah-password host=127.0.0.1 port=5432
```

You might need to adjust the `--pg-uri` argument to suit your local environment. Now you should be able to see the transformed data using tools like DBeaver. Also, if you look at the `data/curated` directory, you will find 3 new files that will be useful in the following guides.

To view the data documentation, you can use `dbt docs`.

```bash
# generate docs
dbt docs generate

# serve the docs in localhost
dbt docs serve --no-browser
```

You can now continue to the next guide.
