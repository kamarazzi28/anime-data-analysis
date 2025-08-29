# Anime Rating Prediction Using Data Analysis (EN)

## Project Overview
The goal of this project is to explore which factors influence anime ratings and whether it is possible to predict the score of a new anime based on its attributes such as genre, type, number of episodes, and studio.  

This project demonstrates skills in data preprocessing, exploratory data analysis, visualization, and building predictive models.

## Research Question
Can we predict the rating of a new anime based on its genre, type, number of episodes, studio, and other attributes?

## Technologies Used
| Tool / Library | Purpose |
|----------------|---------|
| Python (pandas, scikit-learn, seaborn, matplotlib) | Data analysis, visualization, prediction |
| Kaggle dataset | Data source |
| Jupyter Notebook | Implementation of the analysis |
| GitLab / GitHub | Version control |

## Dataset
- **Source:** [Kaggle – Top 15,000 Ranked Anime](https://www.kaggle.com/datasets)  
- **Description:** Information about top-ranked anime including title, type, genre, number of episodes, studio, rating, and other attributes.  
- Data collected using Jikan API (MyAnimeList).  

## Key Steps
- Data preprocessing and cleaning  
- Exploratory data analysis (EDA)  
- Feature engineering  
- Visualization of relationships between attributes and ratings  
- Predictive modeling using machine learning (regression, classification)  
- Evaluation of model performance  

## Outcomes
- Identified key factors influencing anime ratings  
- Built models capable of predicting approximate ratings of new anime  
- Created visualizations to illustrate insights and findings  

## License
This project is intended for educational and portfolio purposes.

----------------------------------------------------------------------------------------------------------------

# Predikce hodnocení anime pomocí datové analýzy (CZ)

Tento projekt byl vytvořen v rámci semestrální práce pro předmět **Základy datových analýz (B6B16ZDA)** na FEL ČVUT. Cílem je zjistit, **jaké faktory ovlivňují hodnocení anime** a zda je možné pomocí těchto faktorů **předpovědět skóre nového anime**.

## Výzkumná otázka

> Lze předpovědět, jaké hodnocení dostane nové anime na základě jeho žánru, typu, počtu epizod, studia a dalších vlastností?

## Použité technologie

| Nástroj / knihovna     | Účel použití                              |
|------------------------|-------------------------------------------|
| Python (pandas, sklearn, seaborn, matplotlib) | Analýza dat, vizualizace, predikce |
| Kaggle dataset         | Zdroj dat                                 |
| Jupyter Notebook       | Implementace analýzy                      |
| Gitlab                 | Správa verzí projektu                      |

## Dataset

- Zdroj: [Kaggle – Top 15 000 Ranked Anime](https://www.kaggle.com/datasets/quanthan/top-15000-ranked-anime-dataset-update-to-32025)
- Popis: Informace o nejlépe hodnocených anime včetně názvu, typu, žánru, počtu epizod, studia, hodnocení a dalších atributů.
- Získáno pomocí Jikan API (MyAnimeList).

## Struktura repozitáře

```
zda-anime-predikce/ 
├── data/ # Datasety, vstupní a přečištěná data 
├── notebooks/ # Analýza a modelování v Jupyteru 
├──  docs/ # Popisy, shrnutí a reflexe 
├── README.md # Tento soubor
```

## Postup práce

1. Import a prozkoumání dat (EDA)
2. Čištění a transformace proměnných
3. Vizualizace vztahů mezi vlastnostmi a hodnocením
4. Příprava trénovacích a testovacích dat
5. Trénink regresního modelu (např. Linear Regression, Random Forest)
6. Vyhodnocení přesnosti predikce (RMSE, MAE, vizualizace)
7. Shrnutí výsledků a doporučení

## Příklad použitých knihoven

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
```

## License
Projekt je určen pouze pro studijní účely.

