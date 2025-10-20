<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect. Let’s get into it — no buzzwords, no overcomplication.<br>
By the end of this, you’ll <em>see</em> how a Python script is structured, and why it’s shaped the way it is.</p>
<hr>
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