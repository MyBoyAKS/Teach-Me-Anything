# Teach Me Anything widget engine: how to build the "video" page

*Part of Teach Me Anything. Read this only when building a Widget or Ultra page described in `TMA_SKILLS.md`.*

A recipe any AI (or person) can follow to build the Widget player. Working examples: `examples/widget-demo-basic.html`, `examples/widget-demo-pointers.html` and `examples/ultra-puzzle-demo.html` (a small Ultra page with puzzle gates, a lab, a notebook page and a quiz). They are in the AI pack, or at https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/examples/.

---

## 1. Data: chapters → frames → tokens

```js
const t  = (id, tex, cls) => ({id, tex, c: cls || ''});        // one token
const fr = (id, top, bot) => ({frac: true, id, top, bot});      // a fraction made of tokens
const BR = {br: true};                                         // line break

const CH = [
  { name: 'Substitute', frames: [
    { row: [t('A','a'), t('P','+'), t('B','b'), t('e1','='), t('T3','3'), BR,
            t('B2','b'), t('e2','='), t('m3','-3a')],
      say:  'Equation (2) says b is the same thing as −3a.',     // main sentence
      note: 'So wherever we see b in (1), we can put −3a.',      // note box
      hold: 7,                                                  // seconds to read
      g:    { a: -1 },                                          // graph state
      pt:   [ { from: 'm3', to: 'B', label: 'put −3a here' } ]  // pointers
    },
    { row: [t('A','a'), t('P','+'), t('B','(-3a)'), t('e1','='), t('T3','3')],
      say: 'b is replaced by (−3a).', note: '…', hold: 6,
      pt: [ { ids: ['B'], label: 'was b', side: 'top' } ] }
  ]}
];
```

**Token ids are the magic.** The same id in two frames = the same object, so it slides. Same id but different `tex` = it cross-fades. An id that vanishes = struck out in red, then fades. A new id = fades in.

**Strike or fade:** a red strike reads as "wrong", so keep it for real cancellations and mistakes. For an ordinary scene change, set `fade: true` on the frame and vanished tokens just fade out.

## 2. Timeline

```js
const TR = 2.0;                       // transition seconds
let total = 0;
F.forEach((f, k) => { f.tr = k ? TR : 0; f.start = total; f.dur = f.tr + f.hold; total += f.dur; });
```

`render(T)` finds the frame k whose start ≤ T, then `p = (T − start) / tr` (0 → 1 during the transition).

## 3. Layout by measuring (FLIP idea)

1. For every frame, build a hidden layer with the tokens laid out normally (flexbox, fractions as a column with a bar token).
2. Measure each token's `offsetLeft / offsetTop / offsetWidth / offsetHeight`.
3. Draw visible copies absolutely positioned. During a transition, interpolate between the two measured boxes with an ease (e.g. ease-in-out quad).

Strike-outs: a red bar inside the token that scales from 0 to full width during the first ~45% of the transition, then the token fades (on a `fade: true` frame, skip the bar and fade from the start).

## 4. Text inside the video

`say` and `note` are layered divs that cross-fade: old text fades out in the first half of the transition, new text fades in during the second half. Typeset maths in them once at build time.

## 5. Pointers

Draw in an SVG overlay that covers the maths area, using the **final** measured boxes of the current frame:

- `{ids:[…], label, side:'top'|'bottom', c}` → rounded rect around the union of those tokens + a curved arrow from a label above/below.
- `{from, to, label}` → filled box on `from`, dashed box on `to`, curved arrow routed around the side.

Opacity: old frame's pointers fade out in the first 30% of the transition; new ones fade in during the last 30%.

**No overlaps (you can't see the page, so check it in code):**
- Leave an empty lane (about 24 px) above and below each token row. Pointer labels go only in those lanes, never on top of a token.
- Keep the colour legend outside the maths area (below it), so no label can land on it.
- Labels are 1 to 3 words.
- After placing labels, compare boxes with `getBoundingClientRect()`: each label against every token, the legend and the other labels. On a hit: flip it to the other side, then shorten it, then drop it.

## 6. Graph

`drawG(g, u)` redraws an SVG from the frame's `g` object, where `u` is 0 → 1 across the frame. Use `u` to animate (a dot sweeping, a line sliding, a zoom). Put a small readout box inside the graph, placed where it doesn't cover the important point.

## 7. Pictures and diagrams

- **Minimum arrow length:** draw every force or vector arrow at least ~28 px long on a phone, even when its value is tiny next to the others (6.8 N beside 49 N). Write the true value on the label, and say in the note that small arrows are drawn longer so you can see them.
- **Pointers into the picture:** a pointer may go from an equation token to a picture element (`{from: 'tokId', toPic: 'svgElementId', label}`): measure the picture element's box in the same overlay coordinates and route the arrow between the two panels.
- Keep labels apart: if two labels would touch, move one to the other side or shorten it.
- **No halfway numbers in text:** a number in a sentence, title or diagram header shows its final value for that frame. Never count it up or down during a move (no "0.488 mol" or "0.69 mol" on the way to 0.500 or 1.00). Animate the picture, not the text. Live readouts sit on their own line, never inside a title.

### Current flow (circuits)
- Draw the circuit flat in 2D SVG. Show current as dots moving along the wires.
- **Equal dot spacing on every wire, dot speed proportional to the current** in that wire. Then dots per second match amps, and the split at a junction is visible (the 3 Ω lane moves twice as fast as the 6 Ω lane).
- Use conventional current (+ to −) and say so once in a note.
- Don't drive the dots with the per-frame `u` (it restarts at 0 every frame, so the dots jump). Use a running flow distance instead: `S(T)` = the sum of current × time from 0 to `T`, and dot position = `(S(T) + offset) mod spacing`. Scrubbing stays smooth both ways.
- Before the current is solved, the dots stay still or move with a "?" label, so the picture doesn't give the answer away.
- Keep the live readout outside the circuit drawing (above or beside it), not on top of the wires.

### 3D (only when depth matters)
- Use 3D for molecules, 3D vectors and fields. Use 2D for anything flat (circuits, graphs, most diagrams).
- three.js from cdnjs with a pinned version (for example `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`).
- Drag to rotate (mouse and touch), pinch or buttons to zoom, a "reset view" button. Auto-spin is optional, with an off switch.
- Labels follow the model (project the 3D point to the screen each frame) and hide when they would overlap the model or each other.
- Don't let the mouse wheel trap the page: zoom only after a click or with buttons, so the page still scrolls.
- **Fallback:** if WebGL or the CDN fails, show a clear message plus a flat 2D drawing with the same labels.
- Keep the key numbers (angles, lengths) in a small table below the model too, so they are readable without rotating.

## 8. Code lessons

MathJax mangles code (`i++`, `%`, `<=`), so code lessons use a different screen:
- **Plain monospace text**, no MathJax. Escape `<`, `>` and `&`.
- **The full program is always visible**, with the current line highlighted and a small marker in the gutter.
- **Pointers can target the code panel**, for example an arrow from `continue;` to `i++` to show where the jump goes.
- **A trace table instead of a graph:** one row per loop lap, one column per variable, the current row highlighted. Values that change cross-fade.

## 9. Ultra: puzzle gates

The video is a pure function of the slider time, except at puzzles:
- Each puzzle sits at a **gate time**. While it is unsolved, the slider and the play loop can't go past it (clamp `T` to the gate). Show the puzzle over the screen when `T` reaches the gate.
- A wrong pick shows a hint and keeps the gate closed. The right pick unlocks it and the next part plays.
- Mark gates on the timeline (🔒, then ✓ once solved). Scrubbing back before a solved gate stays free.

See `examples/ultra-puzzle-demo.html` for a working gate, lab, notebook page and quiz.

**Widget "Show answer" lock** (new questions): the same gate with a button instead of a puzzle. Put the gate at the start of the answer chapter, show a "Your turn: try it on paper, then tap Show answer" card there, and unlock on tap. The 1 to 4 minutes counts playback up to the lock.

## 10. Long processes

"Show every step" for a 5-lap loop is about 30 frames, which breaks the 4-minute cap. Merge repeats: show the first 2 laps in full, then play the remaining laps faster with only the trace table updating, and slow down again for the last lap and the result.

## 11. Layout and self-contained pages

- One order on every screen size: chip, main sentence, working (maths or code), note, then the picture, graph or trace table below.
- Make the player bar sticky at the bottom (`position: sticky; bottom: 0`) so the slider stays visible when a code panel makes the screen tall.
- The speed button gets a fixed width (`min-width`) so "1×" and "0.75×" don't change the layout.
- Load MathJax only if the lesson has maths. If it can't load (offline, a file:// preview, a blocked CDN), fall back to plain text after a few seconds, with `−` for minus and `a/b` for fractions. Use system fonts or a fallback font stack.

## 12. Player

- `<input type="range">` from 0 to total; on input → `render(value)`.
- Play loop with `requestAnimationFrame`, multiplying the time step by the speed.
- Chapter ticks at `chapter.start / total`; chapter buttons jump to `start + TR`.
- Re-measure on resize.

## 13. Checklist before sharing

- [ ] Test at phone width (≈ 390 px) in dark mode, and once with MathJax blocked.
- [ ] Every frame, at the start, middle and end of each move: no label on a token, the legend or another label (box check passes); no number shows a halfway value; readout doesn't hide the key point.
- [ ] Arithmetic double-checked; answer plugged back in; every rounded step uses ≈, not =.
- [ ] Puzzle and quiz options shuffled (the right one is not always first).
- [ ] Last chapter shows what to write in the notebook (and the chat message doesn't give the answer away).
