# Engineering tools

Browser-based calculation tools for structural integrity and manufacturing engineering. Each tool is a single HTML page with no installation or server needed.

## BS 7910 integrity suite

**Live demo:** https://arashazhang.github.io/my-engineering-tools/bs7910/

An interactive fracture and fatigue assessment of a semi-elliptical surface flaw in a flat plate, following the failure assessment diagram (FAD) approach of BS 7910.

### What it does

- **Failure assessment diagram:** plots the assessment point (Lr, Kr) against the FAD curve and reports pass or fail.
- **Fatigue crack growth:** integrates the Paris law from the current flaw size to failure and plots crack depth against cycles and growth rate against ΔK.
- **Remaining life and inspection interval:** estimates cycles to failure and sets the next inspection at 50% of remaining life.
- **Residual stress:** treats welding residual stress as a secondary stress, so it contributes to Kr but not to Lr.
- **Built-in guidance:** every input has a short explanation of its meaning, the formula it enters and its validity limits.

### Inputs

| Group | Parameters |
|---|---|
| Geometry | Wall thickness t, crack depth a, surface length 2c |
| Material | Yield strength σy, fracture toughness Kmat |
| Loading | Primary membrane stress σm, residual stress σres, stress range Δσ |
| Fatigue law | Paris constants C and m, threshold ΔKth |

### Assumptions and limitations

- Flat plate under membrane loading only; bending is not active yet.
- Stress intensity uses a Newman-Raju type shape factor; the reference stress is a simplified flat-plate expression, not the full BS 7910 Annex P solution.
- The FAD curve is the Level 2A form: Kr = (1 − 0.14 Lr²) × [0.3 + 0.7 exp(−0.65 Lr⁶)], with a cut-off at Lr,max. Before any use beyond demonstration, check the curve and solutions against the current edition of BS 7910.
- **For education and demonstration only. Do not use it for safety-critical decisions.**

### Built with

HTML, CSS and JavaScript, [Plotly](https://plotly.com/javascript/) for plots and [MathJax](https://www.mathjax.org/) for equations.

## Licence

MIT. See [LICENSE](LICENSE).
