<h1>Advanced Features</h1>

<p>This page covers the optional features that sit on top of the core optimisation loop: dynamic bandwidth narrowing, crash recovery via checkpoints, evaluation caching, CSV logging, callback functions, and early stopping. All of these are configured through keyword arguments to <code>.optimize()</code> and have sensible defaults, so you can ignore them until you need them.</p>

<hr>

<h2>Bandwidth narrowing</h2>

<p>The pitch adjustment step in Harmony Search perturbs a continuous value by a small amount — the <em>bandwidth</em>. harmonix decays this bandwidth exponentially from <code>bw_max</code> at iteration 0 to <code>bw_min</code> at the final iteration, following:</p>

<pre><code>bw(t) = bw_max × exp(−ln(bw_max / bw_min) × t / T)
</code></pre>

<p>where <code>t</code> is the current iteration and <code>T</code> is <code>max_iter</code>. Early iterations explore broadly; late iterations converge precisely. Only <code>Continuous</code> variables are affected — <code>Discrete</code>, <code>Integer</code>, and <code>Categorical</code> variables always step by their natural unit regardless of bandwidth.</p>

<h3>Parameters</h3>

<table>
<thead>
<tr><th>Parameter</th><th>Default</th><th>Meaning</th></tr>
</thead>
<tbody>
<tr><td><code>bw_max</code></td><td><code>0.05</code></td><td>Initial bandwidth as a fraction of domain width. 0.05 = 5% of <code>hi − lo</code>.</td></tr>
<tr><td><code>bw_min</code></td><td><code>0.001</code></td><td>Final bandwidth. Must be ≤ <code>bw_max</code> and &gt; 0.</td></tr>
</tbody>
</table>

<pre><code class="language-python">result = Minimization(space, objective).optimize(
    max_iter = 10_000,
    bw_max   = 0.10,    # start wide — 10% of domain
    bw_min   = 0.0005,  # finish tight — 0.05% of domain
)
</code></pre>

<h3>Guidance</h3>

<ul>
<li>Set <code>bw_max == bw_min</code> to disable decay and use a constant bandwidth (original HS behaviour).</li>
<li>For large, rugged landscapes increase <code>bw_max</code> to 0.10–0.20 so early iterations can escape local optima.</li>
<li>For fine-grained convergence on smooth problems decrease <code>bw_min</code> to 0.0001 or lower.</li>
<li>Both values must be strictly positive. Passing zero raises a <code>ValueError</code>.</li>
</ul>

<hr>

<h2>Resume and checkpoints</h2>

<p>Long runs can be interrupted by crashes, time limits, or manual stops. harmonix saves the full harmony memory to a JSON file at regular intervals so a run can be continued exactly where it left off.</p>

<h3>Parameters</h3>

<table>
<thead>
<tr><th>Parameter</th><th>Default</th><th>Meaning</th></tr>
</thead>
<tbody>
<tr><td><code>checkpoint_path</code></td><td><code>None</code></td><td>Path to the JSON checkpoint file. Set this to enable checkpointing.</td></tr>
<tr><td><code>checkpoint_every</code></td><td><code>500</code></td><td>Save a checkpoint every this many iterations.</td></tr>
<tr><td><code>resume</code></td><td><code>"auto"</code></td><td>One of <code>"auto"</code>, <code>"new"</code>, or <code>"resume"</code> — see below.</td></tr>
</tbody>
</table>

<h3>The three resume modes</h3>

<table>
<thead>
<tr><th>Mode</th><th>Behaviour</th><th>When to use</th></tr>
</thead>
<tbody>
<tr><td><code>"auto"</code></td><td>Resumes if the checkpoint file exists and is non-empty; starts fresh otherwise.</td><td>Safe default for most situations — run the same script repeatedly without thinking about it.</td></tr>
<tr><td><code>"new"</code></td><td>Always starts fresh. Overwrites any existing checkpoint file.</td><td>When you want to guarantee a clean run regardless of previous state.</td></tr>
<tr><td><code>"resume"</code></td><td>Always resumes. Raises <code>FileNotFoundError</code> if the checkpoint does not exist.</td><td>When continuation is mandatory and a missing checkpoint should be an error, not a silent restart.</td></tr>
</tbody>
</table>

<pre><code class="language-python">result = Minimization(space, objective).optimize(
    max_iter         = 50_000,
    checkpoint_path  = "run.json",
    checkpoint_every = 1000,
    resume           = "auto",
)
</code></pre>

<h3>How it works</h3>

<p>The initial harmony memory is saved immediately at startup — before the first improvisation step. Even a run interrupted in the first few seconds can be resumed cleanly. Each subsequent checkpoint overwrites the previous one; only the latest state is kept.</p>

<p>The checkpoint file stores the complete harmony memory (all harmonies, fitness values, and penalties) and the last completed iteration index. It does not store the random state, so a resumed run will follow a different random trajectory — but from the same starting memory.</p>

<p>For <code>MultiObjective</code>, the Pareto archive is also serialised and restored alongside the harmony memory.</p>

<hr>

<h2>Evaluation cache</h2>

<p>When <code>use_cache=True</code>, harmonix wraps the objective function in an LRU cache. Identical harmonies — same variable values, same order — are never evaluated twice. The cached result is returned immediately.</p>

<h3>Parameters</h3>

<table>
<thead>
<tr><th>Parameter</th><th>Default</th><th>Meaning</th></tr>
</thead>
<tbody>
<tr><td><code>use_cache</code></td><td><code>False</code></td><td>Enable the evaluation cache.</td></tr>
<tr><td><code>cache_maxsize</code></td><td><code>4096</code></td><td>Maximum number of entries. Oldest entries are evicted when full (LRU policy).</td></tr>
</tbody>
</table>

<pre><code class="language-python">result = Minimization(space, objective).optimize(
    max_iter     = 30_000,
    use_cache    = True,
    cache_maxsize = 8192,
)

# Inspect cache performance after the run
print(optimizer._cache.stats())
# EvaluationCache: 4821 hits / 30000 total (16.1% hit rate)  size=4096/8192
</code></pre>

<h3>When the cache helps</h3>

<ul>
<li><strong>Expensive objectives</strong> — FEM simulations, CFD calls, database queries. Even a 5% hit rate can save significant wall time.</li>
<li><strong>Late-stage convergence</strong> — when the harmony memory has largely converged, the same few harmonies are repeatedly considered. Hit rates of 30–50% are common in this phase.</li>
<li><strong>Discrete-heavy spaces</strong> — variables with small finite domains produce repeated harmonies more often than purely continuous spaces.</li>
</ul>

<h3>When the cache does not help</h3>

<ul>
<li><strong>Purely continuous spaces with wide domains</strong> — the probability of sampling exactly the same float twice is negligible. The cache overhead (hashing the harmony dict on every call) costs more than it saves.</li>
<li><strong>Very cheap objectives</strong> — if evaluation takes microseconds, the cache adds more overhead than it removes.</li>
</ul>

<hr>

<h2>CSV logging</h2>

<p>harmonix can write three separate CSV log files during a run. All are readable directly in Excel or with <code>pandas.read_csv()</code>. Log file paths are derived automatically from <code>checkpoint_path</code> unless you specify them explicitly.</p>

<h3>The three log files</h3>

<table>
<thead>
<tr><th>Flag</th><th>Auto path</th><th>Columns</th><th>Written</th></tr>
</thead>
<tbody>
<tr><td><code>log_init=True</code></td><td><code>run_init.csv</code></td><td><code>harmony_index</code>, all variable names, <code>fitness</code>, <code>penalty</code>, <code>feasible</code></td><td>Once, after memory initialisation</td></tr>
<tr><td><code>log_history=True</code></td><td><code>run_history.csv</code></td><td><code>iteration</code>, <code>best_fitness</code>, <code>best_penalty</code>, <code>feasible</code>, all variable names prefixed <code>best_</code></td><td>Every <code>history_every</code> iterations</td></tr>
<tr><td><code>log_evaluations=True</code></td><td><code>run_evals.csv</code></td><td><code>wall_time_s</code>, <code>iteration</code>, all variable names, <code>fitness</code>, <code>penalty</code>, <code>feasible</code></td><td>Every evaluation</td></tr>
</tbody>
</table>

<pre><code class="language-python">result = Minimization(space, objective).optimize(
    max_iter         = 10_000,
    checkpoint_path  = "run.json",   # log paths derived from this
    log_init         = True,         # → run_init.csv
    log_history      = True,         # → run_history.csv
    log_evaluations  = True,         # → run_evals.csv
    history_every    = 50,           # write history every 50 iterations
)
</code></pre>

<p>You can also specify log paths explicitly:</p>

<pre><code class="language-python">result = optimizer.optimize(
    log_history      = True,
    history_log_path = "results/convergence.csv",
    history_every    = 10,
)
</code></pre>

<h3>Guidance</h3>

<ul>
<li><strong><code>log_init</code></strong> is useful for debugging — inspect the starting population to verify your space is sampling the right region.</li>
<li><strong><code>log_history</code></strong> is the most useful for post-run analysis. Plot <code>best_fitness</code> vs <code>iteration</code> to see the convergence curve. Set <code>history_every</code> to a larger value (e.g. 100) to keep file size manageable on long runs.</li>
<li><strong><code>log_evaluations</code></strong> records every harmony evaluated, not just the best. On a 30,000-iteration run this produces a 30,000-row file. Use it for detailed statistical analysis, not routine monitoring.</li>
</ul>

<hr>

<h2>Callback and early stopping</h2>

<p>A callback function is called at the end of every iteration and receives the current iteration index and a partial <code>OptimizationResult</code> (or <code>ParetoResult</code> for multi-objective runs). You can use it to monitor progress, log to an external system, or stop the run early.</p>

<pre><code class="language-python">def my_callback(iteration, partial_result):
    print(f"iter {iteration:>6d} | best = {partial_result.best_fitness:.6g}")

result = Minimization(space, objective).optimize(
    max_iter = 10_000,
    callback = my_callback,
)
</code></pre>

<h3>Early stopping</h3>

<p>Raise <code>StopIteration</code> inside the callback to terminate the run cleanly. The optimiser catches it and returns the best result found so far.</p>

<pre><code class="language-python">def early_stop(iteration, partial_result):
    if partial_result.best_fitness < 1e-6:
        raise StopIteration   # target reached — stop now

    if partial_result.best_penalty > 0 and iteration > 5000:
        raise StopIteration   # still infeasible after 5000 iters — give up

result = Minimization(space, objective).optimize(
    max_iter = 50_000,
    callback = early_stop,
)
print(f"Stopped at iteration {result.iterations}")
</code></pre>

<h3>External progress bars</h3>

<pre><code class="language-python">from tqdm import tqdm

bar = tqdm(total=10_000)

def update_bar(iteration, partial_result):
    bar.set_postfix(fitness=f"{partial_result.best_fitness:.4g}")
    bar.update(1)

result = Minimization(space, objective).optimize(
    max_iter = 10_000,
    callback = update_bar,
)
bar.close()
</code></pre>

<h3>Things to avoid in callbacks</h3>

<ul>
<li>Do not modify the <code>partial_result</code> object — it is a live view of the optimiser state.</li>
<li>Avoid slow operations (file I/O, network calls) unless necessary — the callback is on the critical path of every iteration.</li>
<li>Do not raise any exception other than <code>StopIteration</code> for early stopping. Other exceptions will propagate and abort the run without returning a result.</li>
</ul>

<hr>

<h2>Verbose mode</h2>

<p>Set <code>verbose=True</code> to print the best fitness and penalty to stdout at every iteration. Useful for quick interactive monitoring without writing a callback.</p>

<pre><code class="language-python">result = Minimization(space, objective).optimize(
    max_iter = 1000,
    verbose  = True,
)
# [HS] iter      1 | fitness = 18.4321 | penalty = 0.0000
# [HS] iter      2 | fitness = 15.7842 | penalty = 0.0000
# ...
</code></pre>

<p>For production runs or Jupyter notebooks, prefer a callback with <code>tqdm</code> or a custom logger over <code>verbose=True</code> — the per-iteration print adds measurable overhead on fast objectives.</p>

<hr>

<h2>Combining features</h2>

<p>All features compose freely. A typical long production run might look like:</p>

<pre><code class="language-python">from harmonix import Minimization

def on_iteration(it, res):
    if res.best_fitness < TARGET:
        raise StopIteration

result = Minimization(space, objective).optimize(
    max_iter         = 100_000,
    hmcr             = 0.90,
    par              = 0.40,
    bw_max           = 0.08,
    bw_min           = 0.0005,
    resume           = "auto",
    checkpoint_path  = "long_run.json",
    checkpoint_every = 2000,
    use_cache        = True,
    cache_maxsize    = 8192,
    log_history      = True,
    history_every    = 100,
    callback         = on_iteration,
)
</code></pre>

<hr>

<h2>See also</h2>

<ul>
<li>[[Optimizer Parameters]] — complete reference for <code>hmcr</code>, <code>par</code>, <code>memory_size</code>, and all other core parameters</li>
<li>[[Algorithm Background]] — how bandwidth narrowing fits into the broader HS algorithm</li>
<li>[[Variable Types]] — which variable types respond to bandwidth and which do not</li>
</ul>