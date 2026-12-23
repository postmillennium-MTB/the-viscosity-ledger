# The Viscosity Ledger

An interactive damping-curve explorer for mountain bike forks. Set a baseline, build up to two
comparison setups, and see what oil choice and temperature do to a fork that nobody touched.

All code and data live in one `index.html`, with no frameworks or outside scripts. It also needs the
files beside it: the header background (`pmr-caribou-pattern.webp`) and the favicon and app-icon
images. Served by GitHub Pages from this repository.

**Live:** https://postmillennium-mtb.github.io/the-viscosity-ledger/

---

## Why this exists

Manufacturer dyno charts show you what a clicker does. They don't show you what a chairlift does.

Two 10wt fork oils can be identical on the bottle, identical at 40 °C (104 °F), and nearly **2× apart at
0 °C (32 °F)** — because they have different viscosity indices. Almost nobody checks VI when buying oil.
This tool exists to make that difference visible.

---

## What it does

- **Three comparison setups** (baseline + two), each with its own colour and line style, plotted together
- **Fork-cap dials** for LSC / HSC / LSR / HSR — drag to rotate, or use the arrows
- **14 damper fluids and 4 bath oils** with published cSt and VI figures
- **Ambient temperature** (−10 to 105 °F / −23 to 41 °C) plus heat soak, combining into actual oil temperature
- **Damping circuit controls** the clickers can't reach: free bleed, compression crossover,
  independent rebound crossover, cavitation ceiling
- **Volume tokens** from −1.5 to +3. Tokens raise bottom-out force; negative tokens (Noken-style
  high-volume air cap) flatten the spring curve
- **Simulate 5 runs** — progressive heat build across a day, drawn as a fan of curves, with a
per-run commentary underneath that reads the ambient temperature first and then works through
what the heat did to that specific set of five laps
- **3D surface** *(work in progress)* — compression or rebound force over shaft speed × oil
temperature, with a cavitation plane, a rotatable view and an X/Y/Z key
- **Conversation panel** — plain-prose comparison of the active setups, with an
  "explain it to me like I'm 10" version underneath
- **Under the Hood panel** — every formula, with confidence tiering
- **Dual units everywhere** — every temperature in the tool is given in both °C and °F

---

## The 3D surface — status

The 3D panel is explicitly a work in progress and says so on screen.

What works: a true azimuth rotation (⟲ / ⟳ in 15° steps, plus RESET), axis placement that follows
the rotation so tick labels always sit outside the box, an X/Y/Z key above the chart, and tap-to-read
values off the surface.

What doesn't yet: the surface is depth-sorted with a painter's algorithm on quad centroids, which
can mis-layer where the sheet folds back on itself. Fixing it properly means sorting triangles rather
than quads. Read the 3D panel as a shape; the 2D panel is the trustworthy view.

---

## The math

### Damping curve

Two oil paths in parallel. The **bleed** is a fixed hole: force rises in a straight line with shaft
speed. The **shim stack** is a spring-loaded valve: it stays shut until the force reaches its crack
force, then lets extra oil past.

```
F ≤ F_crack :   F = k_low · v                                  stack shut, bleed only
F > F_crack :   v = F / k_low + ( (F − F_crack) / k_high )^(1/n)   bleed flow + stack flow

F_crack = k_low,ref · v_cross      k_low at the reference oil and temperature
v_knee  = F_crack / k_low          where the stack actually opens today
```

The tool solves the second line for F at each speed. Once the stack opens, oil has two ways out, so
the slope above the knee is always lower than the bleed slope below it: the curve bends down
(digressive) for any oil at any temperature. `n` sets how quickly the stack opens up. This build runs
**n = 0.82** compression, **0.85** rebound. Not currently exposed as a control.

The crack force is set by the shims, not the oil, so the **crossover** slider names the knee speed at
20 °C (68 °F) on the default oil. Thin hot oil has to move faster to reach the crack force, so the
knee moves later; thick cold oil reaches it sooner.

### Coefficients

```
k_low  = (clicker term) × bleedF × μ^0.90
k_high = (tune term)    × μ^0.28

bleedF = 1 / (0.45 + (bleed/10) × 1.15)
μ      = ν(oil, T) / ν_ref          ν_ref = Motorex 10 at 20 °C (68 °F)

comp: clicker = 0.55 + (LSC/22) × 1.95 ,  tune = 3.2 × (0.6 + (HSC/6) × 1.4)
reb : clicker = 0.50 + (LSR/19) × 1.60 ,  tune = 2.8 × (0.6 + (HSR/6) × 1.4)
```

The two viscosity exponents are the load-bearing assumption. Low-speed flow is bleed-orifice
dominated and close to laminar, so force tracks viscosity nearly linearly (0.90). High-speed flow
through shim ports is closer to turbulent and much less viscosity-sensitive (0.28). That gap is why
heat takes far more from low-speed support than from big-hit control.

### Viscosity vs. temperature — ASTM D341 (Walther)

Solved from each oil's published 40 °C (104 °F) and 100 °C (212 °F) points:

```
log₁₀( log₁₀( ν + 0.7 ) ) = A − B · log₁₀( T )        T in kelvin

B = [ LL(ν₄₀) − LL(ν₁₀₀) ] / [ log₁₀(373.15) − log₁₀(313.15) ]
A = LL(ν₄₀) + B · log₁₀(313.15)
```

### Oil temperature

```
T_oil   = T_ambient + soak
soak(n) = 40 · ( 1 − e^(−n/2) )        n = run number
```

Each run adds less heat than the one before, approaching an equilibrium the damper can shed.

### Spring, bottom-out, friction

```
F_spring(x) = A · P₀ · [ (V₊ / (V₊ − A·x))^1.4 − (V₋ / (V₋ + A·x))^1.4 ]

P₀ = psi × 6894.757 + 101325         absolute charge pressure, Pa
A  = 8 cm²    V₊ = 200 cc − 10 cc × tokens    V₋ = 80 cc

F_hbo(x)    = 1800 · ((x − 145)/25)^1.5 · speedMult · μ^0.4     x > 145 mm only
speedMult   = 0.5 slow / 1.0 med / 1.8 fast

F_stiction  = 8 + 26 · (ν_bath / 32)^0.45
```

Two sealed gas chambers compressed adiabatically. The positive chamber shrinks as the fork
compresses and the negative chamber grows, which softens the first part of the stroke. A volume token
takes air out of the positive chamber, so bottom-out force rises while the first third barely changes.
Negative tokens add volume back and flatten the curve toward coil-like. Piston area and chamber
volumes are representative of a 35–38 mm fork, not measured from any one fork.

### Cavitation

A flat ceiling at **1950 N**. Above it the model isn't describing anything real. It marks where a
fork-sized damper tends to run out of oil supply and go harsh — not a calculated limit.

---

## Confidence tiering

| Tier | What |
|---|---|
| **Verified** | Walther / ASTM D341 is the industry-standard viscosity–temperature relation. Oil cSt and VI figures are manufacturer-published. The parallel bleed and shim-stack structure and the two-chamber adiabatic air spring follow established damper and gas theory. |
| **Reasoned** | Viscosity exponents 0.90 and 0.28. Digressive `n` of 0.82 / 0.85. Heat-soak time constant. Direction defensible, exact values not measured. |
| **Picked** | All absolute force magnitudes — the air-spring piston area and chamber volumes, 1800 N HBO scale, 1950 N cavitation ceiling, bleed and stiction coefficients. Tuned to look plausible, not fitted to any dyno. |

**Read the shapes and the percentages, not the newtons.** The relationships — how a curve bends, how
far two oils diverge when cold, how much low speed fades relative to high speed — are the part worth
trusting. Absolute forces are illustrative.

No dyno data from any manufacturer was used. Nothing here has been validated against a real damper.

---

## Known gaps

- Seal and bushing friction is folded into one bath-oil term rather than modelled
- The negative spring is a fixed 80 cc chamber; top-out is not modelled
- Rebound and compression share a single bleed value
- Shaft-speed distribution across real terrain isn't represented, so the chart weights the whole
  velocity range equally even though a rider spends most of their time in a narrow band of it
- `n` (shim stack character) is hardcoded digressive and not adjustable
- **Air-spring pressure rise with heat is not modelled.** A sealed gas volume gains roughly 3–4 %
pressure per 10 °C (18 °F), so a hot fork is slightly *stiffer* in spring while being clearly *softer* in
damping. The two effects fight each other and only one of them is on the chart. The 5-run commentary
calls this out and estimates the pressure, but Panel B still draws the spring at the pressure you set
- Also absent: seal swell, oil aeration after repeated cycling, and heat anywhere outside the fork
- The heat-soak curve's 40 °C (72 °F rise) ceiling and two-run time constant are picked, not measured. A
90-second lift lap and a twenty-minute alpine descent are not the same five runs

## Corrections made during development

An earlier build tied the rebound crossover to compression at a fixed **0.87** ratio. That number had
no source. There is no published rebound-to-compression knee ratio, because the two are set by
physically separate components — rebound has its own crossover gap and shim stack. The rod-area
argument actually points the other way: because the rod occupies part of the bore, a rebound stroke
displaces less oil per mm of travel, so reaching shim-crack flow takes a *higher* shaft velocity.
Rebound crossover is now an independent control defaulting to linked at 1.00.

December 2026 review fixes:

- **Volume tokens worked backwards.** The old spring used tokens as an exponent on the fraction of
  travel used, which pinned every setup to the same bottom-out force and made more tokens softer.
  Replaced with the two-chamber gas model above.
- **The damping knee bent the wrong way.** The old high-speed term started almost vertical at the
  knee, so the warm curve got steeper above the crossover, not flatter. Replaced with the parallel
  bleed and shim-stack model above. High-speed forces come out lower than before (about 30 % at
  700 mm/s at 20 °C / 68 °F); low-speed forces below the knee are unchanged.
- **Altitude.** The altitude panel now says what it changes per component: a tire's gauge pressure
  is real, a sealed fork or shock air spring barely changes, and air trapped in fork lowers pushes back.
  The unused altitude term was removed from the spring formula.
- **Maxima Bicycle Fork 5wt VI** corrected from 150 to 96 (ASTM D2270 from its own 40 °C and 100 °C
  figures; the source table's recalculated column says 98).
- Charts now grow their force axis instead of drawing anything above it as a flat line.

---

## Data sources

Oil viscosity figures are collated from published suspension-fluid comparison tables and are
manufacturer-claimed rather than independently measured. Viscosity index figures were checked against
ASTM D2270 computed from each oil's own 40 °C and 100 °C viscosities; all agree within about 10
except the Maxima 5wt entry noted above. The Motorex SuperGliss / Fox 20wt Gold
pairing rests on a single enthusiast teardown and is the weakest figure in the set.

Damper theory background: Shim ReStackor (restackor.com). Negative token concept: MRP Noken.

---

## Licence

Copyright (c) 2026 Post Millennium Renaissance (https://www.postmillenniumrenaissance.com).

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE). In short: free to use, copy, modify and share for any noncommercial purpose, including personal use, research, education, and use by charities, environmental-protection organizations and government institutions. Commercial use needs a separate license; ask through postmillenniumrenaissance.com. Copies must keep the `Required Notice:` line in `LICENSE`. The license text controls over this summary.

Facts, figures and quotations taken from third-party studies and sources remain the property of their authors. This license covers only this project's own code, selection and arrangement of material, and original text. Third-party components keep their own licenses.
