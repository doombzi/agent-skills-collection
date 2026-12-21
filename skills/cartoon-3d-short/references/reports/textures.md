# Textures: reference surface painting vs ours, and how to paint ours procedurally

Topic folder: `references/textures/` (scripts, crops, data, side-by-sides, prototype). Private study only;
nothing uploaded, Remotion project untouched. Measurements, integration code, and painter source: detail files below.

## Bottom line

The reference paints every surface as a few flat colour fields. Painted lines (board gaps, mortar, tile joints)
are thin, about 3-5 px at 1080p. Sun and shade sit in a narrow, bright, saturated range, and only big shapes
vary in tone. Our surfaces miss in five ways:

1. **Too dark.** Our deck renders at L* 50, the reference at L* 72-80. Iron and side beams render at L* 3-7,
   where the reference never goes below L* 19.
2. **Too dull.** Our sky has C* 22-29 where the reference has 40-89. Our golden sky is a grey-mauve at C* 16-19.
3. **Lines too heavy and blurry.** Our gaps and mortar are 1.5-2.5x wider, and their 10-90 % edge ramps are 4-6 px.
4. **Water texture wrong.** Ripple marks are spread evenly at 4-12 % area and form vertical streaks, and there
   is no depth gradient.
5. **Flat clouds.** Ours are one flat tone. The reference uses three tones with a lavender underside.

Measured from 91 reference frames / 14 videos against our 61 test stills; pixel numbers at 1080x1920
(reference 720p x1.5, our previews x2). The recipe is type-checked; water and deck were CPU-preview measured.

## Reference targets by surface

- **Deck planks.** Sunlit boards #f8bb60 / #dea04b, #e28c29 / #db983e, #ffab49 / #fe983b (muted ship deck
  #cd9a66 / #bf8c5c); median L* 61-74, C* 35-68, against ours L* 50-54, slightly over-orange. Shade bands
  #7d4e1c / #875c27, porch under a roof L* 45; golden dock L* 51, deck L* 35, against ours L* 20. Board-to-board
  L* std 1.2-4.2 (ours 5-6, a staircase of 4 fills); within-board grain std 1.3-2.6, broad and soft — our dark
  bezier strokes at alpha 0.35 read as extra gaps. Gaps: core about 3.3 % of pitch, FWHM 4.6-5.5 % (ours core
  6.5 %, FWHM about 12 %); FWHM near 3.6-4.8 px, mid/far 3.3-3.5 px (they fade rather than thin), extreme close
  7.7 px (ours 5.0-9.1 px). Gap colour #571e00-#6b2903, ΔL* 40-48 in sun, 17-37 in shade/golden/DOF (ours
  ΔL* 16-21, half the contrast). Board edges carry a sunlit lip +4..+7 L* on one side and a shaded lip -3..-6
  on the other (porch: -6 / -7 both sides); ours are flat. Small dark nails, rare knot rings, butt joints; ours
  put 2 nails per board at fixed x. Edge ramp 3.2-3.3 px near. Fine noise 0.5-0.8, same as ours — keep it clean,
  no photographic grain, just flat fields with a gentle broad drift.
- **Wood walls, hulls, beams.** Painted clapboard aqua #a0c5c5 with lines #72a0aa / #57797a, FWHM 3.0-3.1 px,
  ΔL* 15-19, every 23-28 px; purple #7a3c70, 4.1 px lines. Painted hull planks #d33414 / #b82e10, C* 77, almost
  no lines. Timber in shade or lamp light #692c1a / #883b1c (L* 30), #642717 / #411513 (L* 27). Our deck side
  beam is #231001, L* 6.7, a flat black band with no plank structure — 20-25 L* darker than any reference timber.
- **Stone, brick, cobbles.** Blocks #c2b2a5 / #9a8c7f with #f4e2c6 highlights, castle #cdbdb0 / #9c908f (shade
  #533f47), flagstones and plaza slabs #eadabc / #d7c5aa; C* 5-16, L* 60-73. Ours are 10-20 L* darker and
  yellower (tower L* 52, C* 18.5). Mortar #87796c / #6c5b52 / #807270, FWHM 2.8-4.5 px, depth 14-21, edge
  2.1-2.9 px; ours #503f26 at 5.4-9.4 px, darker and browner. Light top bevel about +5 L*, dark bottom about
  -3; dark and light speckles 2-4 px, hairline cracks, chipped corners. Brick #cf5e30 / #dca55f on light mortar
  #f6d9b1, L* 67; our bricks are oversized (1.2 m long at 48 px/m). The reference has no cobbles — ground is
  flat slabs or dirt with pebble dabs; our regular ellipse grid with dark rims (L* std 20) reads as polka dots.
- **Facades, windows, shutters.** Cream #f3e6d2, salmon #e58e6e, red #df585d, timber #804937; aqua clapboard
  #a3cdc7 with trim #fceed5, L* 81 (ours L* 40, 17 % near-black). Trim white/cream, thin dark outline. Glass
  mid-tone blue-violet #7b7ea0 / #6670b0, reflections #a9c2d2, two diagonal glints; ours renders near-black in
  shade. Louvred violet-blue shutters #816e89 / #5a5f9a, some pink curtains. Trim lines crisp, about 3 px;
  our 48 px/m facades are soft (2-4 px/texel at 15-30 m).
- **Roofs.** Terracotta #dc8872 / #c87563 / #ec9c87, L* 64, joints 3.3 px, ΔL* 10, no outline per tile; slate
  from above #bdbfc6 / #dbe0e9, darks #9292a4 / #705960, L* 74; thatch #d49934 / #f0bd59 with #80593d streaks;
  snowy sunset #fab8b8, cone roof #2e5ccd. Ours are about 20 L* too dark, with ink outlines on every tile at
  3x the reference joint width (9.4 px).
- **Grass.** Sun #71b038 / #7dbf3f / #588646, L* 66, C* 64 — our hue and level already match (#70b13b, L* 64,
  C* 66). The difference is variation: reference broad (low-frequency variance 5.7-10, autocorrelation 16-40 px),
  ours fine and uniform (1.6, 6 px). Shadow grass turns teal #305c54. Sparse flowers and dabs (white, yellow,
  orange) and short tuft strokes, not noise only.
- **Sand, dirt, rocks.** Sand/dirt flat, very low noise (#b0937f L* 63, roads #c58b43 / #b99260, golden
  #e3b46b); ground shadows blue-violet #4b3c5a or mauve #806154; sparse cream pebble dabs only. Our flat
  `M.sand` #e2c992 is fine, just too dark at golden hour (L* 36). Rocks are two flat planes, warm lit / cool
  shade, almost no lines (#caae98 / #60737c, #ddc0a6 / #868784, sunset #feb682 / #a67f99); no rocks in the
  bridge scene, so no rock recipe.
- **Metal and iron.** Painted like a matcap: blue-grey mids #8790a6 / #586076, a broad bright band #e8e7df /
  #e3d5c6 on 25-30 % of the area, darks stopping at #282f41 (L* 19); riveted hull #596474, rivets #2d3442 with
  highlight #f1ddb2. Our chains and anchorages render L* 3-7, 16 L* below the reference's darkest iron
  (`M.iron` #2c2f36, chain rings #565c66 on #2c2f36).
- **Painted lines vs ink.** At 1080p, reference plank gaps FWHM 3.6-4.8 px / edge 2.5-3.3 / ΔL* 25-48, mortar
  2.8-4.5 / 2.1-2.9 / 14-21, tile joints 3.3 / 2.7 / 10, clapboard 3.0-4.1 / 2.2-4.0 / 15-19, against geometry
  ink outlines 4.1-5.8 / 2.7-3.8 / 23-55 (#32221f / #4c3234). Rule: painted texture lines are thinner and
  lighter than the ink outline, about 0.7-0.9x the ink width and half its contrast, so surfaces never compete
  with silhouettes.

## Water, sky, clouds

**Water.** A flat, saturated vertical gradient: lighter and more cyan towards the horizon, darker and deeper
near the camera, a 10-35 L* top-to-bottom drop. Marks are sparse and horizontal on screen (aspect 2-7, angle
within ±9°) and thin out towards the camera: about 1.5-5 % of area far, 0-1.6 % mid, 0-0.9 % near. Each crest
is +8..+13 L* with a dark trough right under it (-8..-9 L*). A few long thin glint lines, 1-3 px by 30-100 px.
No mirrored reflections; the sunset lake only has sky colour and blobs of warm light. Ours has no depth
gradient, marks 2-10x too dense near the camera, vertical streaks in side views (aspect 0.7, because 30-100 px
strokes along u face the camera), and dull navy golden water (C* 14) where reference sunset water is saturated
blue #4482b3 or violet-navy #262246.

**Sky.** Day stops #59abff-#66baff up to #0a4ce6 / #1975fd / #4991fc (C* 35-89); ours #8ab6e7-#a0c3e9, C* 22-29,
half the chroma, 5-10 L* paler. Golden reference turns hue through coral, lilac-pink, or magenta (C* 31-67);
ours dusty mauve #ab89a1-#ca9d97. Dusk/night stays saturated (#1849b4-#1857c8, C* 66-69). Why ours is pale:
`mix(hor, top, pow(h, 0.55))` with h = sin(elevation) — a level
camera at vfov 36° only sees elevations 0-18°, so the frame top is a 52 % mix (#7cb5ec) and the saturated
`top` colour never shows. Why golden is grey: mixing blue #5a66b8 with orange #ffc48c passes through grey.

**Clouds.** Lobe chain biggest in the middle, cauliflower crown, flat bottom, 100-640 px wide. Three tones:
lit crown #f1f6fc-#fbfafd (L* 97), mid #e5edf9 / #dadae9, lavender-blue underside #b6c1f2 / #d1d4e1 in the
bottom third; edge ramp 8-20 px (small/band clouds 1.9-8.4 px); sunset #f99a84 / #ea827c / #cf727c. Nine of
eleven have no outline; small far crisp clouds sometimes get a -13 L* ink rim. Ours: one flat tone, 4.2-4.8 px edge.

## Texel density

Screen density for our lens is px/m = 1920 / (2 · D · tan(18°)) = **2954 / D** at vfov 36° on 1080x1920 for a
surface facing the camera (5908 at 0.5 m, 2954 at 1 m, 591 at 5 m, 148 at 20 m, 30 at 100 m); along the depth
axis of a grazing surface multiply by sin(grazing angle). Estimated from painted-edge ramps, the reference
magnifies textures 2-6 px per texel and never more (mortar/clapboard M ≈ 2-3, plank gaps near 3.7, extreme
close deck 5.7). **Target: M ≤ 6 at the closest lens, M ≤ 3 at working distances**; required texels/m = px/m / M.
That gives: deck top `planksHD` 2048 px / 2 m = 1024/m (pre-recipe 128/m; M = 5.8 at 0.5 m, 2.9 at 1 m, anisotropy 16);
deck side beam `beamHD` 341/m along, 512/m vertical (pre-recipe 85/m); tower `stoneHD` 512/m (pre-recipe 256/m), quay wall
the same texture on a 4 m tile = 256/m; cobbles, grass, roofs 1024 / 4 m = 256/m (pre-recipe 128/m); facades 96 px/m
capped at 2048 px a side (pre-recipe 48; 72 px/m still halves the blur if house count makes memory heavy); chain
512/m (pre-recipe 256/m); water two bands, 1024 / 8 m near and 1024 / 40 m far, so marks keep constant on-screen
size; clouds `cloudHD` 1024x512, about 1 texel per px. Memory with mips: `planksHD` 22 MB, each 1024²
5.6 MB (stone/cobble/grass/roof/water set about 75 MB), beam + chain + clouds about 25 MB, facades about
4 MB per 10x10 m front.

## Recipe (three.js 0.175, Lambert, CanvasTexture via `ctex`)

All painters use `ctex(key, w, h, (g, r) => ...)` and `rng` exactly as `paint.ts` does and need no images;
`tsc --strict` passes. Install by pasting the helpers (`U`, `wrapX`, `wrap2`, `rr`, `blotch`, `grain`, `nail`)
and painters into `src/videos/bridge/paint.ts`, changing the import to the local `ctex` / `rng`. All painters
tile seamlessly in x; scattered marks also wrap in y. Full source is in the paint-recipe detail file.

| Painter | Canvas | Covers | Colours / strokes (key values) |
|---|---|---|---|
| `planksHD()` | 2048² | 2 m x 2 m, 8 boards of 256 px (0.25 m) | Fills #efbd82 #e8b47a #f4c58b #e3ae74 #ecb97e (L* 75-82, std 2.6, hue 71-75°; with the study-time pipeline use the lighter set under Shot rules); 5 drift blotches per board (r 120-260, x3 stretch, α 0.08-0.12); 10 grain strokes (500-1500 px, amplitude 2-7, lw 1.5-3.5, rgba(140,82,36,.13) or light rgba(255,238,205,.14)); knot on 35 % of boards; sunlit lip 3 px rgba(255,238,200,.35), shaded lip 18 px gradient to rgba(80,35,10,.24); 1 butt joint per board (6 px #66300f) with 4 nails (r 5, #3a2212 plus glint), joist nails every 1 m; gaps 8 px #66300f plus 1 px rim rgba(102,48,15,.5), about 4 % of pitch |
| `beamHD()` | 1024x512 | 3 m x 1 m | 7 timbers (0.143 m), fills #a8743f #9e6b39 #b07a44; 6 grain strokes α 0.12-0.16; top lip rgba(255,235,195,.30); bottom shade rgba(60,28,8,.26); seams #4a2510; one joint per timber with 2 bolts #2f2a2a |
| `stoneHD(key, cols, mortar)` | 1024² | 2 m tile, 0.25 m courses | Towers ["#ddd0bf","#d3c5b3","#e5d9c9","#cabba8"], mortar #a39584; joint 7 px (5.5 %); blocks 200-360 px running bond; top bevel 6 px α 0.22, left 4 px α 0.10, bottom 5 px rgba(70,55,45,.14); 16 speckles r 1-2.2; cracks on 15 % of blocks; per-block ±7 % tone |
| `cobbleHD()` | 1024² | 4 m, 24 courses of 0.167 m | Joints #8c7e69; setts 48-72 px, radius 7-12, #c4baa8 #b9ae9b #cfc5b3 #b3a793 #c9bfae #bdb4a6; light top-left / dark bottom-right gradient α 0.20 / 0.16; no rim |
| `roofHD(col, slate)` | 1024² | 4 m, 0.25 m courses | Tiles 77 px (slate 52); ±10 % tone per tile; pan gradient; joint 2 px α 0.22; lip light 3 px; course shadow 5 px rgba(55,22,18,.32); **no INKL outline** |
| `grassHD()` | 1024² | 4 m | Base #73b23d; 16 patches r 120-320 (#8cc650 / #5c9a30, α 0.35); 1400 V-tufts 7-16 px lw 2; 12 flowers r 3.5 (#f7f3e8 #f4d24a #f3a9bb) |
| `facadeHD(key, wm, hm, o)` | 96 px/m, cap 2048 | Same options as `facade()` | Plaster blotches r 0.4-1.5 m α 0.05-0.07, hairline cracks, plinth 0.45 m; timber #6e4a30, 0.18 m, with posts; windows 0.85x1.25 m, trim #f7f2e8 0.08 m with 1.5 px rgba(60,45,40,.6) line; glass #8d9cdb to #5761a8; 2 glints at 45° (0.07 / 0.035 m, white α 0.5); curtains on 35 % (#f5c4c8 #f3e3c6 #d7e6cf); louvred shutters, slats every 0.06 m; brick true size 0.25x0.085 m on #e9d3b4 |
| `waterNear()` / `waterFar()` | 1024² data texture (R crest, G trough, B glint) | 8 m and 40 m | Arcs 18-44 px, sag 0.3-0.45 w, lw 3-5, random rotation; trough at +1.5 lw; near 28 arcs + 5 glints, far 220 arcs + 30 glints; glints 40-140 x 1.2-2.4 px; set `colorSpace = THREE.NoColorSpace` |
| `cloudHD(seed, pal)` | 1024x512 | One sprite | 6-9 lobes biggest in the middle plus crown; 3 layers: underside blur 6, mid shifted (-.04, -.12)r x0.9 blur 8, lit shifted (-.10, -.26)r x0.72 blur 10; flat-bottom fade 24 px; `CLOUD_DAY` #fbf8f1 / #e1e5f3 / #c3cbe9, `CLOUD_GOLD` #ffd2a8 / #f2a08f / #a98fc4 |
| `chainHD()` | 256x1024 | 4 faces x 2 m | Background #262c3e; face-on rings lw 15 #5f6880 with #20263a edges; highlight arc lw 5 #d4d6de upper left; glint #fbfaf4; edge-on links #56607a, stripe #c9ccd6 |
| `SKY` | — | — | Day #d8ecf7 (0°), #8ccbf8 (3°), #4aa3f2 (12°), #2a7fe6 (30°+); golden #ffd08a (0°), #ffad7e (4°), #e9849a (14°), #8c78c4 (32°+) |

Integration, in short (exact edits and shader code in the implementation detail file; line numbers are as of
this study): deck-top uv becomes `ZS.flatMap((z) => [0, z / 2, 2.5, z / 2])` with `planksHD()` and anisotropy
16; deck side gets its own `beamHD()` material — do not swap `M.wood`, whose posts/ribs/rails/sign use box UVs
the 7-timber layout would break — and `beam()` itself lifts to base #a8743f with strokes rgba(85,48,20,.16)
lw 2-3, keeping any wood above L* 25 in shade. `M.grass`/`M.cobble` use the HD painters; `M.wall`, `M.cope`,
`M.tower` use `stoneHD` with the palettes in the detail file; **`M.iron` #2c2f36 becomes #4b5468**; chain map
is `rep(chainHD(), 1, 1)`. Water becomes a Lambert material patched with a depression-angle gradient (deep near,
light cyan at horizon) sampling the near/far mark textures, colours per light: day near #0c5a8c, mid #1679ad,
far #2a9cc8, crest #5fcfe6, trough #0a4774, glint #e8fbff; golden #23306a, #3e5594, #b98a9e, #d9a088, #1a2350,
#ffe2b0. Sky becomes 4 stops by elevation (above) instead of the pow mix; fog colour sits near the active
preset's horizon stop (day #d8ecf7, golden #ffd08a). Clouds build day and golden sets and swap the map per
light, dropping the #ffd6b8 multiply tint; sprite aspect stays 2:1. In `build.ts`, `facade(...)` becomes
`facadeHD(...)` with the same options, `roof(col)` becomes `roofHD(col, col === "#5b6470")`, the roof palette
lifts (#b5503c→#d27a62, #8a4a3a→#b8644f, #a35a3a→#c9775a, #6b5a7a→#8e7aa0, slate #5b6470→#8f97a8), and the
church tower uses `stoneHD` with its own palette.

### Shot-level rules (for whoever tunes lights)

- **Sunlit deck L* 72-80 on screen.** The study-time albedo-to-screen transfer, measured on the deck, is about
  **-8 L\* and +7 C\***: fills #c68a52 / #b97c46 / #d39a5f / #bf8550 (L* 62 mean) land at L* about 54. Unless
  the lighting or grade reports lift exposure, use lighter fills ["#fdd3a0", "#f7ca96", "#ffdaa8", "#f2c48e",
  "#fad09b"] (L* 82-89, C* 30-35), which should land at L* 74-81, C* about 40. The painter's default fills
  (L* 75-82) assume a neutral pipeline. If the deck is still short, raise the albedo before the sun.
- **Shade:** timber L* 27-35, deck shade about L* 45, iron no lower than L* 19. Only ink and gap cores go darker.
- **Painted lines:** 3-5 px at 1080, at most half the ink outline's contrast.

### Acceptance checks after the first render

Re-run `scripts/measure_patches.py` / `water.py` / `sky.py` on the new stills. Targets: deck sunlit board
median L* 72-80, C* 35-55, hue 70-78°; deck gaps FWHM 3.5-5 px near, ΔL* 40-48, ≤ 5 % of pitch; water gradient
spread over the whole water area (≥ 10 L* drop top to bottom), crest area far 1.5-5 %, mid ≤ 1.6 %, near
≤ 0.9 %, mark aspect 3-6; sky day top-of-frame C* ≥ 45; sky golden C* ≥ 40 on every stop, no grey midband;
clouds 3 tones, underside L* 79-86, lavender hue 250-280°, edge ramp 8-20 px; iron/chains darkest 10 % at
L* ≥ 18 with bright band present; mortar and tile joints FWHM ≤ 4 px.

### Prototype check (CPU preview, 540x960, 4x4 supersampled)

River (camera 6 m up, pitch 8°): day gradient #2e9dc8, #2591be, #1575a9, #0d5c8e, #0c5a8c top to bottom,
crest area 1.6 / 1.0 / 0.8 % far/mid/near, 1.75 marks per 100², width 10 px (p90 28), height 4 px, aspect 4,
crest ΔL* +12.3; across-flow 1.64 marks, width 10 (p90 30), aspect 3, +12.6; golden +16.4 before the crest
was lowered to #d9a088. All inside reference ranges; widen arcs about 20 % if marks look small. Deck from the
0.36 m lens: boards L* 74-76, gaps 2-4 % of pitch, depth 52 L* before the core was lightened to #66300f
(about 45; reference 40-48), FWHM about 24 px (3.2 % of pitch) at 0.5-0.9 m.

## Top changes, ranked by visual impact

1. **Sky gradient** (4 elevation stops): sky covers 20-35 % of most wide frames at half the reference chroma;
   frame top should read #3d95ee in day light, golden passing through coral and lilac.
2. **River water** (shader + near/far marks): 20-40 % of river shots; depression-angle gradient, sparse
   horizontal marks thinning towards camera (1.6 / 1.0 / 0.8 %, not 4-12 %), no vertical streaks, saturated
   violet-blue golden instead of #213b4e.
3. **Deck planks** (`planksHD` + uv): boards to L* 72-80, gaps half as wide and twice as dark (about 4 % of
   pitch), lit/shaded lips, grain never reading as a gap, 1024 texels/m.
4. **Stone** (`stoneHD`, `cobbleHD`): neutral lighter blocks (C* about 10, L* about 75 in sun), mortar a third
   thinner and much lighter (ΔL* about 18), staggered setts instead of polka-dot cobbles.
5. **Iron and timber out of black** (`M.iron` #4b5468, `chainHD`, `beamHD`, lighter `beam()`): painted highlight
   bands are what make reference iron read as metal.

Next: 6. `facadeHD` 96 px/m; 7. `roofHD` (no per-tile ink); 8. `cloudHD`; 9. `grassHD`.

## Caveats

- Our stills are 540p JPEG previews: our edge/line numbers carry about 2 px of upscale blur, so the true 1080
  render will be slightly sharper than reported. Colour numbers are not affected.
- Screen colours combine albedo, lights, and grade. Albedos are tuned to the study-time day light (a flat deck
  under it gets about x0.93-1.03 per channel, linear); if lighting or grade changes exposure, keep the
  on-screen targets and re-tune the albedos.
- The reference has no cobbles and no suspension chains; those recipes follow its general rules (flat tones,
  thin light joints, painted highlight bands), not a measured counterpart.
- CPU previews have no mipmaps or lighting. Re-measure on real renders.

## Detail Files

- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-measurements.md` — full method
  (caption masking, colour/line definitions, script list), file inventory (side-by-sides, atlases, crops,
  profiles, data JSONs), every reference-vs-ours measurement table including per-frame water/sky/cloud rows,
  and the full texel-density table. Open with `muse.read` to check a number or frame behind a target.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-implementation.md` — exact
  `world.ts` and `build.ts` edits as of the study, with the water and sky shader code and per-light water
  colours. Open with `muse.read` when installing the recipe.
- `~/workspace/custom-skills/cartoon-3d-short/references/reports/textures-paint-recipe.md` — the type-checked
  `proto/paint_recipe.ts` verbatim (helpers and all painters, with measurement comments). Open with `muse.read`
  when copying the painters into `paint.ts`.
