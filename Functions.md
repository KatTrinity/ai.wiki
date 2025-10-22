# 🧩 **Lesson: Functions — Tiny Machines for Reuse**

---

## 🧠 The Mental Model

Think of a **function** as a **small machine**:

* You **feed it inputs** (called *parameters* or *arguments*),
* It **does work** inside (the *body*),
* And optionally **gives something back** (the *return value*).

A function helps you:

* **Avoid repeating yourself** (write once, use many times)
* **Organize logic** (group related steps)
* **Hide complexity** (black box behavior)
* **Test easier** (input → output = predictable)

---

## ⚙️ Basic Structure

```python
def function_name(parameters):
    """Docstring: short description of what it does."""
    # Do some work
    return result
```

**Example:**

```python
def greet(name):
    """Say hello to someone."""
    message = f"Hello, {name}!"
    return message
```

**Usage:**

```python
print(greet("Cali"))
# Output: Hello, Cali!
```

---

## 🧱 Parts of a Function

| Part           | What It Does           | Example                       |
| -------------- | ---------------------- | ----------------------------- |
| `def`          | defines a function     | `def greet(name):`            |
| `name`         | what you call it       | `greet`                       |
| `(parameters)` | placeholders for input | `(name)`                      |
| `:`            | starts the block       |                               |
| body           | the code inside        | `message = f"Hello, {name}!"` |
| `return`       | sends a value back     | `return message`              |

---

## 🧠 Why Functions Matter

Without functions:

```python
print("Hello, Cali!")
print("Hello, Kaelen!")
print("Hello, Lyra!")
```

With a function:

```python
def greet(name):
    print(f"Hello, {name}!")

for person in ["Cali", "Kaelen", "Lyra"]:
    greet(person)
```

Now it’s **reusable**, **clean**, and **changeable in one spot.**

---

## 🧩 Parameters vs Arguments

| Term          | Meaning                                  | Example            |
| ------------- | ---------------------------------------- | ------------------ |
| **Parameter** | variable name in the function definition | `def greet(name):` |
| **Argument**  | actual value you pass when calling       | `greet("Cali")`    |

> You define with **parameters**, and call with **arguments**.

---

## 🔄 Return vs Print

* `print()` just shows something on screen — useful for debugging.
* `return` gives data back to the caller — powerful for reuse.

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # 8
```

If you only print inside:

```python
def add(a, b):
    print(a + b)

x = add(5, 3)  # prints 8 but returns None
```

`x` becomes `None`, because you didn’t *return* anything.

---

## 🧰 Default Parameters

You can make parameters optional:

```python
def greet(name="friend"):
    print(f"Hello, {name}!")

greet("Cali")   # Hello, Cali!
greet()         # Hello, friend!
```

> Use **default arguments** when a common case should be easy.

---

## 🧩 Keyword Arguments

You can call functions by *naming* parameters:

```python
def power(base, exponent):
    return base ** exponent

print(power(2, 3))               # positional
print(power(exponent=3, base=2)) # keyword
```

---

## 🧠 Scope — Where Variables Live

Functions create their own **local scope**:

```python
x = 10

def show():
    x = 5  # local
    print("Inside:", x)

show()
print("Outside:", x)
```

✅ **Output:**

```
Inside: 5
Outside: 10
```

> Variables inside a function don’t leak out — they disappear when the function ends.
> If you need to modify an outer variable, you’d use `global` or `nonlocal`, but avoid those unless necessary.

---

## 🧪 Returning Multiple Values

Return several things at once:

```python
def min_max(values):
    return min(values), max(values)

low, high = min_max([3, 8, 1, 7])
print(low, high)  # 1 8
```

> Technically returns a **tuple** — Python just unpacks it.

---

## 🧱 Type Hints (for clarity)

Type hints help humans and IDEs — they don’t change runtime behavior:

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

---

## 🚫 Common Pitfalls

| Mistake                       | Why It’s a Problem        | Fix                                   |
| ----------------------------- | ------------------------- | ------------------------------------- |
| Printing instead of returning | Can’t reuse the result    | Use `return`                          |
| Forgetting `return`           | Implicitly returns `None` | Explicitly return something           |
| Relying on globals            | Hidden dependencies       | Pass data in/out via parameters       |
| Mutable defaults              | Shared state bug          | Use `None` pattern (`param=None`)     |
| Too many arguments            | Hard to use               | Use dataclasses, dicts, or named args |

---

## 🧠 When to Write a Function

Write one when you:

* Repeat the same logic more than twice
* Need to separate *steps* of a process
* Want to make something testable or reusable
* Want to give a block of code a meaningful name

---

## 💡 Practice Ideas

1. **Calculator:** Write `add(a, b)`, `subtract(a, b)`, and `multiply(a, b)`.
2. **Summarizer:** `summarize_list(nums)` → returns `(min, max, average)`.
3. **File greeter:** `def greet_files(folder):` → prints `"Hello, <filename>"` for each file.
4. **Smart greet:** Add a parameter `formal=False`:

   * If `True`: print `"Good evening, <name>."`
   * If `False`: print `"Hey, <name>!"`



