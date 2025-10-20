
---

# 🧠 Mental models (what a “variable” really is)

* **Names → bindings to objects.** You don’t store values *in* variables; you bind a *name* to an *object*.
* **Objects have type + mutability.** Lists/dicts/sets are mutable; ints/str/tuples are (effectively) immutable.
* **Scope follows LEGB.** Lookup order: **L**ocal → **E**nclosing (closures) → **G**lobal (module) → **B**uiltins.

---

## ✍️ Naming & style (PEP 8)

* `snake_case` for variables, `UPPER_CASE` for constants, `_leading_underscore` for “internal”.
* Be specific: `row_count`, not `x`.
* Avoid shadowing builtins: don’t name a variable `list`, `dict`, `id`, `sum`, etc.

---

## 🌍 Scope & lifetime (LEGB)

```python
X = 10  # module-global (file-level)

def outer():
    y = 20  # local to outer

    def inner():
        nonlocal y     # refers to y in outer()
        global X       # refers to module-level X
        y += 1
        X += 1
        return y, X
    return inner()
```

* Use `nonlocal` to modify a name in the **enclosing function** scope.
* Use `global` to modify a **module-level** name (rare; see “Globals” below).

---

## 🧱 Assignment patterns (binding tricks)

```python
# Multiple assignment / unpacking
a, b = 1, 2
x, *middle, z = [1,2,3,4,5]   # x=1, middle=[2,3,4], z=5

# Swap without temp
a, b = b, a

# Walrus (assign inside an expression) – use sparingly
if (n := len(items)) > 100:
    print(n)
```

---

## 🔁 Mutability & copies (avoid spooky bugs)

```python
# Mutable objects: list/dict/set
a = [1, 2]
b = a
b.append(3)
# a == [1, 2, 3] too (same object)

# Make a shallow copy
b = a.copy()         # lists/dicts
b = list(a)          # list
b = a[:]             # list slice
b = dict(a)          # dict

# Deep copy for nested structures
import copy
b = copy.deepcopy(a_nested)
```

**Rule:** If you plan to modify a passed-in list/dict, consider copying first.

---

## 🚫 Mutable default arguments (classic footgun)

```python
def add_item(item, bucket=[]):  # BAD
    bucket.append(item)
    return bucket

# Good pattern
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

---

## 🌐 Globals (when, why, and better options)

* **Prefer constants at module level** in `UPPER_CASE`: configuration defaults, feature flags, version strings.
* **Avoid `global`** for writable state. It couples code and complicates testing.
* **Good uses of module-level names:**

  * **Constants/config**: `DATA_DIR = Path("data/")`
  * **Single, safe singletons**: compiled regex, session pool object, `logging.getLogger(__name__)`
  * **Caches** guarded by functions (`functools.lru_cache`) instead of manual globals.

**Instead of writable globals, prefer:**

1. **Pass values as function parameters** (pure & testable).
2. **Return new values** (functional style).
3. **Use a small object** to hold state (dataclass or tiny class).
4. **Closures** with `nonlocal` if state is truly local to a factory function.

```python
# Dataclass for state (cleaner than scattered globals)
from dataclasses import dataclass

@dataclass
class Counter:
    n: int = 0
    def bump(self, k=1): self.n += k

C = Counter()  # module-level object is OK if used deliberately
```

---

## ✅ Safe defaults & constants

```python
from pathlib import Path

APP_NAME = "filetool"            # constant
DEFAULT_INPUT_DIR = Path("in")   # constant
DEFAULT_OUTPUT_DIR = Path("out")

def process(src: Path = DEFAULT_INPUT_DIR, dst: Path = DEFAULT_OUTPUT_DIR):
    ...
```

* Constants can be imported elsewhere without surprises.
* If users need to override, accept CLI args or env vars rather than mutating globals.

---

## 🧩 Equality vs identity

```python
a = [1, 2]; b = [1, 2]
a == b          # True  (values equal)
a is b          # False (different objects)

x = None
if x is None:   # identity for singletons
    ...
```

* Use `==` for value comparison; `is` only for identity checks (`None`, `True`, `False`, sentinels).

---

## 🧪 Truthiness (what counts as False)

* Falsey: `0`, `0.0`, `''`, `[]`, `{}`, `set()`, `None`, `False`

```python
if not items:      # empty
    ...
if s:              # non-empty string
    ...
```

---

## 🏷️ Type hints (clarity without noise)

```python
from typing import Iterable, Dict, Optional

def normalize(rows: Iterable[str], upper: bool = False) -> list[str]:
    ...
def get_user(id_: int) -> Optional[dict]:
    ...
```

* Hints help IDEs and future-you; they don’t affect runtime behavior.

---

## 🧰 Handy idioms (day-to-day)

```python
# Enumerate with index
for i, row in enumerate(rows, start=1):
    ...

# Dict lookups with default
value = mapping.get(key, "missing")

# Count things
from collections import Counter, defaultdict
freq = Counter(words)
bucket = defaultdict(list)
bucket[key].append(value)
```

---

## ❌ Things not to do

* Don’t rely on **implicit globals**—pass arguments instead.
* Don’t **rebind builtins** (`list = ...`, `str = ...`).
* Don’t put **heavy work at module top-level** (runs on import).
* Don’t use **mutable defaults** (see above).
* Don’t depend on **object identity** (`is`) for strings/ints; use `==`.

---

## 🧪 Tiny practice (5 minutes)

1. Write `safe_append(item, seq=None)` that avoids the mutable default trap.
2. Make a `Config` dataclass with `in_dir`, `out_dir`, `dry_run=False`; write `run(cfg: Config)` that prints the paths.
3. Show a bug via shared list reference, then fix it by copying (`list(a)`).

If you want, I’ll grade/annotate your answers—or I can spin up Lesson 2 (Variables + Flow in a `main()` pattern) and we’ll write a real script that reads a folder and counts files by extension.
