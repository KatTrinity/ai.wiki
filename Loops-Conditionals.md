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