<html>
<body>
<!--StartFragment--><h1 data-start="288" data-end="325">🧠 Lesson 3: Loops &amp; Conditionals</h1>
<p data-start="326" data-end="377"><em data-start="326" data-end="377">(a.k.a. “How to repeat things and make choices.”)</em></p>
<hr data-start="379" data-end="382">
<h2 data-start="384" data-end="406">⚙️ The Mental Model</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Concept | Think of it as | Real world analogy
-- | -- | --
Conditional | A fork in the road | “If it’s raining, take an umbrella.”
Loop | A conveyor belt | “For every apple in the basket, wash it.”

</div></div>
<hr data-start="665" data-end="668">
<h2 data-start="670" data-end="707">🔀 Conditionals (if / elif / else)</h2>
<h3 data-start="709" data-end="719">Syntax</h3>
<pre class="overflow-visible!" data-start="720" data-end="873"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">if</span></span><span> condition:
    </span><span><span class="hljs-comment"># run this block</span></span><span>
</span><span><span class="hljs-keyword">elif</span></span><span> other_condition:
    </span><span><span class="hljs-comment"># run this if the first was false</span></span><span>
</span><span><span class="hljs-keyword">else</span></span><span>:
    </span><span><span class="hljs-comment"># run this if nothing else matched</span></span><span>
</span></span></code></div></div></pre>
<p data-start="875" data-end="943">Python reads top to bottom, runs only the <strong data-start="917" data-end="926">first</strong> matching branch.</p>
<h3 data-start="945" data-end="956">Example</h3>
<pre class="overflow-visible!" data-start="957" data-end="1089"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>temp = </span><span><span class="hljs-number">75</span></span><span>

</span><span><span class="hljs-keyword">if</span></span><span> temp &gt; </span><span><span class="hljs-number">90</span></span><span>:
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Too hot!"</span></span><span>)
</span><span><span class="hljs-keyword">elif</span></span><span> temp &gt; </span><span><span class="hljs-number">60</span></span><span>:
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Nice weather."</span></span><span>)
</span><span><span class="hljs-keyword">else</span></span><span>:
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Too cold!"</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="1091" data-end="1102">✅ Output:</p>
<pre class="overflow-visible!" data-start="1103" data-end="1124"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">Nice</span></span><span> weather.
</span></span></code></div></div></pre>
<hr data-start="1126" data-end="1129">
<h3 data-start="1131" data-end="1158">🧩 Truthiness shortcuts</h3><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><p data-start="1159" data-end="1219">Python treats values as <strong data-start="1183" data-end="1191">True</strong> or <strong data-start="1195" data-end="1204">False</strong> automatically.</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Value | Truthy or Falsey?
-- | --
0, 0.0, '', [], {}, None | False
Anything else | True

</div></div>
<p data-start="1357" data-end="1374">So you can write:</p>
<pre class="overflow-visible!" data-start="1375" data-end="1435"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">if</span></span><span> </span><span><span class="hljs-keyword">not</span></span><span> items:
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Nothing to process."</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="1436" data-end="1470">instead of <code data-start="1447" data-end="1468">if len(items) == 0:</code></p>
<hr data-start="1472" data-end="1475">
<h3 data-start="1477" data-end="1500">🧠 When to use <code data-start="1496" data-end="1500">if</code></h3>
<p data-start="1501" data-end="1567">Use it when your code must <strong data-start="1528" data-end="1545">choose a path</strong> based on a condition:</p>
<ul data-start="1568" data-end="1683">
<li data-start="1568" data-end="1584">
<p data-start="1570" data-end="1584">validate input</p>
</li>
<li data-start="1585" data-end="1609">
<p data-start="1587" data-end="1609">decide between options</p>
</li>
<li data-start="1610" data-end="1642">
<p data-start="1612" data-end="1642">handle “empty vs filled” cases</p>
</li>
<li data-start="1643" data-end="1683">
<p data-start="1645" data-end="1683">error handling (<code data-start="1661" data-end="1682">if not file_exists:</code>)</p>
</li>
</ul>
<hr data-start="1685" data-end="1688">
<h2 data-start="1690" data-end="1715">🔁 Loops (for / while)</h2>
<h3 data-start="1717" data-end="1757"><code data-start="1721" data-end="1726">for</code> loops — iterate over something</h3>
<p data-start="1759" data-end="1767">Pattern:</p>
<pre class="overflow-visible!" data-start="1768" data-end="1832"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">for</span></span><span> item </span><span><span class="hljs-keyword">in</span></span><span> iterable:
    </span><span><span class="hljs-comment"># do something with item</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1834" data-end="1842">Example:</p>
<pre class="overflow-visible!" data-start="1843" data-end="1943"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>fruits = [</span><span><span class="hljs-string">"apple"</span></span><span>, </span><span><span class="hljs-string">"banana"</span></span><span>, </span><span><span class="hljs-string">"cherry"</span></span><span>]

</span><span><span class="hljs-keyword">for</span></span><span> fruit </span><span><span class="hljs-keyword">in</span></span><span> fruits:
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"Eat <span class="hljs-subst">{fruit}</span></span></span><span>")
</span></span></code></div></div></pre>
<p data-start="1945" data-end="1954">✅ Output:</p>
<pre class="overflow-visible!" data-start="1955" data-end="1994"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">Eat</span></span><span> apple
Eat banana
Eat cherry
</span></span></code></div></div></pre>
<hr data-start="1996" data-end="1999">
<h3 data-start="2001" data-end="2050"><code data-start="2005" data-end="2012">while</code> loops — repeat until condition breaks</h3><!--EndFragment-->
</body>
</html>
Pattern:

while condition:
    # do something


Example:

count = 0
while count < 3:
    print("Counting:", count)
    count += 1


✅ Output:

Counting: 0
Counting: 1
Counting: 2


Use while when you don’t know how many times yet — you loop until a state changes.  
🔄 Loop helpers
break

Exit the loop early.

for num in [1, 2, 3, 99, 5]:
    if num == 99:
        break
    print(num)
# prints 1 2 3

continue

Skip to next iteration.

for num in range(5):
    if num == 2:
        continue
    print(num)
# prints 0 1 3 4

else after a loop

Executes if the loop didn’t break.

for n in [1, 2, 3]:
    if n == 5:
        break
else:
    print("Never found 5")

🧩 Handy for patterns
Looping with index
for i, name in enumerate(["Cali", "Kaelen", "Lyra"], start=1):
    print(i, name)

Looping over dicts
people = {"Cali": "necromancer", "Kaelen": "valkyrie"}
for name, role in people.items():
    print(name, "is a", role)

Looping over files in a folder
from pathlib import Path

for path in Path("input").glob("*.txt"):
    print("Found:", path.name)

🧠 When to use which loop
<html>
<body>
<!--StartFragment--><div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Task | Use
-- | --
You know the collection (list, dict, file lines) | for
You don’t know how long it’ll take (until condition) | while
You just need to repeat N times | for _ in range(N)
You’re scanning until something found | for + break
You’re waiting for state to change | while

</div></div>
<hr data-start="3642" data-end="3645">
<h3 data-start="3647" data-end="3684">🧱 Combining loops + conditionals</h3>
<pre class="overflow-visible!" data-start="3685" data-end="3881"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>numbers = [</span><span><span class="hljs-number">3</span></span><span>, </span><span><span class="hljs-number">7</span></span><span>, </span><span><span class="hljs-number">0</span></span><span>, -</span><span><span class="hljs-number">2</span></span><span>, </span><span><span class="hljs-number">5</span></span><span>]

</span><span><span class="hljs-keyword">for</span></span><span> n </span><span><span class="hljs-keyword">in</span></span><span> numbers:
    </span><span><span class="hljs-keyword">if</span></span><span> n &gt; </span><span><span class="hljs-number">0</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"<span class="hljs-subst">{n}</span></span></span><span> is positive")
    </span><span><span class="hljs-keyword">elif</span></span><span> n == </span><span><span class="hljs-number">0</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Zero found"</span></span><span>)
    </span><span><span class="hljs-keyword">else</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"<span class="hljs-subst">{n}</span></span></span><span> is negative")
</span></span></code></div></div></pre>
<hr data-start="3883" data-end="3886">
<h2 data-start="3888" data-end="3909">🚫 Common pitfalls</h2>
<ul data-start="3910" data-end="4226">
<li data-start="3910" data-end="4031">
<p data-start="3912" data-end="3970">Don’t modify a list while iterating over it — make a copy:</p>
<pre class="overflow-visible!" data-start="3973" data-end="4031"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">for</span></span><span> x </span><span><span class="hljs-keyword">in</span></span><span> </span><span><span class="hljs-built_in">list</span></span><span>(mylist):  </span><span><span class="hljs-comment"># safe</span></span><span>
    ...
</span></span></code></div></div></pre>
</li>
<li data-start="4032" data-end="4097">
<p data-start="4034" data-end="4097">Don’t use <code data-start="4044" data-end="4057">while True:</code> unless you include a <code data-start="4079" data-end="4086">break</code> condition.</p>
</li>
<li data-start="4098" data-end="4160">
<p data-start="4100" data-end="4160">Don’t forget <code data-start="4113" data-end="4116">:</code> — Python uses indentation to define blocks.</p>
</li>
<li data-start="4161" data-end="4226">
<p data-start="4163" data-end="4226">Infinite loops usually mean you forgot to update your variable.</p>
</li>
</ul>
<hr data-start="4228" data-end="4231">
<h2 data-start="4233" data-end="4264">🔧 Practice ideas (pick one)</h2>
<ol data-start="4265" data-end="4570">
<li data-start="4265" data-end="4377">
<p data-start="4268" data-end="4377"><strong data-start="4268" data-end="4285">File counter:</strong> loop through all <code data-start="4303" data-end="4309">.txt</code> files in a folder, count how many lines each has, and print totals.</p>
</li>
<li data-start="4378" data-end="4458">
<p data-start="4381" data-end="4458"><strong data-start="4381" data-end="4400">Filter numbers:</strong> given a list of numbers, print only those divisible by 3.</p>
</li>
<li data-start="4459" data-end="4570">
<p data-start="4462" data-end="4570"><strong data-start="4462" data-end="4484">Word length check:</strong> for each word in a list, print <code data-start="4516" data-end="4525">"short"</code>, <code data-start="4527" data-end="4537">"medium"</code>, or <code data-start="4542" data-end="4550">"long"</code> using if/elif/else.</p></li></ol><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Task | Use
-- | --
You know the collection (list, dict, file lines) | for
You don’t know how long it’ll take (until condition) | while
You just need to repeat N times | for _ in range(N)
You’re scanning until something found | for + break
You’re waiting for state to change | while

</div></div>
<hr data-start="3642" data-end="3645">
<h3 data-start="3647" data-end="3684">🧱 Combining loops + conditionals</h3>
<pre class="overflow-visible!" data-start="3685" data-end="3881"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>numbers = [</span><span><span class="hljs-number">3</span></span><span>, </span><span><span class="hljs-number">7</span></span><span>, </span><span><span class="hljs-number">0</span></span><span>, -</span><span><span class="hljs-number">2</span></span><span>, </span><span><span class="hljs-number">5</span></span><span>]

</span><span><span class="hljs-keyword">for</span></span><span> n </span><span><span class="hljs-keyword">in</span></span><span> numbers:
    </span><span><span class="hljs-keyword">if</span></span><span> n &gt; </span><span><span class="hljs-number">0</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"<span class="hljs-subst">{n}</span></span></span><span> is positive")
    </span><span><span class="hljs-keyword">elif</span></span><span> n == </span><span><span class="hljs-number">0</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Zero found"</span></span><span>)
    </span><span><span class="hljs-keyword">else</span></span><span>:
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">f"<span class="hljs-subst">{n}</span></span></span><span> is negative")
</span></span></code></div></div></pre>
<hr data-start="3883" data-end="3886">
<h2 data-start="3888" data-end="3909">🚫 Common pitfalls</h2>
<ul data-start="3910" data-end="4226">
<li data-start="3910" data-end="4031">
<p data-start="3912" data-end="3970">Don’t modify a list while iterating over it — make a copy:</p>
<pre class="overflow-visible!" data-start="3973" data-end="4031"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">for</span></span><span> x </span><span><span class="hljs-keyword">in</span></span><span> </span><span><span class="hljs-built_in">list</span></span><span>(mylist):  </span><span><span class="hljs-comment"># safe</span></span><span>
    ...
</span></span></code></div></div></pre>
</li>
<li data-start="4032" data-end="4097">
<p data-start="4034" data-end="4097">Don’t use <code data-start="4044" data-end="4057">while True:</code> unless you include a <code data-start="4079" data-end="4086">break</code> condition.</p>
</li>
<li data-start="4098" data-end="4160">
<p data-start="4100" data-end="4160">Don’t forget <code data-start="4113" data-end="4116">:</code> — Python uses indentation to define blocks.</p>
</li>
<li data-start="4161" data-end="4226">
<p data-start="4163" data-end="4226">Infinite loops usually mean you forgot to update your variable.</p>
</li>
</ul>
<hr data-start="4228" data-end="4231">
<h2 data-start="4233" data-end="4264">🔧 Practice ideas (pick one)</h2>
<ol data-start="4265" data-end="4570">
<li data-start="4265" data-end="4377">
<p data-start="4268" data-end="4377"><strong data-start="4268" data-end="4285">File counter:</strong> loop through all <code data-start="4303" data-end="4309">.txt</code> files in a folder, count how many lines each has, and print totals.</p>
</li>
<li data-start="4378" data-end="4458">
<p data-start="4381" data-end="4458"><strong data-start="4381" data-end="4400">Filter numbers:</strong> given a list of numbers, print only those divisible by 3.</p>
</li>
<li data-start="4459" data-end="4570">
<p data-start="4462" data-end="4570"><strong data-start="4462" data-end="4484">Word length check:</strong> for each word in a list, print <code data-start="4516" data-end="4525">"short"</code>, <code data-start="4527" data-end="4537">"medium"</code>, or <code data-start="4542" data-end="4550">"long"</code> using if/elif/else.</p></li></ol><!--EndFragment-->
</body>
</html>