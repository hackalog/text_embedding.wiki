| sources files from | action | creates files in | Typical Actions |
|:--------------------|:--------:|:------------------|:------|
| Anywhere | `make data`     | `data/raw/`<br/>`data/interim/`<br/>`data/processed/`  | fetch, unpack, clean, train/test split |
| `data/processed/`| `make train` | `models/trained` | fit, gridsearch, train
| `data/processed/`<br/>`models/trained/` | `make predict` | `models/predictions` | transform, predict |
| `models/predictions` | `make analysis` | `models/analysis/`| Generate data about predictions; e.g. dataframes, csv files |
| `models/analysis/`| `make summarize` | `reports/figures`<br/>`reports/tables`| Summarize the analysis: figures, tables |
| `reports/figures`<br/>`reports/tables`<br/>`src/`| `make publish` | `reports/*`| Produce final form: paper, slides, source repo. Generate DOIs |