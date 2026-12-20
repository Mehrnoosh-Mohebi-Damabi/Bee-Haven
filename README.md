
# Bee Haven | An Azure data pipeline for beehive sensors

**How does bee traffic change with local weather?** To prepare for that analysis, I built a pipeline that brings together four sensor feeds from a hive in Schwartau, Germany, and hourly observations from the [Bright Sky weather API](https://brightsky.dev/).

The main challenge was time alignment. The hive recorded arrivals and departures in separate blocks, its sensors sampled at different rates, and the weather API returned overlapping month boundaries. I used Azure Data Factory to archive sensor exports and Python to prepare five Parquet tables with UTC timestamps.

![Bee Haven architecture showing Azure Data Factory and Python ingestion, Bronze archives, Silver Parquet tables and a proposed Gold layer](assets/bee-haven.png)

## What the pipeline produced

The archived run covers **January 2017 through May 2019**. The weather data contains **21,143 of 21,144 expected hours**, with no duplicate timestamps. The only gap is **15 April 2018 at 11:00 UTC**. Treating that gap as zero rainfall would incorrectly classify an unknown hour as dry.

| Silver table | Rows in the recorded run | Contents |
| --- | ---: | --- |
| `flow.parquet` | 1,256,918 | Departures and arrivals paired by timestamp |
| `temperature.parquet` | 253,430 | Hive temperature readings |
| `humidity.parquet` | 1,761 | Hive humidity readings |
| `weight.parquet` | 1,761 | Hive weight readings |
| `weather_schwartau.parquet` | 21,143 | Hourly weather and source distance for each measurement |

## How it works

### Bronze · Preserve the original observations

**Hive sensors.** In Azure Data Factory, Get Metadata lists the CSV files in Azure Blob Storage. A ForEach loop passes each filename to a parameterized Copy Data activity. The pipeline writes each file to its own archive folder in Azure Data Lake Storage with a UTC timestamp in the filename.

**Weather.** The Python workflow reads the earliest and latest sensor dates from Silver, requests weather for that interval in monthly batches, and archives the 29 JSON responses. This dependency determines the notebook execution order.

### Silver · Prepare the time series

1. [Hive sensor notebook](notebooks/01-hive.ipynb) splits the flow export into departures and arrivals, converts local Berlin timestamps to UTC, and joins the two series on timestamp. It writes one Parquet file per sensor feed.
2. [Weather notebook](notebooks/02-weather.ipynb) keeps each month's start inclusive and its end exclusive so the same boundary hour cannot appear twice. It preserves the distance to the reporting station for each variable, including readings from fallback stations.
3. The weather notebook compares the result with an hourly UTC calendar. Duplicate timestamps stop the export. Missing hours are reported and left unfilled.

### Gold · Proposed analysis

The next step is to aggregate arrivals and departures by UTC hour, then left-join weather onto the hourly activity table. This keeps sensor observations when weather is missing. A first comparison would examine rainy and dry hours at similar temperatures and times of day, excluding hours with unknown precipitation.

## Run locally

The repository includes the two Python notebooks and the [architecture diagram](assets/bee-haven.png). The Azure Data Factory configuration is documented above. A deployable Azure template, raw sensor exports and generated datasets are outside this repository.

### 1. Prepare the inputs

Place the four sensor CSVs in a `raw/` directory at the repository root. Each file needs a `timestamp` column and a measurement column matching the sensor name.

```text
raw/
├── flow_schwartau_2026-11-25_15h06m15s.csv
├── humidity_schwartau_2026-11-25_15h06m15s.csv
├── temperature_schwartau_2026-11-25_15h06m15s.csv
└── weight_schwartau_2026-11-25_15h06m15s.csv
```

The suffix records the archive time. If your export has a different suffix, update the `timestamp` variable in the first notebook.

### 2. Start JupyterLab

From the repository root on macOS or Linux, run these commands with Python 3 installed.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

### 3. Run the notebooks in order

Open each notebook with `notebooks/` as its working directory. Run all cells in the first notebook before starting the second. The weather requests require internet access.

| Notebook | Output directories |
| --- | --- |
| [01-hive.ipynb](notebooks/01-hive.ipynb) | `silver/cleaned/` |
| [02-weather.ipynb](notebooks/02-weather.ipynb) | `bronze/archive/weather/` and `silver/processing/weather/` |

## Assumptions to check before reuse

- The flow export stores departures in the first half and arrivals in the second. Verify the ordering before applying this split to another hive.
- The hive notebook uses absolute values for humidity and weight. Confirm the sensor's sign convention before reusing this transformation.
- The input timestamps are local to Berlin. Review ambiguous daylight-saving timestamps if the location or sampling pattern changes.
- Historical weather responses may change. The counts above describe the archived run.
