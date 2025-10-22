
# 🧠 Loops & Conditionals

*(a.k.a. “How to repeat things and make choices.”)*

---

## ⚙️ The Mental Model

| Concept         | Think of it as     | Real world analogy                        |
| --------------- | ------------------ | ----------------------------------------- |
| **Conditional** | A fork in the road | “If it’s raining, take an umbrella.”      |
| **Loop**        | A conveyor belt    | “For every apple in the basket, wash it.” |

---

## 🔀 Conditionals (if / elif / else)

### Syntax

```python
if condition:
    # run this block
elif other_condition:
    # run this if the first was false
else:
    # run this if nothing else matched
```

Python reads top to bottom, runs only the **first** matching branch.

### Example

```python
temp = 75

if temp > 90:
    print("Too hot!")
elif temp > 60:
    print("Nice weather.")
else:
    print("Too cold!")
```

✅ Output:

```
Nice weather.
```

---

### 🧩 Truthiness shortcuts

Python treats values as **True** or **False** automatically.

| Value                                | Truthy or Falsey? |
| ------------------------------------ | ----------------- |
| `0`, `0.0`, `''`, `[]`, `{}`, `None` | False             |
| Anything else                        | True              |

So you can write:

```python
if not items:
    print("Nothing to process.")
```

instead of `if len(items) == 0:`

---

### 🧠 When to use `if`

Use it when your code must **choose a path** based on a condition:

* validate input
* decide between options
* handle “empty vs filled” cases
* error handling (`if not file_exists:`)

---

## 🔁 Loops (for / while)

### `for` loops — iterate over something

Pattern:

```python
for item in iterable:
    # do something with item
```

Example:

```python
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(f"Eat {fruit}")
```

✅ Output:

```
Eat apple
Eat banana
Eat cherry
```

---

### `while` loops — repeat until condition breaks

Pattern:

```python
while condition:
    # do something
```

Example:

```python
count = 0
while count < 3:
    print("Counting:", count)
    count += 1
```

✅ Output:

```
Counting: 0
Counting: 1
Counting: 2
```

Use `while` when you don’t know **how many** times yet — you loop until a state changes.

---

### 🔄 Loop helpers

#### `break`

Exit the loop early.

```python
for num in [1, 2, 3, 99, 5]:
    if num == 99:
        break
    print(num)
# prints 1 2 3
```

#### `continue`

Skip to next iteration.

```python
for num in range(5):
    if num == 2:
        continue
    print(num)
# prints 0 1 3 4
```

#### `else` after a loop

Executes if the loop didn’t `break`.

```python
for n in [1, 2, 3]:
    if n == 5:
        break
else:
    print("Never found 5")
```

---

### 🧩 Handy `for` patterns

#### Looping with index

```python
for i, name in enumerate(["Cali", "Kaelen", "Lyra"], start=1):
    print(i, name)
```

#### Looping over dicts

```python
people = {"Cali": "necromancer", "Kaelen": "valkyrie"}
for name, role in people.items():
    print(name, "is a", role)
```

#### Looping over files in a folder

```python
from pathlib import Path

for path in Path("input").glob("*.txt"):
    print("Found:", path.name)
```

---

### 🧠 When to use which loop

| Task                                                 | Use                 |
| ---------------------------------------------------- | ------------------- |
| You know the collection (list, dict, file lines)     | `for`               |
| You don’t know how long it’ll take (until condition) | `while`             |
| You just need to repeat N times                      | `for _ in range(N)` |
| You’re scanning until something found                | `for` + `break`     |
| You’re waiting for state to change                   | `while`             |

---

### 🧱 Combining loops + conditionals

```python
numbers = [3, 7, 0, -2, 5]

for n in numbers:
    if n > 0:
        print(f"{n} is positive")
    elif n == 0:
        print("Zero found")
    else:
        print(f"{n} is negative")
```

---

## 🚫 Common pitfalls

* Don’t modify a list while iterating over it — make a copy:

  ```python
  for x in list(mylist):  # safe
      ...
  ```
* Don’t use `while True:` unless you include a `break` condition.
* Don’t forget `:` — Python uses indentation to define blocks.
* Infinite loops usually mean you forgot to update your variable.

---

## 🔧 Practice ideas (pick one)

1. **File counter:** loop through all `.txt` files in a folder, count how many lines each has, and print totals.
2. **Filter numbers:** given a list of numbers, print only those divisible by 3.
3. **Word length check:** for each word in a list, print `"short"`, `"medium"`, or `"long"` using if/elif/else.


