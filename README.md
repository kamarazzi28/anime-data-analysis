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

anime-hodnoceni/
├── README.md
├── data/
│   ├── raw/
│   └── cleaned/
├── sql/
│   ├── import.sql
│   └── queries.sql
├── powerbi/
│   └── dashboard.pbit
├── python/
│   └── clustering.ipynb           # pandas + klastrování (i jednoduché)
├── documentation/
│   ├── zadani.md
│   ├── struktura-analyzy.md
│   ├── reflexe.md                 # osobní shrnutí (1 strana)
│   └── prezentace.pdf
└── visualizations/


---

## ✅ To-Do seznam

- [x] Výběr výzkumné otázky
- [x] Import datasetu do PostgreSQL
- [x] Vyčištění a normalizace dat
- [x] Analýza dat pomocí SQL (queries.sql)
- [x] Tvorba vizualizací v Power BI
- [x] Doplnění základní analýzy v Pythonu (pandas + klastrování)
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
