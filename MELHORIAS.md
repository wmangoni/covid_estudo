# Plano de Melhorias — Análise Exploratória COVID-19 (Portfólio)

Documento de recomendações para transformar `covid_teste.ipynb` de um rascunho de
estudo (Colab) em um projeto de **portfólio profissional** de análise de dados.

> **Diagnóstico atual:** o notebook funciona e mostra domínio de pandas/matplotlib/seaborn,
> mas tem características de rascunho que reduzem o impacto profissional: dependência do
> Colab/Google Drive, variáveis reaproveitadas com formas diferentes, dados de vacinação
> "chumbados" no código, código duplicado entre os gráficos, células de TensorFlow soltas
> sem relação com a análise, e ausência de uma narrativa que conduza o leitor a conclusões.

---

## 1. Prioridades (o que mais aumenta o valor de portfólio)

| Prioridade | Melhoria | Impacto | Esforço |
|-----------|----------|---------|---------|
| 🔴 Alta | Desacoplar do Colab/Drive: ler CSV de caminho local/URL | Roda em qualquer lugar | Baixo |
| 🔴 Alta | `README.md` com contexto, perguntas de negócio e prints dos gráficos | Primeira impressão | Médio |
| 🔴 Alta | Estrutura de repositório + `requirements.txt` | Profissionalismo | Baixo |
| 🔴 Alta | Narrativa: cada gráfico responde a uma pergunta e tem uma conclusão escrita | Diferencial real | Médio |
| 🟡 Média | Eliminar código duplicado (funções de plot parametrizadas) | Qualidade técnica | Médio |
| 🟡 Média | Remover/separar as células de TensorFlow não relacionadas | Foco | Baixo |
| 🟡 Média | Dados de vacinação a partir de fonte real, não lista fixa | Credibilidade | Médio |
| 🟢 Baixa | Gráficos interativos (Plotly) e/ou dashboard | "Uau" técnico | Alto |

---

## 2. Estrutura de repositório sugerida

```
covid/
├── README.md                 # vitrine do projeto (ver seção 3)
├── requirements.txt          # pandas, numpy, matplotlib, seaborn, jupyter...
├── .gitignore                # data/, *.csv, .ipynb_checkpoints, __pycache__
├── data/
│   ├── raw/                  # caso_full.csv (não versionado; documentar download)
│   └── processed/            # CSVs agregados gerados pela análise
├── notebooks/
│   └── 01_analise_exploratoria.ipynb
├── src/
│   ├── data.py               # carregamento e limpeza
│   └── plots.py              # funções de visualização reaproveitáveis
└── reports/
    └── figures/              # PNGs exportados para o README
```

Mesmo que continue tudo em um notebook, separar `data/`, `requirements.txt` e um
`README` já comunica maturidade.

---

## 3. README.md — a peça mais importante do portfólio

Recrutadores e revisores leem o README, não o código. Estrutura recomendada:

1. **Título + 1 frase** do que o projeto responde.
2. **Contexto e motivação** — por que COVID, qual a base (brasil.io), período coberto.
3. **Perguntas de negócio** que a análise responde (ver seção 4).
4. **Principais descobertas** — 3 a 5 bullets com números concretos
   (ex.: "SP concentrou X% das mortes; o pico de casos em SP ocorreu em mês/ano").
5. **Gráficos-destaque** embutidos como imagens (`reports/figures/*.png`).
6. **Como reproduzir** — clonar, `pip install -r requirements.txt`, baixar o dado, rodar.
7. **Stack técnica** e **próximos passos**.

> Dica: o README deve permitir entender o projeto **sem abrir o notebook**.

---

## 4. Narrativa orientada a perguntas

Hoje os gráficos aparecem em sequência sem fio condutor. Reorganize cada bloco como
**Pergunta → Visualização → Conclusão (em texto markdown)**. Sugestões de perguntas
que os dados já permitem responder:

- Como evoluíram casos e mortes ao longo do tempo nos estados mais populosos (SP, MG, RS, RJ)?
- Qual a relação temporal entre avanço da vacinação e queda de casos em SP?
- Quais estados tiveram maior letalidade (`last_available_death_rate`) vs. maior volume absoluto?
- Há correlação entre população estimada e número de casos/mortes?
- Como se comparam as capitais (Porto Alegre, Rio, São Paulo, Recife) na evolução de óbitos?

Fechar cada seção com **uma frase de conclusão** é o que separa "sei usar matplotlib"
de "sei extrair insight de dados".

---

## 5. Melhorias técnicas no código

### 5.1 Desacoplar do ambiente Colab
- Remover o bloco `google.colab.auth` / PyDrive / `GoogleCredentials`.
- Ler o dado de um caminho relativo (`data/raw/caso_full.csv`) ou direto da URL do brasil.io.
- Trocar os magics `!pip install` por `requirements.txt`.
- Isolar o `ipywidgets` (não funciona fora de Jupyter) em uma seção opcional claramente marcada.

### 5.2 Não reatribuir variáveis com formas diferentes
Hoje `mg`, `sp`, `rs`, `rj` começam como recortes de linhas e viram agregados mensais;
`cities` é redefinido de `place_type=='city'` para `'state'`. Isso é a maior fonte de
confusão do notebook. Use nomes distintos: `sp_diario` vs `sp_mensal`, `df_cidades` vs `df_estados`.

### 5.3 Eliminar código duplicado nas funções de plot
As funções `casos_confirmados_por_mes`, `mortes_confirmadas_por_mes` e
`mortes_acumuladas_por_mes` são quase idênticas (mudam só a coluna e o título), e cada
uma repete 4 linhas `plt.plot(df[i]...)`. Parametrize:

```python
def plot_series_estados(dfs, labels, coluna, titulo, cores):
    plt.figure(figsize=(8, 6))
    for df, label, cor in zip(dfs, labels, cores):
        plt.plot(df.index, df[coluna], cor, label=label)
    plt.title(titulo)
    plt.xticks(rotation=45)
    plt.grid(True)
    plt.legend()
    plt.show()
```

Isso remove ~80 linhas repetidas e mostra capacidade de abstração.

### 5.4 Corrigir bugs/code smells identificados
- `groupby(...).sum()` sem `numeric_only=True` somará colunas como `is_last`/booleanos —
  resultados sem sentido entram nos agregados. Selecione só as colunas numéricas relevantes.
- `fillna(..., inplace=True)` sobre um slice e os encadeamentos `.loc` geram
  `SettingWithCopyWarning`; use `.copy()` ao criar os recortes e `.assign()`/atribuição limpa.
- A variável `mediana` recebe `.mean()` (média, não mediana) — nome enganoso.
- `plot_chart`/`plot_chart2` plotam com eixos invertidos (`x=mortes, y=data`); confirmar
  se é intencional, normalmente data vai no eixo x.
- Evitar sombrear o builtin `max` (`max = states_sorted[...].max()`).

### 5.5 Reprodutibilidade
- Fixar versões em `requirements.txt`.
- `np.random.seed(...)` antes do histograma aleatório (ou remover, pois não é dado real).
- Documentar a versão/data do dump do brasil.io usado (o dataset muda com o tempo).

---

## 6. Limpeza de escopo

- **Mover as células de TensorFlow/Keras** (`Y = 2X-1`, regressões de brinquedo) para fora:
  ou apagar, ou virar um notebook separado de "experimentos ML". Hoje elas poluem a
  narrativa de análise exploratória e dão impressão de rascunho.
- Remover blocos comentados mortos e células que só imprimem `dt.shape`/`x` sem propósito.
- Consolidar os múltiplos `import seaborn as sns` / `import pandas` repetidos no topo.

---

## 7. Próximo nível (diferenciais opcionais)

- **Plotly** para gráficos interativos (hover com valores) — ótimo para portfólio web.
- **Dashboard** em Streamlit com seletor de estado/cidade (substitui o `ipywidgets`).
- **Análise estatística** além de descritiva: médias móveis de 7 dias, taxa de
  crescimento, comparação per capita (`por 100k habitantes`) em vez de absolutos.
- **GitHub Pages / nbviewer** com o notebook renderizado e link no topo do README.
- **Qualidade**: `ruff`/`black` no `src/`, e um teste simples das funções de carga.

---

## 8. Checklist rápido

- [x] Remover dependência de Colab/Drive; ler dado local ou via URL
- [x] `README.md` com contexto, perguntas, descobertas e gráficos
- [x] `requirements.txt` + `.gitignore` + estrutura de pastas
- [ ] Renomear variáveis reaproveitadas (diário vs mensal, cidades vs estados)
- [x] Parametrizar funções de plot duplicadas
- [x] `numeric_only=True`/seleção de colunas nos `groupby().sum()` (+ `freq='ME'`, sem `axis=0`)
- [ ] Conclusão escrita ao fim de cada seção de gráfico
- [x] Separar/remover células de TensorFlow e código morto (movidas para `experimentos_ml.ipynb`)
- [ ] (Opcional) Plotly/Streamlit + métricas per capita e médias móveis
