# Core (stdlib) — no install needed

| Library                        | What it does                              |
| ------------------------------ | ----------------------------------------- |
| `pathlib`                      | Clean, object-oriented file paths.        |
| `os`, `shutil`                 | Files, folders, environment, shell ops.   |
| `sys`, `argparse`              | CLI args, exits, stdio plumbing.          |
| `logging`                      | Structured logs, handlers/formatters.     |
| `json`, `csv`, `sqlite3`       | Common data formats + built-in SQLite.    |
| `datetime`, `time`, `zoneinfo` | Dates, times, time zones.                 |
| `re`                           | Regular expressions.                      |
| `subprocess`                   | Run external commands.                    |
| `typing`, `dataclasses`        | Type hints & lightweight data containers. |
| `functools`, `itertools`       | Functional helpers, fast iterators.       |
| `concurrent.futures`           | Simple threads/process pools.             |
| `asyncio`                      | Async I/O event loop & tasks.             |

# Data wrangling & analysis

| Library                  | What it does                                             |
| ------------------------ | -------------------------------------------------------- |
| `pandas`                 | DataFrames, CSV/Parquet/SQL I/O, transforms.             |
| `numpy`                  | Fast arrays, vectorized math (foundation for many libs). |
| `polars`                 | Blazing-fast DataFrames (Rust core).                     |
| `pyarrow`                | Arrow tables, Parquet/Feather, zero-copy interchange.    |
| `duckdb`                 | In-process analytics SQL engine.                         |
| `openpyxl`, `xlsxwriter` | Read/write Excel.                                        |

# Visualization

| Library      | What it does                              |
| ------------ | ----------------------------------------- |
| `matplotlib` | Core plotting (low-level, very flexible). |
| `plotly`     | Interactive charts for web/notebooks.     |
| `seaborn`    | Statistical plots on top of matplotlib.   |
| `altair`     | Declarative charts (Vega-Lite).           |

# Machine learning & AI

| Library                           | What it does                                             |
| --------------------------------- | -------------------------------------------------------- |
| `scikit-learn`                    | Classic ML (trees, SVM, preprocessing, model selection). |
| `xgboost`, `lightgbm`, `catboost` | Gradient boosting SOTA tabular models.                   |
| `tensorflow`, `keras`, `torch`    | Deep learning frameworks.                                |
| `transformers` (HF)               | Pretrained LLMs, tokenizers, pipelines.                  |
| `sentence-transformers`           | Embeddings, semantic search.                             |
| `accelerate`, `bitsandbytes`      | Training/inference speedups & quantization.              |
| `onnx`, `onnxruntime`             | Model exchange & fast inference.                         |

# NLP / CV / Audio

| Library                     | What it does                                            |
| --------------------------- | ------------------------------------------------------- |
| `spacy`                     | Industrial-strength NLP (tokenization, NER, pipelines). |
| `nltk`                      | Classic NLP toolkit, corpora.                           |
| `gensim`                    | Topic modeling, word2vec/Doc2Vec.                       |
| `opencv-python`             | Computer vision, image/video processing.                |
| `Pillow`                    | Image loading/editing basics.                           |
| `tesseract` + `pytesseract` | OCR (needs Tesseract binary).                           |
| `librosa`                   | Audio analysis features (MFCCs, spectrograms).          |
| `whisper`                   | Speech-to-text (OpenAI Whisper).                        |

# Web, APIs, scraping

| Library                  | What it does                                 |
| ------------------------ | -------------------------------------------- |
| `requests`, `httpx`      | HTTP clients (sync / async).                 |
| `fastapi`, `flask`       | Build web APIs/services.                     |
| `django`                 | Full-stack web framework + ORM/admin.        |
| `beautifulsoup4`, `lxml` | HTML/XML parsing, scraping.                  |
| `selenium`, `playwright` | Browser automation & scraping dynamic sites. |
| `pydantic`               | Data validation & settings via typed models. |

# Databases, storage, formats

| Library               | What it does                     |
| --------------------- | -------------------------------- |
| `sqlalchemy`          | DB ORM + SQL toolkit.            |
| `psycopg2`, `asyncpg` | PostgreSQL clients (sync/async). |
| `pymongo`             | MongoDB client.                  |
| `redis`               | Redis client.                    |
| `pyyaml`              | YAML read/write.                 |
| `orjson`, `ujson`     | Very fast JSON.                  |
| `tomli`, `tomlkit`    | TOML parsing/authoring.          |

# Geospatial

| Library     | What it does              |
| ----------- | ------------------------- |
| `geopandas` | GIS with pandas-like API. |
| `shapely`   | Geometry ops.             |
| `folium`    | Interactive Leaflet maps. |
| `pyproj`    | Coordinate transforms.    |

# Notebooks & apps

| Library                | What it does                    |
| ---------------------- | ------------------------------- |
| `jupyter`, `ipykernel` | Notebooks & kernels.            |
| `nbformat`, `nbclient` | Programmatic notebook I/O/exec. |
| `streamlit`, `gradio`  | Build quick data/ML apps.       |
| `panel`, `dash`        | Dashboarding frameworks.        |

# Dev tooling, testing, packaging

| Library                  | What it does                       |
| ------------------------ | ---------------------------------- |
| `pytest`                 | Testing framework + fixtures.      |
| `ruff`, `black`, `isort` | Linting/formatting/imports.        |
| `mypy`, `pyright`        | Static type checking.              |
| `poetry`, `pip-tools`    | Dependency & packaging management. |
| `pre-commit`             | Run linters/tests on commit.       |
| `tox`, `nox`             | Multi-env testing automation.      |

# CLI, automation, async

| Library                    | What it does                          |
| -------------------------- | ------------------------------------- |
| `typer`, `click`           | Elegant CLIs with type hints/options. |
| `rich`, `textual`          | Pretty terminal output / TUI apps.    |
| `fabric`, `invoke`         | Task runners & remote exec.           |
| `apscheduler`              | Job scheduling.                       |
| `aiohttp`, `trio`, `anyio` | Async networking & concurrency.       |

# Security & auth

| Library         | What it does                 |
| --------------- | ---------------------------- |
| `cryptography`  | Crypto primitives, TLS, PKI. |
| `passlib`       | Password hashing.            |
| `pyjwt`         | JSON Web Tokens.             |
| `python-dotenv` | Load secrets from `.env`.    |

# Cloud & MLOps (grab-bag)

| Library              | What it does                          |
| -------------------- | ------------------------------------- |
| `boto3`              | AWS SDK.                              |
| `google-cloud-*`     | GCP clients.                          |
| `azure-*`            | Azure SDKs.                           |
| `mlflow`, `wandb`    | Experiment tracking & model registry. |
| `prefect`, `airflow` | Orchestration & workflows.            |
| `ray`, `dask`        | Distributed compute.                  |




