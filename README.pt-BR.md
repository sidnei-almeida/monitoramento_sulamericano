**Idiomas:** Português (Brasil) · [**English**](README.md)

---

<p align="center">
  <img src="./images/header.png" alt="Monitoramento econômico — América do Sul — cabeçalho" width="920" />
</p>

<p align="center">
  <strong>Streamlit · Plotly · API do Banco Mundial · Pandas</strong><br />
  <em>Dashboard interativo de indicadores macro e score comparativo de risco de investimento na América do Sul.</em>
</p>

<p align="center">
  <a href="https://github.com/sidnei-almeida/monitoramento_sulamericano"><strong>github.com/sidnei-almeida/monitoramento_sulamericano</strong></a>
</p>

---

## Visão geral

O **Monitoramento Sul-Americano** é um dashboard em **Streamlit** que obtém **séries macroeconômicas** da [API do Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) para **12 países da América do Sul**, consolida tudo em uma base única e calcula um **score relativo de risco de investimento** (0–100) a partir de PIB, inflação, taxa de juros real, desemprego e câmbio (a metodologia detalhada fica no próprio aplicativo).

<p align="center">
  <img src="./images/softwre.png" alt="Visão geral do stack de software" width="780" />
</p>

---

## Funcionalidades

| Área | O que oferece |
|------|----------------|
| **Modos** | Análise de **país único** ou **comparação entre países** (menu lateral). |
| **Indicadores** | PIB (US$ correntes), inflação % anual, taxa de juros **real**, desemprego (% da força de trabalho), taxa de câmbio oficial (moeda local / US$). |
| **Gráficos** | Séries temporais, país vs média regional, histogramas, linhas multi-país, rankings. |
| **Mapas** | Mapa coroplético conforme indicador e recorte temporal. |
| **Score de risco** | Ranking normalizado entre países, faixas de cor (baixo / moderado / alto risco) e expander com a metodologia. |
| **Estatística** | Métricas descritivas e análise de correlação (abas em modo país único e comparação). |
| **Contexto** | Uso opcional de `presidentes.csv` para camada política nas linhas do tempo. |
| **Exportação** | Download dos dados filtrados em **CSV** ou **Excel**. |
| **Desempenho** | Cache de carregamento com **TTL de 1 hora** — revisitações rápidas e dados razoavelmente atualizados. |

---

## Cobertura dos dados

- **Países:** Argentina, Bolívia, Brasil, Chile, Colômbia, Equador, Guiana, Paraguai, Peru, Suriname, Uruguai, Venezuela — conforme `data_api.py`.
- **Anos:** Faixa solicitada **2000–2025**; anos sem publicação na API aparecem vazios após o merge.
- **Atualização:** Expiração automática do cache a cada hora; o sidebar informa essa lógica.

---

## Como executar

```bash
git clone https://github.com/sidnei-almeida/monitoramento_sulamericano.git
cd monitoramento_sulamericano

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements.txt
streamlit run app.py
```

Abra o endereço local indicado no terminal (padrão **http://localhost:8501**).

**Requisitos:** Python **3.10+** recomendado (versões fixadas em `requirements.txt`).

---

## Estrutura do repositório

| Caminho | Função |
|---------|--------|
| `app.py` | Aplicativo Streamlit principal: interface, gráficos, score de risco, downloads. |
| `data_api.py` | Chamadas ao Banco Mundial, lista de países, códigos de indicadores, `DataFrame` consolidado. |
| `requisicoes.py` | Helper genérico de coleta por país/indicador (usado por scripts auxiliares). |
| `coleta_multipla.py` | Script de exemplo para exportação em lote (não é obrigatório para rodar o dashboard). |
| `presidentes.csv` | Dados de mandatos presidenciais para contexto nas visualizações. |
| `sidebar_toggle.js` | Suporte a estilização do sidebar via `streamlit.components`. |
| `.streamlit/config.toml` | Tema e preferências do Streamlit. |
| `images/` | Imagens do README (`header.png`, `softwre.png`). |

---

## Dependências (resumo)

- **streamlit**, **plotly**, **pandas**, **numpy**, **scipy**, **requests**, **openpyxl**, **streamlit-option-menu**

Versões exatas: **`requirements.txt`**.

---

## Aviso legal

Projeto **educacional e de portfólio**. O **score de risco de investimento** é uma **heurística** baseada em séries públicas — **não** constitui assessoria financeira, classificação de crédito ou recomendação de compra/venda. Consulte profissionais habilitados e fontes oficiais antes de decisões de investimento.

---

## Mantenedor

**Sidnei Alves de Almeida** — [@sidnei-almeida](https://github.com/sidnei-almeida)
