# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An exploratory data-analysis project on Brazilian COVID-19 data, originally written
as a **Google Colab notebook** and since decoupled to run locally. Two files hold the
same content, both under `notebooks/`:

- `notebooks/covid_teste.ipynb` — the source notebook (the artifact users actually run).
- `notebooks/covid_teste.py` — a plain-text mirror of the notebook, for diffing/reading.
  Edit the notebook, then mirror the change into the `.py`. Keep them in sync.

A second, self-contained notebook `notebooks/experimentos_ml.ipynb` (mirrored by
`experimentos_ml.py`) holds the unrelated TensorFlow/Keras toy experiments that used to
trail the main notebook.

The repo has a portfolio-oriented layout (`data/`, `notebooks/`, `src/`, `reports/`,
`requirements.txt`), but the analysis itself is still a single linear notebook, not a
package or application. See `README.md` for the project pitch and `MELHORIAS.md` for the
improvement roadmap.

## Running

The notebook now runs **locally** (the Colab auth/PyDrive block and shell magics were
removed). Setup:

- `pip install -r requirements.txt`
- Download `caso_full.csv` from brasil.io into `data/raw/` (git-ignored).
- Run from `notebooks/` so the relative paths resolve: the first cell defines
  `DATA_DIR = Path("../data")` and `FIG_DIR = Path("../reports/figures")`, creating the
  `processed/` and `figures/` dirs. Input is read from `data/raw/caso_full.csv`, monthly
  aggregates are written to `data/processed/`, and exported charts go to `reports/figures/`.

The TensorFlow/Keras experiments now live in `notebooks/experimentos_ml.ipynb`; `tensorflow`
is commented out in `requirements.txt` — uncomment it to run them.

## Data

Input is `caso_full.csv` from **brasil.io** (https://brasil.io/dataset/covid19/caso/),
not committed to this repo. Key columns the analysis depends on: `state`, `city`,
`place_type` (`'city'` vs `'state'`), `date`, `epidemiological_week` (format `YYYYWW`,
e.g. `202011`), `new_confirmed`, `new_deaths`, `last_available_confirmed`,
`last_available_deaths`, `last_available_death_rate`, `estimated_population`.

## Structure of the analysis (top to bottom of the script)

The script runs as one sequence and mutates a handful of module-level DataFrames in place —
order matters, and later cells depend on variables defined earlier:

1. Read CSV from `data/raw/caso_full.csv` into `dt` (the full dataset).
2. Per-state slices (`mg`, `sp`, `rs`, `rj`) filtered from `dt`, dates parsed, then
   **reassigned** to monthly aggregates via
   `set_index('date').groupby(pd.Grouper(freq='ME')).sum(numeric_only=True)`.
   After this point `mg`/`sp`/etc. are monthly summaries, not raw rows.
3. Two parametrized plot helpers driven by `ESTADOS_PLOT` (`[(sigla, cor), ...]`):
   `plot_series_estados(dfs, coluna, titulo, ..., arquivo=)` and
   `plot_painel_estados(dfs, titulo, ..., arquivo=)`. Both take an `arquivo=` to export a
   PNG to `reports/figures/`. Convention throughout: MG=red, SP=blue, RS=green, RJ=yellow.
4. Cases-vs-vaccinations comparison for SP — vaccination numbers are a **hard-coded** list
   (`datas` / `nr_vacinas`), not from the CSV.
5. City-level analysis (`porto_alegre`, `rio`, `sao_paulo`) and the `cities` DataFrame
   (`dt` filtered to `place_type == 'city'`, then `dropna(how='all')` on rows and columns).
   Note `cities` is reassigned partway through to `place_type == 'state'` — watch which
   filter is active when reading a given block.
6. Generic plot helpers `plot_chart`, `plot_chart2`, `plot_simples` (filter by city +
   epidemiological-week range).
7. Outlier/boxplot, correlation heatmap, and per-state evolution charts; an `ipywidgets`
   dropdown that re-renders a city chart on selection. This is where the main notebook ends.

The unrelated Keras/TensorFlow toy linear-regression experiments (`Y = 2X - 1`, etc.) were
moved out of the main notebook into `notebooks/experimentos_ml.ipynb` (mirrored by
`experimentos_ml.py`), which needs `tensorflow` (commented out in `requirements.txt`).

## Conventions / gotchas

- Comments, titles, labels, and variable names are in **Portuguese**; match that when editing.
- Variable names are reused for different shapes (`sp`, `cities`, `rs` get reassigned) —
  trace the latest assignment before a cell rather than assuming the first definition.
- Chained pandas filters use `.loc[df['col'] == val]` repeatedly; `SettingWithCopyWarning`
  is expected and currently ignored.
