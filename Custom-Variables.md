<h1>Custom Variables</h1>

<p>When none of the built-in types — <code>Continuous</code>, <code>Discrete</code>, <code>Integer</code>, <code>Categorical</code>, or the engineering spaces — fit your domain, you can define your own variable type. harmonix provides three patterns for this, ranging from a quick two-minute prototype to a fully registered, reusable plugin.</p>

<hr>

<h2>The three patterns at a glance</h2>

<table>
<thead>
<tr><th>Pattern</th><th>Best for</th><th>Boilerplate</th></tr>
</thead>
<tbody>
<tr><td><strong>Subclass</strong> <code>Variable</code></td><td>Complex domains, reusable components, production code</td><td>Medium — one class, three methods</td></tr>
<tr><td><strong>Factory</strong> <code>make_variable</code></td><td>Quick prototyping, one-off domains, scripting</td><td>Low — three lambdas or functions</td></tr>
<tr><td><strong>Registry</strong> <code>register_variable</code></td><td>Sharing types across modules, plugin architectures</td><td>One decorator on top of either pattern</td></tr>
</tbody>
</table>

<hr>

<h2>Pattern 1 — Subclass <code>Variable</code></h2>

<p>Subclassing gives you full control: constructor arguments, internal state, helper methods, and anything else your domain requires. This is the recommended pattern for anything beyond a quick experiment.</p>

<pre><code class="language-python">from harmonix import Variable, DesignSpace, Minimization
import random

class EvenInteger(Variable):
    """Variable restricted to even integers in [lo, hi]."""

    def __init__(self, lo: int, hi: int):
        if lo % 2 != 0:
            lo += 1   # snap to nearest even
        if hi % 2 != 0:
            hi -= 1
        if lo > hi:
            raise ValueError(f"No even integers in [{lo}, {hi}].")
        self._values = list(range(lo, hi + 1, 2))

    def sample(self, ctx) -> int:
        return random.choice(self._values)

    def filter(self, candidates, ctx):
        valid = set(self._values)
        return [v for v in candidates if v in valid]

    def neighbor(self, value, ctx) -> int:
        if value not in self._values:
            return self.sample(ctx)
        idx = self._values.index(value)
        delta = random.choice([-1, 1])
        new_idx = max(0, min(len(self._values) - 1, idx + delta))
        return self._values[new_idx]


space = DesignSpace()
space.add("n", EvenInteger(4, 20))
</code></pre>

<h3>Rules for a correct implementation</h3>

<ul>
<li><strong><code>sample</code> must always return a feasible value.</strong> It is called both during initialisation (cold start) and when HMCR misses — there is no fallback.</li>
<li><strong><code>filter</code> must never return infeasible values.</strong> The optimiser picks from its output without further checking.</li>
<li><strong><code>filter</code> may return an empty list.</strong> When it does, the optimiser falls back to <code>sample</code> automatically.</li>
<li><strong><code>neighbor</code> must always return a feasible value.</strong> If the supplied <code>value</code> is somehow outside your domain (e.g. after a resume from a checkpoint with different parameters), return <code>self.sample(ctx)</code> as a safe fallback.</li>
<li><strong>Use <code>ctx</code> only to read earlier variables.</strong> Never write to <code>ctx</code> inside a variable method — the optimiser owns that dict.</li>
</ul>

<hr>

<h2>Pattern 2 — Factory function <code>make_variable</code></h2>

<p><code>make_variable</code> creates a <code>Variable</code> subclass from three plain functions. No class declaration needed — useful for quick experimentation or for domains that can be expressed in a few lines.</p>

<pre><code class="language-python">from harmonix import make_variable, DesignSpace
import random

PRIMES = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47]
PRIME_SET = set(PRIMES)

PrimeVar = make_variable(
    sample   = lambda ctx: random.choice(PRIMES),
    filter   = lambda cands, ctx: [c for c in cands if c in PRIME_SET],
    neighbor = lambda val, ctx: PRIMES[
        max(0, min(len(PRIMES) - 1,
            (PRIMES.index(val) if val in PRIME_SET else 0) + random.choice([-1, 1])
        ))
    ],
    name = "prime_under_50",
)

space = DesignSpace()
space.add("p", PrimeVar())   # instantiate like any other variable class
</code></pre>

<p><code>make_variable</code> returns a <strong>class</strong>, not an instance. Call it with <code>PrimeVar()</code> when adding to the space. You can also pass constructor arguments if your functions close over mutable state — but for anything beyond simple closures, the subclass pattern is cleaner.</p>

<hr>

<h2>Pattern 3 — Registry</h2>

<p>The registry lets you store a variable type under a string name and retrieve it later with <code>create_variable</code>. This is useful when you want to define variable types in one module and use them in another, or when building a library of domain-specific types.</p>

<h3>Registering with a decorator</h3>

<pre><code class="language-python">from harmonix import Variable, register_variable

@register_variable("even_integer")
class EvenInteger(Variable):
    def __init__(self, lo: int, hi: int):
        if lo % 2 != 0:
            lo += 1
        if hi % 2 != 0:
            hi -= 1
        self._values = list(range(lo, hi + 1, 2))

    def sample(self, ctx):
        return random.choice(self._values)

    def filter(self, candidates, ctx):
        valid = set(self._values)
        return [v for v in candidates if v in valid]

    def neighbor(self, value, ctx):
        idx = self._values.index(value) if value in self._values else 0
        delta = random.choice([-1, 1])
        return self._values[max(0, min(len(self._values) - 1, idx + delta))]
</code></pre>

<h3>Retrieving and instantiating</h3>

<pre><code class="language-python">from harmonix import create_variable, list_variable_types

# See everything currently registered
print(list_variable_types())
# ['categorical', 'continuous', 'discrete', 'even_integer', 'integer', ...]

# Instantiate by name — kwargs forwarded to __init__
var = create_variable("even_integer", lo=4, hi=20)
space.add("n", var)
</code></pre>

<h3>Registering a factory-made class</h3>

<pre><code class="language-python">PrimeVar = make_variable(
    sample   = lambda ctx: random.choice(PRIMES),
    filter   = lambda cands, ctx: [c for c in cands if c in PRIME_SET],
    neighbor = lambda val, ctx: ...,
    name     = "prime_under_50",
    register = True,   # registers automatically under "prime_under_50"
)
</code></pre>

<h3>Overwriting and unregistering</h3>

<pre><code class="language-python">from harmonix import register_variable, unregister_variable

# Replace an existing registration
register_variable("even_integer", NewEvenInteger, overwrite=True)

# Remove entirely
unregister_variable("even_integer")
</code></pre>

<p>Re-registering an existing name without <code>overwrite=True</code> raises <code>VariableAlreadyRegisteredError</code>. Unregistering a name that does not exist raises <code>VariableNotFoundError</code>.</p>

<hr>

<h2>Dependent bounds in custom variables</h2>

<p>Custom variables participate in the dependency chain exactly like built-in types. The <code>ctx</code> dict passed to every method contains all variables defined before this one. You can use it to resolve bounds, filter a catalogue, or adjust any other domain parameter at call time.</p>

<pre><code class="language-python">class RoundedBar(Variable):
    """
    Diameter chosen from standard bar sizes, filtered to those
    that fit within a width already determined by an earlier variable.
    """

    DIAMETERS = [8, 10, 12, 16, 20, 25, 32, 40]   # mm

    def _feasible(self, ctx):
        width_mm = ctx.get("width", float("inf")) * 1000   # ctx["width"] in metres
        max_dia  = width_mm / 4   # simplified spacing rule
        return [d for d in self.DIAMETERS if d <= max_dia]

    def sample(self, ctx):
        feasible = self._feasible(ctx)
        return random.choice(feasible) if feasible else self.DIAMETERS[0]

    def filter(self, candidates, ctx):
        valid = set(self._feasible(ctx))
        return [c for c in candidates if c in valid]

    def neighbor(self, value, ctx):
        feasible = self._feasible(ctx)
        if value not in feasible:
            return self.sample(ctx)
        idx   = feasible.index(value)
        delta = random.choice([-1, 1])
        return feasible[max(0, min(len(feasible) - 1, idx + delta))]


space = DesignSpace()
space.add("width", Continuous(0.20, 0.60))   # metres
space.add("dia",   RoundedBar())
</code></pre>

<hr>

<h2>Decoding catalogue-based custom variables</h2>

<p>When a custom variable stores an index or code rather than the final value (as <code>ACIRebar</code> and <code>SteelSection</code> do), add a <code>decode</code> method to convert the raw harmony value back to a human-readable form. harmonix does not call <code>decode</code> automatically — it is a convenience you add for your own use.</p>

<pre><code class="language-python">class ProfileVar(Variable):
    PROFILES = ["IPE 200", "IPE 240", "IPE 270", "IPE 300"]

    def sample(self, ctx):
        return random.randrange(len(self.PROFILES))

    def filter(self, candidates, ctx):
        return [c for c in candidates if 0 <= c < len(self.PROFILES)]

    def neighbor(self, value, ctx):
        delta = random.choice([-1, 1])
        return max(0, min(len(self.PROFILES) - 1, value + delta))

    def decode(self, code: int) -> str:
        return self.PROFILES[code]


var = ProfileVar()
space.add("section", var)

result = optimizer.optimize(...)
print(var.decode(result.best_harmony["section"]))   # e.g. "IPE 270"
</code></pre>

<hr>

<h2>Common mistakes</h2>

<table>
<thead>
<tr><th>Mistake</th><th>Consequence</th><th>Fix</th></tr>
</thead>
<tbody>
<tr><td><code>sample</code> can return <code>None</code></td><td>Harmony contains <code>None</code>; objective crashes</td><td>Ensure the domain is always non-empty, or raise a <code>ValueError</code> at construction</td></tr>
<tr><td><code>neighbor</code> returns an infeasible value</td><td>Pitch-adjusted harmonies violate constraints silently</td><td>Always clamp or re-sample within the feasible set</td></tr>
<tr><td>Referencing a later variable in <code>ctx</code></td><td><code>KeyError</code> at runtime</td><td>Only reference variables defined <em>before</em> this one in the space</td></tr>
<tr><td>Mutating <code>ctx</code> inside a method</td><td>Corrupts harmony state for all subsequent variables</td><td>Read <code>ctx</code> but never write to it</td></tr>
<tr><td>Expensive computation inside <code>sample</code>/<code>filter</code>/<code>neighbor</code></td><td>Slow iterations — these methods are called thousands of times</td><td>Pre-compute catalogues and feasibility sets in <code>__init__</code></td></tr>
<tr><td>Re-registering without <code>overwrite=True</code></td><td><code>VariableAlreadyRegisteredError</code></td><td>Pass <code>overwrite=True</code> or unregister first</td></tr>
</tbody>
</table>

<hr>

<h2>See also</h2>

<ul>
<li>[[Variable Types]] — the four built-in primitive types and the variable contract</li>
<li>[[Engineering Spaces]] — domain-specific types to use as reference implementations</li>
<li>[[Dependent Spaces]] — how <code>ctx</code> enables dependent bounds across the variable chain</li>
<li>[[Contributing]] — how to propose a new built-in space for inclusion in harmonix</li>
</ul>