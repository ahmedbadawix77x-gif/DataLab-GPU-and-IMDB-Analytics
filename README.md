# DataLab: GPU & IMDB Analytics

**Two hands-on data projects in one repository: a cleaning and exploratory analysis of a GPU specifications dataset with Pandas, and a Selenium web scraper that collects the IMDB Top 250 movies.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Projects

### 1. GPU Dataset Analysis (`analysis/gpu_analysis_1.ipynb`)

An end-to-end data cleaning and exploration workflow on a GPU specification database (model, launch date, foundry, process node, transistor count, die size, clocks, TDP, GFLOPS and manufacturer).

**What the notebook does**

1. Loads the CSV and inspects it (`head`, `info`, `describe`, null and duplicate counts).
2. Parses `launch_date` to a real datetime.
3. Splits the raw `fab_nm` text (for example `TSMC 28 nm`) into two clean columns, `foundry` and `process_node_nm`, with a regular expression.
4. Selects the analysis columns and fills missing numeric values with the column median.
5. Drops rows missing key text fields (`code_name`, `bus_interface`).
6. Filters to **Nvidia and AMD** GPUs.
7. Summarises by manufacturer and foundry, ranks the **top 10 GPUs by processing power (GFLOPS)**.
8. Plots three charts with Matplotlib: GPUs per manufacturer, foundry distribution, and top 10 by GFLOPS.
9. Exports the result to `cleaned_data.csv`.

**Data:** the notebook expects a file named `gpu_database.csv` next to it. The raw dataset is not stored in this repository, so download a GPU specification database with the columns above and place it in `analysis/`.

### 2. IMDB Top 250 Scraper (`scraping/imdb_top_250.ipynb`)

Uses Selenium to open the IMDB Top 250 chart, reads each list item's rank and title with CSS selectors, builds a DataFrame and saves it.

**Output:** [`scraping/imdb_top_250_rank_movie_name.csv`](scraping/imdb_top_250_rank_movie_name.csv) with two columns, `Rank` and `Movie Name`.

> IMDB changes its page markup from time to time. If the selectors stop matching, update the two CSS selectors in the scraping cell. Respect the site's terms of use and do not scrape at high volume.

## Repository layout

```
analysis/
  gpu_analysis_1.ipynb            cleaning + EDA notebook
scraping/
  imdb_top_250.ipynb              Selenium scraper
  imdb_top_250_rank_movie_name.csv   scraped result
requirements.txt
```

## Run it locally

```bash
git clone https://github.com/ahmedbadawix77x-gif/DataLab-GPU-and-IMDB-Analytics.git
cd DataLab-GPU-and-IMDB-Analytics
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

The scraper needs Google Chrome installed. Selenium 4.6 and newer downloads the matching driver automatically.

## Skills shown

Data cleaning, type conversion, regular-expression feature extraction, missing-value strategy, filtering and aggregation, data visualisation, and basic web scraping.

## Author

**Ahmed Badawy**, Data Engineer (DEPI Microsoft Data Engineering track).
GitHub: [@ahmedbadawix77x-gif](https://github.com/ahmedbadawix77x-gif) · Portfolio: [ahmed-badawy-portfolio.vercel.app](https://ahmed-badawy-portfolio.vercel.app)
