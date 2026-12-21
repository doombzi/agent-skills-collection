---
name: ola-smooth-interpolation
description: Smooth realtime number interpolation with Ola (franciscop/ola) — values glide to new targets with velocity continuity, even when retargeted mid-transition. Use for interactive/web animation, cursor/camera follow, live dashboards, and prototyping motion feel. NOT for deterministic frame rendering (Remotion/Motion Canvas exports); there use frame-based interpolate/spring instead.
---

# Ola — smooth realtime interpolation

Wrapper skill for [franciscop/ola](https://github.com/franciscop/ola) (MIT, ~2.2k stars,
v1.2.2). Ola is a tiny library, not a skill repo; this skill records how and when to use it.
Upstream license kept in `LICENSE.upstream`.

## What it does

`Ola(initial, timeMs = 300)` tracks numbers (single, object, or array). Setting a new target
does not jump: reading the value returns a cubic-Hermite interpolation toward the target over
`timeMs`, preserving current velocity. Retargeting mid-transition stays smooth — no harsh
corners, unlike classic tween libraries. Values are computed lazily on read; there is no
tick/update loop to drive.

```js
import Ola from "ola"; // npm install ola

const pos = Ola({ x: 0, y: 0 }, 300); // 300ms transitions
pos.set({ x: 100, y: 50 });           // retarget any time
pos.x = 200;                          // single-property set also works
// in your render loop (rAF / setInterval), just read:
el.style.transform = `translate(${pos.x}px, ${pos.y}px)`;
pos.$x;        // final target value
pos.get("x");  // explicit read
```

Single number: `const heater = Ola(20); heater.value = 25;`
Change duration per set: `pos.set({ x: 100 }, 1000);` (applies to subsequent transitions too).

## When to use

- Interactive web/UI motion: cursor followers, hover states, animated counters/gauges,
  live data smoothing (sensor/dashboard values that update irregularly).
- Camera/object follow in realtime prototypes where the target changes unpredictably.
- Quick motion-feel prototyping before committing to a timeline.

## When NOT to use

- **Deterministic video rendering (Remotion, Motion Canvas export, cartoon-3d-short):**
  Ola reads wall-clock time (`new Date()`) internally, so frames are not reproducible,
  seeking/scrubbing breaks, and parallel frame rendering gives wrong values. Use
  frame-based math there: Remotion `interpolate()` / `spring()`, or a pure function of
  frame number. If Ola's velocity-continuous feel is wanted in a render, reimplement the
  cubic Hermite as a pure function of frame time with explicit keyframes — do not import Ola.
- Choreographed sequences with fixed timing: use a timeline (anime.js, GSAP, Motion Canvas).
- SVG/CSS property animation with easing presets: anime.js covers more surface.

## Notes

- No dependencies, ~1 KB minified; works in browser and Node.
- Keep values reasonable (well under `Number.MAX_VALUE / 10`).
- Reading before the start time throws ("Cannot read in the past") — relevant if mocking time.
- Install per project (`npm install ola`); do not vendor-copy the library into skills.
