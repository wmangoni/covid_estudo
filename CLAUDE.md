# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An exploratory data-analysis project on Brazilian COVID-19 data, originally written
as a **Google Colab notebook**. Two files hold the same content, both under `notebooks/`:

- `notebooks/covid_teste.ipynb` — the source notebook (the artifact users actually run).
- `notebooks/covid_teste.py` — the Colab auto-export of the notebook. Edit the notebook;
  the `.py` is generated and exists mainly for diffing/reading. Keep them in sync.

The repo has a portfolio-oriented layout (`data/`, `notebooks/`, `src/`, `reports/`,
`requirements.txt`), but the analysis itself is still a single linear notebook, not a
package or application. See `README.md` for the project pitch and `MELHORIAS.md` for the
improvement roadmap.

## Running

The code is written for the Colab runtime and is **not runnable as-is locally**:

- It calls `google.colab.auth`, PyDrive, and `GoogleCredentials` to mount Google Drive,
  and reads/writes absolute Drive paths like `/content/drive/MyDrive/caso_full.csv`
  (locally the file belongs in `data/raw/caso_full.csv`, ignored by git).
- It uses Colab/Jupyter notebook magics (`!pip install ...`, `!jupyter nbextension ...`)
  and `ipywidgets` interactive output.

To run locally you must: remove the `google.colab`/PyDrive auth block, replace the
hard-coded Drive paths with local file paths, and convert the `!`-prefixed shell magics.
Dependencies (install manually): `pandas`, `numpy`, `matplotlib`, `seaborn`,
`ipywidgets`, `tensorflow`/`keras`.

## Data

Input is `caso_full.csv` from **brasil.io** (https://brasil.io/dataset/covid19/caso/),
not committed to this repo. Key columns the analysis depends on: `state`, `city`,
`place_type` (`'city'` vs `'state'`), `date`, `epidemiological_week` (format `YYYYWW`,
e.g. `202011`), `new_confirmed`, `new_deaths`, `last_available_confirmed`,
`last_available_deaths`, `last_available_death_rate`, `estimated_population`.

## Structure of the analysis (top to bottom of the script)

The script runs as one sequence and mutates a handful of module-level DataFrames in place —
order matters, and later cells depend on variables defined earlier:

1. Auth + read CSV into `dt` (the full dataset).
2. Per-state slices (`mg`, `sp`, `rs`, `rj`) filtered from `dt`, dates parsed, then
   **reassigned** to monthly aggregates via `set_index('date').groupby(pd.Grouper(freq='M')).sum()`.
   After this point `mg`/`sp`/etc. are monthly summaries, not raw rows.
3. Plotting helpers that take a 4-element list of state DataFrames + a parallel color list:
   `casos_confirmados_por_mes`, `mortes_confirmadas_por_mes`, `mortes_acumuladas_por_mes`,
   `plotAll`. Convention throughout: MG=red, SP=blue, RS=green, RJ=yellow.
4. Cases-vs-vaccinations comparison for SP — vaccination numbers are a **hard-coded** list
   (`datas` / `nr_vacinas`), not from the CSV.
5. City-level analysis (`porto_alegre`, `rio`, `sao_paulo`) and the `cities` DataFrame
   (`dt` filtered to `place_type == 'city'`, then `dropna(how='all')` on rows and columns).
   Note `cities` is reassigned partway through to `place_type == 'state'` — watch which
   filter is active when reading a given block.
6. Generic plot helpers `plot_chart`, `plot_chart2`, `plot_simples` (filter by city +
   epidemiological-week range).
7. Outlier/boxplot, correlation heatmap, and per-state evolution charts; an `ipywidgets`
   dropdown that re-renders a city chart on selection.
8. A trailing scratch section of Keras/TensorFlow toy linear-regression experiments
   (`Y = 2X - 1`, etc.) unrelated to the COVID analysis — exploratory leftovers.

## Conventions / gotchas

- Comments, titles, labels, and variable names are in **Portuguese**; match that when editing.
- Variable names are reused for different shapes (`sp`, `cities`, `rs` get reassigned) —
  trace the latest assignment before a cell rather than assuming the first definition.
- Chained pandas filters use `.loc[df['col'] == val]` repeatedly; `SettingWithCopyWarning`
  is expected and currently ignored.
