# Characters: original implementation recipe (detail for characters.md)

The TypeScript recipe as written for the bridge `toon.ts`/`cast.ts`. It has been implemented and
has since evolved in `templates/*/toon.ts` (for example `shadedFill` gained radius parameters, faces
moved to v3/v3.3 in rail/diorama, and card shading replaced the emissive material note below), so
treat the templates as current and this file as the porting reference for a fresh `toon.ts`.
The spec was checked before implementation: a PIL preview (`scripts/spec_preview.py`, private study
artifact) drew rifleman x2, officer, kid and townsperson from these numbers, and the snippets
type-checked under `tsc --strict` against `toon.ts`.

## Implementation recipe (TypeScript, toon.ts style)

Where each change went in the original bridge code:

| file / place | change |
|---|---|
| `toon.ts`: `INK`, `SKINS`, `CHEEK` | `INK = "#241726"`, new SKINS, `CHEEK` unused |
| `toon.ts`: `Outfit`, `RIFLEMAN`, `OFFICER`, `KID` | add `build?: "adult" \| "stout" \| "kid"`. RIFLEMAN gets `belt: "#f1efe6"`, `jacket: "#357650"`. OFFICER gets `build: "stout"`. KID gets `build: "kid"` (the `head: 1.15` drops) |
| `toon.ts`: class `Pen` | add `clip`, `shadedFill`, `inkRing`, `band`, `rimLight` |
| `toon.ts`: helpers | new `mix`, `mul`, `rnd`, `Blob`, `blobPts`, `headBlob`, `thickAngle`, `taper`, `rotPts` |
| `toon.ts`: faces | `faceFront` → `faceV2` + `FACE` table |
| `toon.ts`: hats | `hatFront` → `hatV2` |
| `toon.ts`: bodies | `bodyFront` → `bodyFrontV2` (march/stroll/stand below; sit/fall/dress use the same parts with the old poses rescaled). `bodySide` per the side-view spec in `characters-cast-spec.md`. `swingKid` gets the new offset |
| `toon.ts`: `FrontOpts` / `SideOpts` | add `light?: number; facing?: -1 \| 0 \| 1; seed?: number` |
| `cast.ts`: `person()` | pass `seed: who.i`, `facing` (sign of walk direction · `cam.right` for diagonal walkers, else 0) and `light: light2D(cam, sunDir, mirror)` into `fo`/`so`. They enter the texture key through `fkey()` automatically |
| `cast.ts`: material | faces rendered at luma 0.62–0.81 because of `MeshLambert + emissiveIntensity 0.36`; target ≥0.85 lit and ≈0.75 in shade. Superseded by card shading with no emissive (see `bible/characters.md`) |

```ts
// ===================== toon.ts — character construction v2 =====================
export const INK = "#241726";                         // dark plum; reference ink core #201628..#2f1d28
export const SKINS = ["#ffe2c2", "#f5c9a0", "#ecd0b6", "#c99067"];
const SH_SKIN: [number, number, number] = [0.96, 0.86, 0.84];   // measured shadow/lit ratio, skin heads
const SH_WHITE: [number, number, number] = [0.92, 0.9, 0.96];   // white heads: lavender shadow
const SH_CLOTH: [number, number, number] = [0.64, 0.66, 0.74];  // torsos: lit -> shadow side ~0.6

export const mul = (c: string, m: [number, number, number]) => {
  const n = parseInt(c.slice(1), 16);
  const ch = (v: number, k: number) => Math.min(255, Math.round(v * k)).toString(16).padStart(2, "0");
  return `#${ch((n >> 16) & 255, m[0])}${ch((n >> 8) & 255, m[1])}${ch(n & 255, m[2])}`;
};
export const mix = (a: string, b: string, t: number) => {
  const A = parseInt(a.slice(1), 16), B = parseInt(b.slice(1), 16);
  const ch = (s: number) => Math.round(((A >> s) & 255) * (1 - t) + ((B >> s) & 255) * t).toString(16).padStart(2, "0");
  return `#${ch(16)}${ch(8)}${ch(0)}`;
};
/** deterministic per-character random in [0, 1) */
const rnd = (seed: number, k: number) => { const x = Math.sin(seed * 127.1 + k * 311.7) * 43758.5453; return x - Math.floor(x); };
const rotPts = (pts: P2[], a: number, cx: number, cy: number): P2[] =>
  pts.map(([x, y]) => [cx + (x - cx) * Math.cos(a) - (y - cy) * Math.sin(a), cy + (x - cx) * Math.sin(a) + (y - cy) * Math.cos(a)]);

// ---------------- contour ----------------
export type Blob = { a: number; b: number; nTop: number; nBot: number; egg: number; asym: number; rot: number; noise: number; seed: number };

/** superellipse "bean": separate crown / jaw exponents, egg taper (neg = narrower chin), one-side bulge, soft noise.
 *  Points run right -> down -> left -> up (clockwise on screen), 96 per contour. */
export const blobPts = (cx: number, cy: number, B: Blob, n = 96): P2[] => {
  const ph = [rnd(B.seed, 11), rnd(B.seed, 12), rnd(B.seed, 13)].map((v) => v * Math.PI * 2);
  const pts: P2[] = [];
  for (let i = 0; i < n; i++) {
    const t = (i / n) * Math.PI * 2, c = Math.cos(t), s = Math.sin(t), e = 2 / (s < 0 ? B.nTop : B.nBot);
    let X = Math.sign(c) * Math.abs(c) ** e;
    const Y = Math.sign(s) * Math.abs(s) ** e;
    X *= (1 + B.egg * Y) * (1 + B.asym * Math.sign(X));
    const r = 1 + B.noise * (Math.cos(2 * t + ph[0]) + 0.7 * Math.cos(3 * t + ph[1]) + 0.5 * Math.cos(4 * t + ph[2]));
    const x = B.a * X * r, y = B.b * Y * r;
    pts.push([cx + x * Math.cos(B.rot) - y * Math.sin(B.rot), cy + x * Math.sin(B.rot) + y * Math.cos(B.rot)]);
  }
  return pts;
};

/** measured head: H/W 0.94, slightly pointed crown (1.75), fuller jaw (2.3), chin taper -0.12, 8% bulge to the facing side */
export const headBlob = (seed: number, a = 118, facing = 0): Blob => ({
  a, b: a * (0.94 + 0.08 * (rnd(seed, 1) - 0.5)),
  nTop: 1.75 + 0.3 * (rnd(seed, 2) - 0.5), nBot: 2.3 + 0.3 * (rnd(seed, 3) - 0.5),
  egg: -0.12 + 0.06 * (rnd(seed, 4) - 0.5),
  asym: (0.06 + 0.04 * rnd(seed, 5)) * (facing || (rnd(seed, 6) < 0.5 ? -1 : 1)),
  rot: rad(8 * (rnd(seed, 7) - 0.5)), noise: 0.008, seed,
});

/** thickest outline direction: away from the light, pulled toward the ground (64° measured for upper-left light) */
export const thickAngle = (light: number) => Math.atan2(-Math.sin(light) + 0.8, -Math.cos(light));

/** tapered stroke, thick end at a: brows, moustache halves */
const taper = (p: Pen, a: P2, b: P2, wa: number, wb: number, col = INK) => {
  const dx = b[0] - a[0], dy = b[1] - a[1], l = Math.hypot(dx, dy) || 1, nx = -dy / l, ny = dx / l;
  p.poly([[a[0] + nx * wa / 2, a[1] + ny * wa / 2], [b[0] + nx * wb / 2, b[1] + ny * wb / 2],
    [b[0] - nx * wb / 2, b[1] - ny * wb / 2], [a[0] - nx * wa / 2, a[1] - ny * wa / 2]], col, 0);
  p.dot(a[0], a[1], wa / 2, col); p.dot(b[0], b[1], wb / 2, col);
};
```

Add these methods inside `class Pen`:

```ts
  /** draw with a closed shape as clip */
  clip(pts: P2[], fn: () => void) { const g = this.g; g.save(); this.path(pts, true); g.clip(); fn(); g.restore(); }

  /** flat fill + soft crescent on the side away from the light (light = canvas angle the light comes FROM).
   *  shape in the shadow colour, then a copy moved toward the light in the base colour, blurred, clipped. */
  shadedFill(pts: P2[], base: string, shadow: string, light: number, R: number, shift = 0.3, soft = 0.09) {
    const g = this.g, m = g.getTransform(), k = Math.hypot(m.a, m.b);
    const dx = Math.cos(light) * shift * R, dy = Math.sin(light) * shift * R;
    this.clip(pts, () => {
      this.path(pts, true); g.fillStyle = shadow; g.fill();
      g.filter = `blur(${(soft * R * k).toFixed(1)}px)`;
      this.path(pts.map(([x, y]) => [x + dx, y + dy] as P2), true); g.fillStyle = base; g.fill();
      g.filter = "none";
    });
  }

  /** thick-thin ink ring: w(θ) = w0 (1 + k cos(θ − thick)), θ from the contour centroid (canvas angles) */
  inkRing(pts: P2[], w0: number, thick: number, k = 0.45, col = INK) {
    const n = pts.length;
    let cx = 0, cy = 0;
    for (const [x, y] of pts) { cx += x / n; cy += y / n; }
    const out: P2[] = [], inn: P2[] = [];
    pts.forEach((q, i) => {
      const a = pts[(i + n - 1) % n], b = pts[(i + 1) % n];
      let nx = b[1] - a[1], ny = a[0] - b[0];                       // outward normal for clockwise-on-screen contours
      const l = Math.hypot(nx, ny) || 1; nx /= l; ny /= l;
      const h = 0.5 * w0 * (1 + k * Math.cos(Math.atan2(q[1] - cy, q[0] - cx) - thick));
      out.push([q[0] + nx * h, q[1] + ny * h]); inn.push([q[0] - nx * h, q[1] - ny * h]);
    });
    const g = this.g;
    const trace = (r: P2[]) => { r.forEach(([x0, y0], i) => { const [x, y] = this.P(x0, y0); if (i) g.lineTo(x, y); else g.moveTo(x, y); }); g.closePath(); };
    g.beginPath(); trace(out); trace(inn.reverse());
    g.fillStyle = col; g.fill("evenodd");
  }

  /** flat strap with a thin ink rim (cross belts, sash, rifle parts) */
  band(pts: P2[], fill: string, w: number, rim: number) {
    const g = this.g; g.lineCap = "butt"; g.lineJoin = "round";
    this.path(pts, false); g.strokeStyle = INK; g.lineWidth = w + 2 * rim; g.stroke();
    this.path(pts, false); g.strokeStyle = fill; g.lineWidth = w; g.stroke();
  }

  /** optional: thin light rim just inside the shadow-side edge (seen on about half the reference torsos) */
  rimLight(pts: P2[], col: string, light: number, w: number, alpha = 0.55) {
    const g = this.g, dx = Math.cos(light) * w, dy = Math.sin(light) * w;
    this.clip(pts, () => {
      g.beginPath(); g.rect(-5000, -5000, 10000, 10000);
      pts.map(([x, y]) => this.P(x + dx, y + dy)).forEach(([x, y], i) => (i ? g.lineTo(x, y) : g.moveTo(x, y)));
      g.closePath(); g.globalAlpha = alpha; g.fillStyle = col; g.fill("evenodd"); g.globalAlpha = 1;
    });
  }
```

Face library:

```ts
type EyeK = "dot" | "small" | "lid" | "happy" | "dash" | "squeeze" | "shock" | "spiral";
/** eyes [back, front], brows [inner, outer] offsets in u (+ = down), mouth kind */
const FACE: Record<Expr, { eye: [EyeK, EyeK]; brow: [number, number]; mouth: string }> = {
  neutral: { eye: ["lid", "lid"], brow: [0, -1], mouth: "dash" },
  stern: { eye: ["lid", "lid"], brow: [3, -2], mouth: "frown" },
  grin: { eye: ["happy", "happy"], brow: [-3, -3], mouth: "grin" },
  laugh: { eye: ["squeeze", "squeeze"], brow: [-4, -4], mouth: "laugh" },
  whistle: { eye: ["dash", "dash"], brow: [-2, -4], mouth: "o" },
  nervous: { eye: ["small", "small"], brow: [-3, 2], mouth: "wave" },
  shock: { eye: ["shock", "shock"], brow: [-7, -6], mouth: "O" },
  relief: { eye: ["happy", "happy"], brow: [-2, 1], mouth: "smileWide" },
  relief_open: { eye: ["happy", "happy"], brow: [-2, 1], mouth: "grin" },
  dazed: { eye: ["spiral", "spiral"], brow: [-3, 2], mouth: "wave" },
  pained: { eye: ["squeeze", "lid"], brow: [-3, 2], mouth: "teeth" },
  smile: { eye: ["dot", "dot"], brow: [0, -1], mouth: "smirk" },
  smile_closed: { eye: ["happy", "happy"], brow: [0, -1], mouth: "smile" },
  lick: { eye: ["dot", "dot"], brow: [0, -1], mouth: "lick" },
};

/** face v2. u = 1% of the head path width W. Eyes 26u apart on the centre line, brows 20u up, mouth 20u down,
 *  everything slid toward the facing side. No blush, no catchlights. */
export const faceV2 = (p: Pen, cx: number, cy: number, W: number, expr: Expr, facing = 0, look = 0, blink = false, brim = false) => {
  const u = W / 100, F = FACE[expr], fx = cx + 7 * u * facing, lw = 3.8 * u;
  const ex = (F.eye[0] === "shock" ? 12 : 13) * u, ey = cy;
  for (const side of [-1, 1]) {
    const x = fx + side * ex, lx = x + look * 3 * u;
    const kind: EyeK = blink ? "dash" : F.eye[(facing ? side === facing : side > 0) ? 1 : 0];
    if (kind === "dot") p.ell(lx, ey, 3.8 * u, 5.5 * u, INK, 0);
    else if (kind === "small") p.ell(lx, ey, 3 * u, 4.4 * u, INK, 0);
    else if (kind === "lid") { p.ell(lx, ey - u, 7 * u, 6 * u, INK, 0, 0, 180); p.stroke([[x - 9 * u, ey - u], [x + 9 * u, ey - u]], lw); }
    else if (kind === "happy") p.arc(x, ey + 3 * u, 8 * u, 6 * u, 200, 340, lw);
    else if (kind === "dash") p.stroke([[x - 8.5 * u, ey], [x + 8.5 * u, ey]], lw);
    else if (kind === "squeeze") p.stroke([[x + 6 * u * side, ey - 5 * u], [x - 6 * u * side, ey], [x + 6 * u * side, ey + 5 * u]], lw);
    else if (kind === "shock") { p.ell(x, ey, 11 * u, 11 * u, WHITE, 2.6 * u); p.dot(lx - side * 1.5 * u, ey + 1.5 * u, 3 * u); }
    else { const s: P2[] = []; for (let t = 1; t < 15; t++) s.push([x + Math.cos(t * 0.9) * t * 0.55 * u, ey + Math.sin(t * 0.9) * t * 0.55 * u]); p.stroke(s, 2.4 * u); }
    const [dI, dO] = F.brow, by = ey - (brim ? 17 : 20) * u;           // under a brim the brows sit lower
    if (kind === "shock") p.arc(x, by - 6 * u, 9 * u, 3 * u, 200, 340, 4 * u);
    else taper(p, [x - side * 8.5 * u, by + dI * u], [x + side * 8.5 * u, by + dO * u], 5 * u, 2.5 * u);
  }
  const mx = cx + 8 * u * facing, my = cy + 20 * u, mw = 4 * u;
  const dmouth = (rx: number, ry: number, y: number, tongue = false) => {        // open "D" with teeth band (+ tongue)
    p.ell(mx, y, rx, ry, MOUTH, 0, 0, 180);
    p.clip([[mx - rx, y], [mx + rx, y], [mx + rx, y + 3 * u], [mx - rx, y + 3 * u]], () => p.ell(mx, y, rx, ry, WHITE, 0, 0, 180));
    if (tongue) p.ell(mx + 2 * u, y + 0.62 * ry, 0.4 * rx, 0.28 * ry, TONGUE, 0);
    p.ell(mx, y, rx, ry, null, 3 * u, 0, 180);
  };
  switch (F.mouth) {
    case "dash": p.stroke([[mx - 5.5 * u, my], [mx + 5.5 * u, my - 0.8 * u]], mw); break;
    case "frown": p.arc(mx, my + 3 * u, 6.5 * u, 3.5 * u, 200, 340, mw); break;
    case "smirk": p.arc(mx + u, my - 3 * u, 7 * u, 4 * u, 10, 150, mw); break;
    case "smile": p.arc(mx, my - 3 * u, 8 * u, 4.5 * u, 20, 160, mw); break;
    case "smileWide": p.arc(mx, my - 4 * u, 11 * u, 6 * u, 15, 165, mw); break;
    case "grin": dmouth(12 * u, 8 * u, my - u); break;
    case "laugh": dmouth(16 * u, 11 * u, my, true); break;
    case "o": p.ell(mx + 4 * u, my, 3.5 * u, 4 * u, MOUTH, 2.8 * u); break;
    case "O": p.ell(mx, my + 2 * u, 9 * u, 11 * u, MOUTH, 3.2 * u); break;
    case "wave": { const s: P2[] = []; for (let i = 0; i <= 12; i++) s.push([mx - 9 * u + i * 1.5 * u, my + 1.5 * u * Math.sin(i * 1.3)]); p.stroke(s, 3 * u); break; }
    case "teeth":
      p.poly([[mx - 12 * u, my - 4 * u], [mx + 12 * u, my - 4 * u], [mx + 11 * u, my + 4 * u], [mx - 11 * u, my + 4 * u]], WHITE, 3 * u);
      for (const k of [-1, 0, 1]) p.stroke([[mx + k * 6 * u, my - 4 * u], [mx + k * 6 * u, my + 4 * u]], 1.5 * u);
      break;
    case "lick": p.arc(mx, my - 3 * u, 8 * u, 4.5 * u, 20, 160, mw); p.ell(mx + 6 * u, my + 3 * u, 3.6 * u, 4.6 * u, TONGUE, 2.4 * u); break;
  }
  if (expr === "nervous") p.ell(cx + 40 * u * (facing || 1), cy - 22 * u, 3 * u, 5 * u, "#9fd4ff", 2 * u);
};
```

Body (front), shown for march/stroll/stand. Sit, fall and dress reuse the same parts.

```ts
const BUILD = {
  adult: { a: 118, torso: 1.1, legs: 1.4, tw: 0.8 },
  stout: { a: 118, torso: 1.15, legs: 1.32, tw: 0.92 },
  kid: { a: 112, torso: 0.85, legs: 1.0, tw: 0.72 },
};
export type FrontOpts2 = FrontOpts & { light?: number; facing?: -1 | 0 | 1; seed?: number };

export const bodyFrontV2 = (p: Pen, o: Outfit & { build?: keyof typeof BUILD }, { phase = 0, expr = "neutral", mode = "march", look = 0, blink = false, lift = 60, tilt = 0, headTilt = 0, light = rad(-135), facing = 0, seed = 1 }: FrontOpts2) => {
  const B = BUILD[o.build ?? "adult"], skin = o.skin ?? SKINS[0], two = Math.PI * 2;
  const H = headBlob(seed, B.a, facing), W = 2 * H.a, HH = 2 * H.b, u = W / 100;
  const bob = mode === "march" ? 5 * Math.cos(2 * two * phase) : mode === "stroll" ? 3 * Math.cos(2 * two * phase) : 0;
  const sole = 975, torsoBot = sole - B.legs * HH + bob, chin = torsoBot - B.torso * HH, hc = chin - H.b;
  const thick = thickAngle(light), ow = 5 * u;
  const legCol = mix(o.pants, INK, 0.55), armCol = mix(o.jacket, INK, 0.5), footCol = o.boots === INK ? INK : mix(o.boots, INK, 0.3);
  // legs: single thin strokes, no knees, slight A-stance; feet = short outward strokes
  const L = mode === "march" ? lift : mode === "stroll" ? lift * 0.45 : 0;
  for (const [side, ph] of [[-1, 0], [1, 0.5]] as const) {
    const up = Math.max(0, Math.sin(two * (phase + ph))) * L;
    const hx = 300 + side * 15 * u, hy = torsoBot - 0.12 * HH, fx = 300 + side * 22 * u, fy = sole - 4 * u - up;
    p.stroke([[hx, hy], [(hx + fx) / 2 + side * 1.5 * u, (hy + fy) / 2], [fx, fy]], 5.8 * u, legCol);
    p.stroke([[fx, fy], [fx + side * 16 * u, fy + 0.5 * u]], 7.5 * u, footCol);
  }
  p.rot = tilt ? [rad(tilt), 300, torsoBot] : null;
  // torso: bean, widest low, round bottom, top hidden under the head (no neck)
  const T: Blob = { a: (B.tw / 2) * W / 1.06, b: 0.5 * (torsoBot - (chin - 0.25 * HH)), nTop: 2.2, nBot: 2.6, egg: 0.12, asym: 0.04 * facing, rot: 0, noise: 0.006, seed: seed + 7 };
  const tcx = 300 + 3 * u * facing, tcy = torsoBot - T.b, tp = blobPts(tcx, tcy, T);
  const sw = mode === "march" || mode === "stroll" ? Math.sin(two * phase) : 0;
  // arms hang OUTSIDE the bean (shoulder on its edge, elbow/hand clear of it) and come out from behind it
  const arm = (side: number, swing: number): P2[] => {
    const x = tcx + side * 0.85 * T.a, y = chin + 0.12 * HH, out = tcx + side * (1.12 * T.a + 4 * u);
    return [[x, y], [out, y + 0.48 * HH], [out + side * 3 * u + swing * 14 * u, y + 0.92 * HH - Math.abs(swing) * 8 * u]];
  };
  for (const [side, s] of [[-1, -sw], [1, sw]] as const) {      // draw a hand-in-front arm after the torso instead
    const a = arm(side, s);
    p.stroke(a, 5.2 * u, armCol); p.dot(a[2][0], a[2][1], 5.5 * u);
  }
  p.shadedFill(tp, o.jacket, mul(o.jacket, SH_CLOTH), light, T.a, 0.55, 0.18);
  p.clip(tp, () => {                                                     // clothing wraps the bean
    if (o.belt) for (const s of [-1, 1]) p.band([[tcx - s * 0.75 * T.a, chin - 0.05 * HH], [tcx + s * 0.8 * T.a, torsoBot - 0.1 * HH]], o.belt, 5.5 * u, 1.8 * u);
    for (let i = 0; i < 4; i++) p.dot(tcx + 2 * u * facing, chin + 0.12 * HH + i * 0.2 * HH, 2.2 * u, o.buttons ?? shade(o.jacket, 0.7));
    if (o.sash) p.band([[tcx - 1.2 * T.a, torsoBot - 0.32 * HH], [tcx + 1.2 * T.a, torsoBot - 0.32 * HH]], o.sash, 0.13 * HH, 1.8 * u);
  });
  p.rimLight(tp, mix(o.jacket, "#ffffff", 0.45), light, 2 * u);
  p.inkRing(tp, ow, thick);
  // head: tilts around the chin; hat sits low and follows the skull; face last (brows may overlap a brim)
  p.rot = tilt || headTilt ? [rad(tilt + headTilt), 300, chin] : null;
  const hp = blobPts(300, hc, H);
  p.shadedFill(hp, skin, mul(skin, skin === WHITE ? SH_WHITE : SH_SKIN), light, H.a);
  p.inkRing(hp, ow, thick);
  hatV2(p, o, hp, H, 300, hc, light, seed);
  faceV2(p, 300, hc, W, expr, facing, look, blink, !!o.hat && o.hat !== "hair" && o.hat !== "bonnet");
  p.rot = null;
};
```

Hats (shako, cap, hair; top hat and bonnet numbers are in `characters-cast-spec.md`):

```ts
const hatV2 = (p: Pen, o: Outfit, hp: P2[], H: Blob, cx: number, hc: number, light: number, seed: number) => {
  const W = 2 * H.a, HH = 2 * H.b, u = W / 100, crown = hc - H.b, ow = 0.85 * 5 * u;
  const a = H.rot + rad(4 * (rnd(seed, 20) - 0.5));                     // tilt with the head, +-2 deg extra
  const R = (pts: P2[]) => rotPts(pts, a, cx, hc);
  if (o.hat === "shako" || o.hat === "shako_tall") {
    const tall = o.hat === "shako_tall", yb = crown + 0.25 * HH, ht = (tall ? 0.66 : 0.56) * HH, wb = 46 * u, wt = 52 * u;
    const base: P2[] = [];
    for (let i = 0; i <= 12; i++) { const t = i / 12; base.push([cx + wb * (2 * t - 1), yb + 3 * u * (1 - (2 * t - 1) ** 2)]); }
    const body = R([...base.reverse(), [cx - wt, yb - ht], [cx + wt, yb - ht]]);
    p.shadedFill(body, "#3a3d47", "#24262d", light, wt);
    if (tall) p.clip(body, () => p.band(R([[cx - wt, yb - ht + 0.07 * HH], [cx + wt, yb - ht + 0.07 * HH]]), "#e8c45a", 0.06 * HH, 1.5 * u));
    p.poly(body, null, ow);
    const [px, py] = R([[cx, yb + 3 * u]])[0];
    p.ell(px, py, 34 * u, 0.045 * HH, "#16171b", 2.5 * u, 0, 180, (a * 180) / Math.PI);      // peak
    const [bx, by] = R([[cx, yb - 0.45 * ht]])[0];
    p.arc(bx, by, 6 * u, 5 * u, 200, 520, 2.4 * u, "#c9ccd2");                            // bugle-horn badge, simplified
    const [tx, ty] = R([[cx, yb - ht - 6 * u]])[0];
    p.ell(tx, ty, 7 * u, 7 * u, "#2b7a4b", 2.5 * u);                                       // green tuft
  } else if (o.hat === "cap" || o.hat === "hair") {
    const cut = crown + (o.hat === "cap" ? 0.3 : 0.42) * HH;
    const dome = hp.filter(([, y]) => y < cut).map(([x, y]) => [cx + (x - cx) * 1.03, hc + (y - hc) * 1.03] as P2);
    if (o.hat === "hair") {                                                 // scalloped lower edge
      const [x0, y0] = dome[dome.length - 1], [x1] = dome[0];
      for (let i = 1; i < 6; i++) dome.push([x0 + ((x1 - x0) * i) / 6, y0 + (i % 2 ? 4 * u : 0)]);
    }
    const col = o.hat === "cap" ? o.cap! : o.hair!;
    p.shadedFill(dome, col, shade(col, 0.78), light, H.a);
    p.poly(dome, null, ow);
    if (o.hat === "cap") {                                                  // short front peak, nudged to one side
      const s = rnd(seed, 21) < 0.5 ? -1 : 1, [px, py] = R([[cx + s * 4 * u, cut + 1.5 * u]])[0];
      p.ell(px, py, 32 * u, 0.06 * HH, shade(col, 0.8), ow, 0, 180, (a * 180) / Math.PI);
    }
  }
};
```

Light direction in `cast.ts`. Billboards stand upright, so their "up" is world +Y:

```ts
/** canvas angle the sun comes FROM on an upright card facing the camera; 45-degree steps keep the texture cache small */
const light2D = (cam: CamInfo, sunDir: THREE.Vector3, mirror = false) => {
  const sx = sunDir.dot(cam.right) * (mirror ? -1 : 1), sy = -sunDir.y;  // sunDir = normalize(sun.position - sun.target.position)
  return Math.round(Math.atan2(sy, sx) / (Math.PI / 4)) * (Math.PI / 4);
};
```

Notes:
- `ctx.filter = "blur()"` works in Chromium canvases, which is what Remotion renders with. Texture draws are cached per key in `cast.ts`, so the blur cost is paid once per pose, light and expression.
- Characters drawn with `p.rot` rotate their light shift with the tilt. That is negligible for tilts under 8°.
- Quick visual check after porting: render one still each of rifleman, officer and kid and compare proportions against `characters.md` (3.5 / 3.47 / 2.85 HH).

