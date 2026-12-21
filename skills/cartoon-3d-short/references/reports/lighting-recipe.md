# Lighting recipe: original values and implementation map (detail for lighting.md)

The recipe from the lighting study, as first specified. It **has been implemented** in the
templates (`templates/bridge/{lights,shade,cardshade,world,cast,build}.ts`, copied to palace,
rail, court and diorama) and the values were then tuned on renders, so **the templates are the
source of truth** and the numbers below are the original starting points, kept for provenance and
for the predicted-colour checks. Notable tuning since: golden sun az 15/el 9 -> az 6/el 7, day
shade [0.80,0.71,0.83] -> [0.30,0.29,0.36] with a lift added, plus `uBounce`, `uSat` and
`untone()` in shade.ts and gradient/tint scaling (`GRAD_K`, `TINT_K`) and an inner warm rim in
cardshade.ts. The original full code for shade.ts/world.ts/cast.ts is superseded by those files
and is not repeated here; `lighting.md` states the invariants that must survive edits.

## Where each part lives now

| Recipe part | Template file |
|---|---|
| Light presets (`LIGHTS` day/golden, camera-relative az/el) | `lights.ts` (plus `LOOK` sky/water/cloud palette) |
| Two-tone world shading, sun-visibility capture (`LFB`), tone-map inversion (`untone`) | `shade.ts` |
| Character card shading, contact blob material | `cardshade.ts` |
| Sun placement per shot, uniform sync, blob instancing, metal materials | `world.ts` |
| Actor material (`cardShade`, alphaTest 0.5, receiveShadow, renderOrder 1; `customDepthMaterial` RGBADepthPacking + alphaTest 0.5, also works under VSM; alphaToCoverage off — with MSAA it left 1 px sky-depth seams on blurred far cards) | `cast.ts` |
| Applying `twoTone()` in `lam()` / `toLambert()` | `build.ts` |

## Original preset table (starting values)

The sky and fog fields are depth.md's values, so both recipes merge into one table.

```ts
// Light presets per time of day. The sun is CAMERA-RELATIVE and frozen per shot (world.ts update()):
// az = degrees from the shot camera's forward axis (0 = sun straight ahead = backlight, +90 = screen right,
// 180 = behind camera), el = elevation. lit/shade/lift are LINEAR RGB multipliers for shade.ts (may exceed 1).
type C3 = [number, number, number];
export type LightPreset = {
  az: number; el: number;
  lit: C3; shade: C3; lift: C3; lambert: number; sideK: number; term: number;      // world two-tone (shade.ts)
  charTint: C3; charShade: number; charGrad: number; bodyGrad: number; sideTint: C3; // character cards (cast.ts)
  blob: C3; actorShadow: boolean;                                                    // contact blobs / card shadows
  top: string; hor: string; skyCurve: C3; fog: string; fogNear: number; fogFar: number; sunDisc: string; // depth.md 6.5
  sunCol: string; sunI: number; sky: string; ground: string; hemiI: number;         // three lights (unpatched mats only)
  bias: number; normalBias: number;
};
export const LIGHTS: Record<"day" | "golden", LightPreset> = {
  day: {
    az: 75, el: 48,
    lit: [1.54, 1.47, 1.35], shade: [0.80, 0.71, 0.83], lift: [0, 0, 0], lambert: 0.35, sideK: 0.82, term: 0.2,
    charTint: [1.0, 0.94, 0.92], charShade: 0.86, charGrad: 0.07, bodyGrad: 0.2, sideTint: [0.92, 0.90, 0.96],
    blob: [0.62, 0.58, 0.58], actorShadow: false,
    top: "#4284d3", hor: "#c9cdee", skyCurve: [0.0, 0.5, 0.6], fog: "#b0c0e8", fogNear: 25, fogFar: 420, sunDisc: "#000000",
    sunCol: "#fff3e0", sunI: 2.3, sky: "#dcecff", ground: "#b49a78", hemiI: 0.9,
    bias: -0.00025, normalBias: 0.015,
  },
  golden: {
    az: 15, el: 9,
    lit: [1.42, 0.79, 0.48], shade: [0.176, 0.206, 0.72], lift: [0.035, 0.03, 0.075], lambert: 0.35, sideK: 0.82, term: 0.07,
    charTint: [1.0, 0.78, 0.56], charShade: 0.88, charGrad: 0.1, bodyGrad: 0.25, sideTint: [0.85, 0.80, 0.95],
    blob: [0.75, 0.74, 0.9], actorShadow: true,
    top: "#443876", hor: "#ffd08a", skyCurve: [0.05, 0.6, 1.0], fog: "#f4c68c", fogNear: 20, fogFar: 360, sunDisc: "#ffd9a0",
    sunCol: "#ffab5e", sunI: 5.5, sky: "#b9a4e0", ground: "#7a5a6a", hemiI: 0.5,
    bias: -0.0006, normalBias: 0.03,
  },
};
```

Predicted results (`scripts/model.py`, section 5 of its output; up-facing ground; then the camera-facing wall). These
include the Neutral tone map:

| Material | Day lit | Day shade | Day Y ratio | Golden lit | Golden shade | Golden Y ratio |
|---|---|---|---|---|---|---|
| wood (deck) | #db9349 | #a76832 | .50 (ref #c08e5d/#936240) | #bd6010 | #45232e | .14 |
| sand | #f2d291 | #c7a57b | .60 | **#dc9244** | **#565072** | .25 (ref #db9044 / #5b5173) |
| stone / paving | #efdfbf | #bfaba3 | .57 | #d49864 | #515598 | .28 |
| grass | #82c44f | #5d8f37 | .50 (ref #6ca937/#518c27) | #708213 | #14483a | .26 |
| brick wall in shade | – | #973114 | – | – | #450620 + lift → plum | – |

**Notes on the presets.**
- **Per-shot override.** Allow per-shot `sunAz?` / `sunEl?` in `SHOTS` (story.ts) when a facade must be front-lit. Example: shot 2 town wide, az 120.
- **Golden backlight.** az 15 / el 9 puts the sun just outside the right frame edge for every golden camera. Its halo enters the frame, and 2 m cards cast ~13 m shadows toward the camera, as in s01-s04.
- **Head tints.** `charTint` values are the measured light colours for WHITE heads, which is what the reference uses. If our heads keep the peach skin #f7d6b6, use golden `[1.0, 0.88, 0.76]` and day `[1.0, 0.97, 0.96]` so head saturation stays ≤ .37 instead of .46.

## Card shader: predicted result

What the card shader gives, using the model with our skin #f7d6b6:
- **Day.** Lit head #ecc6a4 (V .93). In shadow #e2bb9c (V .89), against the pre-fix #ae9786 (V .68).
- **Gradient.** Head about −14 % at the far edge (matches the .14 median); torso about −20 to −25 %, close to characters.md's 0.55-0.66 at the far edge with `bodyGrad` .2-.25.
- **Head zone.** The 0.55-0.62 v split and the 0.72 head centre assume the 600x1000 card with the head in the top third. Adjust them if characters.md changes the proportions.

## Contact blobs and card casting

Blob size/offset and the day-blob / golden-cast rule are stated in `lighting.md` (Edges, contact,
ground shadows); the original multiply values are the `blob`/`actorShadow` fields in the preset
table above.

## Shadow-map settings

Stated as invariants in `lighting.md` (Implementation invariants): PCFSoft 4096, focus-fitted
frustum, per-preset bias, `Rr ≥ 16` at golden, VSM only if edges stay too crisp after DOF. The
original recipe framed the golden bias/reach at el 9°; the tuned preset runs el 7°, which makes
the reach requirement stricter, not looser.

## AO

Do not add SSAO — rationale in `lighting.md` (Edges, contact, ground shadows). Contact comes from
the blobs, the ink line and the two-tone cast shadows. If SSAO is ever wanted for interiors, the
original suggested parameters were:

```ts
new SSAOEffect(camera, normalPass.texture, { worldDistanceThreshold: 1, worldDistanceFalloff: 0.3,
  worldProximityThreshold: 0.4, worldProximityFalloff: 0.1, intensity: 1.2, radius: 0.05, samples: 9, rings: 4,
  luminanceInfluence: 0.7, resolutionScale: 0.5, color: new Color("#5b4a6a") })
```

## Calibration loop

Targets are the table in `lighting.md` (Calibration targets). Procedure:

1. Render the same test stills (b_100, b_1810, b_1900, c_1450, b_1500, b_1680, c_1745).
2. Measure same-surface pairs (deck Q01/Q02, paving/river P01/P02), heads and grade. The original
   scripts (`run_auto.py`, `run_pairs.py`, `heads_ours.py`, `grade.py` in `references/lighting`)
   are not shipped with this skill, so re-create the measurement or pick the patches by hand;
   boxes were in pixel coordinates, so re-pick them if the framing moved.
3. If a shade ratio misses its target, scale that channel of `shade` by target/measured and
   repeat. The Neutral toe makes it slightly non-linear, so two rounds are usually enough.
