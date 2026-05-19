**Languages:** English · [**Português (Brasil)**](README.pt-BR.md)

---

<p align="center">
  <img src="./images/header.png" alt="South American Economic Monitoring — header" width="920" />
</p>

<p align="center">
  <strong>Streamlit · Plotly · World Bank API · Pandas</strong><br />
  <em>Interactive dashboard for macro indicators and a comparative investment risk score across South America.</em>
</p>

<p align="center">
  <a href="https://github.com/sidnei-almeida/monitoramento_sulamericano"><strong>github.com/sidnei-almeida/monitoramento_sulamericano</strong></a>
</p>

---

## Overview

**South American Economic Monitoring** is a **Streamlit** dashboard that pulls **macroeconomic series** from the [World Bank API](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) for **12 South American countries**, combines them in a single analytical table, and adds a **relative investment risk score** (0–100) derived from GDP, inflation, real interest rate, unemployment, and exchange rate (methodology is documented inside the app).

<p align="center">
  <img src="./images/softwre.png" alt="Software stack overview" width="780" />
</p>

---

## Features

| Area | What you get |
|------|----------------|
| **Modes** | **Single country** deep dive vs **multi-country comparison** (sidebar navigation). |
| **Indicators** | GDP (current US$), annual inflation, real interest rate, unemployment (% labour force), official exchange rate (LCU per US$). |
| **Charts** | Time series, country vs regional average, histograms, multi-country timelines, rankings. |
| **Maps** | Choropleth-style map for the selected indicator and year slice. |
| **Investment risk score** | Normalized ranking across countries with colour bands (low / moderate / high risk) and an in-app methodology expander. |
| **Statistics** | Descriptive metrics, correlation analysis (single-country and multi-country tabs). |
| **Context** | Optional integration with `presidentes.csv` for political context on timelines. |
| **Exports** | Download filtered data as **CSV** or **Excel** from the UI. |
| **Performance** | Data load is cached with **TTL = 1 hour** (`@st.cache_data(ttl=3600)`), so repeat visits stay fast while staying reasonably fresh. |

---

## Data coverage

- **Countries (ISO3):** Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Guyana, Paraguay, Peru, Suriname, Uruguay, Venezuela — as defined in `data_api.py`.
- **Years:** Requested range **2000–2025** where the API publishes values; missing years remain empty in merged tables.
- **Refresh:** Automatic cache expiry every hour; sidebar reminds users that data is refreshed on that schedule.

---

## Quick start

```bash
git clone https://github.com/sidnei-almeida/monitoramento_sulamericano.git
cd monitoramento_sulamericano

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements.txt
streamlit run app.py
```

Open the local URL shown in the terminal (default **http://localhost:8501**).

**Requirements:** Python **3.10+** recommended (see pinned versions in `requirements.txt`).

---

## Repository layout

| Path | Role |
|------|------|
| `app.py` | Main Streamlit application: UI, charts, risk score, downloads. |
| `data_api.py` | World Bank requests, country list, indicator codes, merged dataframe. |
| `requisicoes.py` | Generic single-country World Bank fetch helper (used by utilities). |
| `coleta_multipla.py` | Example batch script for alternative CSV exports (not required to run the app). |
| `presidentes.csv` | Presidential timeline data for contextual layers. |
| `sidebar_toggle.js` | Injected alongside `components.html` for sidebar styling hooks. |
| `.streamlit/config.toml` | Streamlit theme / layout preferences. |
| `images/` | README visuals (`header.png`, `softwre.png`). |

---

## Dependencies (high level)

- **streamlit**, **plotly**, **pandas**, **numpy**, **scipy**, **requests**, **openpyxl**, **streamlit-option-menu**

Exact versions: **`requirements.txt`**.

---

## Disclaimer

This project is **educational and for portfolio demonstration**. The **investment risk score** is a **heuristic composite** based on public macro series — **not** financial advice, a credit rating, or a recommendation to buy or sell assets. **Always** consult licensed professionals and official sources before investment decisions.

---

## Maintainer

**Sidnei Alves de Almeida** — [@sidnei-almeida](https://github.com/sidnei-almeida)
