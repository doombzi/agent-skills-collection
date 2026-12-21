# Lighting: reference rules and our implementation

Measured from a private study: 67 reference frames (20 videos, 720x1280, captions masked), 539 frames
every 2 s for grade stats, and 36 of our pre-fix stills (540x960; pixel widths quoted as 720-wide
equivalents). Ratios are shade/lit per channel in linear light, from lit and shade patches on the same
surface. Per-frame tables, method and the original recipe values are in the detail files at the end.

The recipe below **is implemented** in the templates (`templates/bridge/{lights,shade,cardshade,world,
cast,build}.ts`, copied to palace, rail, court, diorama) and its values have since been tuned on
renders. The templates are the source of truth for current numbers; this file holds the measured
targets and the invariants that must survive edits. Sky, fog and bloom numbers live in `depth.md`;
exposure and highlights in `grade.md`; card proportions in `characters.md`.

## The five changes that matter, in order

1. **Two-tone shadow colours** — every world material shades as `albedo × mix(shadeCol, litCol,
   sunTerm)`, where `sunTerm` is the real shadow-map visibility × a soft N·L terminator and the shadow
   colour is chosen per preset. Light intensities alone cannot produce the measured ratios.
2. **Golden as backlight** — sun ahead of the camera, low, so long shadows run toward the lens and the
   ground is lit orange with violet shade, instead of dim front-lit orange.
3. **Card shading** — no emissive; scene-light tint, a bright floor in shadow, and a side gradient
   toward the sun (head ~14 %, torso ~20-25 %) with a lavender far side.
4. **Day key from the side, frozen per shot** — the sun is placed relative to each shot's camera and
   held for the whole shot, instead of flat front light.
5. **Character ground shadows** — soft offset multiply blobs under standing cards; cards cast real
   shadows only at golden.

## Shadow colour

- **Day:** shadow ≈ **0.5 × lit** (Y 0.49-0.52 on wood, 0.37-0.65 overall), keeping the surface's own
  hue with slightly *more* saturation (sat +0.02-0.13; warm on wood, green on grass, bluish only on
  grey metal). Per channel on wood: R 0.54-0.56, G 0.46-0.50, B 0.47-0.50 — slightly redder than lit.
- **Sunset:** shadow is a **violet-blue replacement colour**: Y 0.15-0.27, R 0.08-0.15, G 0.16-0.30,
  **B 1.35-3.04 × the lit blue** (orange sand #db9044 → violet #5b5173). Additive light cannot raise
  blue above the lit value; this needs the shader mix.
- **Interiors:** light patches are colour replacements too (a yellow sun patch on a green wall,
  B ×4.85; a pale shaft warmer in shade than in the shaft).
- **Night** under a warm lamp keeps the same pattern weaker: shade/lit (0.47, 0.51, 0.91).

Why our pre-fix render failed this: shade was hemisphere + fill only, physically (0.28, 0.36, 0.50) of
lit, so day shadows measured Y 0.25-0.38 — about 2× too dark — and the PBR-Neutral toe
(`x − 6.25x²` on channels whose minimum is below 0.08) crushed the small blue channel of warm shadows
(deck B ratio 0.11-0.18, muddy orange) and greyed the paving (sat 0.17 → 0.07, hue 40° → 176°). At
golden the old 14.5° sun added little to horizontal ground, so the ground sat at shade level
everywhere (V 0.30-0.47, sat 0.74-0.95, dark olive/brown, no light/shadow pattern; model
shade/lit ≈ (0.55, 0.64, 0.81)). A numerical model
of the render path (three r175 Lambert + hemisphere + directional → PBR-Neutral → sRGB) reproduced
these measured shadows, which is how the preset values were solved.

## Key direction

Azimuth is measured from the camera's forward axis: 0° = sun straight ahead (backlight), 90° = side,
180° = behind the camera. Estimates from cast shadows and lit/dark sides, ±15°.

- **Day:** side-back from screen right (az ~50-70°, el ~40-55°) in action/deck shots; frontal-soft
  (az ~150-170°, el ~50-60°) for facade shots; near-top (el ~65°) occasionally. Our preset: **az 75,
  el 48**, with a per-shot `sunAz`/`sunEl` override when a facade must be front-lit (e.g. town wide
  az 120).
- **Sunset:** **10 of 15 frames backlit** — sun ahead at az 0-40°, el ~3-15°, long shadows toward the
  camera. Original recipe az 15 / el 9 (2 m cards cast ~13 m shadows); tuned in the templates to
  **az 6, el 7**. The sun sits just outside the frame edge and its halo enters the frame.
- Pre-fix, 29 of our 41 camera keys were front-lit (sun 116-163° from the view axis) and all 6 golden
  keys were 114-156° — no backlight at all. That flatness, not shadow softness, was the gap.

## Edges, contact, ground shadows

- **In-focus shadow edges are crisp: 3-12 px @720** (0.4-1.7 % of frame width), the same range our
  shadow map already produced (3-10 px). The very soft reference shadows (16-124 px) all sit in
  DOF-blurred foreground. Keep a crisp shadow map; foreground softness comes from `depth.md`'s lens
  blur, not a big light or PCSS.
- **No AO.** There is no SSAO-like darkening in the reference; contact is the ink line plus cast or
  blob shadows. Only small props get a short ramp (a bowl: 25 % darker, gone in 8 px), and that is
  their cast shadow. Do not add SSAO — in postprocessing 6.37 it needs a NormalPass (a second full
  render that ignores our alpha-tested cards) and adds grime the reference does not have.
- **Character ground shadow, day:** a soft elliptical **blob** offset away from the sun, Y ratio
  0.52-0.74, edge 3-12 px. Ours is a 0.7 × 1.1 m multiply ellipse offset 0.25 m from the feet, day
  multiply Y ≈ 0.59, soft rim over the outer 28 % of the radius (~10-14 px in a medium shot), drawn
  after the ground and before the cards. Skip it for water/swing shots.
- **Cards do not cast by day** — at az 75 the sun is only 15° off the card plane, so a card would cast
  a thin sliver; the reference shows blobs. **At golden they cast** long silhouettes plus a light
  contact blob. (This refines `characters.md`'s "keep the cast shadow + blob".) Pre-fix we had hard
  full-silhouette card shadows, rifles and legs included, in every light. Interiors often have no
  character shadow at all.

## Character cards under scene light

Reference heads (white albedo, so they read as the light colour) stay bright in every light:
**V 0.97 median, never below 0.86**; saturation follows the scene (0.03 day → 0.23 sunset → 0.21
night); a soft side gradient toward the key, |grad_lr| ≈ **0.14** across the head; top slightly
brighter (grad_tb −0.11); **no rim** (rim ratio 1.03). Cards receive shadows and light patterns (a
window stripe crosses a face in one interior) but only dim a little. Measured head colours: day
#f8f1ef, sunset #fddeb6 / #fde7d0, warm lamp #fcdfbd, moonlight #b1ace7, window light #d9b5e7.
`characters.md` adds a shadow-side crescent (0.88-0.89×, lavender ×(0.92, 0.90, 0.96)) and a stronger
torso gradient (1.0 → 0.55-0.66 at the far edge).

Pre-fix ours were flat (gradient 0.008, from emissive 0.36 — the pasted-on look), grey in shade
(#ae9786, V 0.68) and orange-dark at golden (#bd7c48 / #a46d41, sat 0.61-0.62, V 0.64-0.74).

Implementation invariants (`cardshade.ts`): emissive off; tint per preset with a bright floor
(`charShade` 0.86 day / 0.88 golden — a cast shadow dims the card only to that); gradient toward the
real sun, head softer than torso; lavender far side. The preset tints were measured on white heads,
so with our peach skin #f7d6b6 they must be weakened (golden ≈ [1.0, 0.88, 0.76], day ≈
[1.0, 0.97, 0.96], keeping head saturation ≤ 0.37 instead of 0.46) — the template does this with
`TINT_K`/`GRAD_K` scaling and adds an inner warm rim at golden, which the reference heads themselves
do not show. Predicted with the original values: day lit head #ecc6a4 (V 0.93), in shadow #e2bb9c
(V 0.89). Head-zone UV splits assume the 600×1000 card with the head in the top third; adjust if
`characters.md` changes proportions.

## Glow, specular, haze, sky

- **Glow:** the only source our film needs is the golden sun — r50 ≈ **13-26 % of frame width** at the
  frame edge (setting sun: core 90 px, r50 188 px @720; low sun: 58 / 94 / 164). Lamp, lantern, moon
  and candle glow sizes are in the measurements file. Bloom settings are `depth.md` 6.4.
- **Specular:** only on metal (copper pot, cannon, armour, iron ball), as one soft broad highlight.
  Wood, ground and characters have none. Ours: iron/steel as Phong through `twoTone()` (iron #2c2f36,
  specular #8a8a8a, shininess 60; steel #9aa3b3, specular #b0b0b0, shininess 45); the specular term
  is masked by shadow because the sun colour is multiplied by the captured visibility. Water also
  goes through `twoTone()` so the bridge shadow on the river takes the shade colour.
- **Rim/backlight:** none on heads in either set. Sunset backlight reads as bloom and haze around
  silhouettes, not rim lines.
- **Haze:** day distance is blue (hills #94cefe, cliffs lavender #a7a3af); sunset distance is pink and
  peach (castle #db9594, palace #d1a57c); night fog is violet #877aea. Exact sky/fog values are
  `depth.md` 2.2/6.5. Reference day sky top is saturated blue (#238bf4 / #0a6beb, sat 0.59-0.96) over
  a pale horizon (#b5d9fb-#f1e3d4); pre-fix ours was washed out (#8bb5e6, sat 0.34-0.40, no gradient).

## Grade consequences

Reference day: L* p2 15.5, p98 95.3, vivid (C*>40) 0.28, dark band hue 39° / C 12.4 (warm darks).
Sunset split_b (warm brights − darks) is **+26**, night +17, interior +22 — warm highlights over
violet darks. Pre-fix ours: day L* p2 1.2, p98 79.6, vivid 0.05, dark C 4.1 (crushed grey darks, dull
highlights); golden split_b only 4.2. The two-tone shadow colours fix the dark-band hue and chroma
(warm by day, violet at sunset); exposure and highlights belong to `grade.md`.

## Implementation invariants

- Shadow visibility is captured inside three's own light loop (`LFB` in `shade.ts`: directional light
  0 is the only shadow caster and three sorts shadow-casting lights first, so only unrolled index 0
  compiles the shadow block). The patch throws if three's `lights_fragment_begin` chunk changes —
  keep that guard. Hemisphere/fill no longer contribute to two-tone materials.
- Every world material goes through `twoTone()` (`lam()` / `toLambert()` in `build.ts`), Lambert or
  Phong. Apply once per material, before first render.
- Sun is camera-relative and **frozen per shot** (from the camera at the shot's first frame); uniforms
  sync from `LIGHTS` every frame in `world.ts`. Read current tuned preset values in
  `templates/bridge/lights.ts`; they are deliberately not copied here, so they cannot go stale.
- **Shadow map:** keep PCFSoft, 4096, focus-fitted frustum `Rr = clamp(dist·1.15 + 7, 12, 95)` (texel
  6 mm close-up to 4.6 cm wide). Bias day −0.00025 / normalBias 0.015·Rr/12; golden −0.0006 /
  0.03·Rr/12 against acne on grazing ground — with two-tone colours acne shows as violet speckles, so
  check the swing shot first. At el ~7-9° a 2 m card throws a ~13 m shadow: keep `Rr ≥ 16` in golden
  shots. VSM (`shadows="variance"`, radius 3, blurSamples 12) only if edges still look too crisp
  after DOF; it costs a blur pass and light bleed is acceptable at these ratios.

## Calibration targets

After changing presets or shaders, re-render the test stills and check same-surface pairs, heads and
grade against:

| Measure | Target |
|---|---|
| Day deck/paving shade/lit Y | **0.45-0.55**; per-channel R ≥ G ≈ B; saturation not lower than lit |
| Golden ground lit | V ≥ 0.75, hue 25-35° |
| Golden shade | B ratio ≥ 1.3 (aim 2-3), hue 240-260° |
| Heads | V ≥ 0.86 everywhere, \|grad_lr\| 0.10-0.17, grad_tb −0.05 to −0.13 |
| Day dark-band chroma | C ≥ 10, hue 20-60° |
| Sunset split_b | ≥ +15 |

If a shade ratio misses, scale that channel of `shade` by target/measured and repeat; the Neutral toe
makes it slightly non-linear, so two rounds are usually enough. Procedure and original predicted
colours are in `lighting-recipe.md`.

## Detail Files

- `references/reports/lighting-measurements.md` — method, per-frame key-direction table, same-surface
  shadow pairs, edge/contact/head/glow/grade tables, and the study file inventory; open with
  `muse.read` when re-measuring, checking a specific frame or surface, or recalibrating. Its scripts,
  CSVs and crops were in the private study folder and are not shipped with this skill.
- `references/reports/lighting-recipe.md` — original preset values and predicted colours, which
  template file implements each part, shadow-map/AO settings and the calibration procedure; open with
  `muse.read` when changing presets or shaders, or when a tuned value needs its starting point.
