# 📊 Analýza hodnocení anime – B6B16ZDA

Tento projekt vznikl jako semestrální práce v rámci předmětu **Základy datových analýz** (B6B16ZDA) na FEL ČVUT. Cílem je analyzovat dataset s 15 000 anime tituly z portálu MyAnimeList a zjistit, **které faktory nejvíce ovlivňují jejich hodnocení**. 

## 🎯 Výzkumná otázka

> **Jaké vlastnosti anime (např. žánr, počet epizod, typ, studio nebo rok vydání) ovlivňují jeho hodnocení?**

---

## 📦 Dataset

- **Název:** Top 15 000 Ranked Anime Dataset (březen 2025)
- **Zdroj:** [Kaggle](https://www.kaggle.com/datasets/quanthan/top-15000-ranked-anime-dataset-update-to-32025)
- **Získáno pomocí API:** Jikan API (napojení na MyAnimeList)

---

## 🧰 Použité technologie

| Nástroj        | Účel použití                    |
|----------------|---------------------------------|
| PostgreSQL     | Import a analýza dat            |
| Power BI       | Vizualizace a interpretace      |
| Python (Pandas)| Doplňková klastrová analýza     |
| DataSpell      | Práce s SQL a .ipynb soubory    |

---

## 📁 Struktura repozitáře

anime-hodnoceni/ ├── README.md # Popis projektu a zadání ├── data/ │ ├── raw/ # Původní dataset z Kaggle │ └── cleaned/ # Vyčištěná a připravená data ├── sql/ │ ├── import.sql # Skript na vytvoření tabulek a import dat │ └── queries.sql # Hlavní SQL dotazy pro analýzu ├── powerbi/ │ └── dashboard.pbit # Soubor s Power BI dashboardem ├── python/ │ └── clustering.ipynb # Kód pro klastrovou analýzu v pandas ├── documentation/ │ ├── zadani.md # Shrnutí zadání předmětu │ ├── struktura-analyzy.md # Popis analytických kroků a metody │ └── prezentace.pdf # Finální prezentace ├── visualizations/ │ ├── genre_vs_score.png │ └── type_vs_score.png # Grafy použití v prezentaci └── .gitignore # Ignorované soubory v GitLabu


---

## ✅ To-Do seznam

- [ ] Výběr výzkumné otázky
- [ ] Import datasetu do PostgreSQL
- [ ] Vyčištění a normalizace dat
- [ ] Analýza dat pomocí SQL (queries.sql)
- [ ] Tvorba vizualizací v Power BI
- [ ] Doplnění základní analýzy v Pythonu (pandas + klastrování)
- [ ] Vytvoření prezentace
- [ ] Doplnění dokumentace (struktura + shrnutí výsledků)

---

## 📌 Výstup

Cílem projektu bude odpověď na výzkumnou otázku doplněná o:
- datové vizualizace,
- SQL dotazy s interpretací,
- doplňkové Python výpočty,
- a závěrečnou prezentaci.

Projekt je veden kompletně v češtině.
