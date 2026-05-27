# Desertos de Saúde em SP — Análise Geoespacial

Projeto desenvolvido para a disciplina de Ciência de Dados Geoespacial.  
Tema 03 do conjunto TerraQ — Saúde pública e acesso a serviços no interior de SP.

## Estrutura do projeto

```
desertos-saude-sp/
├── data/
│   └── raw/              ← arquivos baixados manualmente
├── output/               ← GeoJSONs e visualizações geradas
├── 01_etl.ipynb
├── 02_analise.ipynb
├── 03_visualizacao.ipynb
└── README.md
```

## Como rodar

### 1. Instale as dependências

```bash
pip install pandas geopandas matplotlib seaborn folium scipy requests openpyxl
```

### 2. Baixe os dados manualmente

| Arquivo | Onde baixar | Salvar como |
|---------|-------------|-------------|
| Estabelecimentos SP | [CNES DATASUS](https://cnes.datasus.gov.br/pages/downloads/arquivosBaseDados.jsp) → STSP | `data/raw/STSP.csv` |
| Leitos SP | mesmo link → LTSP | `data/raw/LTSP.csv` |
| PIB Municipal | [IBGE PIB municípios](https://www.ibge.gov.br/estatisticas/economicas/contas-nacionais/9088-produto-interno-bruto-dos-municipios.html) | `data/raw/pib_municipios.csv` |

> A malha municipal e a população são baixados automaticamente pelos notebooks.

### 3. Rode os notebooks em ordem

```
01_etl.ipynb → 02_analise.ipynb → 03_visualizacao.ipynb
```

## Fontes de dados

- **CNES / DATASUS** — Cadastro Nacional de Estabelecimentos de Saúde
- **IBGE** — Malha municipal SP (`geojs-35-mun.json`)
- **IBGE SIDRA** — Estimativas populacionais 2022
- **IBGE** — PIB dos municípios

## Projeção

EPSG:31983 — SIRGAS 2000 / UTM Zona 23S
