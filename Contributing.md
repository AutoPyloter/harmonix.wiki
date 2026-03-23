<h1>Contributing</h1>

<p>Contributions to harmonix are welcome — bug fixes, new variable types, documentation improvements, and additional benchmark problems. This page explains how to set up a development environment, run the test suite, follow the code conventions, and propose a new engineering space for inclusion in the library.</p>

<hr>

<h2>Setting up a development environment</h2>

<pre><code class="language-bash"># Clone the repository
git clone https://github.com/AutoPyloter/harmonix.git
cd harmonix

# Install development dependencies
pip install -r requirements-dev.txt

# Install the package in editable mode
pip install -e .
</code></pre>

<p>Requires Python 3.8 or later. No mandatory runtime dependencies beyond the standard library. Development dependencies (pytest, ruff, etc.) are listed in <code>requirements-dev.txt</code>.</p>

<hr>

<h2>Running the tests</h2>

<pre><code class="language-bash"># Run the full test suite
pytest tests/ -v

# Run a specific test file
pytest tests/test_variables.py -v

# Run tests matching a keyword
pytest tests/ -k "continuous" -v

# Run with coverage report
pytest tests/ --cov=harmonix --cov-report=term-missing
</code></pre>

<p>The suite currently contains 325 tests across 9 files. All tests must pass before a pull request can be merged. The test files and what they cover:</p>

<table>
<thead>
<tr><th>File</th><th>Coverage</th></tr>
</thead>
<tbody>
<tr><td><code>test_variables.py</code></td><td><code>Continuous</code>, <code>Discrete</code>, <code>Integer</code>, <code>Categorical</code> — sample, filter, neighbor, edge cases, lo &gt; hi validation</td></tr>
<tr><td><code>test_space.py</code></td><td><code>DesignSpace</code> — dependency chains, empty space, 50-variable stress test</td></tr>
<tr><td><code>test_optimizers.py</code></td><td><code>Minimization</code>, <code>Maximization</code>, <code>MultiObjective</code></td></tr>
<tr><td><code>test_advanced.py</code></td><td>Bandwidth decay, resume modes, evaluation cache, CSV logging</td></tr>
<tr><td><code>test_pareto.py</code></td><td>Pareto archive — dominance, crowding distance, serialisation</td></tr>
<tr><td><code>test_engineering.py</code></td><td>EC2 formulas, ACI 318 feasibility, steel section properties</td></tr>
<tr><td><code>test_registry.py</code></td><td><code>register_variable</code>, <code>make_variable</code>, <code>create_variable</code>, error types</td></tr>
<tr><td><code>test_determinism.py</code></td><td>Same seed → identical results across runs</td></tr>
<tr><td><code>test_numerical.py</code></td><td>Sphere, Rosenbrock, constrained minimisation correctness</td></tr>
</tbody>
</table>

<hr>

<h2>Code style</h2>

<p>harmonix uses <a href="https://docs.astral.sh/ruff/">ruff</a> for linting and formatting. Configuration is in <code>ruff.toml</code>. Run it before committing:</p>

<pre><code class="language-bash"># Check for issues
ruff check harmonix/

# Auto-fix where possible
ruff check harmonix/ --fix

# Format
ruff format harmonix/
</code></pre>

<p>A few conventions to follow:</p>

<ul>
<li>All public classes and functions must have a docstring. Follow the NumPy docstring style used in the existing codebase.</li>
<li>Type annotations on all public method signatures.</li>
<li>No mandatory runtime dependencies. If you need an external library for a new feature, discuss it in the issue first.</li>
<li>Keep the standard library import / third-party import / local import order with blank lines between groups.</li>
</ul>

<hr>

<h2>Project structure</h2>

<pre><code>harmonix/
├── harmonix/
│   ├── variables.py       # Continuous, Discrete, Integer, Categorical
│   ├── space.py           # DesignSpace
│   ├── optimizer.py       # Minimization, Maximization, MultiObjective
│   ├── pareto.py          # Pareto archive, crowding distance
│   ├── registry.py        # register_variable, make_variable
│   ├── logging.py         # EvaluationCache, RunLogger
│   └── spaces/
│       ├── math.py        # Mathematical search spaces
│       └── engineering.py # Engineering domain spaces
├── examples/
├── tests/
├── requirements-dev.txt
├── ruff.toml
├── pyproject.toml
└── LICENSE
</code></pre>

<p>When adding a new built-in variable type, it belongs in <code>harmonix/spaces/math.py</code> (mathematical domains) or <code>harmonix/spaces/engineering.py</code> (domain-specific catalogues and feasibility rules). After adding it, export it from <code>harmonix/spaces/__init__.py</code> and from the top-level <code>harmonix/__init__.py</code>.</p>

<hr>

<h2>Writing a new engineering space</h2>

<p>Engineering spaces are the most common contribution. Here is the minimum a new space must satisfy to be considered for inclusion:</p>

<h3>1. Implement the full variable contract</h3>

<p>All three methods — <code>sample</code>, <code>filter</code>, <code>neighbor</code> — must be correct and always return feasible values. See [[Variable Types]] for the contract rules and [[Custom Variables]] for common mistakes.</p>

<h3>2. Encode to an integer or float index</h3>

<p>Catalogue-based variables (sections, grades, bar arrangements) should store an opaque integer code in the harmony rather than the full object. Add a <code>decode(code)</code> method and a <code>describe(code) -> str</code> method for human-readable output. This keeps harmony serialisation (checkpoints, CSV logs) simple and unambiguous.</p>

<h3>3. Register with a lowercase snake_case name</h3>

<pre><code class="language-python">from harmonix.registry import register_variable

@register_variable("my_space")
class MySpace(Variable):
    ...
</code></pre>

<h3>4. Support callable expressions for geometry-dependent parameters</h3>

<p>Parameters that a user might want to link to other variables (depths, widths, material strengths) should accept either a fixed value or a <code>callable(ctx) -> value</code>. Follow the pattern used in <code>ACIRebar</code>:</p>

<pre><code class="language-python">def _resolve(self, ctx):
    d  = self._d(ctx)  if callable(self._d)  else float(self._d)
    fc = self._fc(ctx) if callable(self._fc) else float(self._fc)
    return d, fc
</code></pre>

<h3>5. Write tests</h3>

<p>At minimum, cover:</p>

<ul>
<li><code>sample</code> returns a value in the valid set for a representative context.</li>
<li><code>filter</code> removes infeasible candidates and keeps feasible ones.</li>
<li><code>neighbor</code> always returns a feasible value, including when the input is on the boundary.</li>
<li><code>decode</code> round-trips correctly: <code>decode(sample({}))</code> should not raise.</li>
<li>Edge cases: empty domain (should raise <code>ValueError</code> at construction, not silently at sample time), minimum and maximum parameter values.</li>
</ul>

<h3>6. Document the feasibility rules</h3>

<p>Add a module-level docstring to the class that states clearly which standard or catalogue the domain is based on, what the feasibility rules are, and what units are expected. See the <code>ACIRebar</code> class docstring in <code>engineering.py</code> as a reference.</p>

<hr>

<h2>Submitting a pull request</h2>

<ol>
<li>Fork the repository and create a branch from <code>main</code>: <code>git checkout -b feature/my-space</code>.</li>
<li>Make your changes. Keep commits focused — one logical change per commit.</li>
<li>Run the full test suite and confirm all 325+ tests pass, plus your new ones.</li>
<li>Run <code>ruff check</code> and <code>ruff format</code> and fix any issues.</li>
<li>Open a pull request against <code>main</code>. Describe what the change does, why it is useful, and what standards or references it is based on (for new engineering spaces).</li>
</ol>

<p>For significant new features or new engineering domains, opening an issue to discuss the approach before writing code is recommended. This avoids effort on contributions that may not align with the project's scope or design principles.</p>

<hr>

<h2>Reporting bugs</h2>

<p>Open an issue on GitHub with:</p>

<ul>
<li>A minimal reproducible example — the shortest code that demonstrates the problem.</li>
<li>The expected behaviour and the actual behaviour.</li>
<li>Your Python version and harmonix version (<code>import harmonix; print(harmonix.__version__)</code>).</li>
</ul>

<hr>

<h2>Citation</h2>

<p>If you use harmonix in published research, please cite it:</p>

<p><strong>APA:</strong><br>
Özcan, A. (2026). harmonix-opt: Harmony Search optimisation with dependent variable spaces (Version 1.0.1) [Computer software]. https://doi.org/10.5281/zenodo.19160019</p>

<pre><code class="language-bibtex">@software{ozcan_harmonix_2026,
  author    = {Özcan, Abdulkadir},
  title     = {harmonix-opt: Harmony Search optimisation with dependent variable spaces},
  month     = mar,
  year      = 2026,
  publisher = {Zenodo},
  version   = {1.0.1},
  doi       = {10.5281/zenodo.19160019},
  url       = {https://doi.org/10.5281/zenodo.19160019}
}
</code></pre>

<hr>

<h2>See also</h2>

<ul>
<li>[[Custom Variables]] — the three patterns for defining variable types outside the core library</li>
<li>[[Variable Types]] — the variable contract every type must satisfy</li>
<li>[[Engineering Spaces]] — existing domain spaces to use as implementation references</li>
</ul>