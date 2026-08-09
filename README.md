# Irish Rent Prices EDA

Exploratory Data Analysis of Irish rental prices (2020–2025) using RTB official data.

## Objective

Understand how rental prices in Ireland vary by time, location, and property size, using official RTB (Residential Tenancies Board) data covering 2020 to 2025.

## Dataset

- **Source**: RTB Official Data (Kaggle)
- **Size**: 50,208 records, 15 columns
- **Key fields**: rent price, year, county, area, property type, bedroom count, Dublin flag

## Key questions explored

1. How has average rent evolved from 2020 to 2025?
2. How does Dublin compare to the rest of the country?
3. How does bedroom count affect price?
4. Which counties have the highest and lowest average rents?

## Key findings

- Dublin rents average **€1,831**, 79% higher than the rest of the country (**€1,023**)
- Rent increases steadily with bedroom count, from **€1,098** (one bed) to **€1,626** (four+ beds)
- The most expensive counties form a ring around Dublin (Wicklow, Kildare, Meath); the cheapest are rural counties (Donegal, Leitrim, Monaghan, Cavan)

## Tools used

- Python (pandas, matplotlib, seaborn)
- Google Colab

## Notebook

See [`Rent_price_ireland.ipynb`](./Rent_price_ireland.ipynb) for the full analysis.
