# Examples

Download a file and open it in any browser. The two Widget demos load MathJax and a font from public CDNs; offline they fall back to plain-text maths. The Ultra demo needs no internet.

| File | What it shows |
|---|---|
| `how-to-use.html` | A 50-second walkthrough: copy the prompt, paste it into any AI, fill in your profile, ask with a mode, or upload the files once. |
| `ultra-puzzle-demo.html` | A small Ultra page you can click through: a player whose slider stops at 🔒 puzzle gates until you pick the right step, an explore lab, a notebook page with common traps, and a quiz. |
| `widget-demo-basic.html` | Solving 2x + 3 = 7. Terms slide and morph while two lines on a graph move but always cross at x = 2. |
| `widget-demo-pointers.html` | A real Calculus homework step (finding a and b for an inflection point). Highlight boxes and arrows point at exactly the term being explained, including a curved "substitute here" arrow. |

### Other subjects

Full lessons made by an AI following `TMA_SKILLS.md`, then cleaned up. They aren't in the AI pack (to keep it small), but an AI can open them as references.

| File | What it shows |
|---|---|
| `physics-friction-ultra.html` | Ultra: a 5 kg box pulled at 30° with friction. Force diagram, 2 puzzle gates, an explore lab, a notebook page and a quiz. |
| `chem-water-3d.html` | A 3D water molecule you can rotate and zoom, with the 104.5° bond angle, bond length and lone pairs. Needs internet for three.js; shows a flat drawing if it can't load. |
| `circuit-current-flow.html` | Widget: 12 V with 4 Ω in series with 6 Ω ∥ 3 Ω. Moving dots show the current, faster where more current flows, and the split at the junction. |
| `code-loop-widget.html` | Widget: a C loop with `continue`. The current line is highlighted, an arrow shows where `continue` jumps, and a trace follows `i` and `s`. |

All were built with the recipe in [`../TMA_WIDGET_ENGINE.md`](../TMA_WIDGET_ENGINE.md).
