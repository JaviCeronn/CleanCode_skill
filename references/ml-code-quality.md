# ML / MLOps Code Quality

Clean code in machine learning has extra failure modes that ordinary software does not:
**silent correctness bugs** (data leakage, non-determinism) that don't crash but quietly
inflate metrics or make results irreproducible. This file covers the ML-specific practices
that the general principles don't.

**Contents**
1. [Separation of concerns](#1-separation-of-concerns)
2. [No data leakage](#2-no-data-leakage-the-1-ml-bug)
3. [Reproducibility](#3-reproducibility)
4. [Configuration management](#4-configuration-management)
5. [Logging & experiment tracking](#5-logging--experiment-tracking)
6. [Data validation](#6-data-validation)
7. [Efficiency](#7-efficiency-vectorise-stream-cache)
8. [Testing ML code](#8-testing-ml-code)
9. [Notebooks vs. production](#9-notebooks-vs-production-code)

---

## 1. Separation of concerns

Keep the five stages independent so each can be tested, reused, and changed alone:

```
load → preprocess → train → evaluate → serve
```

Mirror this in the project layout (e.g. `src/data/`, `src/features/`, `src/models/`,
`src/evaluation/`, `src/serving/`). A function that loads a CSV, fits a scaler, trains a
model, and prints accuracy violates SRP and hides the leakage bug below. The
[Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) layout is a
reasonable default.

---

## 2. No data leakage (the #1 ML bug)

> Leakage = information from outside the training set sneaks into training. The model looks
> great in validation and fails in production. It is a **correctness** bug that clean
> structure prevents.

**Fit transforms on the training data only**, then apply to validation/test.

### ❌ Before — scaler sees the whole dataset (test statistics leak in)
```python
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)                  # fit on ALL rows 🚩
X_train, X_test = train_test_split(X_scaled)        # test stats already baked in
```

### ✅ After — fit on train, transform test; better, use a Pipeline
```python
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=42)

pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", LogisticRegression()),
])
pipeline.fit(X_train, y_train)        # scaler fits on TRAIN only, inside CV folds too
pipeline.score(X_test, y_test)
```
An `sklearn` `Pipeline` (with `ColumnTransformer` for mixed column types) makes leak-free
preprocessing the default and keeps fit/transform coupled correctly during cross-validation.

**Other leakage sources to watch:** target-derived features; using future rows for past
predictions in time series (use `TimeSeriesSplit`, never shuffle); fitting imputers/encoders
before splitting; duplicate rows across train/test; normalising per-batch using global stats.

---

## 3. Reproducibility

> Same code + same data + same config ⇒ same result. Without it, you cannot debug,
> compare experiments, or trust a number.

**Seed every source of randomness:**
```python
import os, random, numpy as np

def set_seed(seed: int = 42) -> None:
    os.environ["PYTHONHASHSEED"] = str(seed)
    random.seed(seed)
    np.random.seed(seed)
    # torch:
    # torch.manual_seed(seed); torch.cuda.manual_seed_all(seed)
    # torch.backends.cudnn.deterministic = True
```
Pass `random_state=` to every sklearn estimator/splitter. Avoid hidden nondeterminism
(set ordering, multi-thread reductions) where exactness matters.

**Version the four things that define a result:**
- **Code** — git; tag the commit used for a run.
- **Data** — DVC / lakeFS / a hashed snapshot; never "the latest file on the share".
- **Environment** — pin dependencies (`requirements.txt` with hashes, `poetry.lock`, or
  `uv.lock`); record Python and CUDA versions.
- **Config & artifacts** — log hyperparameters and save the trained model with its metadata.

---

## 4. Configuration management

> No hardcoded paths, hyperparameters, or credentials. Config is data, not code — keep it
> external, typed, and validated.

### ❌ Before
```python
df = pd.read_csv("/home/javier/data/train_v3_final.csv")   # breaks on every other machine
model = RandomForestClassifier(n_estimators=137)            # why 137? where to change it?
API_KEY = "sk-abc123"                                       # 🚨 secret in source control
```

### ✅ After — typed config from a file; secrets from the environment
```python
# config.yaml
#   data_path: data/train.csv
#   model: { n_estimators: 100, max_depth: 8 }

from dataclasses import dataclass
import os, yaml

@dataclass(frozen=True)
class ModelConfig:
    n_estimators: int = 100
    max_depth: int = 8

@dataclass(frozen=True)
class Config:
    data_path: str
    model: ModelConfig

def load_config(path: str) -> Config:
    raw = yaml.safe_load(open(path))
    return Config(data_path=raw["data_path"], model=ModelConfig(**raw["model"]))

cfg = load_config("config.yaml")
api_key = os.environ["MODEL_API_KEY"]        # secrets via env vars / a secret manager
```
For larger projects use **Hydra**, **OmegaConf**, or **pydantic-settings** (config groups,
overrides, `.env` support). Keep paths relative to a project root; never commit secrets
(use `.env` + `.gitignore`, or a vault).

---

## 5. Logging & experiment tracking

**Use the `logging` module, not `print`** — levels, timestamps, and routing you can control
without editing code:
```python
import logging
logger = logging.getLogger(__name__)

logger.info("Loaded %d rows from %s", len(df), path)
logger.warning("Dropped %d rows with nulls", n_dropped)
```
`print` goes only to stdout, has no severity, and can't be filtered or shipped to a file/JSON
sink in production.

**Track experiments** (metrics, params, artifacts) with **MLflow**, **Weights & Biases**, or
**DVC experiments** so runs are comparable and a model can be traced back to the exact code,
data, and config that produced it.

---

## 6. Data validation

> Validate data at the boundaries — garbage in, garbage model. Fail fast on schema/quality
> violations instead of training on silently corrupt data.

```python
import pandera.pandas as pa
from pandera.typing import Series

class TrainingSchema(pa.DataFrameModel):
    age: Series[int] = pa.Field(ge=0, le=120)
    income: Series[float] = pa.Field(gt=0, nullable=False)
    target: Series[int] = pa.Field(isin=[0, 1])

validated_df = TrainingSchema.validate(df)   # raises on out-of-range / wrong dtype / nulls
```
Use **pandera** (DataFrames), **pydantic** (request/response payloads), or
**Great Expectations** (data-quality suites). Validate at ingestion and again at the serving
boundary — training/serving skew often hides in unvalidated inputs.

---

## 7. Efficiency: vectorise, stream, cache

- **Vectorise** with numpy/pandas instead of Python `for`/`iterrows()` loops:
  ```python
  df["bmi"] = df["weight"] / df["height"] ** 2          # ✅ vectorised
  # not: for i in range(len(df)): df.loc[i, "bmi"] = ...  # ❌ orders of magnitude slower
  ```
- **Don't load what you can't fit**: stream with chunks (`pd.read_csv(..., chunksize=...)`),
  or use Polars / Dask / DuckDB for larger-than-memory data.
- **Cache** expensive, pure computations (`functools.lru_cache`, `joblib.Memory`,
  `@st.cache_data`) — but only when the function is genuinely pure.
- **Profile before optimising** (`cProfile`, `line_profiler`, `memory_profiler`,
  `scalene`). Optimise the measured bottleneck, not a guess. Readability first; speed where
  it pays.

---

## 8. Testing ML code

You can't assert an exact accuracy, but you can test the engineering around the model:

- **Deterministic units** — preprocessing, feature functions, metric calculations (pure
  functions are easy to test; this is why purity matters).
- **Shapes & invariants** — output shape, value ranges, no NaNs/Infs, columns preserved.
- **Behavioural tests** — known-easy cases the model must get right; invariance (irrelevant
  perturbation → same prediction); directional expectations.
- **Pipeline tests** — fit on a tiny fixture, assert it runs and produces valid output.
- **Leakage guard** — a test that fitting on train and scoring on an unseen split works
  without referencing test data.

```python
def test_clean_data_drops_nulls_and_is_pure():
    df = pd.DataFrame({"age": [1.0, None], "target": [0, 1]})
    out = clean_data(df)
    assert out["age"].isna().sum() == 0
    assert df["age"].isna().sum() == 1      # original untouched ⇒ no side effect
```
Use **pytest** + fixtures; `hypothesis` for property-based tests; small committed fixtures
over downloading data in tests. See [tooling.md](tooling.md).

---

## 9. Notebooks vs. production code

Notebooks are great for exploration, poor for production: hidden execution order, no tests,
hard to diff/review, easy to leak state across cells.

- **Explore** in notebooks; **graduate** stable logic into importable `.py` modules
  (`from src.features import build_features`) and import those back into the notebook.
- Keep notebooks runnable **top-to-bottom**; restart-and-run-all before committing.
- Clear outputs before commit or use **nbstripout**/**jupytext** so diffs are readable.
- Move anything reused more than once, or that needs a test, out of the notebook.

> The litmus test: if a result matters (a reported metric, a shipped model), the code that
> produced it should live in a tested, reviewed, reproducible module — not only in a cell.
