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
<p data-start="4462" data-end="4570"><strong data-start="4462" data-end="4484">Word length check:</strong> for each word in a list, print <code data-start="4516" data-end="4525">"short"</code>, <code data-start="4527" data-end="4537">"medium"</code>, or <code data-start="4542" data-end="4550">"long"</code> using if/elif/else.</p>
</li>
</ol>
<hr data-start="4572" data-end="4575">
<p data-start="4577" data-end="4714" data-is-last-node="" data-is-only-node="">Would you like me to turn one of those practice ideas (say, the <em data-start="4641" data-end="4655">file counter</em>) into a real, runnable mini-script with explanations next?</p><!--EndFragment-->
</body>
</html>