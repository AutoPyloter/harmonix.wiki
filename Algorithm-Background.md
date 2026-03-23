<h1>Algorithm Background</h1>

<p>This page explains how Harmony Search works, what enhancements harmonix adds on top of the original algorithm, how constraints are handled, and how the multi-objective extension operates. It also lists the academic references the implementation is based on.</p>

<hr>

<h2>The original Harmony Search algorithm</h2>

<p>Harmony Search (HS) was introduced by Geem, Kim, and Loganathan in 2001, inspired by the improvisation process of jazz musicians. A musician trying to find a perfect harmony either plays a note from memory, plays a note from memory with a slight adjustment, or plays a completely random note. The algorithm maps this directly onto optimisation:</p>

<ul>
<li>The <strong>harmony memory</strong> is a fixed-size pool of candidate solutions (harmonies), each of which is a complete assignment of values to all design variables.</li>
<li>At each iteration, a new harmony is <em>improvised</em> by deciding, for each variable independently, whether to draw from memory or sample randomly.</li>
<li>If the new harmony is better than the worst in memory, it replaces it.</li>
</ul>

<p>Three parameters control this process:</p>

<table>
<thead>
<tr><th>Parameter</th><th>Abbreviation</th><th>Role</th></tr>
</thead>
<tbody>
<tr><td>Harmony Memory Size</td><td>HMS</td><td>Number of solutions kept in memory. Larger pools increase diversity but slow convergence.</td></tr>
<tr><td>Harmony Memory Considering Rate</td><td>HMCR</td><td>Probability of drawing a variable's value from memory rather than sampling randomly. Controls exploitation vs exploration.</td></tr>
<tr><td>Pitch Adjusting Rate</td><td>PAR</td><td>Given that HMCR fires, the probability of further perturbing the chosen memory value. Controls local refinement.</td></tr>
</tbody>
</table>

<hr>

<h2>The improvisation step in harmonix</h2>

<p>For each variable in definition order, the improviser does the following:</p>

<ol>
<li>With probability <strong>HMCR</strong> — memory consideration:
    <ol type="a">
        <li>Collect all values for this variable currently in the harmony memory.</li>
        <li>Pass them through <code>filter(candidates, ctx)</code> to keep only those feasible given the current context.</li>
        <li>If any feasible candidates remain, pick one at random.</li>
        <li>With probability <strong>PAR</strong> — pitch adjustment: call <code>neighbor(value, ctx)</code> to perturb the chosen value.</li>
    </ol>
</li>
<li>With probability <strong>(1 − HMCR)</strong>, or if no feasible memory candidates survived the filter — random selection: call <code>sample(ctx)</code>.</li>
</ol>

<p>The context <code>ctx</code> accumulates values as each variable is assigned, so later variables can depend on earlier ones. This is the mechanism that makes dependent spaces work — by the time a dependent variable's <code>filter</code> or <code>sample</code> is called, all its dependencies are already in <code>ctx</code>.</p>

<p>One important design decision: pitch adjustment calls <code>neighbor(value, ctx)</code>, not <code>sample(ctx)</code>. The common incorrect implementation calls <code>sample</code> on PAR, which discards the memory value entirely and effectively increases the random exploration rate beyond what HMCR alone would suggest. harmonix avoids this.</p>

<hr>

<h2>Enhancement 1 — Dynamic bandwidth narrowing</h2>

<p>In the original HS algorithm the pitch adjustment step size (bandwidth) is fixed throughout the run. harmonix decays it exponentially:</p>

<pre><code>bw(t) = bw_max × exp(−ln(bw_max / bw_min) × t / T)
</code></pre>

<p>where <code>t</code> is the current iteration and <code>T</code> is <code>max_iter</code>. This was proposed by Lee and Geem (2005) as the Improved Harmony Search (IHS) algorithm. The effect is a natural transition from broad exploration in early iterations to precise local refinement in late iterations, without requiring the user to manually schedule parameter changes.</p>

<p>Only <code>Continuous</code> variables are affected. The bandwidth is injected into the context as <code>ctx["__bw__"]</code> at each iteration; <code>Continuous.neighbor</code> reads it to scale its Gaussian perturbation. All other variable types ignore it and step by their natural unit.</p>

<hr>

<h2>Enhancement 2 — Deb constraint handling</h2>

<p>Raw Harmony Search has no principled mechanism for handling constraints. The common approach — adding a penalty term to the objective — works but introduces artificial landscape features (cliffs, plateaus) that can mislead the search.</p>

<p>harmonix uses Deb's constraint handling method (2000), which imposes a lexicographic preference order:</p>

<ol>
<li><strong>A feasible solution always dominates an infeasible one</strong>, regardless of their objective values.</li>
<li><strong>Among infeasible solutions</strong>, the one with smaller total penalty is preferred.</li>
<li><strong>Among feasible solutions</strong>, the one with better objective value is preferred.</li>
</ol>

<p>This is implemented in <code>HarmonyMemory</code>'s <code>_dominates</code> method, which governs both <code>best_index</code> and <code>worst_index</code>. The practical consequence is that the optimiser always drives toward feasibility first, and only competes on objective value once feasibility is achieved. Penalty terms remain in the objective signature for compatibility, but Deb's rule means a large penalty does not distort the fitness landscape for feasible candidates.</p>

<hr>

<h2>Enhancement 3 — Dependent search spaces</h2>

<p>The original HS algorithm treats all variables as independent. harmonix introduces the dependency context mechanism: variables are sampled in definition order, and each receives a dict of previously assigned values. This allows bounds, catalogue filters, and feasibility rules to reference earlier variables directly.</p>

<p>The result is that infeasible designs can be structurally eliminated at generation time rather than penalised after evaluation. See [[Dependent Spaces]] for the motivation, benchmark evidence, and practical guidance.</p>

<hr>

<h2>The harmony memory replacement rule</h2>

<p>After a new harmony is improvised and evaluated, it is compared to the worst harmony currently in memory using Deb's dominance rule. If the new harmony dominates the worst, the worst is replaced. Otherwise the memory is unchanged.</p>

<p>This means the memory size stays fixed throughout the run and represents a sliding window of the best solutions seen so far. Unlike genetic algorithms, there is no crossover between harmonies — each new candidate is built independently from the memory pool.</p>

<hr>

<h2>Multi-objective extension</h2>

<p>harmonix extends Harmony Search to multi-objective problems using a Pareto archive, following the approach of Ricart et al. (2011). The key differences from single-objective HS are:</p>

<p><strong>Archive instead of single best.</strong> Non-dominated feasible solutions are collected in a bounded Pareto archive rather than tracked as a single best. The archive is pruned by crowding distance when it exceeds <code>archive_size</code>: the most crowded solution (smallest crowding distance) is removed first, preserving diversity along the front.</p>

<p><strong>Improvisation from the archive.</strong> When the archive is non-empty, new harmonies are improvised by drawing base values from archive entries rather than the working harmony memory. This drives the search toward the Pareto front rather than a single optimum.</p>

<p><strong>Crowding distance tournament.</strong> When selecting which archive entry to use as the base for improvisation, harmonix runs a small tournament on crowding distance: the least crowded (most isolated) entry wins. This promotes exploration across the full extent of the front.</p>

<p><strong>Feasibility gate.</strong> Only feasible harmonies (penalty ≤ 0) enter the archive. Infeasible harmonies remain in the working memory — the search can still learn from near-feasible regions — but they do not contaminate the Pareto front.</p>

<p><strong>Dominance check.</strong> A candidate is added to the archive only if it is not dominated by any existing entry. Any existing entries dominated by the new candidate are removed before insertion.</p>

<hr>

<h2>Pareto dominance and crowding distance</h2>

<p>Solution <strong>a</strong> dominates solution <strong>b</strong> (written a ≻ b) when:</p>

<ul>
<li><code>a[i] ≤ b[i]</code> for every objective <em>i</em>, and</li>
<li><code>a[i] &lt; b[i]</code> for at least one objective <em>i</em>.</li>
</ul>

<p>All objectives are assumed to be minimised. To maximise an objective, negate it inside the objective function.</p>

<p>Crowding distance measures how isolated a solution is along the objective axes. For each objective, solutions are sorted and the distance assigned to each interior solution is the normalised gap to its two neighbours. Boundary solutions (best and worst per objective) receive infinite distance. The total crowding distance is the sum across all objectives. A higher crowding distance means more isolated — these solutions are preferred during archive pruning to maintain a well-spread front.</p>

<hr>

<h2>Complexity</h2>

<p>Each iteration of the single-objective optimiser performs:</p>

<ul>
<li><strong>O(V × HMS)</strong> work for the improvisation step, where <em>V</em> is the number of variables and <em>HMS</em> is the memory size. For each variable, the filter scans all HMS memory values.</li>
<li><strong>O(HMS)</strong> work for the dominance check to find the worst memory entry.</li>
<li><strong>One objective evaluation</strong> — typically the dominant cost.</li>
</ul>

<p>For the multi-objective case, the archive operations add:</p>

<ul>
<li><strong>O(A)</strong> for the dominance check against all <em>A</em> archive entries.</li>
<li><strong>O(A² × M)</strong> for crowding distance computation when the archive overflows, where <em>M</em> is the number of objectives. This is run only when the archive exceeds <code>archive_size</code> and is bounded by the archive cap.</li>
</ul>

<hr>

<h2>References</h2>

<p>Geem, Z. W., Kim, J. H., &amp; Loganathan, G. V. (2001). A new heuristic optimization algorithm: Harmony search. <em>Simulation</em>, 76(2), 60–68.</p>

<p>Lee, K. S., &amp; Geem, Z. W. (2005). A new meta-heuristic algorithm for continuous engineering optimization: harmony search theory and practice. <em>Computer Methods in Applied Mechanics and Engineering</em>, 194(36–38), 3902–3933.</p>

<p>Deb, K. (2000). An efficient constraint handling method for genetic algorithms. <em>Computer Methods in Applied Mechanics and Engineering</em>, 186(2–4), 311–338.</p>

<p>Ricart, J., Hüttemann, G., Lima, J., &amp; Barán, B. (2011). Multiobjective harmony search algorithm proposals. <em>Electronic Notes in Theoretical Computer Science</em>, 281, 51–67.</p>

<p>Deb, K., Pratap, A., Agarwal, S., &amp; Meyarivan, T. (2002). A fast and elitist multiobjective genetic algorithm: NSGA-II. <em>IEEE Transactions on Evolutionary Computation</em>, 6(2), 182–197.</p>

<hr>

<h2>See also</h2>

<ul>
<li>[[Optimizer Parameters]] — how to choose HMS, HMCR, PAR, and bandwidth values</li>
<li>[[Advanced Features]] — dynamic bandwidth narrowing, checkpointing, early stopping</li>
<li>[[Dependent Spaces]] — how the dependency context enhances the improvisation step</li>
<li>[[Variable Types]] — how <code>sample</code>, <code>filter</code>, and <code>neighbor</code> plug into the algorithm</li>
</ul>