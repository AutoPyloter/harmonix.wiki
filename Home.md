<h1>harmonix Wiki</h1>
<p>Welcome to the harmonix documentation.</p>
<p>harmonix is a Python library for solving single- and multi-objective optimisation problems using the <a href="https://en.wikipedia.org/wiki/Harmony_search">Harmony Search</a> metaheuristic. Its key strength is <strong>domain-aware search spaces</strong>: variables know their own feasibility rules, catalogue lookups, and dependency constraints — the optimiser just calls <code>sample</code>, <code>filter</code>, and <code>neighbor</code>.</p>

<hr>

<h2>Pages</h2>

<table>
<thead>
<tr><th>Page</th><th>What you'll find</th></tr>
</thead>
<tbody>
<tr><td>[[Getting Started]]</td><td>Installation, first example, 5-minute quickstart</td></tr>
<tr><td>[[Variable Types]]</td><td>Continuous, Discrete, Integer, Categorical — API and examples</td></tr>
<tr><td>[[Dependent Spaces]]</td><td>What dependent spaces are, when they help, benchmark evidence, decision guide</td></tr>
<tr><td>[[Engineering Spaces]]</td><td>ACIRebar, SteelSection, ConcreteGrade, SoilSPT, SeismicZoneTBDY</td></tr>
<tr><td>[[Optimizer Parameters]]</td><td>Every parameter explained with guidance on how to choose values</td></tr>
<tr><td>[[Advanced Features]]</td><td>Bandwidth narrowing, resume/checkpoint, evaluation cache, CSV logging</td></tr>
<tr><td>[[Custom Variables]]</td><td>Subclass, factory function, plugin registry</td></tr>
<tr><td>[[Algorithm Background]]</td><td>How Harmony Search works, enhancements, references</td></tr>
<tr><td>[[Contributing]]</td><td>How to contribute, run tests, write new spaces</td></tr>
</tbody>
</table>

<hr>

<h2>Why dependent spaces?</h2>

<p>harmonix can be used as a drop-in Harmony Search optimiser with plain variables and penalty terms — no dependent spaces required. But when your problem has <strong>geometric constraints between variables</strong> (dimensional ratios, assembly laws, catalogue membership), encoding those constraints directly into the search space rather than the objective function can make a measurable difference.</p>

<p>Instead of sampling blindly from the full hypercube and penalising infeasible results after the fact, a dependent variable simply never produces an infeasible value. Every evaluation cycle is spent on a potentially useful design.</p>

<p>Across six classical engineering benchmarks, this approach reduced mean cost by 1–32% and eliminated solution variance entirely on problems where constraints could be fully embedded analytically. See [[Dependent Spaces]] for the full benchmark data, a frank discussion of the limitations, and a practical decision guide for when to use this feature — and when not to.</p>

<hr>

<h2>Quick example</h2>

<pre><code class="language-python">from harmonix import DesignSpace, Continuous, Integer, Minimization

space = DesignSpace()
space.add("x", Continuous(-5.0, 5.0))
space.add("y", Continuous(-5.0, 5.0))
space.add("n", Integer(1, 10))

def objective(h):
    fitness = h["x"]**2 + h["y"]**2 + h["n"]
    return fitness, 0.0   # (fitness, penalty)

result = Minimization(space, objective).optimize(max_iter=3000)
print(result.best_harmony)
print(result.best_fitness)
</code></pre>

<hr>

<h2>Installation</h2>

<pre><code class="language-bash">pip install harmonix-opt
</code></pre>

<p>Requires Python 3.8+. No mandatory dependencies beyond the standard library.</p>