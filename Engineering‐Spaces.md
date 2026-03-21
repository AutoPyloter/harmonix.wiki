<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Engineering Spaces</h1>
<p>harmonix ships six domain-specific variable types for structural, geotechnical, and seismic engineering. Each encodes a discrete catalogue of physically meaningful choices and enforces domain-specific feasibility rules internally — the optimiser never sees invalid designs.</p>
<hr>
<h2>Table of contents</h2>
<ul>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#acirebar">ACIRebar</a> — ACI 318 single-row reinforcement</li>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#acidoublerebar">ACIDoubleRebar</a> — ACI 318 double-row reinforcement</li>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#steelsection">SteelSection</a> — Standard I-sections (IPE, HEA, HEB, W)</li>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#concretegrade">ConcreteGrade</a> — EN 206 concrete strength classes</li>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#soilspt">SoilSPT</a> — TBDY 2018 soil profiles by SPT-N</li>
<li><a href="https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#seismiczonetbdy">SeismicZoneTBDY</a> — TBDY 2018 seismic hazard zones</li>
</ul>
<hr>
<h2>ACIRebar</h2>
<p>Single-row reinforcement satisfying ACI 318-19 ductility and spacing requirements.</p>
<h3>What it checks</h3>
<p>For every (diameter, bar count) combination the following must hold:</p>

Check | Formula
-- | --
Minimum steel ratio | ρ ≥ max(0.25√f'c / fy, 1.4 / fy)
Maximum steel ratio | ρ ≤ 0.85 β₁ (f'c / fy) × 0.003 / 0.007
Tension-controlled | c < c_max = d_net × εcu / (εcu + 0.004)
Clear bar spacing | s_clear ≥ max(d_b, 25 mm)


<h3>Usage</h3>
<pre><code class="language-python">from harmonix import SeismicZoneTBDY

# All 25 zones
space.add("zone", SeismicZoneTBDY())

# Filter by hazard level
space.add("zone", SeismicZoneTBDY(hazard_levels=["DD-2"]))

# Filter by site class
space.add("zone", SeismicZoneTBDY(site_classes=["ZC", "ZD"]))

# Combined filter
space.add("zone", SeismicZoneTBDY(
    hazard_levels=["DD-2", "DD-3"],
    site_classes=["ZC", "ZD", "ZE"],
))
</code></pre>
<h3>Decoding</h3>
<pre><code class="language-python">idx = result.best_harmony["zone"]
zone = zone_var.decode(idx)

print(zone.name)          # "DD-2 / ZD"
print(zone.hazard_level)  # "DD-2"
print(zone.site_class)    # "ZD"
print(zone.Ss)            # Short-period spectral acceleration [g]
print(zone.S1)            # 1-second spectral acceleration [g]
print(zone.SDS)           # Design short-period acceleration [g]
print(zone.SD1)           # Design 1-second acceleration [g]
print(zone.PGA)           # Peak ground acceleration [g]
</code></pre>
<h3>Neighbor behaviour</h3>
<p><code>neighbor()</code> moves to an adjacent zone ordered by SDS value, providing smooth transitions in the seismic hazard space rather than random jumps.</p>
<hr>
<h2>Combining engineering spaces</h2>
<p>All engineering variables are context-aware. A common pattern is to chain ConcreteGrade → depth → ACIRebar so that rebar feasibility is checked against the actual concrete strength:</p>
<pre><code class="language-python">from harmonix import DesignSpace, Continuous, Discrete, ACIRebar, ConcreteGrade

space = DesignSpace()

grade_var = ConcreteGrade(min_grade="C20/25", max_grade="C50/60")
space.add("grade_idx", grade_var)

space.add("b", Discrete(200.0, 50.0, 600.0))   # beam width [mm]
space.add("d", Discrete(300.0, 50.0, 900.0))   # effective depth [mm]

rebar_var = ACIRebar(
    d_expr  = lambda ctx: ctx["d"] / 1000.0,   # mm → m
    cc_expr = 60.0,
    fc      = lambda ctx: grade_var.decode(ctx["grade_idx"]).fck_MPa,
    fy      = 420.0,
)
space.add("rebar", rebar_var)

def objective(h):
    grade = grade_var.decode(h["grade_idx"])
    code  = h["rebar"]
    if code is None:
        return 1e9, 1e6
    dia_mm, count = rebar_var.decode(code)
    # ... compute moment capacity and cost
    return cost, penalty
</code></pre>
<p>See <code>examples/07_rc_section_full.py</code> for a complete worked example.</p></body></html><!--EndFragment-->
</body>
</html># Engineering Spaces

harmonix ships six domain-specific variable types for structural, geotechnical, and seismic engineering. Each encodes a discrete catalogue of physically meaningful choices and enforces domain-specific feasibility rules internally — the optimiser never sees invalid designs.

---

## Table of contents

- [[ACIRebar](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#acirebar)](#acirebar) — ACI 318 single-row reinforcement
- [[ACIDoubleRebar](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#acidoublerebar)](#acidoublerebar) — ACI 318 double-row reinforcement
- [[SteelSection](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#steelsection)](#steelsection) — Standard I-sections (IPE, HEA, HEB, W)
- [[ConcreteGrade](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#concretegrade)](#concretegrade) — EN 206 concrete strength classes
- [[SoilSPT](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#soilspt)](#soilspt) — TBDY 2018 soil profiles by SPT-N
- [[SeismicZoneTBDY](https://claude.ai/chat/b3201d9d-7b20-443b-a1cc-0de9ca5d777e#seismiczonetbdy)](#seismiczonetbdy) — TBDY 2018 seismic hazard zones

---

## ACIRebar

Single-row reinforcement satisfying ACI 318-19 ductility and spacing requirements.

### What it checks

For every (diameter, bar count) combination the following must hold:

| Check | Formula |
|-------|---------|
| Minimum steel ratio | ρ ≥ max(0.25√f'c / fy, 1.4 / fy) |
| Maximum steel ratio | ρ ≤ 0.85 β₁ (f'c / fy) × 0.003 / 0.007 |
| Tension-controlled | c < c_max = d_net × εcu / (εcu + 0.004) |
| Clear bar spacing | s_clear ≥ max(d_b, 25 mm) |

### Available bar sizes

| Index | Diameter (mm) | Area / 50 mm width (mm²) |
|-------|--------------|--------------------------|
| 0 | 9.5 (No. 3) | 1418 |
| 1 | 12.7 (No. 4) | 2530 |
| 2 | 15.9 (No. 5) | 3960 |
| 3 | 19.1 (No. 6) | 5700 |
| 4 | 22.2 (No. 7) | 7760 |
| 5 | 25.4 (No. 8) | 10160 |
| 6 | 28.7 (No. 9) | 12960 |
| 7 | 32.3 (No. 10) | 16290 |
| 8 | 35.8 (No. 11) | 20070 |
| 9 | 43.0 (No. 14) | 28970 |
| 10 | 57.3 (No. 18) | 51480 |

Bar counts range from 4 to 41.

### Usage

```python
from harmonix import DesignSpace, Continuous, ACIRebar

space = DesignSpace()
space.add("d",     Continuous(0.30, 1.20))   # effective depth [m]
space.add("rebar", ACIRebar(
    d_expr  = lambda ctx: ctx["d"],          # effective depth from context [m]
    cc_expr = 60.0,                          # cover to bar centroid [mm]
    fc      = 30.0,                          # concrete compressive strength [MPa]
    fy      = 420.0,                         # steel yield strength [MPa]
))
```

`fc` and `fy` also accept callables for context-dependent values:

```python
space.add("grade", ConcreteGrade())
space.add("rebar", ACIRebar(
    d_expr  = lambda ctx: ctx["d"],
    cc_expr = 60.0,
    fc      = lambda ctx: ctx["grade_props"].fck_MPa,
    fy      = 420.0,
))
```

### Decoding

```python
code = result.best_harmony["rebar"]
diameter_mm, bar_count = rebar_var.decode(code)
print(rebar_var.describe(code))
# "8 bars of Ø22.20 mm"
```

---

## ACIDoubleRebar

Double-row reinforcement. Encodes two independent (diameter, count) pairs. The second row uses the same bar size as the first.

### Usage

```python
from harmonix import ACIDoubleRebar

space.add("rebar", ACIDoubleRebar(
    d1_expr = 0.55,    # effective depth to top row [m]
    d2_expr = 0.50,    # effective depth to bottom row [m]
    cc_expr = 60.0,
    fc      = 30.0,
    fy      = 420.0,
))
```

### Decoding

```python
code = result.best_harmony["rebar"]
dia_mm, count1, count2 = rebar_var.decode(code)
```

---

## SteelSection

Standard I-sections from the built-in catalogue. Supports IPE, HEA, HEB, and W-sections.

### Built-in catalogue

| Series | Profiles | Range |
|--------|----------|-------|
| IPE | 20 | IPE 80 – IPE 600 |
| HEA | 14 | HEA 100 – HEA 500 |
| HEB | 14 | HEB 100 – HEB 500 |
| W | 17 | W 6×9 – W 36×194 |

### Usage

```python
from harmonix import SteelSection

# All sections
space.add("section", SteelSection())

# Filter by series
space.add("section", SteelSection(series=["IPE", "HEA"]))

# Custom catalogue from JSON file
space.add("section", SteelSection(catalogue="my_sections.json"))
```

### Custom catalogue format (JSON)

```json
[
  {
    "name": "IPE 200",
    "series": "IPE",
    "h_mm": 200, "b_mm": 100,
    "tf_mm": 8.5, "tw_mm": 5.6,
    "A_cm2": 28.5,
    "Iy_cm4": 1943, "Wy_cm3": 194.3,
    "Iz_cm4": 142.4, "Wz_cm3": 28.5,
    "mass_kg_m": 22.4
  }
]
```

### Decoding

```python
idx = result.best_harmony["section"]
sec = section_var.decode(idx)

print(sec.name)          # "IPE 330"
print(sec.series)        # "IPE"
print(sec.h_mm)          # 330
print(sec.b_mm)          # 160
print(sec.A_cm2)         # 62.6
print(sec.Iy_cm4)        # 11770
print(sec.Wy_cm3)        # 713
print(sec.mass_kg_m)     # 49.1
print(section_var.describe(idx))   # "IPE 330  (h=330mm, A=62.6cm², Iy=11770cm⁴)"
```

### SectionProperties fields

| Field | Unit | Description |
|-------|------|-------------|
| `name` | — | Profile name |
| `series` | — | Series (IPE, HEA, HEB, W) |
| `h_mm` | mm | Total height |
| `b_mm` | mm | Flange width |
| `tf_mm` | mm | Flange thickness |
| `tw_mm` | mm | Web thickness |
| `A_cm2` | cm² | Cross-sectional area |
| `Iy_cm4` | cm⁴ | Second moment of area (strong axis) |
| `Wy_cm3` | cm³ | Elastic section modulus (strong axis) |
| `Iz_cm4` | cm⁴ | Second moment of area (weak axis) |
| `Wz_cm3` | cm³ | Elastic section modulus (weak axis) |
| `mass_kg_m` | kg/m | Mass per unit length |

---

## ConcreteGrade

EN 206 concrete strength classes from C12/15 to C90/105.

### Available grades

| Grade | fck (MPa) | fck,cube (MPa) | fcm (MPa) | Ecm (GPa) |
|-------|-----------|----------------|-----------|-----------|
| C12/15 | 12 | 15 | 20 | 27.1 |
| C16/20 | 16 | 20 | 24 | 28.9 |
| C20/25 | 20 | 25 | 28 | 30.0 |
| C25/30 | 25 | 30 | 33 | 31.5 |
| C30/37 | 30 | 37 | 38 | 32.8 |
| C35/45 | 35 | 45 | 43 | 34.1 |
| C40/50 | 40 | 50 | 48 | 35.2 |
| C45/55 | 45 | 55 | 53 | 36.3 |
| C50/60 | 50 | 60 | 58 | 37.3 |
| C55/67 | 55 | 67 | 63 | 38.2 |
| C60/75 | 60 | 75 | 68 | 39.1 |
| C70/85 | 70 | 85 | 78 | 40.7 |
| C80/95 | 80 | 95 | 88 | 42.2 |
| C90/105 | 90 | 105 | 98 | 43.6 |

Formulas follow EN 1992-1-1 (EC2):
- **fcm** = fck + 8 MPa
- **fctm** = 0.30 × fck^(2/3) for fck ≤ 50 MPa
- **Ecm** = 22 × (fcm/10)^0.3 GPa

### Usage

```python
from harmonix import ConcreteGrade

# All grades
space.add("grade", ConcreteGrade())

# Restrict range
space.add("grade", ConcreteGrade(min_grade="C25/30", max_grade="C50/60"))
```

### Decoding

```python
idx = result.best_harmony["grade"]
props = grade_var.decode(idx)

print(props.name)        # "C30/37"
print(props.fck_MPa)     # 30
print(props.fcm_MPa)     # 38
print(props.fctm_MPa)    # 2.90
print(props.Ecm_GPa)     # 32.8
print(props.eps_cu)      # 3.5  (ultimate compressive strain ‰)
```

### ConcreteGradeProperties fields

| Field | Unit | Description |
|-------|------|-------------|
| `name` | — | Grade designation (e.g. "C30/37") |
| `fck_MPa` | MPa | Characteristic cylinder strength |
| `fck_cube_MPa` | MPa | Characteristic cube strength |
| `fcm_MPa` | MPa | Mean cylinder strength |
| `fctm_MPa` | MPa | Mean tensile strength |
| `Ecm_GPa` | GPa | Secant modulus of elasticity |
| `eps_cu` | ‰ | Ultimate compressive strain |

---

## SoilSPT

TBDY 2018 soil profiles classified by SPT-N value. Used for site class determination in Turkish seismic code.

### Available profiles

| Site class | Description | SPT-N range | φ (°) | cu (kPa) | Vs,30 (m/s) |
|-----------|-------------|-------------|-------|-----------|------------|
| ZA | Hard rock | — | — | — | > 1500 |
| ZB | Rock | — | — | — | 760–1500 |
| ZC | Dense soil / soft rock | > 50 | 40 | > 250 | 360–760 |
| ZD | Stiff soil | 15–50 | 32 | 70–250 | 180–360 |
| ZE | Soft soil | < 15 | 28 | < 70 | < 180 |

### Usage

```python
from harmonix import SoilSPT

# All profiles
space.add("soil", SoilSPT())

# Filter by site class
space.add("soil", SoilSPT(site_classes=["ZC", "ZD"]))

# Filter by SPT-N range
space.add("soil", SoilSPT(N_min=15, N_max=50))
```

### Decoding

```python
idx = result.best_harmony["soil"]
profile = soil_var.decode(idx)

print(profile.site_class)   # "ZD"
print(profile.N_lo)         # 15
print(profile.N_hi)         # 50
print(profile.phi_deg)      # 32
print(profile.cu_kPa)       # 70
print(profile.vs30_mps)     # 270
```

---

## SeismicZoneTBDY

TBDY 2018 (Turkish Building Earthquake Code) seismic hazard zones. Combines 5 hazard levels (DD-1 to DD-5) with 5 site classes (ZA–ZE) for 25 total zones.

### Hazard levels

| Level | Return period | Description |
|-------|--------------|-------------|
| DD-1 | 2475 years | Very rare earthquake (2% in 50 years) |
| DD-2 | 475 years | Rare earthquake (10% in 50 years) |
| DD-3 | 72 years | Occasional earthquake (50% in 50 years) |
| DD-4 | 43 years | Frequent earthquake (68% in 50 years) |

### Usage

```python
from harmonix import SeismicZoneTBDY

# All 25 zones
space.add("zone", SeismicZoneTBDY())

# Filter by hazard level
space.add("zone", SeismicZoneTBDY(hazard_levels=["DD-2"]))

# Filter by site class
space.add("zone", SeismicZoneTBDY(site_classes=["ZC", "ZD"]))

# Combined filter
space.add("zone", SeismicZoneTBDY(
    hazard_levels=["DD-2", "DD-3"],
    site_classes=["ZC", "ZD", "ZE"],
))
```

### Decoding

```python
idx = result.best_harmony["zone"]
zone = zone_var.decode(idx)

print(zone.name)          # "DD-2 / ZD"
print(zone.hazard_level)  # "DD-2"
print(zone.site_class)    # "ZD"
print(zone.Ss)            # Short-period spectral acceleration [g]
print(zone.S1)            # 1-second spectral acceleration [g]
print(zone.SDS)           # Design short-period acceleration [g]
print(zone.SD1)           # Design 1-second acceleration [g]
print(zone.PGA)           # Peak ground acceleration [g]
```

### Neighbor behaviour

`neighbor()` moves to an adjacent zone ordered by SDS value, providing smooth transitions in the seismic hazard space rather than random jumps.

---

## Combining engineering spaces

All engineering variables are context-aware. A common pattern is to chain ConcreteGrade → depth → ACIRebar so that rebar feasibility is checked against the actual concrete strength:

```python
from harmonix import DesignSpace, Continuous, Discrete, ACIRebar, ConcreteGrade

space = DesignSpace()

grade_var = ConcreteGrade(min_grade="C20/25", max_grade="C50/60")
space.add("grade_idx", grade_var)

space.add("b", Discrete(200.0, 50.0, 600.0))   # beam width [mm]
space.add("d", Discrete(300.0, 50.0, 900.0))   # effective depth [mm]

rebar_var = ACIRebar(
    d_expr  = lambda ctx: ctx["d"] / 1000.0,   # mm → m
    cc_expr = 60.0,
    fc      = lambda ctx: grade_var.decode(ctx["grade_idx"]).fck_MPa,
    fy      = 420.0,
)
space.add("rebar", rebar_var)

def objective(h):
    grade = grade_var.decode(h["grade_idx"])
    code  = h["rebar"]
    if code is None:
        return 1e9, 1e6
    dia_mm, count = rebar_var.decode(code)
    # ... compute moment capacity and cost
    return cost, penalty
```

See `examples/07_rc_section_full.py` for a complete worked example.