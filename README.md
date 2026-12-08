# Lidl Data Science Case Study - Donát Hordós

Expanding our candy brand: which product characteristics drive customer sentiment, and which new store-brand candy follows from that? The analysis uses the FiveThirtyEight candy ranking data.

The result is a five-page presentation: [presentation/candy_case.pdf](presentation/candy_case.pdf)

## Structure

The analysis is in five notebooks that are run in order:

- `01_data_preparation.ipynb`: loads and checks the data, removes the two entries that are not candy
- `02_exploration.ipynb`: the win rate, the attributes one by one, how they overlap, product types in the raw data
- `03_modelling.ipynb`: linear regression of the win rate on all attributes, with bootstrap intervals
- `04_validation.ipynb`: cross-validation against simpler and more flexible models, robustness checks, assumption checks
- `05_recommendation.ipynb`: the evidence for each attribute, product ideas scored with the model, the recommendation, and the build of the presentation

Other folders:

- `data/`: `candy-data.csv` from https://github.com/fivethirtyeight/data/tree/master/candy-power-ranking (CC BY 4.0), plus the tables the notebooks save for each other
- `outputs/`: charts and numbers saved by the notebooks
- `presentation/`: the slide template, the chart style, and the finished presentation

Modelling (regression, ridge, cross-validation, bootstrap) uses numpy and scipy only. pandas and matplotlib are used for data handling and charts.

## How to run

```bash
git clone https://github.com/dhordos/lidl-case-study.git
cd lidl-case-study
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
python -m notebook
```

- Run the notebooks from 01 to 05, each with Restart & Run All.
- The last cell of notebook 05 prints the presentation to PDF with Chrome or Edge.
- Tested on Python 3.12.
