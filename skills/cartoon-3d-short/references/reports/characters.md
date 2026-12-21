# Characters: how the reference builds its 2D cast vs. our bridge cast

Private study of a reference channel. Only general construction rules were taken; none of its
characters (chef, cowboy, potato-heads and so on) is copied, and reference frames and crops stay
private. "Ours" below is our bridge cast before this spec: perfect-ellipse heads, 2.7 head-heights,
tube limbs. The spec has since been implemented in `templates/*/toon.ts`; the current default face
is face v3.3 "emote" + head v3 wide, bald by default (approved 2026-11-18, see
`bible/characters.md`), while bridge/palace still draw the v2 face specified here. This report is
the measured source behind those numbers.

**Short answer:** the user is right about the bodies, but the head diagnosis needs correcting.

- **Heads.** The reference heads are actually *rounder* than ours: slightly wider than tall
  (H/W 0.93) against our tall ellipses (1.17). What makes theirs look hand-drawn is that the shape
  is not a perfect ellipse: a slightly pointed crown, a fuller jaw narrowing toward the chin, about
  10% left/right asymmetry, a few degrees of tilt, a plum outline about 3 times thicker on the
  bottom/shadow side than at the top, eyes and mouth shifted toward the side the character faces,
  and no blush and no catchlights in the eyes.
- **Bodies.** Their adults are about 3.5 head-heights tall: a bean-shaped torso on long legs drawn
  as single thin ink strokes, with ink-dot hands. Ours were 2.7 head-heights with limbs about
  5 times too thick, skin-coloured ball hands and big oval boots. That reads as "chibi sticker".

Coverage: 96 frames from all 20 reference videos; 38 head-contour fits from 19 videos (23 front
and 8 three-quarter views usable after removing bad fits); 15 full-body crops from 9 videos;
3 of our stills measured (riflemen, officer, crowd).

Units: `W` = head width (face fill inside the outline), `HH` = head height. Angles are canvas
angles (0 = right, 90° = down). Reference pixels are from 720×1280 frames, ours from 540×960 stills.

## Measured rules

**Head contour.** Front view, median: H/W **0.93**, egg taper **−0.125** (narrower at the chin),
crown exponent **1.70** (slightly pointed), jaw exponent **2.26** (fuller), asymmetry **+0.10**
(one side wider), tilt a few degrees per character. Contour wobble is only ~1.0% W RMS, so smooth
curves are fine; shape variety is what is needed. The silhouette bulges on the side the face is
turned to, and the eyes and mouth shift to that same side (eye-pair mean shift **+0.08 W**; ours
was 0). Three-quarter heads measure taller (H/W 1.04) with ~19° tilt.

**Outline.** Median width **5.0% W**, thick/thin ratio **2.9–3.5** around one head, thickest at
50–90° (median 64°, bottom-right for upper-left light; it flips with the light). Ink core is dark
plum **#201628 … #2f1d28**, warming under orange light; ours rendered crushed to black (#0a0014).
Inner detail lines run 0.6–0.9× the outline, clothing seams about 0.4×.

**Face colour and shading.** Fills are near-white or cream/skin at median luma **0.93**; ours
rendered at 0.62–0.81. Shading is a soft crescent on the side away from the light, flat out to
r≈0.6R then falling to **0.88–0.89×** the lit value — not a hard cel edge. Shadow tint is lavender
on white heads (×(0.92, 0.90, 0.96)) and warm on skin (×(0.96, 0.86, 0.84)), following the scene
light. No grain, **no blush** (0 of ~40 faces; ours had it on 11 of 14 expressions) and **no
catchlights** (0 of ~40). The one later exception is face v3.3, where blush hatch appears only on
the `blush` expression.

**Features** (÷ W, y from head centre, + = down). Eyes **0.26 W** apart on the centre line (ours
0.38, 45% too far apart). Default eye is a lidded half-disc (lid line 0.18 wide, dark half-disc
below) giving a deadpan look; shock eyes are white circles 0.21–0.24 across, almost touching.
Brows are tapered, 0.17–0.18 long, at y −0.20, often one higher (skeptical). Mouth sits at y +0.19,
shifted to the facing side; neutral mouth is a short tilted dash 0.09–0.14 wide. No nose or ears
in front view; three-quarter view gets a small nose tick and hair wrapping the back of the head.
Our old side-view skin bump nose has no counterpart.

**Bodies.** Adults: **3.5 HH** total (3.3–3.7), chin→torso bottom **1.1 HH**, legs **1.4 HH**,
torso width **0.80 W**. Kids are 2.7–3.0 HH with near-adult heads; only the body is shorter. Ours
were 2.7 HH for every adult — kid proportions. Legs are one ink stroke **0.05–0.08 W** (median
0.055), no knees, slight curve, A-stance; arms ≈0.05 W starting inside the torso sides, no
shoulders or elbows; hands are filled ink dots **0.08–0.15 W**, no fingers, props held by the dot;
feet are short round-capped strokes 0.15–0.25 W long pointing outward (front) or forward (side).
No neck: the head overlaps the torso top. Our limbs measured 0.25–0.28 W, hands 0.23 W skin balls,
boots 0.39×0.26 W ovals.

**Torso.** A vertical bean/capsule: top narrower and hidden under the head, widest at 60–70% of
its height, bottom fully round. Torso shading is much stronger than on faces, **1.0 → 0.55–0.66**
lit to shadow side as a smooth gradient, about half with a light rim just inside the shadow edge.
Clothing detail is at most ~5 elements per torso (buttons, pocket, belt, tie, collar, stripes) as
flat fills with thin inner lines. Hats sit low, covering the top 25–40% of the head, base edge
following the skull as a shallow "smile" curve, brim out on the facing side. Poses lean 3–8°, head
tilt typically ±5°, one arm doing something while the other hangs, feet turned out, rarely
symmetric. Grounding is real 3D cast shadow plus a soft contact blob under the feet
(0.5 W × 0.06 W, alpha 0.3, blurred).

## Drawing spec (600×1000 design units, soles at y=975)

### Builds

`W = 2a` is the head path width, `HH = 2b`. Builds are selected by the outfit's `build` flag.

| build | used for | head a / b (W × HH) | chin→torso bottom | legs | total | torso width |
|---|---|---|---|---|---|---|
| **adult** | riflemen, parent, townsfolk | 118 / 111 (236 × 222) | 1.10 HH = 244 | 1.40 HH = 311 | **3.5 HH**, crown y≈198 | 0.80 W = 189 |
| **stout** | officer | 118 / 111 | 1.15 HH = 255 | 1.32 HH = 293 | 3.47 HH | 0.92 W = 217, rounder belly |
| **kid** | kid | 112 / 108 (224 × 216) | 0.85 HH = 184 | 1.00 HH = 216 | **2.85 HH**, crown y≈359 | 0.72 W = 161 |

### Head contour (`blobPts` / `headBlob`)

Superellipse bean with separate crown/jaw exponents, egg taper, one-side bulge and soft noise.
These are the v2 values; head v3 (rail/diorama) widens `a` ×1.15 at height 0.94a.
Base values, varied per character from a seed (`who.i`):

| param | front base | per-character spread | side view | 3/4 view |
|---|---|---|---|---|
| b/a | 0.94 | ±0.04 | 0.94 | 1.02 |
| egg | −0.12 | ±0.03 | −0.10 | 0 |
| nTop | 1.75 | ±0.15 | 1.8 | 2.2 |
| nBot | 2.30 | ±0.15 | 2.3 | 1.9 |
| asym | +0.08 × facing (random sign when facing = 0) | 0.06–0.10 | **+0.12** (jaw toward front) | +0.08 |
| rot | ±4° random | — | +3° | ±12° toward facing side |
| noise | 0.8% radius, harmonics 2–4, seeded phases | — | same | same |

### Line weights (u = 1% of W ≈ 2.36 units for adults)

| line | width | rule |
|---|---|---|
| head and torso outline | **w0 = 5u ≈ 11.8** | `w(θ) = w0·(1 + 0.45·cos(θ − θthick))`, thin 6.5 to thick 17.1; `θthick = atan2(−sin(light) + 0.8, −cos(light))`, 65° for upper-left light |
| hats and props | 0.85 × w0 | uniform, round joins |
| legs | 5.8u ≈ 13.7, `mix(pants, INK, 0.55)` | no tube or rim, slight bow |
| feet | 7.5u thick, 16u long | outward front, forward side |
| arms | 5.2u ≈ 12.3, `mix(jacket, INK, 0.5)` | back arm before torso, front arm after |
| hands | ink dot r = 5.5u ≈ 13 | — |
| brows | tapered 5u inner → 2.5u outer, 17u long | — |
| eye lid / dash / arcs | 3.8u | — |
| mouth line | 4u | — |
| clothing internal lines | 1.5–1.8u | belt rims, pockets |

At texture tier k=0.4 keep every line ≥ 1.5/k design units (≈4) so lines survive mip-mapping.

### Colours (core, v2 spec)

INK **#241726** (reference core #201628–#2f1d28). Skins **#ffe2c2, #f5c9a0, #ecd0b6, #c99067**,
landing at luma ≥0.85 on screen; skin shadow `mul(skin, [0.96, 0.86, 0.84])`. Optional pale
townsfolk-white head #fbf8f4 with lavender shadow ×[0.92, 0.90, 0.96]. No CHEEK blush colour.
Per-character palettes (coatee, shako, kid, parent, officer) are in the cast-spec detail file.

### Face, body, side view, shading

Face layout (v2): eyes at x = cx + 7u·facing ± 13u (shock ±12u) on the centre line, brows at
cy − 20u (−17u under a brim), mouth at cx + 8u·facing, cy + 20u. Lidded deadpan default, shock
eyes 22u and almost touching, no blush, no catchlights; optional quirk: facing-side brow 2u higher.
The 14-expression table is in the cast-spec detail file.

Front body draw order: legs and feet; arms and dot hands (they hang **outside** the bean and come
out from behind it — arms drawn inside vanish; draw an arm after the torso only when the hand is in
front holding a prop); torso shaded fill → clothing clipped to the torso → ink ring; head shaded
fill → ink ring; hat; face last so brows can overlap a brim. Hips at torsoBot − 0.12 HH, x ±15u;
feet x ±22u. Torso blob: `a = (tw/2)·W/1.06`, `b = (torsoBot − (chin − 0.25 HH))/2`, nTop 2.2,
nBot 2.6, egg +0.12, asym 0.04·facing. Lean everything above the hips 3–6° (marchers alternate
±2° with the step).

Side view: same head blob with asym +0.12, rot +3°; one eye, tapered brow, dash mouth, optional
nose tick, no bump nose and no ear. Torso bean a = 0.31 W, egg +0.10, asym +0.06 (belly forward),
lean +4° marching. Legs thigh = shin = 0.72 HH at 5.8u, far leg darker; arm one 5.2u stroke of
0.95 HH swinging ±30° into a dot hand. Exact coordinates are in the cast-spec detail file.

Shading: fill the shape in the shadow colour, then a copy shifted toward the light in the base
colour, blurred, clipped to the shape. Head: shift 0.30R, blur 0.09R, multipliers SH_SKIN
[0.96, 0.86, 0.84] or SH_WHITE [0.92, 0.90, 0.96]. Torso: shift 0.55R, blur 0.18R, SH_CLOTH
[0.64, 0.66, 0.74], optional 2u rim light inside the shadow edge at 55% alpha. `light` is the
canvas angle the key light comes from, worked out per shot and quantised to 45°; the outline's
thick side follows it. Grain off, or at most 2% multiply noise clipped to the shapes.

## Top 5 changes, ranked by visual impact

1. **Body build and limbs.** Adults to 3.5 HH (head 1 : torso 1.1 : legs 1.4), kid 2.85 HH; legs
   single 0.058 W strokes, arms 0.052 W, hands 0.055 W ink dots, feet short 0.16 W strokes; bean
   torso instead of rounded box. Biggest silhouette change; this is the "poor body structure"
   complaint.
2. **Head contour.** Superellipse bean H/W 0.94, egg −0.12, crown 1.75 / jaw 2.3, 8% bulge to the
   facing side, tilt ±4°, per-character seed and 0.8% noise. The fix is not "less round"; it is
   taper plus asymmetry plus tilt.
3. **Thick-thin plum outline.** INK #241726, w0 = 5% W, thickness `1 + 0.45·cos(θ − θthick)` weighted
   away from the light and toward the ground; inner details 0.4–0.9×.
4. **Face library.** Eyes 0.26 W apart on the centre line, lidded deadpan default, shock eyes
   0.22 W almost touching; no blush or catchlights; thicker tapered brows at −0.20 W, small mouths
   at +0.20 W; features slide 0.07–0.08 W toward the facing side.
5. **Value and shading.** Faces render light (luma ≥0.85 against 0.62 before; material/light work,
   coordinate with the lighting and grade reports); soft crescent on heads, broad gradient on
   torsos to ×0.6 with optional shadow-edge rim; grain off or ≤2%.

## Detail Files

- `references/reports/characters-measurements.md` — full measurement tables: head-contour fit model
  and spreads, outline widths by direction, face colour/shading values, feature table, per-figure
  body rows, limbs, torso, hats, poses and ground shadows. Open with `muse.read` when a headline
  number above needs its spread, sample size or exact reference value.
- `references/reports/characters-cast-spec.md` — per-character colours, the v2 14-expression face
  table, front/side construction coordinates, shading method and fitting numbers for riflemen,
  officer, kid, parent and townsfolk. Open with `muse.read` when drawing or adjusting one of those
  characters.
- `references/reports/characters-implementation.md` — the original TypeScript recipe (`blobPts`,
  `inkRing`, `shadedFill`, `faceV2`, `bodyFrontV2`, `hatV2`, `light2D`) and where each change went.
  Open with `muse.read` when porting the construction to a fresh `toon.ts`; the templates are the
  current, evolved code.
