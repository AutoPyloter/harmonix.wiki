<html>
<body>
<!--StartFragment--><html><head></head><body><h1>harmonix Wiki</h1>
<p>Welcome to the harmonix documentation.</p>
<p>harmonix is a Python library for solving single- and multi-objective optimisation problems using the <a href="https://en.wikipedia.org/wiki/Harmony_search">Harmony Search</a> metaheuristic. Its key strength is <strong>domain-aware search spaces</strong>: variables know their own feasibility rules, catalogue lookups, and dependency constraints — the optimiser just calls <code>sample</code>, <code>filter</code>, and <code>neighbor</code>.</p>
<hr>
<h2>Pages</h2>

Page | What you'll find
-- | --
Getting Started | Installation, first example, 5-minute quickstart
Variable Types | Continuous, Discrete, Integer, Categorical — API and examples
Engineering Spaces | ACIRebar, SteelSection, ConcreteGrade, SoilSPT, SeismicZoneTBDY
Optimizer Parameters | Every parameter explained with guidance on how to choose values
Advanced Features | Bandwidth narrowing, resume/checkpoint, evaluation cache, CSV logging
Custom Variables | Subclass, factory function, plugin registry
Algorithm Background | How Harmony Search works, enhancements, references
Contributing | How to contribute, run tests, write new spaces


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
<pre><code class="language-bash">pip install harmonix
</code></pre>
<p>Requires Python 3.8+. No mandatory dependencies beyond the standard library.</p></body></html><!--EndFragment-->
</body>
</html># harmonix Wiki

Welcome to the harmonix documentation.

harmonix is a Python library for solving single- and multi-objective optimisation problems using the [[Harmony Search](https://en.wikipedia.org/wiki/Harmony_search)](https://en.wikipedia.org/wiki/Harmony_search) metaheuristic. Its key strength is **domain-aware search spaces**: variables know their own feasibility rules, catalogue lookups, and dependency constraints — the optimiser just calls `sample`, `filter`, and `neighbor`.

---

## Pages

| Page | What you'll find |
|------|-----------------|
| [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) | Installation, first example, 5-minute quickstart |
| [[Variable Types](https://claude.ai/chat/Variable-Types)](Variable-Types) | Continuous, Discrete, Integer, Categorical — API and examples |
| [[Engineering Spaces](https://claude.ai/chat/Engineering-Spaces)](Engineering-Spaces) | ACIRebar, SteelSection, ConcreteGrade, SoilSPT, SeismicZoneTBDY |
| [[Optimizer Parameters](https://claude.ai/chat/Optimizer-Parameters)](Optimizer-Parameters) | Every parameter explained with guidance on how to choose values |
| [[Advanced Features](https://claude.ai/chat/Advanced-Features)](Advanced-Features) | Bandwidth narrowing, resume/checkpoint, evaluation cache, CSV logging |
| [[Custom Variables](https://claude.ai/chat/Custom-Variables)](Custom-Variables) | Subclass, factory function, plugin registry |
| [[Algorithm Background](https://claude.ai/chat/Algorithm-Background)](Algorithm-Background) | How Harmony Search works, enhancements, references |
| [[Contributing](https://claude.ai/chat/Contributing)](Contributing) | How to contribute, run tests, write new spaces |

---

## Quick example

```python
from harmonix import DesignSpace, Continuous, Integer, Minimization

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
```

---

## Installation

```bash
pip install harmonix
```

Requires Python 3.8+. No mandatory dependencies beyond the standard library.