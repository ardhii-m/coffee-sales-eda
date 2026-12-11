# Coffee Sales Exploratory Data Analysis

A full year analysis of Coffee sales, delivered as an interactive Streamlit dashboard.

<!-- **[Live dashboard]()** | **[Analysis notebook](notebook.ipynb)** -->

<!-- ![Dashboard preview]() -->

## Business Questions

1. How has monthly revenue since March 2024 ?
2. Which drink is the most popular and which does the most revenue ?
3. Which drink rarely ordered and could be dropped from menu ? 
4. When are the peak hours occurs and which drink sells the most during peak hour ?
5. Which season do most profit ?

## Key Findings

| Question | Finding |
|---|---|
| Revenue | From Mar to Aug 2024 revenue stayed in a narrow band of about 6.7k–9.1k per month (average about 7.5k). Revenue climbed to 13.9k in Oct 2024 and reached an all-time high of 16.8k in Feb 2025. |
| Popular Drink | Americano with Milk sells the most cups, but Latte earns the most because its price per cup is higher. |
| Rarely ordered drinks | 18 drinks sold 6 or fewer cups in about 13 months. Together they earned about 1,250 UAH, roughly 1% of revenue. Eight of them sold exactly one cup: Caramel, Double chocolate, Chocolate, Vanilla coffee, Double espresso, Double ristretto, Coffee with chocolate and Hot milkshake. |
| Peak hours | 10:00 is clearly the busiest hour, followed by a second peak at 11:00 and an afternoon peak at 16:00. Americano with Milk and Latte are the top sellers around the peak hours. |
| Season | Autumn is the strongest with average 10k per month, then Winter and Spring. |

## Recommendations

1. Simplify the menu. Review the 18 drinks with 6 or fewer sales for removal. First check ingredient overlap and margins, because a drink that shares ingredients with the core menu costs little to keep.
2. The top 4 drinks bring in about 73% of revenue, so never run out of them, and promote Latte (highest revenue) and Americano with Milk (most cups).

## Limitations

- No cost data. "Profit" in this analysis means revenue. Margins per drink and per season are unknown.
- About one year of data. Seasonal effects cannot be separated from the business simply growing. A second year is needed to confirm seasonality.
- Partial last month. The data ends on 23 March 2025.

## Approach

1. **Data wrangling:** assessed missing values, duplicates, data types and consistency between casual + registered and total counts; decoded categorical columns; renamed columns.
2. **EDA:** distributions, daily/monthly/yearly usage, relationships with season, weather and time.
3. **Visualisation and explanatory analysis:** one section per business question.
4. **Dashboard:** built with Streamlit and Plotly, deployed on Streamlit Community Cloud.

## Tech Stack

Python | pandas | NumPy | Matplotlib | Seaborn | Streamlit


## Project Structure
```
├── dashboard/
│   ├── dashboard.py        # Streamlit app
├── data/                   # raw data (index_1.csv, index_2.csv)
├── notebook.ipynb          # wrangling, EDA, visualisations, conclusions
├── requirements.txt
└── README.md
```

## Installation
### Setup Environment - Anaconda
```
conda create --name main-ds python=3.10
conda activate main-ds
pip install -r requirements.txt
```

### Setup Environment Shell/Terminal
```
mkdir coffee_sales_eda
cd coffee_sales_eda
pipenv install
pipenv shell
pip install -r requirements.txt
```

### Run Streamlit
```
streamlit run dashboard.py
```

## Data
[Bike Sharing Dataset](https://www.kaggle.com/datasets/ihelon/coffee-sales), Kaggle.

## Author

Ardhianda Maulana · [LinkedIn](https://www.linkedin.com/in/ardhi-m/) · [GitHub](https://github.com/ardhii-m)