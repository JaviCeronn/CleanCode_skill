# SOLID Principles

Five foundational principles of object-oriented design (Robert C. Martin). They reduce
coupling, raise cohesion, and make code easier to extend and test.

| Letter | Principle | One-liner |
|--------|-----------|-----------|
| **S** | Single Responsibility | One class, one reason to change. |
| **O** | Open/Closed | Open to extension, closed to modification. |
| **L** | Liskov Substitution | Subtypes must be substitutable for their base type. |
| **I** | Interface Segregation | Prefer many small interfaces over one fat one. |
| **D** | Dependency Inversion | Depend on abstractions, not concretions. |

---

## S — Single Responsibility Principle (SRP)

> A class or module should have one, and only one, reason to change. Each unit handles a
> single responsibility, which promotes **high cohesion**.

### ❌ Before — one class does loading, cleaning, training, and evaluation
```python
class MLPipeline:
    def run(self, filepath: str):
        df = pd.read_csv(filepath)
        df = df.dropna()
        X, y = df.drop("target", axis=1), df["target"]
        self.model.fit(X, y)
        predictions = self.model.predict(X)
        return accuracy_score(y, predictions)
```
Four reasons to change (I/O format, cleaning rules, training, metric) live in one method.
It is also evaluating on the training data — a correctness bug hidden by the tangle.

### ✅ After — one responsibility per class
```python
class DataLoader:
    def load_data(self, filepath: str) -> pd.DataFrame:
        return pd.read_csv(filepath)

class DataPreprocessor:
    def clean(self, df: pd.DataFrame) -> pd.DataFrame:
        return df.dropna()

class ModelTrainer:
    def train(self, model, X, y):
        model.fit(X, y)
        return model

class ModelEvaluator:
    def evaluate(self, model, X_test, y_test) -> float:
        predictions = model.predict(X_test)
        return accuracy_score(y_test, predictions)
```
Each class can be changed, tested, and reused independently. This is exactly why
scikit-learn separates estimators, transformers, and `Pipeline` composition.

**Smells that signal an SRP violation:** "and" in the class/function name
(`load_and_train`), methods that touch unrelated fields, a class that changes for several
unrelated reasons, mixed levels of abstraction (file I/O next to matrix math).

---

## O — Open/Closed Principle (OCP)

> Software entities should be **open for extension but closed for modification**. Add new
> behaviour without editing existing, working code — which avoids introducing regressions.

### ❌ Before — every new model forces an edit to this function
```python
def evaluate_model_predictions(model, X: np.ndarray, model_type: str):
    if model_type == "sklearn":
        predictions = model.predict(X)
    elif model_type == "pytorch":
        import torch
        tensor_X = torch.tensor(X, dtype=torch.float32)
        with torch.no_grad():
            predictions = model(tensor_X).numpy()
    else:
        raise ValueError("Unsupported model type")
    print(f"Generated {len(predictions)} predictions.")
```
Adding TensorFlow means editing (and re-testing) a function that already worked.

### ✅ After — extend by adding a subclass; the function never changes
```python
from abc import ABC, abstractmethod

class BaseModel(ABC):
    @abstractmethod
    def predict(self, X: np.ndarray) -> np.ndarray: ...

class SklearnModel(BaseModel):
    def __init__(self, model):
        self.model = model

    def predict(self, X: np.ndarray) -> np.ndarray:
        return self.model.predict(X)

class PyTorchModel(BaseModel):
    def __init__(self, model):
        self.model = model

    def predict(self, X: np.ndarray) -> np.ndarray:
        import torch
        tensor_X = torch.tensor(X, dtype=torch.float32)
        with torch.no_grad():
            return self.model(tensor_X).numpy()

def evaluate_model_predictions(model: BaseModel, X: np.ndarray):
    predictions = model.predict(X)
    print(f"Generated {len(predictions)} predictions.")
```
A new `TensorFlowModel(BaseModel)` slots in without touching `evaluate_model_predictions`.
OCP is usually achieved through **polymorphism**, the **Strategy** pattern, or a
**Factory/Registry** (see [design-patterns.md](design-patterns.md)).

---

## L — Liskov Substitution Principle (LSP)

> Objects of a subtype must be usable anywhere the base type is expected **without
> changing the correctness** of the program. A subclass must honour the base class's
> contract: don't strengthen preconditions, weaken postconditions, throw unexpected
> exceptions, or change return semantics.

*(The source slides name LSP but give no example — here is one.)*

### ❌ Before — a subtype breaks the base contract
```python
class Transformer(ABC):
    @abstractmethod
    def transform(self, X: np.ndarray) -> np.ndarray:
        """Return an array with the SAME number of rows as X."""

class Standardizer(Transformer):
    def transform(self, X: np.ndarray) -> np.ndarray:
        return (X - X.mean(axis=0)) / X.std(axis=0)        # n rows in, n rows out ✅

class OutlierDropper(Transformer):
    def transform(self, X: np.ndarray) -> np.ndarray:
        mask = (np.abs(X - X.mean(axis=0)) < 3 * X.std(axis=0)).all(axis=1)
        return X[mask]                                       # fewer rows out ❌

def build_features(t: Transformer, X: np.ndarray, y: np.ndarray):
    X_t = t.transform(X)
    return X_t, y          # 💥 X_t and y now have different lengths for OutlierDropper
```
`OutlierDropper` is a `Transformer` by inheritance but violates the row-count contract, so
substituting it silently corrupts any caller that pairs the output with `y`.

### ✅ After — model the differing capability honestly
```python
class Transformer(ABC):
    @abstractmethod
    def transform(self, X: np.ndarray) -> np.ndarray:
        """Row-preserving feature transform."""

class Standardizer(Transformer):
    def transform(self, X: np.ndarray) -> np.ndarray:
        return (X - X.mean(axis=0)) / X.std(axis=0)

# Row-dropping is a DIFFERENT operation — give it its own, honest interface.
class SampleFilter(ABC):
    @abstractmethod
    def filter(self, X: np.ndarray, y: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
        """Return X and y filtered together, keeping them aligned."""

class OutlierFilter(SampleFilter):
    def filter(self, X, y):
        mask = (np.abs(X - X.mean(axis=0)) < 3 * X.std(axis=0)).all(axis=1)
        return X[mask], y[mask]
```
Now every `Transformer` truly is row-preserving, and row-dropping has a contract that keeps
`X` and `y` aligned. The classic textbook version is "a `Square` that inherits from
`Rectangle` but breaks `set_width`/`set_height`" — same lesson.

**Smells:** a subclass overriding a method to `raise NotImplementedError`, `if
isinstance(obj, SubType)` checks in client code, or an override that returns `None`/changes
shape where the base returned a value.

---

## I — Interface Segregation Principle (ISP)

> No client should be forced to depend on methods it does not use. Prefer several small,
> role-specific interfaces over one large general-purpose one.

*(The source slides name ISP but give no example — here is one.)*

### ❌ Before — one fat interface forces empty implementations
```python
class Model(ABC):
    @abstractmethod
    def fit(self, X, y): ...
    @abstractmethod
    def predict(self, X): ...
    @abstractmethod
    def predict_proba(self, X): ...      # only classifiers have this
    @abstractmethod
    def save(self, path: str): ...

class LinearRegressor(Model):
    def fit(self, X, y): ...
    def predict(self, X): ...
    def predict_proba(self, X):
        raise NotImplementedError("Regressors have no probabilities")  # 🚩 forced stub
    def save(self, path): ...
```
A regressor is forced to implement (and fake) `predict_proba`, and every client of `Model`
appears to be able to call it — a runtime trap.

### ✅ After — small, composable protocols
```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Estimator(Protocol):
    def fit(self, X, y) -> "Estimator": ...
    def predict(self, X): ...

@runtime_checkable
class ProbabilisticClassifier(Protocol):
    def predict_proba(self, X): ...

@runtime_checkable
class Persistable(Protocol):
    def save(self, path: str) -> None: ...

class LinearRegressor:          # implements only what it actually supports
    def fit(self, X, y): ...
    def predict(self, X): ...
    def save(self, path): ...

def rank_by_confidence(clf: ProbabilisticClassifier, X):
    return clf.predict_proba(X).max(axis=1)   # type-safe: only accepts things with proba
```
Each class implements only the capabilities it genuinely has; functions ask for exactly the
narrow interface they need. Python `Protocol`s give you this with structural typing and no
inheritance — which is also how libraries like scikit-learn describe estimators with mixins
(`ClassifierMixin`, `TransformerMixin`).

---

## D — Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules; both should depend on
> **abstractions**. Abstractions should not depend on details. This reduces coupling and
> makes components swappable and testable.

### ❌ Before — high-level tuner is hard-wired to a concrete metric
```python
class RMSE:
    def calculate(self, y_true, y_pred) -> float:
        return ((y_true - y_pred) ** 2).mean() ** 0.5

class HyperparameterTuner:
    def __init__(self):
        self.metric = RMSE()          # tight coupling: cannot tune on a different metric

    def evaluate_trial(self, model, X_val, y_val) -> float:
        preds = model.predict(X_val)
        return self.metric.calculate(y_val, preds)
```
Switching to MAE means editing `HyperparameterTuner`, and you can't unit-test it with a
fake metric.

### ✅ After — depend on an abstraction, inject the concrete one
```python
from abc import ABC, abstractmethod

class ErrorMetric(ABC):
    @abstractmethod
    def calculate(self, y_true, y_pred) -> float: ...

class RMSE(ErrorMetric):
    def calculate(self, y_true, y_pred) -> float:
        return ((y_true - y_pred) ** 2).mean() ** 0.5

class MAE(ErrorMetric):
    def calculate(self, y_true, y_pred) -> float:
        return abs(y_true - y_pred).mean()

class HyperparameterTuner:
    # Depends on the interface (abstraction), not a specific implementation.
    def __init__(self, metric: ErrorMetric):
        self.metric = metric

    def evaluate_trial(self, model, X_val, y_val) -> float:
        preds = model.predict(X_val)
        return self.metric.calculate(y_val, preds)

# Behaviour injected from the outside (Dependency Injection):
tuner = HyperparameterTuner(MAE())
```
`HyperparameterTuner` now works with any `ErrorMetric`, present or future, and you can inject
a stub metric in tests. **Dependency Injection** is the most common way to satisfy DIP — see
[design-patterns.md](design-patterns.md).

---

## How SOLID fits together

- **SRP** keeps units small → easier to give each a clean **interface (ISP)**.
- **OCP** is *achieved* by programming to abstractions (**DIP**) and substitutable subtypes
  (**LSP**), typically via **Strategy / Factory** patterns.
- Over-applying SOLID produces a maze of one-method classes. Apply it where change is
  likely or variation is real — not to a script that will never grow (**YAGNI**).
