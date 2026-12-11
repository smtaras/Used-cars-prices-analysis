# Used Cars Price Analysis

Data cleaning, exploratory analysis and a simple price prediction model for ~370,000 used-car listings scraped from eBay Kleinanzeigen (Germany, March–April 2016).

The goal of the project is to answer two questions:

1. What drives the asking price of a used car (age, mileage, power, brand and model, gearbox, fuel type, vehicle type, unrepaired damage)?
2. How well can a simple model predict the price from these features?

## Dataset

- **Source:** [Used cars database on Kaggle](https://www.kaggle.com/datasets/thedevastator/uncovering-factors-that-affect-used-car-prices) by *orgesleka*. The data was scraped from eBay Kleinanzeigen, the classifieds section of the German eBay.
- **Size:** 371,528 listings, 20 original columns (some copies of the dataset also contain an extra `index` column, which is dropped during cleaning).
- **Period:** listings crawled between 2016-03-05 and 2016-04-07.
- **Prices** are asking prices in EUR.
- The raw data is **not stored in this repository**. See the next section for how to download it.

## How to reproduce

**1. Clone the repository and install dependencies**

```bash
git clone https://github.com/smtaras/Used-cars-prices-analysis.git
cd Used-cars-prices-analysis

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

**2. Download the raw data**

The `data/` folder is not in git, so create it first (this also creates the folder for the cleaned data, which notebook 01 needs):

```bash
mkdir -p data/raw data/processed
```

On Windows PowerShell use `mkdir data/raw, data/processed`.

Then download the CSV from the Kaggle link above and place it here:

```
data/raw/autos.csv
```

(If your file has a different name, change the path in the `pd.read_csv(...)` cell of `notebooks/01_cleaning.ipynb`.)

**3. Run the notebooks in order**

Open the notebooks in Jupyter or VS Code and run each one from top to bottom (*Restart & Run All*):

| Order | Notebook | What it does | Output |
|---|---|---|---|
| 1 | `notebooks/01_cleaning.ipynb` | Cleans the raw data | `data/processed/cars_clean.csv` |
| 2 | `notebooks/02_eda.ipynb` | Exploratory analysis and visualizations | figures in `reports/figures/` |
| 3 | `notebooks/03_modeling.ipynb` | Baseline and price prediction model | model comparison, figures in `reports/figures/` |

Notebooks 02 and 03 read the cleaned file created by notebook 01, so **run 01 first**.

## Project structure

```
Used-cars-prices-analysis/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                  # raw Kaggle CSV (download manually, not in git)
│   └── processed/            # cleaned dataset, created by notebook 01
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_eda.ipynb
│   └── 03_modeling.ipynb
└── reports/
    └── figures/              # saved charts used in this README
```

## Data cleaning

Each step below is documented with its reasoning in `notebooks/01_cleaning.ipynb`.

| Step | Rule | Rows removed |
|---|---|---|
| Start | raw dataset | 371,528 rows |
| Seller / offer type | keep only private sellers with offers ("sell" ads); 3 commercial sellers and 12 "wanted" ads removed | 15 |
| Price | keep 100–50,000 EUR (zero and extreme prices are errors or placeholders) | 14,876 |
| Registration year | keep 1950–2016 (data was crawled in 2016, so later years are impossible) | 13,997 |
| Engine power | keep 20–500 PS (zero means "not specified") | 32,939 |
| Duplicates | drop listings identical in all columns except crawl timestamps | 2,162 |
| **Final** | | **307,539 rows** |

Rows removed are counted with the filters applied one after another, in the order shown. In the notebook, the price, year and power filters are applied together, which removes 61,812 rows in total.

Other cleaning decisions:

- Dropped columns without useful information: `index`, `seller`, `offerType`, `abtest`, `nrOfPictures` (all zeros), `name`, `postalCode`, `monthOfRegistration` and the date columns.
- Missing values in `vehicleType`, `gearbox`, `model`, `fuelType` and `notRepairedDamage` are kept as a separate `unknown` category instead of dropping those rows.
- Created a new feature `age` = 2016 − year of registration.

## Results

### What drives the price

![Price vs age](reports/figures/price_vs_age.png)

The sharp drop at age 0 comes from 6,425 listings registered in 2016 with suspiciously low prices (median 1,250 EUR), most likely a wrong registration year. They are excluded from the later parts of the analysis and from the model.

- **Age** has the strongest link with price (Spearman −0.74). Prices drop fast in the first years: the median falls from 22,800 EUR for 1-year-old cars to 1,950 EUR at 15 years.
- **Engine power** comes next (+0.57).
- **Unrepaired damage** strongly lowers the price: among cars of the same age, undamaged cars are about 1.5–2.2 times more expensive.
- **Mileage** lowers the price (−0.42), but its effect is weakened by the 150,000 km cap.
- **Brand, gearbox, fuel type and vehicle type** also show large differences (e.g. automatic cars have a 2.6 times higher median price than manual), but a large part of these differences comes from the cars being younger and more powerful.

![Price by brand](reports/figures/price_by_brand.png)

### Price prediction

The models are trained on 80% of the 301,114 listings left after removing age-0 cars, and evaluated on the remaining 20%.

| Model | MAE (EUR) | RMSE (EUR) | R² |
|---|---|---|---|
| Baseline (median price) | 4,470 | 7,338 | −0.14 |
| Linear regression (log price) | 2,139 | 4,649 | 0.54 |
| Hist Gradient Boosting (log price) | **1,208** | **2,277** | **0.89** |

Histogram Gradient Boosting explains 89% of the variation in prices, with an average error of about 1,200 EUR. It works well for cars above ~1,000 EUR, but overestimates the cheapest cars.

![Predicted vs actual](reports/figures/predicted_vs_actual.png)

According to the model, the most important features are age, engine power, car model and mileage. Gearbox and fuel type add almost nothing once these are known.

![Feature importance](reports/figures/feature_importance.png)

## Limitations

- **About one month of data.** All listings were crawled between 5 March and 7 April 2016, so the results describe the German market at that time, not price dynamics over the years.
- **Asking prices, not sale prices.** Real transaction prices are usually lower after negotiation.
- **Mileage is capped.** The `kilometer` column has a maximum value of 150,000, because the site offers a fixed list of choices. Cars with higher real mileage all appear as 150,000, which weakens the effect of mileage in the model.
- **Rows with unspecified engine power were removed.** About 11% of listings had `powerPS = 0`. Removing them may slightly bias the sample.
- **Data was scraped,** so it can contain remaining errors and mislabelled listings that were not caught by the cleaning rules.
- **Simple model.** The goal was a clear, reproducible pipeline, not the best possible accuracy. The models use default hyperparameters; no tuning was done.

## Tech stack

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, Jupyter.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
