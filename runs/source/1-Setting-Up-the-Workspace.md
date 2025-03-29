This project uses Python 3.11 and `uv` as the package manager. You can use tools like `mise` or `asdf` to install both Python and `uv`. Otherwise, follow the official documentation to install it.

After you have installed Python and uv, execute these commands:

```bash
# clone repository
git clone https://github.com/fahminlb33/bogor-house-price.git
cd bogor-house-price

# create working directories
mkdir -p data/curated
mkdir -p data/osm
mkdir -p data/rumah123/images
mkdir -p data/shp

# create new venv
uv venv

# activate venv
source .venv/bin/activate

# install packages
uv sync
```

> Note: for every code block like the above, the author assumes you start executing the code in the root directory of the repo. Hence, the very first command will always be `cd`.

After you have installed and prepped the workspace, the next step is to download the Bogor Shapefile. You can find it online or download it from the [data availability](https://github.com/fahminlb33/bogor-house-price/wiki/Data-Availability) page.

Now you can continue to the next guide.
