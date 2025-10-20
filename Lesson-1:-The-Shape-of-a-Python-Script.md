<html>
<body>

<h2>🧱 Lesson 1: The Shape of a Python Script</h2>
<p>Think of a Python file (<code inline="">.py</code>) like a <strong>stage play</strong>:</p>

Part | What It Is | Analogy | Example
-- | -- | -- | --
Imports | Bring tools and helpers from other places | Backstage crew bringing props | import os
Constants / Config | Define global settings or defaults | The stage setup before the play starts | LOG_FILE = "app.log"
Functions / Classes | Reusable blocks of behavior | Rehearsed scenes that can play any time | def say_hello(name): ...
Main Code | The live action — what happens when you run it | The actual performance | say_hello("Cali")
Guard Block | Keeps the “show” from starting accidentally | Curtain that opens only when you say “Go” | if __name__ == "__main__":


<hr>
<h3>🧩 1. A Minimal Example</h3>
<pre><code class="language-python">#!/usr/bin/env python3
"""A tiny demo script — 'The Shape of a Python Script'"""

# 1. Imports (tools we need)
import os

# 2. Constants / Config
GREETING = "Hello"

# 3. Functions (reusable actions)
def say_hello(name):
    print(f"{GREETING}, {name}!")

# 4. Main Code Block (only runs when called directly)
if __name__ == "__main__":
    say_hello("Calitryx")
</code></pre>
<hr>
<h3>🧠 2. The Pattern to Remember</h3>
<h4>Step 1 — Imports up top</h4>
<p>Python reads top to bottom.<br>
You import libraries before using them:</p>
<pre><code class="language-python">import os, sys
</code></pre>
<h4>Step 2 — Define constants and defaults</h4>
<p>Anything you might want to change later goes here:</p>
<pre><code class="language-python">DEBUG = True
DATA_DIR = "input_files"
</code></pre>
<h4>Step 3 — Define functions</h4>
<p>They’re your “verbs.” They <em>do</em> things.</p>
<pre><code class="language-python">def count_files(folder):
    return len(os.listdir(folder))
</code></pre>
<h4>Step 4 — The “main” block</h4>
<p>When you run a file, Python sets a hidden variable <code inline="">__name__ = "__main__"</code>.<br>
If you <em>import</em> the file somewhere else, that code doesn’t run.<br>
That’s why this pattern is used for scripts:</p>
<pre><code class="language-python">if __name__ == "__main__":
    main()
</code></pre>
<p>It protects your script from accidentally running when it’s just being imported as a helper.</p>
<hr>
<h3>🧭 3. Why It Matters</h3>
<p>Once you understand this shape:</p>
<ul>
<li>
<p>You can <em>read</em> any Python file and know what’s happening.</p>
</li>
<li>
<p>You can <em>build</em> reusable scripts that don’t break other code.</p>
</li>
<li>
<p>You can grow your script safely — add logging, CLI, file reading, etc.</p>
</li>
</ul>
<hr>
<h3>🧩 4. Tinker Task (Your Turn)</h3>
<p>Create a small script called <code inline="">hello_script.py</code> that:</p>
<ol>
<li>
<p>Imports <code inline="">os</code></p>
</li>
<li>
<p>Has a constant <code inline="">GREETING = "Welcome back"</code></p>
</li>
<li>
<p>Defines a function <code inline="">say_hello(name)</code> that prints <code inline="">Welcome back, &lt;name&gt;!</code></p>
</li>
<li>
<p>Uses the main guard (<code inline="">if __name__ == "__main__":</code>) to run <code inline="">say_hello("Cali")</code></p>
</li>
</ol>
<p>Then run it in your terminal with:</p>
<pre><code class="language-bash">python hello_script.py
</code></pre>
<p>You should see:</p>
<pre><code>Welcome back, Cali!
</code></pre>
<hr>
<h3>🧾 5. Cheat-Sheet Summary</h3>
<pre><code># Standard script layout
import &lt;modules&gt;

# Constants
CONSTANT_NAME = "value"

# Functions
def function_name(args):
    """Docstring: what it does."""
    ...

# Guard Block
if __name__ == "__main__":
    main()
</code></pre>
<hr>
</body></html><!--EndFragment-->
</body>
</html>

<p>Why is it structured like this --> if __name__ == "__main__":</p>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent question — this line is one of Python’s most <em>mysterious-looking</em> ones, but once you understand the “why,” it suddenly makes perfect sense.</p>
<p>Let’s decode it slowly.</p>
<hr>
<h2>🧠 What’s Going On</h2>
<p>When Python runs a file, it sets a hidden variable called <code inline="">__name__</code>.<br>
That variable tells Python <strong>how</strong> the file is being used.</p>
<p>There are only two cases that matter:</p>

How you run the file | What __name__ becomes | What it means
-- | -- | --
You run it directly (e.g. python myscript.py) | "__main__" | This file is the entry point — the main show
You import it from another file | "the module’s name" (e.g. "myscript") | It’s being used as a library, not run


<p>Python checks:</p>
<pre><code class="language-python">if __name__ == "__main__":
</code></pre>
<p>and only runs that code if the file is executed directly — not imported.</p>
<hr>
<h2>🔒 TL;DR Mental Model</h2>
<ul>
<li>
<p>Think of <code inline="">__name__</code> as a <strong>name tag</strong> that Python gives every file.</p>
</li>
<li>
<p>When you <em>run</em> the file: the tag says <code inline="">"__main__"</code>.</p>
</li>
<li>
<p>When you <em>import</em> it: the tag says <code inline="">"helper"</code>, <code inline="">"utils"</code>, etc.</p>
</li>
<li>
<p>The guard line is the <strong>bouncer at the door</strong> — it only lets main actions run when the file is the “main event.”</p>
</li>
</ul>
<hr>
<h3>🎯 Why It Matters</h3>
<p>It lets your file act like <em>two things at once</em>:</p>
<ol>
<li>
<p>A <strong>standalone script</strong> (you can run it directly).</p>
</li>
<li>
<p>A <strong>reusable module</strong> (other scripts can import its functions safely).</p>
</li>
</ol>
<p>That’s why every professional Python script you’ll ever see uses it.</p>
<hr>
<p>Would you like me to show you a quick <strong>before/after example</strong> — one file with and without the guard so you can see exactly how the output differs?</p></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>

<p>We’ll use two files just like real projects do:</p>
<hr>
<h2>🧩 Example 1: <em>Without</em> the Guard</h2>
<p><strong><code inline="">helper.py</code></strong></p>
<pre><code class="language-python">print("Helper loaded!")  # This runs immediately

def greet(name):
    print(f"Hello, {name}!")
</code></pre>
<p><strong><code inline="">main.py</code></strong></p>
<pre><code class="language-python">import helper

print("Main running...")
helper.greet("Calitryx")
</code></pre>
<h3>Run it:</h3>
<pre><code class="language-bash">python main.py
</code></pre>
<h3>Output:</h3>
<pre><code>Helper loaded!
Main running...
Hello, Calitryx!
</code></pre>
<hr>
<h3>❗ What Happened</h3>
<p>When you imported <code inline="">helper</code>, Python executed <em>everything</em> in it — including the top-level <code inline="">print("Helper loaded!")</code>.</p>
<p>That means just <strong>importing</strong> the module already did something.<br>
Not always what you want — especially in larger systems.</p>
<hr>
<h2>🧩 Example 2: <em>With</em> the Guard</h2>
<p><strong><code inline="">helper.py</code></strong></p>
<pre><code class="language-python">def greet(name):
    print(f"Hello, {name}!")

if __name__ == "__main__":
    print("Helper running directly!")
    greet("Cali")
</code></pre>
<p><strong><code inline="">main.py</code></strong></p>
<pre><code class="language-python">import helper

print("Main running...")
helper.greet("Calitryx")
</code></pre>
<hr>
<h3>Run it:</h3>
<pre><code class="language-bash">python main.py
</code></pre>
<h3>Output:</h3>
<pre><code>Main running...
Hello, Calitryx!
</code></pre>
<p>Now if you run the helper file <em>directly</em>:</p>
<pre><code class="language-bash">python helper.py
</code></pre>
<p>You’ll get:</p>
<pre><code>Helper running directly!
Hello, Cali!
</code></pre>
<hr>
<h3>🧠 Pattern Takeaway</h3>

Situation | __name__ value | Code under guard runs? | Result
-- | -- | -- | --
Run file directly | "__main__" | ✅ Yes | Runs script
Import file | "helper" | ❌ No | Only functions load


<hr>
<h3>🔧 Why This Matters for You</h3>
<p>Once your scripts grow (like the file normalizer or folder walker you mentioned), you’ll want to:</p>
<ul>
<li>
<p>define your logic in functions,</p>
</li>
<li>
<p>and protect your <em>run section</em> with this guard.</p>
</li>
</ul>
<p>That way you can later import your script into other tools (like your AI pipeline) without it executing automatically.</p>
<hr>
<p>Would you like the <strong>next step</strong> to show how to combine this guard with a proper <code inline="">main()</code> function (the next layer of structure)?<br>
That’s a natural bridge to Lesson 2: variables and flow.</p></body></html><!--EndFragment-->
</body>
</html>
Great question — the names look similar but mean different things.

### The short answer

* `__name__` ➜ a **built-in variable** that Python sets for every module.
* `"__main__"` ➜ a **string literal** you compare `__name__` to.

You never “use `_main_`” by itself. You **compare** the variable `__name__` to the string `"__main__"`:

```python
if __name__ == "__main__":
    main()
```

### What `__name__` can be

* When you **run a file directly**: `__name__ == "__main__"`.
* When you **import** that file as a module: `__name__ == "<module_name>"` (e.g., `"helper"`).
* In the **REPL / notebook**: `__name__ == "__main__"`.
* When you run **`python -m package.module`**: for that `module`, `__name__ == "__main__"`.

### When to use the guard

Put the guard in files that can be both:

1. executed as scripts **and**
2. imported as libraries.

```python
def main():
    ...

if __name__ == "__main__":  # only runs on direct execution
    main()
```

### Common pitfalls

* Use **double underscores**: `__name__`, `"__main__"`, not single.
* Don’t assign to `__name__` (it’s set by Python).
* Don’t put heavy “do stuff” code at top-level if the file may be imported—wrap it under the guard or inside `main()`.

### Bonus: packages

* A file named `package/__main__.py` runs if you do `python -m package`. Inside it you’ll still use the same guard pattern if you want to allow importing without auto-run.

If you want, I can show a tiny package example with `__main__.py` next, or we can roll into Lesson 2 (variables + flow) and start building a `main()`-driven script.

so it always looks like this --> if __name__ == "__main__": 
Pretty much, yes—that exact line (with the double underscores) is the standard, idiomatic pattern:

```python
if __name__ == "__main__":
    main()
```

Quick truths:

* `__name__` is a variable Python sets.
* `"__main__"` is the literal string you compare it to.
* Quotes can be single or double; the underscores and casing must match exactly.

When you use it

* Use it in files that might be **run directly** *and* **imported** elsewhere.
* Omit it in pure **library modules** (meant only to be imported).

Common variants you’ll see

```python
if __name__ == "__main__":
    main()  # simplest

if __name__ == "__main__":
    import sys
    sys.exit(main())  # proper exit codes for CLI scripts

if __name__ == "__main__":
    parser = make_parser()
    args = parser.parse_args()
    sys.exit(main(args))  # with argparse
```

Package note

* For `python -m yourpackage`, Python runs `yourpackage/__main__.py`. Inside that file you can still use the same guard if you want to allow importing it without auto-running.

If this is clear, we can roll into Lesson 2 (Variables + Flow) and wire up a tiny `main()` that reads a filename from args and prints a count—your first real script scaffold.

Short answer: **no**—only files that you might run directly need it.
Use the guard **when a file can act as both** a runnable script **and** an importable module. Skip it for pure helper modules.

### ✅ Put the guard in these cases

* **CLI / entrypoints**: the file is meant to be executed (`python tool.py`).
* **Modules with a demo or smoke test** at the bottom (handy for quick checks).
* **Examples/tutorial files** that you sometimes run, sometimes import.
* **Package launcher**: `yourpkg/__main__.py` for `python -m yourpkg`.

```python
# tool.py (entrypoint)
def main():
    ...

if __name__ == "__main__":
    import sys
    sys.exit(main())
```

### ❌ Skip the guard in these cases

* **Pure helper/library modules**: only functions/classes/constants, no top-level behavior.
* **Data-only / constants files**.
* **Plugin modules** whose whole job is to be imported (and ideally have no side effects on import).

```python
# helpers.py (pure library)
def normalize_name(s: str) -> str:
    return " ".join(s.split()).title()
```

### Why not put it everywhere?

* It adds noise where it’s never used.
* It tempts you to put runnable code in files that should stay side-effect free.
* Clean separation makes testing and reuse easier.

### Quick decision checklist

* **Will I ever `python this_file.py`?** → Yes → add guard.
* **Is this file only imported by others?** → Yes → no guard.
* **Do I want a tiny self-test/demo at the bottom?** → Add guard and put demo there.
* **Is this the package runner (`__main__.py`)?** → Must have runnable code (often with the guard pattern too).

### Minimal project shape (where the guard goes)

```
mytool/
├─ __init__.py            # no guard
├─ helpers.py             # no guard (pure library)
├─ core.py                # optional guard for demo/tests
└─ __main__.py            # yes: entrypoint for `python -m mytool`
```

If you want, we can set up a tiny two-file project next (entrypoint + helpers) so you can feel the difference in practice.
 Great question. `__init__.py` is the file that turns a folder into a **package** (i.e., something you can `import`). Think of it as the package’s “front desk.”

### What it does (in practice)

* **Marks a directory as a package** so you can write `import mypkg` (classic behavior).
* **Runs when the package is imported** → good place for light setup.
* **Controls the public API** you expose from the package.

### Typical things you put inside

```python
# mypkg/__init__.py

# 1) Package version (handy for logging/CLI)
__version__ = "0.1.0"

# 2) Re-export key functions/classes so users can do:
#    from mypkg import useful_fn
from .core import useful_fn, Processor

# 3) Optional: define what `from mypkg import *` exposes
__all__ = ["useful_fn", "Processor", "__version__"]
```

### When you need it vs. when you don’t

* **Needed** if you want to run code on import or curate the API (re-exports, `__version__`, etc.).
* **Optional** in modern Python: folders can be packages **without** `__init__.py` (implicit/namespace packages, Python 3.3+).
  Use this when you just want the folder to be importable and don’t need init code.

### Do / Don’t

**Do**

* Keep it **lightweight** (imports, constants, re-exports).
* Treat it as the package’s **public face** (what users import).

**Don’t**

* Put heavy logic, I/O, or side effects here (slow imports hurt everyone).
* Create circular imports by eagerly importing everything; re-export only what’s needed.

### Tiny package shape

```
mypkg/
├─ __init__.py        # public API, version, light glue
├─ core.py            # real logic
└─ utils.py           # helpers
```

Now importing feels clean:

```python
from mypkg import useful_fn, __version__
```

If you want, next I can show how `__init__.py` + `__main__.py` work together so `python -m mypkg` runs your tool while still offering a tidy import API. 

Awesome — here’s a tiny, concrete example showing how `__init__.py` (public API) and `__main__.py` (runnable entrypoint) work together.

---

# 📦 Package layout

```
mytool/
├─ __init__.py      # public API (what users import)
├─ __main__.py      # entrypoint for: python -m mytool
├─ core.py          # real logic lives here
└─ utils.py         # helpers
```

---

## `core.py` — real logic

```python
# mytool/core.py
from .utils import normalize

def count_words(text: str) -> int:
    return len(normalize(text).split())
```

## `utils.py` — helpers

```python
# mytool/utils.py
def normalize(s: str) -> str:
    return " ".join(s.strip().split())
```

## `__init__.py` — package “front desk”

```python
# mytool/__init__.py
__version__ = "0.1.0"

# Re-export so users can import from the top-level:
from .core import count_words

__all__ = ["count_words", "__version__"]
```

Now people can do:

```python
from mytool import count_words, __version__
```

## `__main__.py` — runnable CLI

```python
# mytool/__main__.py
import sys
import argparse
from . import __version__
from .core import count_words

def main(argv=None) -> int:
    parser = argparse.ArgumentParser(prog="mytool", description="Word counter")
    parser.add_argument("text", nargs="*", help="Text to count")
    args = parser.parse_args(argv)

    text = " ".join(args.text) if args.text else sys.stdin.read()
    print(count_words(text))
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

---

## How to run it

### 1) As a module (preferred for packages)

From the parent folder (the one **containing** `mytool/`):

```bash
python -m mytool "Hello   world!"
```

Output:

```
2
```

Pipe input works too:

```bash
echo "Cali makes scythes" | python -m mytool
```

Output:

```
3
```

### 2) As a library (import the API)

```python
>>> from mytool import count_words, __version__
>>> __version__
'0.1.0'
>>> count_words("  Amerack   speaks  in edges ")
4
```

---

## Why this split is great

* `__init__.py` gives you a **clean import surface** (`from mytool import count_words`).
* `__main__.py` gives you a **clean entrypoint** (`python -m mytool`).
* `core.py` & `utils.py` keep logic **testable and side-effect-free**.

---

## Tiny practice (your turn)

* Change `count_words` to return a dict like `{"words": N, "chars": M}` and have `__main__.py` print both.
* Add `--json` to print a JSON object instead of plain text when requested.

If you want, I can turn that into a step-by-step exercise next and we’ll build it together.


Short answer: **it can be empty**—and sometimes you don’t even need the file at all.

### What’s valid

* **Empty `__init__.py`** ✅
  Turns the folder into a classic package and runs no code on import.

* **No `__init__.py`** (Python 3.3+) ✅
  That’s a *namespace package*. The folder is still importable if it’s on the path. Useful when one logical package is spread across multiple directories. Many simple projects still include `__init__.py` for clarity.

### When to put *something* in it

* You want a **version string**: `__version__ = "0.1.0"`.
* You want to **re-export** a clean API:

  ```python
  from .core import count_words
  __all__ = ["count_words", "__version__"]
  ```
* You need very **light setup** on import (avoid heavy I/O or side effects).

### Practical rule of thumb

* **Small/solo project:** add an (initially) **empty `__init__.py`** for clarity.
* **Monorepo/shared package spread across dirs:** consider **no file** (namespace package).
* Only add code later when you *actually* need it.

If you want, I can glance at your planned folder layout and tell you whether to keep it empty, omit it, or put a tiny public API in there.

Here’s your no-nonsense **Python Variables Cheat Sheet** — patterns first, then tiny examples, then “don’t step on these rakes.”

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


