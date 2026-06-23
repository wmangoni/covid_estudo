# Análise Exploratória da COVID-19 no Brasil 🦠📊

Análise exploratória de dados (EDA) sobre a evolução da pandemia de COVID-19 no Brasil,
com foco na comparação entre estados e capitais e na relação entre vacinação e número de
casos. Projeto de portfólio em **Python / pandas / matplotlib / seaborn**.

> ⚠️ **Status:** em evolução de rascunho (Colab) para projeto de portfólio. Veja o plano
> de melhorias em [`MELHORIAS.md`](MELHORIAS.md).

---

## 🎯 Perguntas de negócio

A análise busca responder:

1. Como evoluíram **casos e mortes** ao longo do tempo nos estados mais populosos (SP, MG, RS, RJ)?
2. Qual a relação temporal entre o **avanço da vacinação** e a queda de casos em São Paulo?
3. Quais estados tiveram maior **letalidade** vs. maior **volume absoluto** de casos?
4. Há **correlação** entre população estimada e número de casos/mortes?
5. Como se comparam as **capitais** (Porto Alegre, Rio, São Paulo, Recife) na evolução de óbitos?

---

## 📂 Estrutura do projeto

```
covid/
├── README.md                 # este arquivo
├── MELHORIAS.md              # plano de evolução do projeto
├── CLAUDE.md                 # notas técnicas do repositório
├── requirements.txt          # dependências Python
├── .gitignore
├── data/
│   ├── raw/                  # caso_full.csv (NÃO versionado — baixar do brasil.io)
│   └── processed/            # CSVs agregados gerados pela análise
├── notebooks/
│   ├── covid_teste.ipynb     # notebook principal da análise
│   ├── covid_teste.py        # espelho .py do notebook (para leitura/diff)
│   └── experimentos_ml.ipynb # experimentos de ML (TensorFlow), fora da análise
├── src/                      # (futuro) funções reaproveitáveis de carga e plot
└── reports/
    └── figures/              # gráficos exportados para este README
```

---

## 📥 Dados

Os dados **não estão versionados** neste repositório (são grandes e mudam com o tempo).

- **Fonte:** [brasil.io — dataset COVID-19](https://brasil.io/dataset/covid19/caso/)
- **Arquivo:** `caso_full.csv`
- **Onde colocar:** `data/raw/caso_full.csv`

Principais colunas usadas: `state`, `city`, `place_type` (`city`/`state`), `date`,
`epidemiological_week`, `new_confirmed`, `new_deaths`, `last_available_confirmed`,
`last_available_deaths`, `last_available_death_rate`, `estimated_population`.

---

## 🚀 Como reproduzir

```bash
# 1. Clonar o repositório
git clone <url-do-repo> && cd covid

# 2. Criar ambiente e instalar dependências
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Baixar o dado do brasil.io e salvar em data/raw/caso_full.csv

# 4. Abrir o notebook (execute a partir de notebooks/ para os caminhos relativos funcionarem)
jupyter notebook notebooks/covid_teste.ipynb
```

> **Nota:** o notebook foi originalmente escrito no Google Colab e já foi **desacoplado**
> para rodar localmente — sem autenticação do Google Drive. A primeira célula define
> `DATA_DIR = Path("../data")`, lê de `data/raw/caso_full.csv`, grava os agregados em
> `data/processed/` e salva gráficos em `reports/figures/`.

---

## 🛠️ Stack técnica

- **Python 3.10+**
- **pandas / numpy** — manipulação e agregação de dados
- **matplotlib / seaborn** — visualização
- **ipywidgets** — exploração interativa por cidade
- **Jupyter Notebook**

---

## 📈 Principais visualizações

Gráficos gerados pelo notebook (exportados para `reports/figures/`):

### Comparativo por estado — MG, SP, RS, RJ
![Painel por estado](reports/figures/painel_estados.png)

### Casos confirmados por mês
![Casos confirmados por estado](reports/figures/casos_confirmados_por_mes.png)

### Mortes confirmadas por mês
![Mortes confirmadas por estado](reports/figures/mortes_confirmadas_por_mes.png)

### Casos acumulados por mês
![Casos acumulados por estado](reports/figures/casos_acumulados_por_mes.png)

A análise produz ainda: comparação casos × vacinas em SP, ranking de casos/mortes por
estado, boxplots de outliers, mapa de correlação e evolução de óbitos nas capitais.

---

## 🗺️ Próximos passos

Resumo (detalhes em [`MELHORIAS.md`](MELHORIAS.md)):

- [x] Desacoplar do Colab/Drive (leitura local de `data/raw`)
- [ ] Adicionar conclusões escritas a cada seção de gráfico
- [x] Parametrizar funções de plot duplicadas (`plot_series_estados` / `plot_painel_estados`)
- [ ] Métricas per capita e médias móveis de 7 dias
- [ ] (Opcional) Dashboard interativo em Plotly/Streamlit
