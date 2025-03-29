<h1 align="center">🏡 House Price Analysis in Bogor</h1>

Welcome to the House Price Analysis in Bogor wiki!

Here's you will find the documentation on how to perform the data analysis processes. If you're having trouble, contact me at [LinkedIn](https://www.linkedin.com/in/fahmi-noor-fiqri/) or email in my profile.

## Project Structure

The project is structured into a few parts,

- `data` that contains all the raw and curated data,
- `docker` that contains docker environment variables,
- `notebooks` and `scripts` that contains ad-hoc data analysis scripts, and
- `src` that contains multiple projects (dbt, scrapy, streamlit app, and MCP app)

To successfully run every script in this project, you would need to follow the documentation step-by-step. But, if you want to just run the final app (Streamlit chat app and MCP server), you can download the prebuilt data and run the apps using Docker.

### What's included in this project?

1. **Scrapy project** to scrape the property listing data from Rumah123.com
2. **OSM downloader** to download public amenities in Bogor for spatial analysis
3. **dbt project** to perform ETL on the data from previous steps
4. **Power BI dashboard** to visualize the data
5. **LightGBM model** to predict housing price
6. **Optuna tuning** script to tune the hyperparameters of the LightGBM model with MLflow tracking
7. **Streamlit app** implementing RAG to chat with the data
8. **MCP server** to connect the predictive model and data to 3rd party chat clients
9. **Other ad-hoc** data analysis notebooks

The above list should give you an insight about the processing steps. It is quite a lot but it should not be complicated.

## Running the Project

Now there are two ways you can run the project:

| Strategy | Tutorial Link |
|----------|---------------|
| You only want to use the (a) Power BI dashboard, the (b) Streamlit chat app, or the (c) MCP server using SSE transport and you don't care about the data pipeline, you can download the pre-built data and run the project using Docker Compose. | [Docker Path](https://github.com/fahminlb33/bogor-house-price/wiki/Docker) |
| You want to run the data pipeline, from scraping, modelling, and everything else | [Source Path](https://github.com/fahminlb33/bogor-house-price/wiki/From-Source) |

In both cases, you need these things:

1. Docker
2. Gemini API key
3. uv

To get the Gemini API key, visit [Google AI Studio](https://aistudio.google.com). You can get the API key for free with limited usage.

You will also need some supporting data which you can download from the [Data Availability](https://github.com/fahminlb33/bogor-house-price/wiki/Data-Availability) page.
