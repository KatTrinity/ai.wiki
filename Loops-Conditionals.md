<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect 👏 — loops and conditionals are the <em>muscles</em> of any script.<br>
If variables are the “nerves,” loops and conditionals are what make your program actually move and make decisions.</p>
<p>Let’s build this from the ground up — patterns first, then examples, then when to use which.</p>
<hr>
<h1>🧠 Lesson 3: Loops &amp; Conditionals</h1>
<p><em>(a.k.a. “How to repeat things and make choices.”)</em></p>
<hr>
<h2>⚙️ The Mental Model</h2>

Concept | Think of it as | Real world analogy
-- | -- | --
Conditional | A fork in the road | “If it’s raining, take an umbrella.”
Loop | A conveyor belt | “For every apple in the basket, wash it.”


<hr>
<h3>🧱 Combining loops + conditionals</h3>
<pre><code class="language-python">numbers = [3, 7, 0, -2, 5]

for n in numbers:
    if n &gt; 0:
        print(f"{n} is positive")
    elif n == 0:
        print("Zero found")
    else:
        print(f"{n} is negative")
</code></pre>
<hr>
<h2>🚫 Common pitfalls</h2>
<ul>
<li>
<p>Don’t modify a list while iterating over it — make a copy:</p>
<pre><code class="language-python">for x in list(mylist):  # safe
    ...
</code></pre>
</li>
<li>
<p>Don’t use <code inline="">while True:</code> unless you include a <code inline="">break</code> condition.</p>
</li>
<li>
<p>Don’t forget <code inline="">:</code> — Python uses indentation to define blocks.</p>
</li>
<li>
<p>Infinite loops usually mean you forgot to update your variable.</p>
</li>
</ul>
<hr>
<h2>🔧 Practice ideas (pick one)</h2>
<ol>
<li>
<p><strong>File counter:</strong> loop through all <code inline="">.txt</code> files in a folder, count how many lines each has, and print totals.</p>
</li>
<li>
<p><strong>Filter numbers:</strong> given a list of numbers, print only those divisible by 3.</p>
</li>
<li>
<p><strong>Word length check:</strong> for each word in a list, print <code inline="">"short"</code>, <code inline="">"medium"</code>, or <code inline="">"long"</code> using if/elif/else.</p>
</li>
</ol>
<hr>
<p>Would you like me to turn one of those practice ideas (say, the <em>file counter</em>) into a real, runnable mini-script with explanations next?</p></body></html><!--EndFragment-->
</body>
</html>