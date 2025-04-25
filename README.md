# 🎌 Predikce hodnocení anime pomocí datové analýzy

Tento projekt byl vytvořen v rámci semestrální práce pro předmět **Základy datových analýz (B6B16ZDA)** na FEL ČVUT. Cílem je zjistit, **jaké faktory ovlivňují hodnocení anime** a zda je možné pomocí těchto faktorů **předpovědět skóre nového anime**.

---

## 🎯 Výzkumná otázka

> Lze předpovědět, jaké hodnocení dostane nové anime na základě jeho žánru, typu, počtu epizod, studia a dalších vlastností?

---

## 🛠️ Použité technologie

| Nástroj / knihovna     | Účel použití                              |
|------------------------|-------------------------------------------|
| Python (pandas, sklearn, seaborn, matplotlib) | Analýza dat, vizualizace, predikce |
| Kaggle dataset         | Zdroj dat                                 |
| Jupyter Notebook       | Implementace analýzy                      |

---

## 📦 Dataset

- Zdroj: [Kaggle – Top 15 000 Ranked Anime](https://www.kaggle.com/datasets/quanthan/top-15000-ranked-anime-dataset-update-to-32025)
- Popis: Informace o nejlépe hodnocených anime včetně názvu, typu, žánru, počtu epizod, studia, hodnocení a dalších atributů.
- Získáno pomocí Jikan API (MyAnimeList).

---

## 📁 Struktura repozitáře

```
📂 anime-predikce-zda/ 
├── 📂 data/ # Datasety, vstupní a přečištěná data 
├── 📂 notebooks/ # Analýza a modelování v Jupyteru 
├── 📂 figures/ # Exportované vizualizace a grafy 
├── 📂 docs/ # Popisy, shrnutí a reflexe 
├── 📂 .gitlab/ # CI/CD konfigurace (volitelné) 
├── README.md # Tento soubor
```

## 🧠 Postup práce

1. Import a prozkoumání dat (EDA)
2. Čištění a transformace proměnných
3. Vizualizace vztahů mezi vlastnostmi a hodnocením
4. Příprava trénovacích a testovacích dat
5. Trénink regresního modelu (např. Linear Regression, Random Forest)
6. Vyhodnocení přesnosti predikce (RMSE, MAE, vizualizace)
7. Shrnutí výsledků a doporučení

---

## 🧪 Příklad použitých knihoven

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error

