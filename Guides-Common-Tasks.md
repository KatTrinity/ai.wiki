# ===================================================== 
# Loops: which style when?
# ===================================================== 

**Use `for`** for finite iterations over a sequence/iterator (lists, dicts, DB rows).

* Prefer `for x in xs` over index math.
* Use `enumerate(xs)` when you need the index.
* Use `zip(a, b)` when walking multiple sequences.
* Use `for k, v in d.items()` for dicts.

```python
for i, row in enumerate(rows): ...
for key, val in settings.items(): ...
for a, b in zip(as_, bs): ...
```

**Use `while`** only for open-ended loops with a condition that changes inside the loop (polling, retries, interactive prompts).

```python
while attempts < max_ and not success: ...
```

**Use comprehensions** when you’re *building a new collection* from another and the transformation is simple (no side effects).

* List: `ys = [f(x) for x in xs if pred(x)]`
* Set: `uniques = {normalize(x) for x in xs}`
* Dict: `m = {c.id: c for c in customers}`

**Use generator expressions** when you want to stream or immediately reduce:

```python
total = sum(x.size for x in files if x.ready)
```

**Avoid**:

* Side effects inside comprehensions.
* `range(len(xs))` when you can use `enumerate`.
* Nesting >2 levels—extract a helper instead.

**When to vectorize** (NumPy/pandas): when you’re crunching large numeric/tabular data and can express the op as columnar math—huge speedups, less Python looping.

---
# ===================================================== 
# Functions vs helpers vs methods
# ===================================================== 

**Start with small functions.** A function is the default unit of work.

Good helper function traits:

* Single responsibility, < ~25–40 lines.
* Pure if possible (outputs depend only on inputs).
* Named with a verb (`load_users`, `sanitize_text`, `rrf_blend`).
* Internal/private helpers prefixed with `_` if only used in-module.

Where to put them:

* Same module if only used there.
* A focused `utils_*.py` (e.g., `utils_io.py`, `utils_text.py`) if reused across modules. Avoid a giant junk-drawer `utils.py`.

When to extract a helper:

* You commented a block (“// compute scores…”).
* You want to unit test it in isolation.
* The loop body got complex (branching, error handling).

Here’s a tight, practical cheat-sheet you can tape above your monitor.

# ===================================================== 
# Functions (Python)
# ===================================================== 

* **One job, one level of abstraction.** If you can summarize it in a short verb phrase (“load chunks,” “rrf_blend”), it’s likely cohesive.
* **Aim small.** ~5–30 lines. If it grows past ~40 or has 3+ nested blocks, extract helpers.
* **Pure by default.** Prefer no side effects (no I/O, no global state). Put I/O at the edges and keep core logic pure/testable.
* **Name with verbs.** `load_users`, `sanitize_text`, `mmr_rank`, not `do_stuff`.
* **Minimize parameters.** 2–4 args is comfy. If you need more, pass a config dataclass.
* **Type-hint everything.** Inputs, outputs, and important locals (when unclear). It’s free docs + catches bugs.
* **Return values > mutate args.** Avoid “hidden” changes to inputs. If you must mutate, document it loudly.
* **Guard clauses early.** Fail fast at the top to reduce nesting.

  ```python
  def read_json(p: Path) -> dict:
      if not p.exists(): raise FileNotFoundError(p)
      return json.loads(p.read_text(encoding="utf-8"))
  ```
* **Clear contracts.** State expectations (preconditions) and guarantees (postconditions) in a one-line docstring.
* **Avoid boolean soup.** If the condition is long, extract a `is_candidate(x)` helper.
* **No mutable defaults.** Use `None` sentinels.

  ```python
  def add_tags(tags: list[str] | None = None) -> list[str]:
      tags = tags or []
      ...
  ```
* **Errors: raise, don’t return magic codes.** Use specific exceptions callers can catch (`ValueError`, `UserInputError`).
* **Don’t log inside pure functions.** Log at orchestration layers; keep compute functions silent.
* **Prefer comprehension/generators** for simple transforms; switch to loops when you need clarity or multiple steps.
* **Early returns are fine.** They improve readability; don’t force a single exit.
* **Document edge cases.** Empty inputs, `None`, timeouts, ties in ranking, etc.
* **Performance last.** Write the clear version first; only optimize hotspots (profile!). Consider vectorizing with pandas/NumPy for big loops.
* **Testability check.** If it’s hard to unit test, the function is doing too much (I/O + compute intertwined).
* **Referential transparency for mathy bits.** Deterministic functions (same input → same output) are easier to cache and combine.
* **Small, reusable helpers > comments.** If you wrote a comment “# compute rrf,” that’s a function.
* **Stable order & determinism.** When ties happen (e.g., ranking), document tie-breakers or sort keys.

## Micro-patterns

* **Transform function**

  ```python
  def rrf(scores: list[float], *, k: float = 60.0) -> float:
      return sum(1.0 / (k + i) for i, _ in enumerate(sorted(scores, reverse=True)))
  ```
* **Validate + normalize inputs**

  ```python
  def normalize_query(q: str | None) -> str:
      q = (q or "").strip()
      if not q: raise ValueError("empty query")
      return " ".join(q.split())
  ```
* **I/O wrapper at the edge**

  ```python
  def load_yaml(p: Path) -> dict:
      text = p.read_text(encoding="utf-8")
      return yaml.safe_load(text) or {}
  ```
* **Config via dataclass when args explode**

  ```python
  @dataclass(slots=True)
  class BlendCfg:
      k: int = 20
      alpha: float = 0.7
      beta: float = 0.3
  def fuse(dense, fts, cfg: BlendCfg) -> list:
      ...
  ```

## Quick “should I make this a function?” checklist

* You repeated a code block twice. ✅
* You can write a meaningful name for it. ✅
* You can unit test it without standing up a DB/server. ✅
* It reduces nesting/branches in the caller. ✅

---
# ===================================================== 
# When to use a class
# ===================================================== 

Use a **class** when you need *state + behavior* that travel together.

Choose a class if ≥2 of these are true:

* You manage a **resource/lifecycle** (open/close DB, cache, model handle).
* You need multiple related **methods** sharing the same config/state.
* You enforce **invariants** or **validation** (on init / property sets).
* You expect **polymorphism** (plug different strategies).
* You want to hide internal details behind a small public surface.

Patterns you’ll actually use:

* **Service/Manager**: wraps connections (DB, vector store, FTS).
* **Strategy**: interchangeable algorithms with same interface.
* **Context manager** (`__enter__/__exit__`) for “with …” blocks.

Prefer **composition** over inheritance. If you think you need inheritance, try a protocol (typing) or a passed-in function/strategy first.

---
# ===================================================== 
# When to use a `@dataclass`
# ===================================================== 

Use a **dataclass** for “just data” records with optional light behavior.

* Think: config blobs, domain records, message payloads, result rows.
* Add `slots=True` for memory/perf; `frozen=True` for immutability; `order=True` if you need comparisons.
* Put domain-specific helpers as methods only if they’re *pure* and clearly about that record.

```python
from dataclasses import dataclass

@dataclass(slots=True, frozen=True)
class EmbeddingSpec:
    model: str
    dim: int
    persist_dir: str
```

**Dataclass vs class?**

* If most code is about *doing things* (methods, side effects, lifecycles) → class.
* If it’s about *holding things* (fields, equality, serialization) → dataclass.

**Alternatives**:

* `typing.NamedTuple` (tiny, immutable tuples).
* `TypedDict` (for JSON-like dicts).
* Pydantic models (validation/serialization heavy lifting) when you cross I/O boundaries (APIs, config files).

---

# Exceptions: when & how

* Raise **custom exceptions** for domain errors you expect callers to handle (e.g., `UserInputError`, `VectorStoreNotFound`).
* Use `ValueError`, `TypeError`, `FileNotFoundError` for generic cases.
* Catch narrowly; prefer *let it crash* during development.

---
# ===================================================== 
# Tiny decision cheatsheet
# ===================================================== 

* **Am I transforming a sequence into another?**
  → Comprehension/generator.

* **Am I looping until some external condition changes?**
  → `while`.

* **Is the logic reusable and independent of state?**
  → Helper function.

* **Do several functions share config/resources/invariants?**
  → Class with a clear constructor and small public API.

* **Is this a passive record I’ll pass around?**
  → `@dataclass(slots=True)`.

* **Do I need to operate on files/DB safely?**
  → Context managers (`with open(...) as f:`), or a class that implements them.

* **Will I serialize/compare this thing a lot?**
  → `frozen=True` dataclass (hashable, safe in dict/set).

---
---
# ===================================================== 
# Quick style nudges
# ===================================================== 

* Prefer `Path` and explicit encodings.
* Make I/O thin; keep core logic pure.
* Avoid “god classes” and “god utils”. Split by domain.
* Keep methods small; if a method grows, extract a helper.
* Log at the edges; keep pure functions log-free.

# ===================================================== 
# Python containers—what to pick and why.
# ===================================================== 

# Quick decision table

* **I just need an ordered bag I can grow/shrink** → **list**
* **I need (key → value) lookups** → **dict**
* **I need uniqueness / fast membership checks** → **set**
* **I need a fixed, read-only record** → **tuple** or **NamedTuple/dataclass(frozen=True)**
* **I push/pop from both ends a lot** → **collections.deque**
* **I need numeric math over big data** → **NumPy array**
* **I need typed, compact C-style numbers only** → **array.array**
* **I need counts/frequencies** → **collections.Counter**
* **I need default values on missing keys** → **collections.defaultdict**
* **I need a priority queue (min-first)** → **heapq** (with a list)
* **I need tabular analytics** → **pandas.DataFrame** (built on NumPy)

---

## Core Python types

### list

* **Use for:** ordered, mutable sequences; append/slice/sort.
* **Perf:** append O(1) amortized; membership O(n).
* **Examples:** collected results, work queues (small), ordered IDs.

```python
xs = [3, 1, 2]; xs.append(4); xs.sort()
```

### dict

* **Use for:** fast lookups, maps, indexes, JSON-like blobs.
* **Perf:** get/set average O(1). Ordered by insertion (Py3.7+).
* **Tips:** keys must be hashable (immutable). Prefer small, flat dicts for speed.

```python
by_id = {u.id: u for u in users}
```

### set / frozenset

* **Use for:** uniqueness, membership tests, set ops.
* **Perf:** membership O(1) average (vs list O(n)).

```python
seen = set(ids); if x in seen: ...
```

### tuple

* **Use for:** small, fixed records; as dict keys; return multiple values.
* **Perf:** slightly smaller/faster than list; immutable.

```python
pt = (x, y)
```

### dataclass / NamedTuple

* **Use for:** readable records with fields.
* `dataclass(slots=True, frozen=True)` → immutable, memory-lean, nice repr.
* `NamedTuple` → super lightweight, always immutable.

```python
from dataclasses import dataclass
@dataclass(slots=True, frozen=True)
class ChunkRef: doc_id: str; chunk_id: str
```

### collections.deque

* **Use for:** fast append/pop on both ends (queues, sliding windows).
* **Perf:** O(1) at both ends; lists are O(n) for pop(0)/insert(0).

```python
from collections import deque
dq = deque(maxlen=1000); dq.append(x); dq.appendleft(y)
```

### array.array

* **Use for:** tight, homogeneous numeric storage (no math ops like NumPy).
* **When:** you need compact storage and simple iteration.

```python
from array import array
buf = array('f', [0.0, 1.5, 2.0])
```

---

## Numeric / data science

### NumPy ndarray

* **Use for:** large numeric arrays, vectorized math, linear algebra.
* **Perf:** huge speedups; avoid Python loops.
* **When:** embeddings, similarity matrices, image/audio buffers.

```python
import numpy as np
v = np.array([1.0, 2.0]); w = v / np.linalg.norm(v)
```

### pandas.DataFrame

* **Use for:** tabular data, joins/groupby/time series, reporting.
* **When:** analytics, CSV/DB extracts, data quality scans.

---

## Specialized helpers

### Counter

* **Use for:** frequency tallies and top-k.

```python
from collections import Counter
top = Counter(tokens).most_common(10)
```

### defaultdict

* **Use for:** grouping/accumulating without `if key not in dict` boilerplate.

```python
from collections import defaultdict
by_tag = defaultdict(list)
for item in items: by_tag[item.tag].append(item)
```

### heapq (with a list)

* **Use for:** priority queue, keep smallest/largest N.

```python
import heapq
heap = []; heapq.heappush(heap, (score, item)); best = heapq.heappop(heap)
```

---

## What not to do (common foot-guns)

* Using a **list** for repeated membership checks → use a **set**.
* Using a **dict of dicts** for structured records → use a **dataclass** (clearer, typed).
* Doing many **pop(0)** on lists → use a **deque**.
* Storing millions of floats in a **list** → use **NumPy** or **array.array**.
* Using **mutable objects as dict keys** → keys must be hashable/immutable.
* Relying on **order from a set** → sets are unordered (don’t depend on iteration order).

---

## Quick patterns tied to your stack

* **RAG indexes:**

  * `dict` for `by_id` maps; `list` for ranked results; `set` for dedup.
  * `defaultdict(list)` for grouping chunks by doc.
* **Fusion:**

  * `list[tuple[id, score]]` for sortable ranks; use `heapq.nlargest(k, ...)` for top-k.
* **Front-matter / YAML:**

  * `dataclass` for typed config; convert to/from dict when crossing I/O.
* **Embeddings:**

  * **NumPy arrays** for vectors; `array('f')` if you just need compact storage without math.
* **Streamlit state:**

  * `dict`/`st.session_state` for UI state; `deque` for limited history.