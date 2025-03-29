# Running using Docker

Docker is the preferred way to run the apps without the complicated data scraping and ETL processes. This repo contains 3 different apps:

1. Power BI dashboard
2. Streamlit chat app
3. MCP server using SSE transport

The downsides to this method is you can't run the ad-hoc data analysis notebooks and other modelling scripts. But, it is a great way to start testing what this repo has to offer.

1. Install git and Docker
2. Clone this repo
3. Prepare the secrets in the `docker` directory. See notes below.
4. Start the apps: `docker compose up`
5. Restore the SQL dump to database. See notes below.
6. Visit the Streamlit app: http://localhost:8000

You can also open the Power BI dashboard in the `src/dashboard.pbix` and connect to the database.

## Preparing the Secrets

Before starting the apps, you need to setup environment variables and secrets. THere are 3 different config that you need to set. Usually, you can just copy the example file and remove the `.example` extension. Except for the Gemini API key!

### `db.env`

You can use the default values like this:

```env
POSTGRES_USER=rumah-user
POSTGRES_PASSWORD=rumah-password
POSTGRES_DB=rumah-db
```

### `streamlit-secrets.toml`

Now you need to get your own Gemini API key and paste it in the config below. Also, you need to have a directory to the house images. You can leave this directory empty. Check the `docker-compose.yml` file for the directory path.

```toml
IMAGE_ROOT = "/rumah123-images"

REGRESSOR_PATH = "assets/rumah-regressor.txt"

DB_URI = "dbname=rumah-db user=rumah-user password=rumah-password host=postgres port=5432"

GEMINI_API_KEY = "YOUR KEY HERE"
GEMINI_MODEL = "gemini-2.0-flash"

```

### `mcp.env`

The content is basically the same as `streamlit-secrets.toml`.

After you have prepared the above 3 secrets, you're ready to start the containers.

## Restoring the Database

To seed the database, you can download the SQL dump from the button below (TODO, I'm still uploading the files).

[![](https://img.shields.io/badge/SQL-Download-blue?logo=postgresql)](#)

After you have downloaded the SQL dump, extract it and restore. You can use `psql` or tools like DBeaver to restore it. If you want to use `psql`, you can run:

```bash
psql -U rumah-user -d rumah-db -f dump.sql
```

Check the database before visiting the web apps to make sure you have all the data!
