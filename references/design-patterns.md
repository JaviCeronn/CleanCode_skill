# Design Patterns (for ML/MLOps)

Design patterns are well-tested, reusable solutions to recurring problems.
[refactoring.guru](https://refactoring.guru/design-patterns) is an excellent catalogue.
Many GoF patterns rarely apply to ML code; this file focuses on the handful that solve very
frequent ML problems, plus guidance on **when not to use a pattern at all**.

**Contents**
1. [Factory (+ Registry)](#1-factory--registry)
2. [Strategy](#2-strategy)
3. [Adapter](#3-adapter)
4. [Dependency Injection](#4-dependency-injection)
5. [Template Method](#5-template-method)
6. [Builder / Config object](#6-builder--config-object)
7. [Singleton (use sparingly)](#7-singleton-use-sparingly)
8. [When NOT to use a pattern](#when-not-to-use-a-pattern)

---

## 1. Factory (+ Registry)

**Problem:** object creation is scattered across the codebase as `if model_type == ...`
chains, so adding a type means editing many places.
**Solution:** centralise creation behind a factory. A **registry** keeps it open/closed —
new types register themselves without editing the factory.

```python
from abc import ABC, abstractmethod
from typing import Any, Type

class BaseModel(ABC):                       # Common interface (abstraction)
    @abstractmethod
    def train(self, X: list, y: list) -> None: ...

class RandomForestModel(BaseModel):         # Concrete implementation
    def train(self, X, y) -> None:
        print("Training Random Forest...")

class NeuralNetworkModel(BaseModel):        # Concrete implementation
    def train(self, X, y) -> None:
        print("Training Deep Neural Network...")

class ModelFactory:                         # Factory using a registry (adheres to OCP)
    _registry: dict[str, Type[BaseModel]] = {
        "random_forest": RandomForestModel,
        "neural_network": NeuralNetworkModel,
    }

    @classmethod
    def register(cls, name: str, model_cls: Type[BaseModel]) -> None:
        cls._registry[name] = model_cls

    @classmethod
    def create_model(cls, config: dict[str, Any]) -> BaseModel:
        model_type = config.get("type")
        model_class = cls._registry.get(model_type)
        if model_class is None:
            raise ValueError(f"Unsupported model type: {model_type}")
        return model_class()

config = {"type": "random_forest", "n_estimators": 100}
model = ModelFactory.create_model(config)
model.train(X=[1, 2], y=[0, 1])
```

A decorator makes self-registration elegant — adding a model touches only the new file:
```python
def register_model(name: str):
    def deco(cls: Type[BaseModel]) -> Type[BaseModel]:
        ModelFactory.register(name, cls)
        return cls
    return deco

@register_model("xgboost")
class XGBoostModel(BaseModel):
    def train(self, X, y) -> None: ...
```

**Use when:** you instantiate one of several types chosen from config/CLI/experiment files
(models, optimisers, datasets, loss functions). This is the backbone of config-driven ML.

---

## 2. Strategy

**Problem:** you need to choose between interchangeable algorithms at runtime, and you don't
want the caller wrapped in conditionals.
**Solution:** define a family of strategies behind one interface; pick one and inject it into
a context object. Worked end-to-end example — pick a scaler per feature by its statistics:

```python
from abc import ABC, abstractmethod

# 1) Family of interchangeable strategies -----------------------------------
class ScalingStrategy(ABC):
    @abstractmethod
    def scale(self, data: list[float]) -> list[float]: ...

class StandardScalerStrategy(ScalingStrategy):
    def scale(self, data):
        print("-> StandardScaler (assumes normal distribution, no outliers)")
        return [x - 0.5 for x in data]            # simulated logic

class MinMaxScalerStrategy(ScalingStrategy):
    def scale(self, data):
        print("-> MinMaxScaler (standard scaling)")
        m = max(data)
        return [x / m if m > 0 else x for x in data]

class RobustScalerStrategy(ScalingStrategy):
    def scale(self, data):
        print("-> RobustScaler (handles outliers via medians/quantiles)")
        return [x * 0.8 for x in data]

# 2) Pure analysis helpers (single responsibility each) ----------------------
def has_outliers(data: list[float]) -> bool:
    """Detect outliers with the IQR (Tukey fence) method."""
    s = sorted(data)
    n = len(s)
    q1, q3 = s[n // 4], s[(n * 3) // 4]
    iqr = q3 - q1
    lower, upper = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    return any(x < lower or x > upper for x in data)

def is_normal_distribution(data: list[float]) -> bool:
    """Stand-in for a normality test (e.g. Shapiro–Wilk)."""
    ...
    return True

# 3) Assignment: business rules choose the strategy --------------------------
def assign_scaling_strategy(data: list[float]) -> ScalingStrategy:
    if has_outliers(data):
        return RobustScalerStrategy()
    if is_normal_distribution(data):
        return StandardScalerStrategy()
    return MinMaxScalerStrategy()

# 4) Context / executor: knows nothing about the concrete strategy -----------
class DataPreprocessor:
    def __init__(self, strategy: ScalingStrategy):
        self._strategy = strategy

    def process(self, data: list[float]) -> list[float]:
        return self._strategy.scale(data)

# 5) Pipeline: strategy assigned on the fly, processor injected --------------
if __name__ == "__main__":
    raw_dataset = {
        "employee_age":     [25.0, 30.0, 31.0, 35.0, 28.0, 40.0],
        "director_salary":  [3000.0, 3500.0, 3200.0, 4000.0, 950000.0],  # has outlier
        "vacation_days":    [5.0, 15.0, 22.0],
    }
    for feature_name, data in raw_dataset.items():
        print(f"\nAnalyzing '{feature_name}': {data}")
        strategy = assign_scaling_strategy(data)        # chosen at runtime
        preprocessor = DataPreprocessor(strategy)       # injected
        processed = preprocessor.process(data)
```

**Strategy vs. Factory:** Factory decides *which object to create*; Strategy decides *which
behaviour to run*. They compose well — a factory often produces the strategy.

**Use when:** swappable algorithms (scalers, loss functions, samplers, retrieval methods,
metrics) selected per run or per data characteristics.

---

## 3. Adapter

**Problem:** third-party models expose incompatible APIs (`sklearn` `.predict`, PyTorch
`forward`, an HTTP endpoint), but your pipeline wants one uniform interface.
**Solution:** wrap each external object in an adapter that conforms to your interface. (This
is the `SklearnModel`/`PyTorchModel` wrapping in [solid.md](solid.md#o--openclosed-principle-ocp).)

```python
class Predictor(ABC):
    @abstractmethod
    def predict(self, X: np.ndarray) -> np.ndarray: ...

class SklearnAdapter(Predictor):
    def __init__(self, model): self.model = model
    def predict(self, X): return self.model.predict(X)

class TorchAdapter(Predictor):
    def __init__(self, model): self.model = model
    def predict(self, X):
        import torch
        with torch.no_grad():
            return self.model(torch.tensor(X, dtype=torch.float32)).numpy()

class RemoteAPIAdapter(Predictor):
    def __init__(self, url): self.url = url
    def predict(self, X):
        return np.array(requests.post(self.url, json=X.tolist()).json()["preds"])
```
Now serving, evaluation, and monitoring code depends only on `Predictor` and treats every
backend identically.

**Use when:** integrating heterogeneous libraries/services behind one contract; migrating
between frameworks without rewriting callers.

---

## 4. Dependency Injection

**Problem:** a class constructs its own collaborators (`self.metric = RMSE()`), making it
rigid and untestable.
**Solution:** pass collaborators in from outside (constructor/setter/parameter). This is the
practical mechanism behind DIP.

```python
class HyperparameterTuner:
    def __init__(self, metric: ErrorMetric, sampler: Sampler):
        self.metric = metric        # injected
        self.sampler = sampler      # injected

# Production wiring
tuner = HyperparameterTuner(metric=RMSE(), sampler=BayesianSampler())
# Test wiring — inject fakes, no real computation needed
tuner = HyperparameterTuner(metric=FakeMetric(0.5), sampler=FixedSampler([0.1]))
```
Frameworks aren't required — plain constructor injection ("poor man's DI") is enough for most
ML code. Keep object construction at the application's edges (a `main`/`build` function), and
keep business logic dependency-free.

**Use when:** anything you'd want to stub in tests — metrics, data sources, model backends,
clocks, random number generators, external clients.

---

## 5. Template Method

**Problem:** several workflows share the same skeleton but differ in a few steps (every model
trainer: setup → fit → checkpoint → evaluate, with only `fit` varying).
**Solution:** put the invariant skeleton in a base-class method that calls overridable hooks.

```python
class Trainer(ABC):
    def run(self, X, y):                 # template method — fixed skeleton
        self.setup()
        model = self.fit(X, y)           # the varying step (hook)
        self.checkpoint(model)
        return self.evaluate(model, X, y)

    def setup(self) -> None: ...
    def checkpoint(self, model) -> None: ...
    def evaluate(self, model, X, y) -> float: ...

    @abstractmethod
    def fit(self, X, y): ...             # subclasses implement only this

class RFTrainer(Trainer):
    def fit(self, X, y):
        m = RandomForestClassifier(random_state=42); m.fit(X, y); return m
```
**Strategy vs. Template Method:** Strategy varies behaviour via *composition* (inject an
object); Template Method varies it via *inheritance* (override a hook). Prefer composition
(Strategy) when steps are independent and reusable; use Template Method for a fixed
multi-step algorithm with a couple of customisable points.

---

## 6. Builder / Config object

**Problem:** constructing an object needs many parameters, some optional, with validation.
**Solution:** a `@dataclass` (or `pydantic.BaseModel`) groups and validates them — the clean
alternative to a long argument list (see clean-code rule #3).

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)                  # frozen ⇒ immutable, hashable, safe to share
class ExperimentConfig:
    model_type: str
    learning_rate: float = 1e-3
    epochs: int = 100
    features: list[str] = field(default_factory=list)

    def __post_init__(self):
        if not 0 < self.learning_rate < 1:
            raise ValueError(f"learning_rate out of range: {self.learning_rate}")

cfg = ExperimentConfig(model_type="resnet", learning_rate=0.01)
```
`pydantic` adds type coercion and rich validation; `frozen=True`/`field(default_factory=...)`
avoid shared-mutable-state bugs. Pairs naturally with config files — see
[ml-code-quality.md](ml-code-quality.md#4-configuration-management).

---

## 7. Singleton (use sparingly)

**Problem:** you want exactly one shared instance (a config registry, a connection pool, a
loaded model server).
**Caution:** singletons are global state — they hinder testing and hide dependencies. In
Python, a plain **module** is already a singleton; prefer that, or DI, over a clever pattern.

```python
# Idiomatic Python: module-level object is created once on import.
# config.py
settings = load_settings()          # import elsewhere: `from config import settings`

# Or cache an expensive, stateless factory:
from functools import lru_cache

@lru_cache(maxsize=1)
def get_embedding_model():
    return SentenceTransformer("all-MiniLM-L6-v2")   # loaded once, reused
```
Reach for it only for genuinely shared, expensive, read-mostly resources — and still prefer
injecting the instance so tests can substitute it.

---

## When NOT to use a pattern

Patterns add indirection; indirection has a cost. Skip the pattern when:

- **There is only one implementation** and no concrete plan for a second → a plain function
  or class is clearer (YAGNI). One `if/else` does not need Strategy.
- **The code is exploratory** (a notebook, a one-off analysis) → optimise for iteration speed.
- **The abstraction would have a single caller** → inline it.
- **A built-in already solves it** → use `sklearn.Pipeline`/`ColumnTransformer`,
  `functools`, `enum`, `dataclasses` instead of hand-rolling a pattern.

> Rule of three: tolerate duplication twice; on the third occurrence, abstract it. Introduce a
> pattern to remove *real, present* pain — not anticipated pain. The goal is readable,
> changeable code, and a pattern is only worth it when it delivers that.
