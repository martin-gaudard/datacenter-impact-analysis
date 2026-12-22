
# Environmental and Economic Impact of Data Centers in Virginia

## Project description

This project investigates the environmental and economic impact of data center development in Virginia, United States, between 2015 and 2024.

The objective is to determine whether the expansion of data centers is associated with changes in air pollution, water withdrawals, electricity consumption and utility prices.

The project relies on publicly available datasets, which are cleaned, transformed and merged primarily using county FIPS codes and years as common identifiers.

The analysis is divided into two main categories:

- **Environmental analysis:** air quality, water withdrawals and electricity consumption.
- **Economic analysis:** residential water and electricity prices.

## Main findings

- No clear positive association was identified between data center development and local air pollution.
- Industrial water withdrawals did not exhibit a clear increase associated with data center presence.
- Electricity consumption increased substantially alongside data center development, even after accounting for population growth.
- Counties containing data centers did not exhibit higher average water or electricity prices than counties without data centers in our analysis.

These results must be interpreted cautiously due to limited data coverage, potential confounding factors and the distinction between correlation and causation.

## Data sources

All datasets used in this project are publicly available.

| Dataset | Source |
|---|---|
| VDC-SENSE – Data center characteristics | [University of Virginia](https://doi.org/10.18130/V3/AYLB4S) |
| Air quality measurements | [US Environmental Protection Agency](https://aqs.epa.gov/aqsweb/airdata/download_files.html) |
| Water withdrawals | [United States Water Withdrawals Database](https://doi.org/10.4211/hs.11c91bde19864106a9e85b39ffcf0ff1) |
| Population estimates | [US Census Bureau](https://www.census.gov/programs-surveys/popest/data/data-sets.html) |
| Electricity prices | [Electric Consumer / EIA-861](https://electricconsumer.org/data.html) |
| Water prices | [Virginia Water and Wastewater Rate Report](https://www.vaco.org/wp-content/uploads/2025/05/2024-Water-and-Wastewater-Report.pdf) |
| Electricity consumption | [EIA State Energy Data System](https://www.eia.gov/state/seds/seds-data-complete.php) |
| County geographical boundaries | [US Census Bureau](https://www.census.gov/geographies/mapping-files/2024/geo/carto-boundary-file.html) |
| County electricity utility mapping | [Electric Consumer](https://electricconsumer.org/data.html) |

Further descriptions of the datasets, their characteristics and limitations are provided in the Jupyter notebook.

## Installation and execution

This project uses Python, Jupyter Notebook and the `uv` package and environment manager.

### 1. Install uv

Follow the installation instructions available at:

https://docs.astral.sh/uv/getting-started/installation/

### 2. Clone the repository

```bash
git clone <GITHUB_REPOSITORY_URL> datacenter-impact-analysis
cd datacenter-impact-analysis
```

### 3. Install dependencies

```bash
uv sync --locked
```

The project dependencies are specified in `pyproject.toml`, while `uv.lock` ensures a reproducible Python environment.

The main libraries used are:

- pandas
- numpy
- matplotlib
- seaborn
- geopandas
- requests
- pdfplumber
- openpyxl

### 4. Launch the Jupyter notebook

```bash
uv run --with notebook jupyter notebook main.ipynb
```

Run all cells sequentially, from data acquisition to the final conclusions.

## Data acquisition and preparation

Most datasets are retrieved directly from their original online sources during notebook execution. An internet connection is therefore required.

Due to connectivity issues with the EPA AirData servers, air quality measurements were retrieved from an archived version of the original EPA datasets:

[Academic Torrents – EPA AirData Archive](https://academictorrents.com/details/75bd916972ae78cbe59534dd88da55d11c4719f2)

The ten annual ZIP files must be located in the `airdata/` directory, following this structure:

```text
airdata/
├── annual_conc_by_monitor_2015.zip
├── annual_conc_by_monitor_2016.zip
├── ...
└── annual_conc_by_monitor_2024.zip
```

If these files are already included in the repository, no additional download is required. The ZIP files do not need to be extracted manually.

The archived air quality dataset is a December 2024 snapshot, meaning that measurements for 2024 may be incomplete.

All subsequent data cleaning, transformation, aggregation and merging operations are performed directly within the notebook.

## Limitations

The main limitations of this project include:

- Limited geographical coverage of air quality monitoring stations.
- Water withdrawal data only available until 2021.
- Water prices only available for 2024.
- Electricity consumption available at the state level rather than the county level.
- Estimated data center capacities rather than measured resource consumption.
- Potential confounding factors such as industrial activity, traffic, weather and economic development.

The project should therefore be considered an exploratory analysis rather than a causal assessment of data center impacts.

## Use of artificial intelligence

Generative AI was used as an assistance tool for dataset identification an acquisition, debugging, preprocessing for methods not covered during class.

## GitHub repository

https://github.com/martin-gaudard/datacenter-impact-analysis