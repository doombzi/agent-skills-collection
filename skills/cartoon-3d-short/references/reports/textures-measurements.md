# Textures — measurements and evidence

Detail file for `textures.md`: full method, file inventory, reference-vs-ours measurement tables, and texel-density table. Open when checking a number, a frame, or why a target in the main report was chosen. Private study only; paths are under `references/textures/` unless stated.

## 1. Method

- **Reference:** 91 frames from 14 videos (01 02 03 04 05 07 08 10 11 12 13 14 18 19), named `VV_SS.s` (video, second).
  99 crops were made from 13 of those videos, full resolution in `crops/` and 2x in `crops/x2/`, and 30 zoom crops (`crops/z_*`).
  The measurements cover 79 + 14 surface patches (`data/patches*.json`), 40 line profiles (`data/lines.json`),
  11 water regions, 17 sky spans and 11 cloud crops.
- **Ours:** the 61 test stills in `out/bridge/test/` of the Remotion project (540x960 JPEG previews, read only).
- **Scale:** every pixel number is given at 1080x1920. Reference frames (720p) are scaled x1.5 and our stills x2.
  Our stills are half-resolution previews, so our edge widths include about 2 px of upscale blur. that blur is removed
  where the magnification is estimated.
- **Captions:** the reference word captions sit at rows 874-934 of 1280. `scripts/captions.py` detects them
  (`data/captions.json`). Water statistics mask rows 760-952. Three patch and line boxes that touched a caption were
  moved off it and measured again (grass 12_57.5, metal 12_52.5, dock edge 05_40.5).
- **Colour:** hex values are sRGB. L* and C* are CIE Lab (D65). "Clusters" are k-means with k = 4 in Lab, given as
  colour : area share. FWHM is the full width at half depth of a dark painted line, measured perpendicular to the line
  with band medians. "Edge" is the 10-90 % ramp width of that line's flank.
- **Scripts** (all in `textures/scripts/`):
  - `extract.py`, `crops.py`, `mosaic.py` make the frames, crops and atlases.
  - `measure_patches.py` and `tm.py` give colour, noise and line fraction.
  - `lines.py` and `lines_batch.py` measure line width, edge and depth.
  - `profile.py` gives board profiles, `water.py` water, `sky.py` sky and `clouds.py` clouds.
  - `sidebyside.py` makes the comparison sheets.

## 2. Files to look at

| What | Path (under `references/textures/`) |
|---|---|
| Ref vs ours side-by-sides at the same 1080p scale | `side/sbs_planks.png`, `sbs_beam.png`, `sbs_stone.png`, `sbs_water.png`, `sbs_sky.png`, `sbs_facade_roof.png`, `sbs_grass.png`, `sbs_metal.png`; all in one: `side/sbs_overview_half.jpg` |
| Surface atlases (every crop of a surface) | `mosaic/atlas_planks.jpg`, `atlas_woodwall`, `atlas_dirt`, `atlas_stone`, `atlas_facade`, `atlas_window`, `atlas_roof`, `atlas_grass`, `atlas_water`, `atlas_cloud`, `atlas_rock`, `atlas_metal` |
| Full-res and 2x crops | `crops/*.png`, `crops/x2/*_x2.png`, index `crops/crops.json` |
| Zoom crops (detail) | `crops/z_planks_0125.png`, `z_planks_0540.png`, `z_stone_1255.png`, `z_stone_1409.png`, `z_brick_1220.png`, `z_water_1205.png`, `z_water_1305.png`, `z_cloud_0412.png`, `z_cloud_1415.png`, `z_roof_1312.png`, `z_window_1052.png`, `z_metal_1255.png` ... ; ours `o_planks_b100.png`, `o_cobble_b1810.png`, `o_tower_b1810.png`, `o_water_b470.png` |
| Board profiles | `side/prof_planks_all.png`, `prof_planks_0125.png`, `prof_dock_0540.png`, `prof_porch_0206.png`, ours `prof_planks_b100.png` / `b380` / `b1900` |
| Water mark maps (magenta = crest, green = trough) | `side/watermarks_cmp.png`, `side/watermarks_<frame>.png` |
| Sky row-median strips | `side/sky_strips.png` |
| Numbers | `data/patches.json`, `patches_extra.json`, `lines.json`, `water.json`, `sky.json`, `clouds.json`, `captions.json` |
| Recipe prototype (type-checked) | `proto/paint_recipe.ts` (code in `textures-paint-recipe.md`), swatch page `proto/swatches_inline.html`, previews `proto/views_inline.html`, `proto/build.sh` |

## 3. Measurements, reference vs ours

### 3.1 Deck planks (wooden planks / decks)

| | Reference | Ours | Gap |
|---|---|---|---|
| Sunlit board colours | #f8bb60 (64 %) / #dea04b (01_25.5); #e28c29 / #db983e (01_17.5); #ffab49 / #fe983b (01_50.5); muted ship deck #cd9a66 / #bf8c5c (12_13.5). Median L* 61-74, C* 35-68 | #b77a37 (64 %) / #a46826 (b_100); #c28844 / #ac6d29 (b_380). L* 50-54, C* 47 | ours 20-25 L* too dark, slightly over-orange |
| Shade | rigging and wheel shadow bands #7d4e1c / #875c27 (01_20.5, 01_22.5); porch under a roof #916351 / #a27864, L* 45 (02_06.5) | not measured | |
| Golden hour | dock #c18d61 / #a57651, L* 51 (05_40.5); deck #805345 / #714c46, L* 35 (12_41.5) | #8a440a / #663107 with 32 % #1f0904, L* 20 (b_1680) | ours 15-30 L* too dark |
| Board-to-board L* std | 1.2-4.2 | 5-6 (a staircase of 4 fills) | ours too varied |
| Within-board L* std (grain) | 1.3-2.6, broad, soft | 2-3; dark bezier strokes at alpha 0.35 read as extra gaps | |
| Gap width / board pitch | core about 3.3 %, FWHM 4.6-5.5 % (01_25.5 4.75 / 96 px, 01_50.5 7.67 / 166 px) | core 6.5 %, FWHM about 12 % (b_100 6.57 / 52 px) | ours about 2x too wide |
| Gap FWHM at 1080 | near 3.6-4.8 px, mid and far 3.3-3.5 px (they fade rather than thin), extreme close 7.7 px | near 5.0-6.6 px, mid and far 7.5-9.1 px | ours 1.5-2.5x |
| Gap colour, depth | #571e00 / #591e00 / #6b2903; ΔL* 40-48 in sun, 17-37 in shade, golden or DOF | #582e02 / #703f05 / #794308; ΔL* 16-21 | ours half the contrast |
| Board edges | dock: sunlit lip +4..+7 L* on one side, shaded lip -3..-6 on the other; porch: -6 / -7 on both | flat | missing |
| Details | small dark nails, rare knot rings (05_40.5), butt joints | 2 nails per board at fixed x, one 3 px cut | |
| Edge ramp 10-90 % | 3.2-3.3 px near, 4.8 px extreme close | 3.6-4.9 px | |
| Fine noise (hf) | 0.5-0.8 | 0.7-0.8 | same; keep it clean |

Style: hand-painted but flat. The colour fields are flat with a gentle broad drift, the lines are thin and dark, and there
is no photographic grain. Side by side: `side/sbs_planks.png`, profiles `side/prof_planks_all.png`.

### 3.2 Wood walls, hulls, side beams

| | Reference | Ours |
|---|---|---|
| Painted clapboard | aqua #a0c5c5 with lines #72a0aa / #57797a, FWHM 3.0-3.1 px, ΔL* 15-19, every 23-28 px (10_48.5, 10_52.5); purple #7a3c70, 4.1 px lines (07_43.5) | (none) |
| Painted hull planks | #d33414 (66 %) / #b82e10, C* 77, almost no lines (01_01.5) | (none) |
| Timber in shade or lamp light | #692c1a / #883b1c, L* 30 (12_31.5); #642717 / #411513, L* 27 (01_45.5) | deck side beam #231001, L* 6.7, std 2.3: a flat black band (b_470) |
| Golden | | swing beam #9c602b / #221a05, L* 32 (c_1450) |

Gap: our side beam is 20-25 L* darker than any reference timber, and it has no plank structure at all.

### 3.3 Stone, brick, cobbles, slabs

| | Reference | Ours | Gap |
|---|---|---|---|
| Block colours | bridge wall #c2b2a5 (44 %) / #9a8c7f (35 %) + #f4e2c6 highlights (14_09.5); castle #cdbdb0 / #9c908f, shade #533f47 (11_28.5); flagstones #c4b6b3 / #b5a8a5 / #a79998 (12_55.5); plaza slabs #eadabc / #d7c5aa (03_09.5). C* 5-16, L* 60-73 | tower #9d8d74 / #8d795a, L* 52, C* 18.5 (b_1810); far #927f63 / #59534c, L* 43 (c_140); golden #995d22 / #7a3f09, L* 31 | ours 10-20 L* darker, yellower |
| Mortar | #87796c, FWHM 3.6 px, depth 14 (14_09.5); #6c5b52, 2.8 px, depth 21 (11_28.5); #807270, 4.5 px, depth 20 (12_55.5); edge 2.1-2.9 px | #503f26, FWHM 5.4 px, edge 4.0, depth 22 (b_1810); far 9.4 px, edge 5.7 (c_140) | ours 1.5-2.6x wider, darker and browner |
| Block shading | light top bevel about +5 L*, dark bottom about -3 | flat block plus a thin white top band (alpha 0.12) | |
| Surface detail | dark and light speckles 2-4 px, hairline cracks, chipped corners | dark specks | |
| Brick | #cf5e30 (40 %) / #dca55f, light mortar #f6d9b1 (35 %), L* 67 (12_20.5) | #b5543c family on cream mortar, bricks 1.2 m long at 48 px/m (mill) | ours oversized |
| Cobbles | (no cobbles in the reference; ground is flat slabs or dirt with pebble dabs) | regular grid of ellipses with dark rims: #c3b18f / #756446 / #3d2d17, L* std 20, line fraction 0.13 (b_1810) | reads as a polka-dot pattern |

### 3.4 Plaster facades, windows, shutters

| | Reference | Ours |
|---|---|---|
| Walls | cream plaster #f3e6d2, salmon #e58e6e, red #df585d, timber #804937 / #785248 (13_00.5, 13_12.5); aqua clapboard #a3cdc7 / #b4dbd4 with trim #fceed5, L* 81 (10_48.5) | #879590 (44 %) / #4f4347 (34 %) / near-black #0b0d18 (17 %), L* 40 (b_1810) |
| Window trim | white or cream #d6dfcf / #fceed5, thin dark outline | white #f4efe2 frame with a 2.5 px ink stroke |
| Glass | mid-tone blue-violet #7b7ea0 / #6670b0 with light reflections #a9c2d2 / #9ebacd (10_52.5), two diagonal glints | gradient #8fd0f5 to #3f7fc0; renders near-black in shade |
| Shutters | louvred, violet-blue #816e89 / #5a5f9a, slat lines | flat colour plus ink outline |
| Curtains | pink #f0d5df / #f5c0c8 in some windows | none |
| Texel density | crisp trim lines about 3 px at 1080 | 48 px/m: 2-4 px per texel at 15-30 m, soft |

### 3.5 Roofs

| | Reference | Ours |
|---|---|---|
| Terracotta | #dc8872 (41 %) / #c87563 (31 %) / #ec9c87 (26 %), L* 64, joints 3.3 px, ΔL* 10, no outline per tile (13_12.5) | #92391b family, L* about 40, joints 9.4 px, ΔL* 15, INKL outline on every tile (c_1050) |
| Slate (from above) | #bdbfc6 / #dbe0e9, darks #9292a4 / #705960, L* 74 (11_15.5) | #5b6470 base |
| Thatch | #d49934 / #f0bd59 with #80593d streaks (13_04.5) | |
| Sunset / night | snowy #fab8b8 (07_55.5); cone roof #2e5ccd (11_42.5) | golden #bc949c (c_1450) |

Gap: our roofs are about 20 L* too dark. The tile pattern is drawn with ink outlines 3x the reference joint width.

### 3.6 Grass

| | Reference | Ours |
|---|---|---|
| Sun | #71b038 (44 %) / #7dbf3f (42 %) / #588646, L* 66, C* 64 (10_52.5); #75b43b / #5da12e (12_57.5); plaza #488e2e, L* 53 (03_52.5) | #70b13b / #67a832, L* 64, C* 66 (c_140): **hue and level match** |
| Variation | broad: low-frequency variance 5.7-10, autocorrelation 16-40 px at 1080 | fine and uniform: low-frequency variance 1.6, autocorrelation 6 px |
| Shadow | teal #305c54 (10_48.5) | golden #405106 / #1f0f09, L* 26 (c_1450) |
| Details | sparse flowers and dabs (white, yellow, orange), short tuft strokes | noise only |

### 3.7 Sand and dirt roads

The reference is flat and very low in noise:
- western sand #b0937f (L* 63, std 3.7) in 04_02.5;
- town road #c58b43 / #cc9247 in 02_13.5;
- castle road #b99260 in 11_28.5;
- golden road #e3b46b / #ce9c5d in 13_39.5.

Shadows on the ground turn blue-violet (#4b3c5a in 02_02.5) or warm mauve (#806154 in 13_39.5). The only detail is
sparse cream pebble dabs. Ours: `M.sand` is a flat #e2c992, which renders #774f1c (L* 36) at golden hour (c_1450).
The approach is fine; it is just too dark at golden hour.

### 3.8 Rocks

Every reference rock uses two flat planes: a warm lit face and a cool shade face, with almost no lines (line fraction 0-0.04).
- sea cliffs (12_05.5): lit #caae98, shade #60737c;
- pillars (12_01.5): lit #ddc0a6, shade #868784;
- mountain at sunset (11_58.5): #feb682 / #a67f99;
- pebbles (04_18.5): #bf9d7f / #745a55.

The bridge scene has no rocks, so no rock recipe was written.

### 3.9 Metal and iron

| | Reference | Ours |
|---|---|---|
| Cannon | bright band #e8e7df (30 %), #8790a6 (27 %), #586076 (23 %), darkest #282f41 (20 %, L* 19) (12_55.5); #e3d5c6 band (27 %) (12_00.5) | |
| Riveted hull | #596474 (84 %), rivets #2d3442 with highlight #f1ddb2 (12_52.5) | |
| Chains, iron | | chain links #040d16 (56 %, L* 3), chains overhead #050b1b, anchorage near-black (c_1042, b_470, d_1030) |

The reference paints iron like a matcap: blue-grey mids, a broad bright band on 25-30 % of the area, and darks that
stop at L* 19. Ours renders 16 L* below the reference's darkest iron. `M.iron` is #2c2f36, and the chain texture
draws #565c66 rings on #2c2f36.

### 3.10 Painted lines vs geometry ink (all at 1080p)

| Line | Reference FWHM / edge / ΔL* | Ours FWHM / edge / ΔL* |
|---|---|---|
| Plank gaps, near | 3.6-4.8 / 2.5-3.3 / 25-48 | 5.0-6.6 / 3.6-4.9 / 16-21 |
| Mortar | 2.8-4.5 / 2.1-2.9 / 14-21 | 5.4-9.4 / 4.0-5.7 / 13-22 |
| Tile joints | 3.3 / 2.7 / 10 | 9.4 / 5.7 / 15 |
| Clapboard | 3.0-4.1 / 2.2-4.0 / 15-19 | (none) |
| Geometry ink outlines (for scale) | 4.1-5.8 / 2.7-3.8 / 23-55, #32221f / #4c3234 | (see the outlines report) |

Rule: painted texture lines are thinner and lighter than the ink outline. They are about 0.7-0.9x the ink width and
half its contrast, so surfaces never compete with silhouettes.

### 3.11 Water

The reference was measured in 11 regions (`data/water.json`). Marks count when L* is more than 6 above the local median
(crest) or more than 6 below it (trough).

| Frame | Gradient stops, far to near | Crest area far / mid / near | Marks per 100x100 px | Crest w / h (px), aspect, angle | Crest colour, ΔL* | Trough colour, ΔL* |
|---|---|---|---|---|---|---|
| 12_18.5 teal sea | #1194b6, #087fa2, #05678f, #035077 | 1.9 / 0.2 / 0.0 % | 0.67 | 12 (p90 47) / 3, 3.0, -9° | #43b7d3, +8.8 | #0e819e, -8.9 |
| 12_05.5 teal sea | #1d97b2, #097fa2, #05668c, #034f77 | 4.9 / 1.6 / 0.9 % | 0.94 | 21 (p90 84) / 3, 4.0, -4° | #47abbd, +8.4 | #267285, -8.4 |
| 01_01.5 azure sea | #81acf1, #4bbbff, #30abff, #27a4ff | 1.5 / 0 / 0 % | 0.32 | 6 (p90 38) / 3, 2.0 | #a8d0f5, +10.4 | |
| 01_02.5 by the hull | #4bbdff, #7dcaff, #1a94fa | 4.0 / 0.4 / 0.0 % | 1.54 | 12 / 1.5, 5.7, 0° | #c0feff, +7.1 | |
| 13_05.5 harbour | #1e70bb, #1663af, #1357a0, #0d4e97 | 4.9 / 1.5 / 0.4 % | 1.28 | 30 (p90 97) / 4.5, 6.0, 0° | +11.0 | |
| 12_52.5 at the hull | #06628b, #045e88, #04557f, #02466f | 1.8 / 0.2 / 0.6 % | 0.24 | 52 / 10, 2.8 | #3d6b94, +12.4 | |
| 14_10.5 river from above | #8fb8d3, #8cb5d2, #87b0d2, #7c9ebc | 2.5 / 7.4 / 1.1 % | 5.38 | 9 / 3, 2.0, 0° | #bccec4, +10.4 | |
| 14_09.5 river under the arch | #0d2138 in shade, #7294b4 lit | 0.4 / 0 / 0.2 % | 0.4 | 13.5 / 1.5, 7.5 | +7.3 | |
| 05_40.5 lake, sunset | #77a5c3, #4482b3, #396362, #5c87a8 | 9.5 / 7.4 / 11.4 % (reflections) | 10.5 | 7.5 / 4.5, 1.5 | +13.3 | |
| 12_34.5 sea, dusk | #262246, #171841, #0a0f38, #040a2d | 10.0 / 1.0 / 0.8 % | 0.99 | 25.5 / 9, 2.1 | #783b52, +13.3 | |
| 08_18.5 night | #1c6ec8, #105fb6, #0a4a99, #083a7c | 5.3 / 2.3 / 0 % | 2.02 | 13.5 / 4.5, 3.0, 0° | #3494a1, +9.7 | #0f5e74, -11.0 |
| **ours b_470** (side view) | #3f7cb7 flat | 11.2 / 12.4 / 12.2 % | 3.94 | 12 / **18, 0.7, -14°** | #619ac9, +10.7 | |
| **ours b_200** (from the bank) | #275690, #2b76af, #3b7bb6 | 7.4 / 6.7 / 9.1 % | 10.2 | 14 / 2, 4.3 | +8.3 | |
| **ours b_1045, c_1050** | #457fb8 / #4a85bc, about flat | 2-4 / 2-9 / 4-6 % | 2.5-3.5 | 12-16 / 6-8, 2.3-2.8 | +7-8 | |
| **ours golden b_1350, b_1680** | #213b4e flat (L* 24, C* 14) | 5-9 % everywhere | 2.9-7.0 | 12 / 4-18, **0.7-4.0** | #3f525d | |

What the reference water does:
- **Base colour.** A flat, saturated vertical gradient: lighter and more cyan towards the horizon, darker and deeper
  near the camera. The top-to-bottom drop is 10-35 L*.
- **Marks.** Sparse and horizontal on screen, with an aspect of 2-7 and an angle within ±9°. They thin out towards the
  camera: about 1.5-5 % of the area far away, 0-1.6 % in the middle, 0-0.9 % near.
- **Crest and trough.** Each crest is +8..+13 L* and has a dark trough right under it (-8..-9 L*).
- **Glints.** A few long, thin glint lines, 1-3 px by 30-100 px.
- **No reflections.** No mirrored geometry. The lake at sunset only has the sky colour and blobs of warm light.

Where ours differs:
- No depth gradient.
- Marks are 2-10x too dense near the camera.
- In side views the marks are vertical streaks (aspect 0.7), because 30-100 px strokes along u face the camera.
- Golden water is a dull navy, C* 14. Reference sunset water is saturated: blue #4482b3 or violet-navy #262246.

### 3.12 Sky gradients (row medians over clean sky; `data/sky.json`, `side/sky_strips.png`)

| Light | Reference stops, top of frame to horizon (C*) | Ours (C*) |
|---|---|---|
| Day | #59abff, #208cfb, #3e9bff, #66baff (49-58) in 04_06.5; #0b6ced, #0f7af9, #1881fd (54-76) in 04_12.5; #266ac1 to #2a88df (52-54) in 18_25.5; #5ba8f0 to #82c4fc (35-43) in 02_13.5; #4d96d5, #7fbcf1, then a thin haze #d7e0e6 (39 to 5) in 12_18.5; #0a4ce6, #1975fd, #4991fc (61-89) in 01_00.5 | #8ab6e7 to #a0c3e9 (22-29) in b_200, c_140, b_1810: half the chroma, 5-10 L* paler |
| Golden / sunset | coral #d27472, #e27d7c, #fda77d, #ffca83 (43) in 13_39.5; lilac to pink #c18dde, #eb9ede, #feb0c6 (48 to 31) in 07_55.5; magenta #312384, #70339f, #ec5080 (63-67) in 02_53.5; blue to cream to peach #508bce, #d5cdbd, #f0bd97 in 05_40.5 | #ab89a1, #b9929d, #ca9d97 (16-19) in b_1350; #c69a99 to #dca890 in b_1680: dusty mauve |
| Dusk / night | #365296 to #a59ba9 (02_48.5); #1849b4 to #1857c8 (C* 66-69) in 11_42.5 | |

Why ours is pale: `mix(hor, top, pow(h, 0.55))` with h = sin(elevation). A level camera with vfov 36° only sees
elevations 0-18°, so the top of the frame is a 52 % mix, #7cb5ec. The saturated `top` colour never shows.

Why our golden sky is grey: mixing blue #5a66b8 with orange #ffc48c passes through grey. The reference turns its hue
through coral, pink and lilac instead.

### 3.13 Clouds (`data/clouds.json`)

| | Lit crown | Mid | Underside | Edge ramp 10-90 % | Dark rim |
|---|---|---|---|---|---|
| 04_12.5, 04_06.5 day | #f1f6fc / #f2f6fb (L* 97) | #e5edf9 | #cfe3fc / #ada7ad | 8.6 / 10.6 px | none |
| 02_02.5 big cumulus | #faedd7 (warm, 63 %) | #dadae9 (30 %) | #b6c1f2 lavender-blue (7 %), bottom third 12.5 % vs top 0.3 % | 16.2 px | none |
| 14_15.5 big cumulus | #fbfafd | #ecedf6 | #d1d4e1 (47 %) | 19.5 px | none |
| 12_01.5, 13_05.5 bands | #ece6e8 / #e2e8f1 | #e6e1e4 / #d3dae8 | #d6d6e0 / #c7cedf | 3.3-8.4 px | none |
| 12_55.5, 18_25.5 small, crisp | #f9eedc / #f7fafe | #ebebec | #d1d8e5 / #ccd6e9 | 1.9-2.1 px | **yes**, -13 L* ink rim |
| 02_48.5 dusk puffs | #daa07e | #9e96ab | #7b88af | 13.4 px | none |
| 13_39.5 sunset | #f99a84 | #ea827c | #cf727c | 25.2 px | none |
| **ours b_200, b_1810 day** | #f0f0f0 for everything (83 % one tone) | | | 4.3-4.8 px | none |
| **ours b_1350 golden** | #f0c9aa flat | | | 4.2 px | none |

The reference cloud shape is a chain of round lobes that is biggest in the middle, with a cauliflower crown and a flat
bottom. It is 100-640 px wide at 1080. Nine of eleven clouds have no outline. Small far crisp clouds sometimes get the
ink rim.

## 4. Texel density

Screen density for our lens is px/m = 1920 / (2 · D · tan(18°)) = **2954 / D**, at vfov 36° on 1080x1920, for a surface
facing the camera. Along the depth axis of a grazing surface, multiply by sin(grazing angle).

| D (m) | 0.5 | 1 | 2 | 5 | 10 | 20 | 50 | 100 |
|---|---|---|---|---|---|---|---|---|
| px/m | 5908 | 2954 | 1477 | 591 | 295 | 148 | 59 | 30 |

**What the reference does.** The reference's magnification was estimated (screen px per texel) from its painted-edge
ramps, after removing the 720p video blur:
- ramp 10-90 % ≈ sqrt((0.8 M)² + 1.5²);
- mortar and clapboard: M ≈ 2-3;
- plank gaps near: M ≈ 3.7;
- extreme close deck (01_50.5): M ≈ 5.7.

So the reference textures are magnified 2-6 px per texel and never more. **Target: M ≤ 6 at the closest lens, M ≤ 3 at
working distances.** Required texels/m = px/m / M.

| Surface | Now | Typical D | Now: px per texel | Target texels/m | Recipe |
|---|---|---|---|---|---|
| Deck top | 512 px / 4 m = 128 /m | 0.5-3 m (lens 0.36 m above the deck, nearest deck about 1.05-1.3 m, grazing about 18°) | 46 at 0.5 m facing; about 6-10 along z at 1.2 m | ≥ 1000 (0.5 m), ≥ 500 (1 m) | `planksHD` 2048 px / 2 m = **1024 /m** (M = 5.8 at 0.5 m, 2.9 at 1 m); anisotropy 16 |
| Deck side beam | 256 px / 3 m = 85 /m | 1-5 m | 35 at 1 m | ≥ 300 | `beamHD` 1024 / 3 m = 341 /m along, 512 /m vertical |
| Tower blocks | 512 / 2 m = 256 /m | 3-60 m | 3.8 at 3 m | ≥ 500 for 3 m close-ups | `stoneHD` 1024 / 2 m = **512 /m** |
| Quay wall | 512 / 4 m = 128 /m | 5-40 m | 4.6 at 5 m | ≥ 200 | `stoneHD` on the 4 m tile = 256 /m (0.5 m blocks) |
| Cobbles | 512 / 4 m = 128 /m | 3-30 m | 7.7 at 3 m | ≥ 250 | `cobbleHD` 1024 / 4 m = 256 /m |
| Grass | 512 / 4 m = 128 /m | 3-60 m | 7.7 at 3 m | ≥ 250 | `grassHD` 1024 / 4 m = 256 /m |
| Roofs | 512 / 4 m = 128 /m | 15-200 m | 1.5 at 15 m | ≥ 100 | `roofHD` 1024 / 4 m = 256 /m (no ink) |
| Facades | 48 px/m | 15-100 m | 4.1 at 15 m | ≥ 96 | `facadeHD` **96 px/m**, capped at 2048 px a side |
| Chain | 512 / 2 m = 256 /m | 1-10 m | 11.5 at 1 m | ≥ 500 | `chainHD` 1024 / 2 m = 512 /m |
| Water | 512 / 8 m = 64 /m | 6-500 m | see section 3.11 | marks keep a constant on-screen size | 2 bands: 1024 / 8 m near, 1024 / 40 m far |
| Clouds | 600x300 per 110-185 m sprite | 620-740 m | sprite 500-840 px on screen | about 1 texel per px | `cloudHD` 1024x512 |

Memory, RGBA plus mips:
- `planksHD` 22 MB;
- each 1024² texture 5.6 MB (towers, cope and wall stones, cobbles, grass, 5 roof colours, 2 water textures: about 75 MB);
- beam, chain and 8 cloud sprites together about 25 MB;
- facades at 96 px/m, about 4 MB for a 10x10 m front.

If the house count makes facades too heavy, use 72 px/m. That still halves the current blur.
