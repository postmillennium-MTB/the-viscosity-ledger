# CLAUDE.md

Brief for AI-assisted work on this repository. `README.md` explains the tool and its math; this file explains how to change it safely.

## What this is

The Viscosity Ledger: a teaching model of a mountain bike fork's damping and spring curves, showing what oil choice and temperature do. All code is in `index.html`, which also loads the icon files and `pmr-caribou-pattern.webp` (header background) from this repository. `pmr-caribou-pattern.png` is the full-size original artwork; the page no longer loads it. There is no build step, package manager or test suite. To run it, open the file in a browser.

It is a model, not a dyno. Shapes and percentages matter; newtons are illustrative.

## How to work here

- Changes are applied through GitHub's web editor. Deliver complete files, not patches or "add this to your CSS".
- Explain each change and its tradeoff in plain English.
- Ask before restructuring anything that touches most of the file.
- Keep it one file: no frameworks, no new runtime dependencies.
- Mobile first: check every change at 390 px wide as well as on desktop.
- Never invent an oil figure. Keep the Verified / Reasoned / Picked tiers accurate when a formula or constant changes.
- Formulas are written in three places (code, the "Under the Hood" panel, the README). Change all three together.

## Map of `index.html`

Search for these banner comments. Line numbers drift.

| Banner | Holds |
|---|---|
| `OIL LIBRARY` | damper oils and bath oils: cSt at 40 and 100 °C, viscosity index |
| `CONFIGS` | default setup and the three comparison slots |
| `PHYSICS` | viscosity (ASTM D341), parallel bleed and shim-stack damper (`compForce`, `rebForce`, `compKnee`), two-chamber air spring (`springF`, `SPRING`), `hboF`, heat soak |
| `FORK CAP DIALS`, `CHART UTILS`, `MINI CHARTS`, `AMBIENT BAR`, `PANEL A`, `PANEL B` | controls and charts |
| `SYNC CONTROLS`, `EVENTS`, `THEME` | UI wiring |
| `QUICK LOOK`, `DEMO SCENARIO` | preset setups; they find oils by exact name |
| `CONVERSATION`, `RUN SWEEP` | generated commentary and the five-run chart |
| `ALTITUDE & ATMOSPHERE` | gauge-pressure calculator |

## Data rules

- Each oil has `n` (name), `v40`, `v100` (cSt) and `vi`.
- Check `vi` against ASTM D2270 computed from `v40` and `v100`. If they differ by more than about 10, record the computed value and note the source's figure.
- Renaming an oil breaks any preset that looks it up by name.
- Published figures only. Label estimates.

## Before calling a change done

After the December 2026 fixes, checks 2 to 9 pass when the tool's own functions are called directly. The 390 px layout and contrast still need a look in a real browser. A failure is a bug to fix, not behavior to preserve.

1. No console errors, nothing after `</html>`, no sideways scrolling at 390 px.
2. Air spring: adding a volume token raises force at bottom-out and changes little in the first third of travel.
3. Damping: past the crossover the slope is lower than below it. Check at 15, 68 and 100 °F, with and without heat soak.
4. Every slider updates every readout that depends on it (ambient drives oil temperature, viscosity and the hint; compression crossover drives a linked rebound crossover).
5. Gas-law work uses absolute pressure and absolute temperature (kelvin or Rankine).
6. Altitude changes a tire's gauge pressure. It barely changes the spring force of a sealed fork or shock chamber.
7. Generated commentary agrees with the numbers printed beside it.
8. No curve is silently flattened at the top of a chart axis.
9. Every temperature appears in both °C and °F.

## Deployment

- Live at https://postmillennium-mtb.github.io/the-viscosity-ledger/.
- The page at postmillenniumrenaissance.com/viscosity-ledger/ embeds that URL. The wrapper lives in the site's own repository.
- Links that leave the tool use `target="_top"` so they do not load inside the frame.
