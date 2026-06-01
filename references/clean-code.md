# Clean Code Rules

A practical, expanded selection of Clean Code principles (Robert C. Martin and the broader
craft). They overlap with SOLID but are not OOP-specific. Each rule has a smell → fix.

**Contents**
1. [Functions do one thing](#1-functions-do-one-thing)
2. [Descriptive names + type hints](#2-descriptive-names--type-hints)
3. [Few arguments (≤ 2–3)](#3-few-arguments--23)
4. [No flag arguments](#4-no-flag-arguments)
5. [No side effects](#5-no-side-effects)
6. [Avoid negative conditionals](#6-avoid-negative-conditionals)
7. [Replace conditionals with polymorphism](#7-replace-conditionals-with-polymorphism)
8. [DRY — Don't Repeat Yourself](#8-dry--dont-repeat-yourself)
9. [KISS & YAGNI](#9-kiss--yagni)
10. [Guard clauses / early return](#10-guard-clauses--early-return)
11. [No magic numbers](#11-no-magic-numbers)
12. [Comments explain *why*, not *what*](#12-comments-explain-why-not-what)
13. [Error handling: fail fast](#13-error-handling-fail-fast)
14. [Python gotchas](#14-python-gotchas-that-bite-clean-code)
15. [Command–Query Separation](#15-commandquery-separation)
16. [Formatting & the Boy Scout Rule](#16-formatting--the-boy-scout-rule)

---

## 1. Functions do one thing

> A function should do one thing, do it well, and do only it — at a single level of
> abstraction.

### ❌ Before
```python
def preprocess_and_train(path, model):
    df = pd.read_csv(path)
    df = df.dropna()
    X, y = df.drop("target", axis=1), df["target"]
    model.fit(X, y)
    return model
```

### ✅ After
```python
def load_dataset(path: str) -> pd.DataFrame:
    return pd.read_csv(path)

def preprocess(df: pd.DataFrame) -> tuple[pd.DataFrame, pd.Series]:
    df = df.dropna()
    X = df.drop("target", axis=1)
    y = df["target"]
    return X, y

def train_rf(X, y) -> RandomForestClassifier:
    model = RandomForestClassifier()
    model.fit(X, y)
    return model
```
Smaller functions are independently testable, reusable, and composable. **Rule of thumb:**
if you struggle to name a function without "and", it does more than one thing.

---

## 2. Descriptive names + type hints

> Classes, methods, and functions should have names that reveal intent. Type hints make the
> contract explicit.

### ❌ Before
```python
class Model:
    def run(self, data):
        ...

pipeline = Model()
pipeline.run(data)   # train? predict? evaluate? nobody knows
```

### ✅ After
```python
class Model:
    def predict(self, X: np.ndarray) -> np.ndarray:
        """Generate predictions for input features X."""
        return self.estimator.predict(X)

model = Model()
predictions = model.predict(X_test)
```
**Naming guidance:** verbs for functions (`load_dataset`, `compute_rmse`), nouns for
classes (`DataLoader`), `is_/has_/should_` for booleans, plural for collections. Avoid `data`,
`tmp`, `df2`, `x1`, abbreviations, and Hungarian notation. Names should be searchable and
pronounceable. Type hints double as documentation and unlock `mypy` and IDE autocompletion.

---

## 3. Few arguments (≤ 2–3)

> The fewer parameters, the easier to call and to test. Three or more is a smell; bundle
> related parameters into a configuration object.

### ❌ Before
```python
def train_model(X, y, lr, epochs, batch_size, optimizer, weight_decay):
    ...
```
Seven positional arguments → easy to transpose, hard to remember, painful to test.

### ✅ After
```python
from dataclasses import dataclass

@dataclass
class TrainingConfig:
    """Hyperparameters for model training."""
    lr: float = 1e-3
    epochs: int = 100
    batch_size: int = 32
    optimizer: str = "adam"
    weight_decay: float = 0.0

def train_model(X, y, config: TrainingConfig):
    ...

train_config = TrainingConfig(lr=0.01, epochs=50, batch_size=64)
train_model(X_train, y_train, train_config)
```
A `@dataclass` (or `pydantic`/`attrs`) config is self-documenting, supports defaults, is easy
to serialise to YAML/JSON, and lets you add a parameter without changing every call site.
Use keyword-only arguments (`def f(*, lr, epochs)`) when you must keep several scalars.

---

## 4. No flag arguments

> A boolean parameter that switches behaviour means the function does (at least) two things.
> Split it into separate, well-named functions.

### ❌ Before
```python
def scale_features(X: np.ndarray, use_standard: bool = True) -> np.ndarray:
    if use_standard:
        mean, std = X.mean(axis=0), X.std(axis=0)
        return (X - mean) / std
    else:
        min_val, max_val = X.min(axis=0), X.max(axis=0)
        return (X - min_val) / (max_val - min_val)
```

### ✅ After
```python
def standard_scale(X: np.ndarray) -> np.ndarray:
    mean, std = X.mean(axis=0), X.std(axis=0)
    return (X - mean) / std

def minmax_scale(X: np.ndarray) -> np.ndarray:
    min_val, max_val = X.min(axis=0), X.max(axis=0)
    return (X - min_val) / (max_val - min_val)
```
`standard_scale(X)` reads better than `scale_features(X, True)`, and each function stays
single-purpose. If the choice must be dynamic, select between them with **Strategy** rather
than a flag (see [design-patterns.md](design-patterns.md)).

---

## 5. No side effects

> A side effect is hidden work — writing a file, mutating a global, or mutating an argument
> — that the caller does not expect. Prefer **pure functions**: inputs in, new value out.

In pandas, `dropna(inplace=True)` and column assignment mutate the original DataFrame
silently. Work on explicit copies and return the result.

### ❌ Before — mutates a global silently
```python
training_data = pd.read_csv("data.csv")

def clean_data() -> None:
    global training_data
    training_data.dropna(inplace=True)
    training_data["age"] = training_data["age"].astype(int)

clean_data()
# training_data was mutated; every other user of it now sees different data.
```

### ✅ After — pure, returns a new DataFrame
```python
def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    result = df.copy()
    result = result.dropna()
    result["age"] = result["age"].astype(int)
    return result

training_data = pd.read_csv("data.csv")
cleaned = clean_data(training_data)
# training_data is unchanged; `cleaned` is a new, independent DataFrame.
```
Pure functions are predictable, cacheable, parallelisable, and trivial to test. Avoid
`global`, avoid `inplace=True`, and never mutate a list/dict/array passed in as an argument.

---

## 6. Avoid negative conditionals

> Positive conditions are easier to read and harder to get subtly wrong than negated ones.

### ❌ Before
```python
def is_not_numeric(value) -> bool:
    return not isinstance(value, (int, float))

def process_feature(value):
    if is_not_numeric(value):
        return value.upper()    # assumes "not numeric" ⇒ string … but lists/dicts pass too
```

### ✅ After
```python
def is_string(value) -> bool:
    return isinstance(value, str)

def process_feature(value):
    if is_string(value):
        return value.upper()    # clear: only strings reach here
```
Phrase predicates affirmatively. `if is_string(x)` states exactly what is handled; the
negative version conflates "string" with "anything non-numeric" and invites bugs.

---

## 7. Replace conditionals with polymorphism

> Functions/classes with `if/elif` chains dispatching on a "type" usually do more than one
> thing. Polymorphism (or Strategy) achieves the same outcome with single-purpose units.

### ❌ Before — caller must know magic strings; typos fail at runtime
```python
class Preprocessor:
    def __init__(self, method: str):
        self.method = method

    def transform(self, X: np.ndarray) -> np.ndarray:
        if self.method == "standard":
            return (X - X.mean(axis=0)) / X.std(axis=0)
        elif self.method == "minmax":
            return (X - X.min(axis=0)) / (X.max(axis=0) - X.min(axis=0))
        elif self.method == "robust":
            median = np.median(X, axis=0)
            iqr = np.percentile(X, 75, axis=0) - np.percentile(X, 25, axis=0)
            return (X - median) / iqr

preprocessor = Preprocessor(method="standard")   # "standrd" → silent failure
```

### ✅ After — one class per behaviour, swappable without touching callers
```python
from abc import ABC, abstractmethod

class Preprocessor(ABC):
    @abstractmethod
    def transform(self, X: np.ndarray) -> np.ndarray: ...

class StandardPreprocessor(Preprocessor):
    def transform(self, X):
        return (X - X.mean(axis=0)) / X.std(axis=0)

class MinMaxPreprocessor(Preprocessor):
    def transform(self, X):
        return (X - X.min(axis=0)) / (X.max(axis=0) - X.min(axis=0))

class RobustPreprocessor(Preprocessor):
    def transform(self, X):
        median = np.median(X, axis=0)
        iqr = np.percentile(X, 75, axis=0) - np.percentile(X, 25, axis=0)
        return (X - median) / iqr

preprocessor = StandardPreprocessor()
X_scaled = preprocessor.transform(X_train)
```
This is OCP in action: add a new scaler by writing a class, not by editing a conditional.
**Caveat (don't over-do it):** a single `if/else` with two stable branches is fine —
reach for polymorphism when the branch set grows or changes often.

---

## 8. DRY — Don't Repeat Yourself

> Every piece of knowledge should have a single, authoritative representation. Duplicated
> logic drifts out of sync and multiplies bug fixes.

### ❌ Before
```python
train_acc = (train_preds == y_train).sum() / len(y_train)
val_acc   = (val_preds   == y_val).sum()   / len(y_val)
test_acc  = (test_preds  == y_test).sum()  / len(y_test)
```

### ✅ After
```python
def accuracy(preds: np.ndarray, labels: np.ndarray) -> float:
    return (preds == labels).mean()

train_acc = accuracy(train_preds, y_train)
val_acc   = accuracy(val_preds,   y_val)
test_acc  = accuracy(test_preds,  y_test)
```
**Caution:** DRY is about *knowledge*, not coincidental similarity. Two snippets that look
alike but change for different reasons should stay separate — premature de-duplication
creates the wrong coupling (the WET/AHA principle: "Avoid Hasty Abstractions").

---

## 9. KISS & YAGNI

- **KISS** — Keep It Simple: choose the simplest design that is correct and readable. A list
  comprehension beats a metaclass if both work.
- **YAGNI** — You Aren't Gonna Need It: don't build configurability, abstraction layers, or
  "future-proofing" for requirements that don't exist yet. Add structure when the second
  real case appears.

```python
# ❌ Over-engineered for a single, fixed model
class AbstractModelFactoryProviderBuilder: ...

# ✅ Enough for today
model = RandomForestClassifier(n_estimators=100, random_state=42)
```
The cost of a needless abstraction is paid on every read forever; the cost of adding one
later is paid once, when you actually need it.

---

## 10. Guard clauses / early return

> Handle edge cases first and return early to keep the happy path flat and the nesting
> shallow. Deep nesting (arrow code) hides logic.

### ❌ Before
```python
def predict(model, X):
    if model is not None:
        if X is not None and len(X) > 0:
            if model.is_fitted:
                return model.predict(X)
            else:
                raise RuntimeError("Model not fitted")
        else:
            raise ValueError("Empty input")
    else:
        raise ValueError("No model")
```

### ✅ After
```python
def predict(model, X):
    if model is None:
        raise ValueError("No model")
    if X is None or len(X) == 0:
        raise ValueError("Empty input")
    if not model.is_fitted:
        raise RuntimeError("Model not fitted")
    return model.predict(X)
```
Each precondition is checked once, up front; the final line is the real work, unindented.

---

## 11. No magic numbers

> Unexplained literals scattered in code are hard to understand and change. Name them.

### ❌ Before
```python
if iqr_ratio > 1.5:                      # why 1.5?
    data = data[:int(len(data) * 0.8)]   # why 0.8?
```

### ✅ After
```python
from typing import Final

IQR_OUTLIER_FACTOR: Final = 1.5     # Tukey's fence multiplier
TRAIN_SPLIT_RATIO: Final = 0.8

if iqr_ratio > IQR_OUTLIER_FACTOR:
    data = data[: int(len(data) * TRAIN_SPLIT_RATIO)]
```
Use module-level constants, `enum.Enum` for fixed sets of options, or config fields. The
name documents the intent and the value changes in exactly one place.

---

## 12. Comments explain *why*, not *what*

> Good code is mostly self-documenting. Comments should capture intent, trade-offs, and
> context the code can't — not restate it. Stale comments are worse than none.

```python
# ❌ Restates the obvious
i += 1   # increment i

# ✅ Explains a non-obvious decision
# Use float32 to halve GPU memory; the accuracy loss is < 0.1% on this dataset.
tensor_X = torch.tensor(X, dtype=torch.float32)
```
Prefer **docstrings** (Google/NumPy style) for the public contract of modules, classes, and
functions. Delete commented-out code — version control already remembers it. A comment that
exists to apologise for confusing code is a prompt to fix the code instead.

---

## 13. Error handling: fail fast

> Detect invalid states early and signal them loudly with specific exceptions. Silent
> failure (returning `None`, swallowing exceptions) hides bugs until far from their cause.

### ❌ Before
```python
def load_model(path):
    try:
        return joblib.load(path)
    except Exception:
        return None        # caller gets None, crashes mysteriously later
```

### ✅ After
```python
def load_model(path: str) -> BaseEstimator:
    if not os.path.exists(path):
        raise FileNotFoundError(f"Model file not found: {path}")
    return joblib.load(path)   # let a real load error propagate with its traceback
```
Catch only the **specific** exceptions you can handle, and only where you can do something
useful. Never use a bare `except:`. Validate inputs at boundaries and raise `ValueError`/
`TypeError` with a message that says what was expected vs. received.

---

## 14. Python gotchas that bite clean code

**Mutable default arguments** — the default is created once and shared across calls:
```python
# ❌ Bug: the same list is reused on every call
def add_feature(x, acc=[]):
    acc.append(x)
    return acc

# ✅ Use None as the sentinel
def add_feature(x, acc: list | None = None):
    acc = [] if acc is None else acc
    acc.append(x)
    return acc
```

**Use context managers for resources** so files/connections always close:
```python
with open("metrics.json", "w") as f:   # ✅ closed even if an exception is raised
    json.dump(metrics, f)
```

**Prefer comprehensions / vectorisation** over manual loops where it's clearer and faster:
```python
squared = [x**2 for x in values]          # over building a list with append
normalised = (X - X.mean(0)) / X.std(0)   # vectorised numpy, not a Python for-loop
```

**Compare to `None` with `is`**, not `==`; **don't** use `== True`/`== False`.

---

## 15. Command–Query Separation

> A method should either **do** something (a command, changes state, returns nothing) or
> **answer** something (a query, returns a value, no side effects) — not both. This makes
> queries safe to call freely and commands explicit.

```python
# ❌ Query that also mutates — calling it twice changes behaviour
def get_next_batch(self):
    self.index += 1                 # side effect hidden inside a getter
    return self.data[self.index]

# ✅ Separate the command from the query
def advance(self) -> None:          # command
    self.index += 1

def current_batch(self):            # query
    return self.data[self.index]
```

---

## 16. Formatting & the Boy Scout Rule

- Follow **PEP 8**; let `black`/`ruff format` enforce it so style is never a review topic.
- Keep related code vertically close; separate concepts with blank lines.
- Consistent ordering: imports (stdlib → third-party → local), then constants, then code.
- **Boy Scout Rule:** leave each file a little cleaner than you found it — rename one unclear
  variable, extract one helper, delete one dead branch. Quality compounds.

See [tooling.md](tooling.md) to automate all of this.
