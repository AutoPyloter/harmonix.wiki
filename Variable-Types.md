<h1>Variable Types</h1>

<p>Every design variable in harmonix implements the same three-method contract. This page covers the four built-in primitive types — <code>Continuous</code>, <code>Discrete</code>, <code>Integer</code>, and <code>Categorical</code> — explains how callable bounds work, and describes what <code>sample</code>, <code>filter</code>, and <code>neighbor</code> actually do inside the optimiser loop.</p>

<p>Domain-specific types (<code>ACIRebar</code>, <code>SteelSection</code>, <code>ConcreteGrade</code>, etc.) follow the same contract and are covered in [[Engineering Spaces]].</p>

<hr>

<h2>The variable contract</h2>

<p>Every variable — whether built-in or custom — must implement exactly three methods:</p>

<table>
<thead>
<tr><th>Method</th><th>Signature</th><th>When the optimiser calls it</th></tr>
</thead>
<tbody>
<tr><td><code>sample(ctx)</code></td><td><code>→ value</code></td><td>During initialisation and when HMCR misses — draws a fresh random value from the full domain.</td></tr>
<tr><td><code>filter(candidates, ctx)</code></td><td><code>→ List[value]</code></td><td>During HMCR memory consideration — receives all values for this variable currently in the harmony memory and returns only those that are feasible given the current context.</td></tr>
<tr><td><code>neighbor(value, ctx)</code></td><td><code>→ value</code></td><td>During pitch adjustment (PAR step) — returns a value adjacent to <code>value</code> within the current domain. Must always return a feasible value.</td></tr>
</tbody>
</table>

<p>The <code>ctx</code> argument is a plain <code>dict</code> mapping the names of all variables defined <em>before</em> this one to their already-assigned values in the current harmony. Variables that have no dependencies simply ignore it. Variables with dependent bounds use it to resolve their bounds at call time.</p>

<p>One additional key, <code>ctx["__bw__"]</code>, is injected automatically by the optimiser and carries the current pitch-adjustment bandwidth (a float between <code>bw_min</code> and <code>bw_max</code>). <code>Continuous</code> reads this to scale its Gaussian perturbation step; all other built-in types ignore it.</p>

<hr>

<h2>Continuous</h2>

<p>Uniformly distributed real-valued variable over a closed interval <code>[lo, hi]</code>.</p>

<h3>Constructor</h3>

<pre><code class="language-python">Continuous(lo, hi)
</code></pre>

<p>Both <code>lo</code> and <code>hi</code> accept either a fixed <code>float</code> or a callable <code>lambda ctx: ...`</code>. Static bounds are validated at construction time; callable bounds are resolved each time the variable is called.</p>

<h3>Behaviour</h3>

<ul>
<li><strong>sample</strong> — returns <code>random.uniform(lo, hi)</code>.</li>
<li><strong>filter</strong> — keeps candidates satisfying <code>lo ≤ v ≤ hi</code>.</li>
<li><strong>neighbor</strong> — perturbs the value by a Gaussian step of size <code>bw × (hi − lo)</code>, then clamps to <code>[lo, hi]</code>. The bandwidth <code>bw</code> is read from <code>ctx["__bw__"]</code> and defaults to 0.05 if absent.</li>
</ul>

<h3>Examples</h3>

<pre><code class="language-python">from harmonix import DesignSpace, Continuous

space = DesignSpace()

# Fixed bounds
space.add("x", Continuous(-5.0, 5.0))

# One fixed bound, one dependent
space.add("h",  Continuous(0.30, 1.20))
space.add("bf", Continuous(lo=lambda ctx: ctx["h"] * 0.4,
                           hi=lambda ctx: ctx["h"] * 2.0))

# Both bounds dependent on the same earlier variable
space.add("d",  Continuous(0.40, 0.80))
space.add("tw", Continuous(lo=lambda ctx: ctx["d"] / 50,
                           hi=lambda ctx: ctx["d"] / 10))
</code></pre>

<h3>When to use</h3>
<p>Any real-valued design parameter — dimensions, angles, force magnitudes, stiffnesses. Use callable bounds whenever the valid range of a variable is physically constrained by another variable already in the space.</p>

<hr>

<h2>Discrete</h2>

<p>Variable taking values on a regular grid <code>{lo, lo+step, lo+2·step, …, hi}</code>. All three parameters may be fixed scalars or callables.</p>

<h3>Constructor</h3>

<pre><code class="language-python">Discrete(lo, step, hi)
</code></pre>

<h3>Behaviour</h3>

<ul>
<li><strong>sample</strong> — draws uniformly from the grid.</li>
<li><strong>filter</strong> — keeps candidates that fall on the grid within a tolerance of 1e-9 (guards against floating-point drift).</li>
<li><strong>neighbor</strong> — steps one position left or right on the grid. Bandwidth has no effect on <code>Discrete</code>.</li>
</ul>

<h3>Examples</h3>

<pre><code class="language-python">from harmonix import Discrete

# Thickness in 5 mm increments from 10 mm to 50 mm
space.add("t", Discrete(10.0, 5.0, 50.0))

# Spacing dependent on another variable
space.add("s", Discrete(lo=lambda ctx: ctx["d"] * 0.1,
                        step=0.05,
                        hi=lambda ctx: ctx["d"] * 0.5))
</code></pre>

<h3>When to use</h3>
<p>Parameters that must come from a regular grid — standard plate thicknesses, bolt spacings, mesh resolutions, any value that increments by a fixed amount. For integer steps of 1, use <code>Integer</code> instead.</p>

<hr>

<h2>Integer</h2>

<p>Integer-valued variable over the closed interval <code>{lo, lo+1, …, hi}</code>. A convenience wrapper around <code>Discrete(lo, 1, hi)</code> that returns and accepts <code>int</code> values rather than floats.</p>

<h3>Constructor</h3>

<pre><code class="language-python">Integer(lo, hi)
</code></pre>

<p>Both bounds accept fixed values or callables.</p>

<h3>Behaviour</h3>

<ul>
<li><strong>sample</strong> — returns <code>int(random.randint(lo, hi))</code>.</li>
<li><strong>filter</strong> — keeps integer candidates in <code>[lo, hi]</code>.</li>
<li><strong>neighbor</strong> — steps ±1, clamped to <code>[lo, hi]</code>.</li>
</ul>

<h3>Examples</h3>

<pre><code class="language-python">from harmonix import Integer

# Number of storeys
space.add("n_storeys", Integer(1, 20))

# Number of bolts — at least 4, at most dependent on available length
space.add("n_bolts", Integer(lo=4,
                             hi=lambda ctx: int(ctx["L"] / 0.05)))
</code></pre>

<h3>When to use</h3>
<p>Countable quantities — number of bars, storeys, load cases, grid points, iterations. Prefer <code>Integer</code> over <code>Discrete(lo, 1, hi)</code> for clarity.</p>

<hr>

<h2>Categorical</h2>

<p>Variable taking values from an unordered finite set of labels. There is no meaningful notion of adjacency for nominal data, so <code>neighbor</code> returns a different randomly chosen member of the set.</p>

<h3>Constructor</h3>

<pre><code class="language-python">Categorical(choices)
</code></pre>

<p><code>choices</code> is any sequence — list of strings, numbers, or any hashable objects. The set is fixed at construction time and does not support callable filtering.</p>

<h3>Behaviour</h3>

<ul>
<li><strong>sample</strong> — returns <code>random.choice(choices)</code>.</li>
<li><strong>filter</strong> — keeps candidates that appear in <code>choices</code>.</li>
<li><strong>neighbor</strong> — returns a uniformly random choice from <code>choices</code> excluding the current value (or the current value itself if it is the only option).</li>
</ul>

<h3>Examples</h3>

<pre><code class="language-python">from harmonix import Categorical

# Steel grade selection
space.add("grade", Categorical(["S235", "S275", "S355", "S420"]))

# Structural system type
space.add("system", Categorical(["moment_frame", "braced_frame", "shear_wall"]))

# Numeric labels are fine too
space.add("config", Categorical([1, 2, 4, 8]))
</code></pre>

<h3>When to use</h3>
<p>Nominal choices with no natural ordering — material grades, cross-section families, load combinations, configuration flags. If there <em>is</em> a natural ordering (e.g. concrete grades C25 → C30 → C35), consider <code>ConcreteGrade</code> or a <code>Discrete</code> index instead, so that <code>neighbor</code> can explore meaningfully.</p>

<hr>

<h2>Callable bounds in depth</h2>

<p>Any bound parameter of <code>Continuous</code>, <code>Discrete</code>, or <code>Integer</code> can be replaced with a callable that accepts <code>ctx</code> and returns a number. This is the mechanism that makes dependent spaces possible.</p>

<pre><code class="language-python">space.add("h",   Continuous(0.30, 1.20))
space.add("b",   Continuous(lo=lambda ctx: ctx["h"] * 0.3,
                            hi=lambda ctx: ctx["h"] * 1.0))
space.add("tw",  Continuous(lo=lambda ctx: ctx["b"] / 30,
                            hi=lambda ctx: ctx["b"] / 10))
space.add("n",   Integer(lo=4,
                         hi=lambda ctx: max(4, int(ctx["b"] * 1000 / 80))))
</code></pre>

<p>A few things to keep in mind:</p>

<ul>
<li><strong>Order matters.</strong> Variables are sampled in definition order. A callable can only reference variables defined <em>before</em> it. Referencing a variable defined later will raise a <code>KeyError</code> at runtime.</li>
<li><strong>The callable is called every time.</strong> <code>sample</code>, <code>filter</code>, and <code>neighbor</code> each call the bound callable independently. Keep the expression lightweight — avoid expensive lookups inside bounds lambdas.</li>
<li><strong>Validation is deferred.</strong> Static bounds (<code>lo &gt; hi</code>) are caught at construction. Callable bounds are only checked when the variable is actually called; an invalid bound at runtime (e.g. <code>lo &gt; hi</code> due to an unusual context) will raise a <code>ValueError</code>.</li>
<li><strong>Circular dependencies are not supported.</strong> If variable A's bounds depend on B and B's bounds depend on A, you cannot encode both as dependent bounds. Encode one direction as a dependent bound and handle the other with a penalty term.</li>
</ul>

<hr>

<h2>Which type should I use?</h2>

<table>
<thead>
<tr><th>Your parameter is…</th><th>Use</th></tr>
</thead>
<tbody>
<tr><td>A real number in a range</td><td><code>Continuous</code></td></tr>
<tr><td>A real number on a fixed grid (e.g. 5 mm steps)</td><td><code>Discrete</code></td></tr>
<tr><td>A whole number count</td><td><code>Integer</code></td></tr>
<tr><td>A label from an unordered set</td><td><code>Categorical</code></td></tr>
<tr><td>A standard steel section (IPE, HEA, HEB, W)</td><td><code>SteelSection</code></td></tr>
<tr><td>An ACI 318 rebar arrangement</td><td><code>ACIRebar</code> / <code>ACIDoubleRebar</code></td></tr>
<tr><td>An EN 206 concrete grade</td><td><code>ConcreteGrade</code></td></tr>
<tr><td>An SPT-N soil profile class</td><td><code>SoilSPT</code></td></tr>
<tr><td>A TBDY 2018 seismic zone</td><td><code>SeismicZoneTBDY</code></td></tr>
<tr><td>Something domain-specific not listed above</td><td>[[Custom Variables]]</td></tr>
</tbody>
</table>

<hr>

<h2>See also</h2>

<ul>
<li>[[Dependent Spaces]] — when and why to use callable bounds, benchmark evidence</li>
<li>[[Engineering Spaces]] — domain-specific variable types with built-in feasibility rules</li>
<li>[[Custom Variables]] — subclassing <code>Variable</code>, the factory function, and the plugin registry</li>
<li>[[Optimizer Parameters]] — how <code>hmcr</code>, <code>par</code>, <code>bw_max</code>, and <code>bw_min</code> interact with <code>sample</code>, <code>filter</code>, and <code>neighbor</code></li>
</ul>