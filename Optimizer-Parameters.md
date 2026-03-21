<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Optimizer Parameters</h1>
<p>Every parameter accepted by <code>Minimization.optimize()</code>, <code>Maximization.optimize()</code>, and <code>MultiObjective.optimize()</code> is documented here, with guidance on how to choose values.</p>
<hr>
<h2>Full signature</h2>
<pre><code class="language-python">result = Minimization(space, objective).optimize(
    # Core HS parameters
    memory_size      = 20,
    hmcr             = 0.85,
    par              = 0.35,
    max_iter         = 5000,
    bw_max           = 0.05,
    bw_min           = 0.001,
    # Resume / checkpoint
    resume           = "auto",
    checkpoint_path  = None,
    checkpoint_every = 500,
    # Evaluation cache
    use_cache        = False,
    cache_maxsize    = 4096,
    # CSV logging
    log_init         = False,
    init_log_path    = None,
    log_history      = False,
    history_log_path = None,
    history_every    = 1,
    log_evaluations  = False,
    eval_log_path    = None,
    # Output
    verbose          = False,
    callback         = None,
)
</code></pre>
<p><code>MultiObjective</code> additionally accepts <code>archive_size</code>.</p>
<hr>
<h2>Core Harmony Search parameters</h2>
<h3><code>memory_size</code> (int, default 20)</h3>
<p><strong>Harmony Memory Size (HMS)</strong> — the number of candidate solutions kept in memory.</p>
<ul>
<li>Larger values → more diversity, slower convergence</li>
<li>Smaller values → faster but may miss global optimum</li>
<li><strong>Typical range:</strong> 10–50</li>
<li><strong>Guideline:</strong> use 20–30 for most problems; increase to 50+ for high-dimensional spaces (&gt; 20 variables)</li>
</ul>
<hr>
<h3><code>hmcr</code> (float, default 0.85)</h3>
<p><strong>Harmony Memory Considering Rate</strong> — probability of drawing a value from memory rather than sampling randomly.</p>
<ul>
<li>Range: (0, 1)</li>
<li>Higher HMCR → more exploitation of known good solutions</li>
<li>Lower HMCR → more random exploration</li>
<li><strong>Typical range:</strong> 0.70–0.95</li>
<li><strong>Guideline:</strong> 0.85 works well for most problems. Lower to 0.70 if the algorithm gets stuck early.</li>
</ul>
<hr>
<h3><code>par</code> (float, default 0.35)</h3>
<p><strong>Pitch Adjusting Rate</strong> — given that a value was drawn from memory, probability of applying a small perturbation (pitch adjustment) rather than using the value as-is.</p>
<ul>
<li>Range: (0, 1)</li>
<li>Higher PAR → more local search around memory values</li>
<li>Lower PAR → more exact memory recall</li>
<li><strong>Typical range:</strong> 0.25–0.50</li>
<li><strong>Guideline:</strong> 0.35 is a robust default. Increase to 0.45 for continuous problems, decrease to 0.20 for heavily discrete/categorical spaces.</li>
</ul>
<hr>
<h3><code>max_iter</code> (int, default 5000)</h3>
<p>Total number of improvisation steps.</p>
<ul>
<li><strong>Guideline:</strong> start with 2000–5000. Monitor the history plot — if fitness is still decreasing at <code>max_iter</code>, increase it.</li>
<li>For expensive objectives (FEM, CFD): use <code>use_cache=True</code> and a larger budget.</li>
</ul>
<hr>
<h3><code>bw_max</code> (float, default 0.05)</h3>
<p><strong>Initial bandwidth</strong> for continuous pitch adjustment, as a fraction of domain width.</p>
<p>At iteration 0, <code>Continuous.neighbor()</code> uses a Gaussian step of σ = <code>bw_max × (hi − lo)</code>.</p>
<ul>
<li>Default 0.05 means ±5% of domain width at the start</li>
<li><strong>Guideline:</strong> 0.05–0.20 for most problems. Increase for wide domains where large jumps are needed early.</li>
</ul>
<p>Only affects <code>Continuous</code> variables. <code>Discrete</code>, <code>Integer</code>, and <code>Categorical</code> variables ignore bandwidth.</p>
<hr>
<h3><code>bw_min</code> (float, default 0.001)</h3>
<p><strong>Final bandwidth</strong> — the step size decays exponentially from <code>bw_max</code> to <code>bw_min</code> over <code>max_iter</code> iterations.</p>
<ul>
<li>Default 0.001 means ±0.1% of domain width at the end</li>
<li>Set <code>bw_min == bw_max</code> for constant bandwidth (original HS behaviour)</li>
<li><strong>Guideline:</strong> <code>bw_min</code> should be small enough for the desired solution precision. For structural problems requiring mm-precision, 0.001 is usually sufficient.</li>
</ul>
<p><strong>Decay formula:</strong></p>
<pre><code>bw(t) = bw_max × exp(−ln(bw_max/bw_min) × t / max_iter)
</code></pre>
<hr>
<h2>Resume / checkpoint parameters</h2>
<h3><code>resume</code> (str, default <code>"auto"</code>)</h3>
<p>Controls whether to continue from an existing checkpoint or start fresh.</p>

Value | Behaviour
-- | --
"auto" | Resume if checkpoint exists and is non-empty, else start fresh. Safe default for long runs.
"new" | Always start fresh. Existing checkpoint is overwritten. Use when you want a clean run.
"resume" | Always resume. Raises FileNotFoundError if checkpoint not found. Use to enforce continuity.


<p>For expensive objectives, always enable <code>use_cache=True</code>.</p></body></html><!--EndFragment-->
</body>
</html>