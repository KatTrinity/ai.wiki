<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s the full lesson reformatted cleanly as a <strong>Markdown cheat sheet</strong>, ready to drop into a wiki, repo, or study notes file:</p>
<hr>
<h1>🧩 <strong>Lesson: Functions — Tiny Machines for Reuse</strong></h1>
<hr>
<h2>🧠 The Mental Model</h2>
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
<p>A function helps you:</p>
<ul>
<li>
<p><strong>Avoid repeating yourself</strong> (write once, use many times)</p>
</li>
<li>
<p><strong>Organize logic</strong> (group related steps)</p>
</li>
<li>
<p><strong>Hide complexity</strong> (black box behavior)</p>
</li>
<li>
<p><strong>Test easier</strong> (input → output = predictable)</p>
</li>
</ul>
<hr>
<h2>⚙️ Basic Structure</h2>
<pre><code class="language-python">def function_name(parameters):
    """Docstring: short description of what it does."""
    # Do some work
    return result
</code></pre>
<p><strong>Example:</strong></p>
<pre><code class="language-python">def greet(name):
    """Say hello to someone."""
    message = f"Hello, {name}!"
    return message
</code></pre>
<p><strong>Usage:</strong></p>
<pre><code class="language-python">print(greet("Cali"))
# Output: Hello, Cali!
</code></pre>
<hr>
<h2>🧱 Parts of a Function</h2>

Part | What It Does | Example
-- | -- | --
def | defines a function | def greet(name):
name | what you call it | greet
(parameters) | placeholders for input | (name)
: | starts the block |  
body | the code inside | message = f"Hello, {name}!"
return | sends a value back | return message

🧠 Why Functions Matter

Without functions:

print("Hello, Cali!")
print("Hello, Kaelen!")
print("Hello, Lyra!")


With a function:

def greet(name):
    print(f"Hello, {name}!")

for person in ["Cali", "Kaelen", "Lyra"]:
    greet(person)


Now it’s reusable, clean, and changeable in one spot.
<html>
<body>
<!--StartFragment--><hr data-start="1752" data-end="1755">
<h2 data-start="1757" data-end="1786">🧩 Parameters vs Arguments</h2>

</div></div>
<blockquote data-start="2003" data-end="2065">
<p data-start="2005" data-end="2065">You define with <strong data-start="2021" data-end="2035">parameters</strong>, and call with <strong data-start="2051" data-end="2064">arguments</strong>.</p>
</blockquote>
<!--EndFragment-->
</body>
</html>

<!--StartFragment--><div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
<🧩 Parameters vs Arguments>
Term | Meaning | Example
-- | -- | --
Parameter | variable name in the function definition | def greet(name):
Argument | actual value you pass when calling | greet("Cali")

</div></div>
<blockquote data-start="2003" data-end="2065">
<p data-start="2005" data-end="2065">You define with <strong data-start="2021" data-end="2035">parameters</strong>, and call with <strong data-start="2051" data-end="2064">arguments</strong>.</p>
</blockquote>
<hr data-start="2067" data-end="2070">
<h2 data-start="2072" data-end="2093">🔄 Return vs Print</h2>
<ul data-start="2095" data-end="2224">
<li data-start="2095" data-end="2161">
<p data-start="2097" data-end="2161"><code data-start="2097" data-end="2106">print()</code> just shows something on screen — useful for debugging.</p>
</li>
<li data-start="2162" data-end="2224">
<p data-start="2164" data-end="2224"><code data-start="2164" data-end="2172">return</code> gives data back to the caller — powerful for reuse.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="2226" data-end="2310"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">add</span></span><span>(</span><span><span class="hljs-params">a, b</span></span><span>):
    </span><span><span class="hljs-keyword">return</span></span><span> a + b

result = add(</span><span><span class="hljs-number">5</span></span><span>, </span><span><span class="hljs-number">3</span></span><span>)
</span><span><span class="hljs-built_in">print</span></span><span>(result)  </span><span><span class="hljs-comment"># 8</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2312" data-end="2337">If you only print inside:</p>
<pre class="overflow-visible!" data-start="2338" data-end="2427"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">add</span></span><span>(</span><span><span class="hljs-params">a, b</span></span><span>):
    </span><span><span class="hljs-built_in">print</span></span><span>(a + b)

x = add(</span><span><span class="hljs-number">5</span></span><span>, </span><span><span class="hljs-number">3</span></span><span>)  </span><span><span class="hljs-comment"># prints 8 but returns None</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2428" data-end="2485"><code data-start="2428" data-end="2431">x</code> becomes <code data-start="2440" data-end="2446">None</code>, because you didn’t <em data-start="2467" data-end="2475">return</em> anything.</p>
<hr data-start="2487" data-end="2490">
<h2 data-start="2492" data-end="2516">🧰 Default Parameters</h2><!--EndFragment-->
</body>
</html>

<hr>
<h2>🧠 When to Write a Function</h2>
<p>Write one when you:</p>
<ul>
<li>
<p>Repeat the same logic more than twice</p>
</li>
<li>
<p>Need to separate <em>steps</em> of a process</p>
</li>
<li>
<p>Want to make something testable or reusable</p>
</li>
<li>
<p>Want to give a block of code a meaningful name</p>
</li>
</ul>
<hr>
<h2>💡 Practice Ideas</h2>
<ol>
<li>
<p><strong>Calculator:</strong> Write <code inline="">add(a, b)</code>, <code inline="">subtract(a, b)</code>, and <code inline="">multiply(a, b)</code>.</p>
</li>
<li>
<p><strong>Summarizer:</strong> <code inline="">summarize_list(nums)</code> → returns <code inline="">(min, max, average)</code>.</p>
</li>
<li>
<p><strong>File greeter:</strong> <code inline="">def greet_files(folder):</code> → prints <code inline="">"Hello, &lt;filename&gt;"</code> for each file.</p>
</li>
<li>
<p><strong>Smart greet:</strong> Add a parameter <code inline="">formal=False</code>:</p>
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
<p>Would you like me to make a <strong>follow-up Markdown page</strong> on how functions work <em>together</em> (e.g. <code inline="">main()</code> calling helpers, arguments flowing between them, and organizing code across files)?</p></body></html><!--EndFragment-->
</body>
</html>


---

### 3. **Invisible characters (copied from rich text)**
If you copied from ChatGPT or another editor, there might be **non-breaking spaces** or **invisible unicode characters** around the backticks or pipes (`|`).  
GitHub silently stops rendering when it hits one.

✅ **Fix:**  
Open the file in a plain-text editor (like VS Code → “Reopen with Encoding → UTF-8”)  
and retype the backticks and any strange spaces around tables or code fences.

---

### 4. **Table formatting errors**
GitHub Wikis reject tables if there’s a missing pipe `|` or uneven column count.

✅ **Fix:**  
Make sure every row in the function parts or pitfalls tables has the same number of columns.

---

### 5. **File size / hidden cut-off**
Very rarely, long wiki edits time out or truncate if you paste a huge chunk directly in the browser editor.

✅ **Fix:**  
Try editing via **GitHub Desktop** or clone your wiki locally,  
then paste and commit through your editor.

---

## 🧰 Quick Diagnostic
To find the issue fast:
1. Copy everything into [dillinger.io](https://dillinger.io/) or VS Code Markdown preview.  
   → See where the preview *stops rendering*.  
2. The last good section before the break = where a code fence or table is malformed.

---

## ⚙️ Easiest Fix for GitHub Wiki
If you just want a “works every time” version:
- Replace all ```python with ``` (no language hint).  
- Leave one blank line between every code block.  
- Keep each code block under ~50 lines.  

So it would look like this:
```markdown
