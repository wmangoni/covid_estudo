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
│   └── covid_teste.py        # export .py do notebook (para leitura/diff)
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

A análise gera, entre outros:

- Séries temporais mensais de casos e mortes por estado (MG, SP, RS, RJ)
- Comparação casos confirmados × vacinas aplicadas em SP
- Ranking de casos e mortes por estado
- Boxplots de outliers de mortes por estado
- Mapa de correlação entre variáveis numéricas
- Evolução de óbitos nas capitais

> _Em breve: prints dos principais gráficos em `reports/figures/` embutidos aqui._

---

## 🗺️ Próximos passos

Resumo (detalhes em [`MELHORIAS.md`](MELHORIAS.md)):

- [x] Desacoplar do Colab/Drive (leitura local de `data/raw`)
- [ ] Adicionar conclusões escritas a cada seção de gráfico
- [ ] Parametrizar funções de plot duplicadas
- [ ] Métricas per capita e médias móveis de 7 dias
- [ ] (Opcional) Dashboard interativo em Plotly/Streamlit
