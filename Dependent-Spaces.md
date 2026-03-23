<h1>Dependent Spaces</h1>

<p>Dependent spaces are one of harmonix's most distinctive features — but they are entirely optional. Every problem you can solve with a dependent space can also be solved with plain variables and a penalty term. This page explains what dependent spaces are, when they genuinely help, when they add unnecessary complexity, and how to decide which approach suits your problem.</p>

<hr>

<h2>What is a dependent space?</h2>

<p>In harmonix, every variable has three methods: <code>sample</code>, <code>filter</code>, and <code>neighbor</code>. By default the bounds of a variable are fixed numbers. A <strong>dependent variable</strong> is one whose bounds are callables — functions that receive the values already assigned to earlier variables in the same harmony:</p>

<pre><code class="language-python">space = DesignSpace()
space.add("h",  Continuous(0.30, 1.20))          # fixed bounds
space.add("bf", Continuous(lo=lambda ctx: ctx["h"] * 0.4,
                           hi=lambda ctx: ctx["h"] * 2.0))  # dependent bounds
</code></pre>

<p>Here <code>bf</code> can never be sampled, filtered, or pitch-adjusted outside the range <code>[0.4·h, 2.0·h]</code>. The constraint is not checked after the fact — it is structurally impossible to violate it. This is the core idea: <strong>infeasible values are excluded from the search space rather than penalized after evaluation.</strong></p>

<p>The same principle extends to catalogue-based variables like <code>ACIRebar</code> or <code>SteelSection</code>, where feasibility rules (ACI 318 reinforcement limits, standard section tables) are embedded inside <code>sample</code> and <code>filter</code> rather than handled in the objective function.</p>

<hr>

<h2>The dependency chain</h2>

<p>Variables are sampled in definition order. Each variable receives a <code>ctx</code> dict containing everything assigned before it. This means dependencies can be chained arbitrarily deeply:</p>

<pre><code class="language-python">space.add("d",   Continuous(0.40, 0.80))
space.add("tw",  Continuous(lo=lambda ctx: ctx["d"] / 50,
                            hi=lambda ctx: ctx["d"] / 10))
space.add("tf",  Continuous(lo=lambda ctx: ctx["tw"] * 1.2,
                            hi=lambda ctx: ctx["tw"] * 3.0))
</code></pre>

<p>In the benchmark Speed Reducer problem, a chain of eleven constraints — <code>m → l₁ → z → d₁ → d₂ → b</code> — was fully embedded this way. The result: the penalty term in every evaluated harmony was exactly 0.0.</p>

<hr>

<h2>Why dependent spaces can help — the core hypothesis</h2>

<p>The key insight is about <em>where</em> infeasible designs are eliminated.</p>

<p>In a <strong>penalty-based approach</strong>, the optimiser samples freely from the full hypercube and then discards or penalises infeasible designs after evaluating the objective. If a large fraction of the hypercube is infeasible, the algorithm spends most of its budget on designs it will never accept. Penalty cliffs also create artificial plateaus that can trap the search in suboptimal regions and cause premature convergence.</p>

<p>In a <strong>dependent space approach</strong>, infeasible designs are never generated in the first place. Every call to <code>sample</code>, <code>filter</code>, and <code>neighbor</code> produces a geometrically valid design. Each evaluation cycle processes a potentially useful solution rather than a broken one.</p>

<p>The hypothesis is therefore: <strong>the advantage is largest when the feasible region is a small, geometrically structured subset of the full variable domain, especially when constraints impose geometric relationships between variables</strong> — ratios, bounding relationships, catalogue membership, assembly laws. In those cases, eliminating infeasible designs at generation time concentrates the entire search budget on productive candidates.</p>

<p>The benchmark results support this. In the Robot Gripper problem, roughly 50% of naively sampled linkage configurations are geometrically unassemblable. The dependent space eliminates this entirely. In the Pressure Vessel and Spring Design problems — where constraints could be encoded analytically — the dependent space achieves deterministic convergence with zero variance across 50 independent runs, while the static penalty baseline shows standard deviations of 324 and 0.0014 respectively.</p>

<hr>

<h2>Benchmark evidence</h2>

<p>The following table summarises results from six classical engineering optimisation problems (30,000 iterations except Retaining Wall at 15,000; 50-run statistics from <code>STATISTICAL_REPORT.md</code>):</p>

<table>
<thead>
<tr>
<th>Problem</th>
<th>Penalty baseline (mean)</th>
<th>Dependent space (mean)</th>
<th>Improvement</th>
<th>Variance eliminated?</th>
</tr>
</thead>
<tbody>
<tr>
<td>Pressure Vessel</td>
<td>6,739</td>
<td><strong>5,804</strong></td>
<td>~14%</td>
<td>Yes (σ → 0.0)</td>
</tr>
<tr>
<td>Spring Design</td>
<td>0.01550</td>
<td><strong>0.01060</strong></td>
<td>~32%</td>
<td>Yes (σ → 0.0)</td>
</tr>
<tr>
<td>Speed Reducer</td>
<td>2996.355</td>
<td><strong>2996.348</strong></td>
<td>marginal</td>
<td>Yes (σ → 0.0)</td>
</tr>
<tr>
<td>Robot Gripper</td>
<td>100.0058</td>
<td><strong>100.0005</strong></td>
<td>~6× closer to optimum</td>
<td>Largely</td>
</tr>
<tr>
<td>Retaining Wall</td>
<td>208.67</td>
<td><strong>206.81</strong></td>
<td>~1% mean, 13% best-run</td>
<td>No</td>
</tr>
<tr>
<td>Welded Beam</td>
<td>2.650</td>
<td><strong>2.060</strong></td>
<td>~22%</td>
<td>No</td>
</tr>
</tbody>
</table>

<p>The problems where variance was eliminated to zero are precisely those where constraints were embedded fully analytically. The Welded Beam and Retaining Wall problems only partially embed constraints, and residual penalty terms continue to create stochastic variance.</p>

<hr>

<h2>When dependent spaces genuinely help</h2>

<p>Dependent spaces are most effective when one or more of the following applies:</p>

<p><strong>Geometric coupling between variables.</strong> If your design has variables related by physical ratios, assembly conditions, or dimensional constraints (e.g. <code>h/b</code> ratios in beams, linkage closure conditions in mechanisms, reinforcement spacing rules), these translate naturally into dependent bounds.</p>

<p><strong>Catalogue-constrained variables.</strong> When a variable must be chosen from a discrete set that is itself filtered by other variables (e.g. a rebar arrangement that depends on the effective depth and concrete grade), encoding this filter inside the variable is cleaner and more efficient than a penalty.</p>

<p><strong>High infeasibility rate in the unconstrained space.</strong> If you know from domain experience that a large fraction of random designs are infeasible, a dependent space directly addresses this waste.</p>

<p><strong>Convergence quality matters more than speed.</strong> The Pressure Vessel and Speed Reducer benchmarks show that full constraint embedding can reduce the iteration count needed to converge by 3–13× compared to the penalty baseline, while also achieving better final cost.</p>

<hr>

<h2>When dependent spaces are unnecessary or counterproductive</h2>

<p>Dependent spaces are not always the right choice:</p>

<p><strong>When the feasible region is dense.</strong> If most randomly sampled designs already satisfy your constraints, the overhead of encoding dependencies into variables adds complexity without benefit.</p>

<p><strong>When constraints are non-geometric or discontinuous.</strong> Some constraints involve conditional logic, external simulation results, or properties that are not expressible as closed-form bounds. Trying to force these into <code>sample</code>/<code>filter</code> often produces fragile code that is harder to maintain than a clean penalty term.</p>

<p><strong>When constraints couple all variables bidirectionally.</strong> The dependency mechanism is sequential — variable <em>k</em> can only reference variables defined before it. Circular constraints (where A depends on B and B depends on A) cannot be directly embedded and must remain as penalties.</p>

<p><strong>When you just need a quick solution.</strong> For prototyping or simple problems, plain variables with a penalty term get you to a working optimiser in minutes. Dependent spaces require upfront domain analysis and more careful implementation.</p>

<p><strong>When constraint boundaries are dynamic or user-supplied at runtime.</strong> Fixed catalogue-based constraints encode elegantly; constraints that change between runs based on external inputs may be simpler to express as penalties.</p>

<hr>

<h2>harmonix is a general-purpose library</h2>

<p>Dependent spaces are an optional feature, not a requirement. The simplest possible harmonix problem uses no dependencies at all:</p>

<pre><code class="language-python">from harmonix import DesignSpace, Continuous, Integer, Minimization

space = DesignSpace()
space.add("x", Continuous(-5.0, 5.0))
space.add("y", Continuous(-5.0, 5.0))
space.add("n", Integer(1, 10))

def objective(h):
    fitness  = h["x"]**2 + h["y"]**2 + h["n"]
    penalty  = max(0.0, h["x"] + h["y"] - 3.0)   # x + y ≤ 3
    return fitness, penalty

result = Minimization(space, objective).optimize(max_iter=3000)
</code></pre>

<p>This is perfectly idiomatic harmonix. All of the library's features — bandwidth narrowing, checkpointing, evaluation cache, multi-objective, CSV logging — work identically whether or not you use dependent bounds. Dependent spaces are an <em>upgrade path</em> for users who want to push convergence quality further on domain-specific problems, not a gate that must be passed before using the library.</p>

<hr>

<h2>A practical decision guide</h2>

<p>Ask yourself these questions before reaching for a dependent space:</p>

<ol>
<li><strong>Can I write the constraint as a bound on one variable given the values of earlier variables?</strong> If yes, a dependent bound is natural.</li>
<li><strong>Does the constraint involve a catalogue or a physical feasibility check?</strong> If yes, consider a domain-specific variable type.</li>
<li><strong>Is infeasibility common in naive random sampling?</strong> Estimate the infeasibility rate. If it is above ~20%, a dependent space is likely to pay off.</li>
<li><strong>Is the constraint expression stable and testable?</strong> Embedded constraints need to be correct — they are never checked externally. If you are uncertain about the formula, start with a penalty (which can be verified independently) and migrate to a dependent space once the formula is validated.</li>
<li><strong>Does the constraint couple variables in both directions?</strong> If yes, the sequential dependency mechanism cannot help, and a penalty is the right tool.</li>
</ol>

<hr>

<h2>See also</h2>

<ul>
<li>[[Variable Types]] — <code>Continuous</code>, <code>Discrete</code>, <code>Integer</code>, <code>Categorical</code> and their callable-bound syntax</li>
<li>[[Engineering Spaces]] — <code>ACIRebar</code>, <code>SteelSection</code>, <code>ConcreteGrade</code>, <code>SoilSPT</code>, <code>SeismicZoneTBDY</code></li>
<li>[[Custom Variables]] — how to embed your own feasibility logic</li>
<li>[[Algorithm Background]] — Deb constraint handling and how the optimiser treats penalty &gt; 0</li>
</ul>