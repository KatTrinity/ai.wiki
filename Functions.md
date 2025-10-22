<html>
<body>
<!--StartFragment--><html><head></head><body><p>Got it ✅ — here’s your <strong>GitHub-Wiki-safe version</strong> of the <em>Functions</em> lesson, formatted in that “YAML-style” layout with section dividers, headers, and clean code fences that won’t break.<br>
You can copy-paste this whole thing directly into your wiki.</p>
<hr>
<h1>🧩 Lesson: Functions — Tiny Machines for Reuse</h1>
<hr>
<h3>🧠 1. The Mental Model</h3>
<p>Think of a <strong>function</strong> as a <strong>small machine</strong>:</p>
<ul>
<li>
<p>You <strong>feed it inputs</strong> (called <em>parameters</em> or <em>arguments</em>),</p>
</li>
<li>
<p>It <strong>does work</strong> inside (the <em>body</em>),</p>
</li>
<li>
<p>And optionally <strong>gives something back</strong> (the <em>return value</em>).</p>
</li>
</ul>
<p><strong>Functions help you:</strong></p>
<ul>
<li>
<p>Avoid repeating yourself</p>
</li>
<li>
<p>Organize logic</p>
</li>
<li>
<p>Hide complexity</p>
</li>
<li>
<p>Test easier (predictable input → output)</p>
</li>
</ul>
<hr>
<h3>⚙️ 2. Basic Structure</h3>
<pre><code>def function_name(parameters):
    """Docstring: short description of what it does."""
    # Do some work
    return result
</code></pre>
<p><strong>Example</strong></p>
<pre><code>def greet(name):
    """Say hello to someone."""
    message = f"Hello, {name}!"
    return message
</code></pre>
<p><strong>Usage</strong></p>
<pre><code>print(greet("Cali"))
# Output: Hello, Cali!
</code></pre>
<hr>
<h3>🧱 3. Parts of a Function</h3>

Part | What It Does | Example
-- | -- | --
def | defines a function | def greet(name):
name | what you call it | greet
(parameters) | placeholders for input | (name)
: | starts the block |  
body | the code inside | message = f"Hello, {name}!"
return | sends a value back | return message

### 🧠 4. Why Functions Matter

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

Now it’s reusable, clean, and changeable in one spot.

<html>
<body>
<!--StartFragment--><h3 data-start="1763" data-end="1796">🧩 5. Parameters vs Arguments</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Term | Meaning | Example
-- | -- | --
Parameter | variable name in the function definition | def greet(name):
Argument | actual value you pass when calling | greet("Cali")

</div></div>
<blockquote data-start="2012" data-end="2074">
<p data-start="2014" data-end="2074">You define with <strong data-start="2030" data-end="2044">parameters</strong>, and call with <strong data-start="2060" data-end="2073">arguments</strong>.</p>
</blockquote>
<!--EndFragment-->
</body>
</html>

### 🔄 6. Return vs Print

print() shows text — good for debugging.

return sends data back — good for logic.

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # 8
```

If you only print:

def add(a, b):
    print(a + b)

x = add(5, 3)  # prints 8 but returns None


x becomes None, because nothing was returned.

###  🧰 7. Default Parameters

Make parameters optional:

def greet(name="friend"):
    print(f"Hello, {name}!")

greet("Cali")   # Hello, Cali!
greet()         # Hello, friend!

### 🧩 8. Keyword Arguments

You can call functions by naming parameters:

def power(base, exponent):
    return base ** exponent

print(power(2, 3))               # positional
print(power(exponent=3, base=2)) # keyword

### 🧠 9. Scope — Where Variables Live

Functions create their own local scope:

x = 10

def show():
    x = 5  # local
    print("Inside:", x)

show()
print("Outside:", x)


✅ Output

Inside: 5
Outside: 10


Variables inside a function don’t leak out.
Use global or nonlocal only when absolutely needed.
Use defaults when a common case should be easy.

### 🧪 10. Returning Multiple Values

Return several things at once:

def min_max(values):
    return min(values), max(values)

low, high = min_max([3, 8, 1, 7])
print(low, high)  # 1 8


Returns a tuple — Python just unpacks it.

### 🧱 11. Type Hints (for clarity)

Type hints help humans and IDEs:

def greet(name: str) -> str:
    return f"Hello, {name}!"
<html>
<body>
<!--StartFragment--><h3 data-start="3637" data-end="3663">🚫 12. Common Pitfalls</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Mistake | Why It’s a Problem | Fix
-- | -- | --
Printing instead of returning | Can’t reuse the result | Use return
Forgetting return | Implicitly returns None | Explicitly return something
Relying on globals | Hidden dependencies | Pass data via parameters
Mutable defaults | Shared state bug | Use None pattern (param=None)
Too many arguments | Hard to use | Use dataclasses, dicts, or named args

</div></div>
<!--EndFragment-->
</body>
</html>
<hr>
<h3>🧠 13. When to Write a Function</h3>
<p>Write one when you:</p>
<ul>
<li>
<p>Repeat the same logic more than twice</p>
</li>
<li>
<p>Need to separate steps of a process</p>
</li>
<li>
<p>Want testable or reusable code</p>
</li>
<li>
<p>Want to give a block of code a clear name</p>
</li>
</ul>
<hr>
<h3>💡 14. Practice Ideas</h3>
<ol>
<li>
<p><strong>Calculator</strong> — Write <code inline="">add(a, b)</code>, <code inline="">subtract(a, b)</code>, and <code inline="">multiply(a, b)</code>.</p>
</li>
<li>
<p><strong>Summarizer</strong> — <code inline="">summarize_list(nums)</code> → returns <code inline="">(min, max, average)</code>.</p>
</li>
<li>
<p><strong>File Greeter</strong> — <code inline="">def greet_files(folder):</code> → prints <code inline="">"Hello, &lt;filename&gt;"</code> for each file.</p>
</li>
<li>
<p><strong>Smart Greet</strong> — add <code inline="">formal=False</code>:</p>
<ul>
<li>
<p>If <code inline="">True</code>: print <code inline="">"Good evening, &lt;name&gt;."</code></p>
</li>
<li>
<p>If <code inline="">False</code>: print <code inline="">"Hey, &lt;name&gt;!"</code></p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>✅ GitHub Wiki Tips</h3>
<ul>
<li>
<p>Use three backticks ````` (no language tag).</p>
</li>
<li>
<p>Leave one blank line before and after every code block.</p>
</li>
<li>
<p>Keep each code block under ~50 lines.</p>
</li>
<li>
<p>Re-type any stray quotes or pipes (<code inline="">|</code>) if formatting stops.</p>
</li>
<li>
<p>Paste in <strong>plain text</strong> mode to remove invisible characters.</p>
</li>
</ul>
<hr>
<p>Would you like me to format your <strong>Loops &amp; Conditionals</strong> lesson the same way next so all your GitHub Wiki pages match?</p></body></html><!--EndFragment-->
</body>
</html>
