# Characters: full measurements (detail for characters.md)

Private study of a reference channel: only general construction rules were taken, none of its
characters is copied. The reference frames, crops, data and scripts behind these numbers were
private study artifacts and are not shipped in this skill; the numbers are what survives.
"ours" throughout is our bridge cast before this spec was implemented (perfect-ellipse heads,
2.7 head-heights, tube limbs). Open this file when a headline number in `characters.md` needs its
spread, sample size or per-figure rows.

## Units
- `W` = head width (the face fill inside the outline).
- `HH` = head height.
- Angles are canvas angles: 0 = right, 90° = down.
- Reference pixels are from 720×1280 frames; ours are from 540×960 stills.

## Head contour

The fit model is a superellipse with separate exponents for the crown and the jaw, an egg taper and a left/right bulge. Points are generated as:
`X = sgn(c)|c|^(2/n), Y = sgn(s)|s|^(2/n)`, then `X *= (1+egg*Y)*(1+asym*sgnX)`, then `x = aX, y = bY`, then rotate by `rot`.
`n` is `n_top` for the upper half and `n_bot` for the lower half.

| param | ref front, median (IQR), n=23 | ref "reliable" 10 | ref 3/4 view, n=8 | **ours** (design / still) | gap |
|---|---|---|---|---|---|
| H/W | **0.93** (0.83–1.01) | 0.96 (0.94–1.02) | 1.04 | **1.17** (150/128; still fit 1.16) | ours 25% too tall |
| egg (neg = narrower at chin) | **−0.125** (−0.15…−0.04) | −0.12 | 0.00 | 0 | missing chin taper |
| n_top (crown; <2 = slightly pointed) | **1.70** (1.40–1.97) | 1.76 | 2.31 | 2 | missing |
| n_bot (jaw; >2 = fuller) | **2.26** (2.08–2.52) | 2.27 | 1.88 | 2 | missing |
| asym (one side wider) | **+0.10** (0.05–0.12) | +0.10 | ±0.1 | 0 | missing |
| tilt `rot` | −1° (−8.6…+3.0), per character | ±2.5° | **+19°** | 0 (only `headTilt`) | missing |
| contour wobble RMS | **1.0% W** (0.5–1.5) | 1.2% | 0.7% | 0 (48-gon ellipse) | smooth curves; only shape variety is needed |

Rules taken from this:
- The silhouette bulges on the side the face is turned to (jaw/cheek), and the eyes and mouth shift to that same side.
- The mean shift of the eye pair is **+0.08 W** (range +0.03 to +0.13); ours is 0.

## Outline (ink)

| | reference | **ours** | gap |
|---|---|---|---|
| median width / W | **5.0% W** (reliable 10), 5.9% W (all 23); IQR 4.8–6.9% | 4.9% (12 / 244 design); **3.3–4.6% on screen** (5 px on a 140 px face, `c_1745`) | slightly thin on screen |
| thick/thin ratio (p90/p10 around one head) | **2.9–3.5** (IQR 2.5–4.2) | ~1.0–1.25 | uniform line, no taper |
| width by direction (normalised to the head's own median; octant medians) | top-right (−68°) **0.65**, top-left (−112°) 0.74, left-up (−158°) 0.88, right-up (−22°) 1.02, right-down (22°) 1.05, **bottom-right (68°) 1.11**, bottom-left (112°) 1.00, left-down (158°) 0.73 | flat 1.0 | no weight at the bottom or shadow side |
| angle of the thickest point | clusters at **50–90°**, median **64°** (bottom-right). It moves to the left-bottom when the light comes from the right (`10_018`: left 20 px vs right 7 px on a 361 px head) | — | |
| ink colour (darkest core) | **#201628 … #2f1d28** dark plum (median core rgb 47,29,40). Under orange light it goes warm (#5d2c19…#6e3e30) | design #221f2e; **on screen #0a0014**, crushed to black | lift it and make it plum |
| inner detail lines (brows, mouth, clothing) | ≈0.6–0.9× of the outline; clothing seams/pockets ≈0.4× | brows 9, mouth 8 (0.75× of 12); belts drawn in solid ink | ok |

## Face colour and shading (front heads; on-screen values)

| | reference | **ours** |
|---|---|---|
| fill | white **#fef9f6 / #e7edf5–#fffcfc**; cream/skin **#ffe0b4, #f6b988, #e9c8ae**; median luma **0.93** (0.76–1.0) | design SKIN #f7d6b6. On screen **#af9886, luma 0.62** (riflemen `c_1745`); #e8c5a5, 0.81 (officer `c_1800`) |
| shading | **soft crescent** on the side away from the light. Flat out to r≈0.6R, then falls off over 0.6→0.8R to **0.88–0.89×** the lit value. Angular FWHM ≈150° around the shadow direction (mostly 45–105°). Not a hard cel edge | none (flat) |
| shadow tint | white heads ×(0.92, 0.90, **0.96**), i.e. lavender (#fffcfc→#f1e6f0, #edf1f7→#d9dcf2). Skin ×(0.96, 0.86, 0.84) (#ffe7bd→#f5c69f). It follows the scene light (orange rim at the casino) | — |
| texture / grain | none measurable (residual is at JPEG-noise level); faces are clean | none |
| blush cheeks | **0 of ~40 faces inspected**. One character has brown freckle/stubble dots | **blush on 11 of 14 expressions** (#f3aa98) |
| catchlight dots in the eyes | **0 of ~40** | white r4 highlight on every dot eye |

## Features (÷ W; y measured from the head centre, + = down)

| | reference (13 heads) | **ours** (`faceFront`, s=1, W=244) | gap |
|---|---|---|---|
| eye spacing, centre to centre | **0.26** (0.19–0.28) | **0.38** | +45%, eyes too far apart |
| eye height | **0.00** (−0.06…+0.03) | +0.025 | ok |
| default eye | **lidded half-disc**: lid line 0.18 wide plus a dark half-disc below it (0.18×0.10–0.12), giving a deadpan look. Also flat dashes 0.16–0.18×0.03–0.05, and dot eyes as vertical ovals ≈0.09×0.13 | round dot 0.107 + white highlight | wrong default |
| shock eyes | white sclera circles **0.21–0.24 diameter**, almost touching (gap ≈0.02); small pupil dots ≈0.06 | white ellipses 0.17×0.2, gap 0.2 | eyes too small and too far apart |
| brows | **0.17–0.18 long × 0.045–0.055 thick**, tapered, at **y −0.20** (0.18–0.24 above the eyes). Often one brow higher (skeptical) | 0.17 × 0.037, uniform, at y −0.12 | thin, low, symmetric |
| mouth position | **y +0.19** (0.17–0.31), x shifted to the facing side | y +0.24, centred | |
| neutral mouth | short dash **0.09–0.14 × 0.04–0.06**, often tilted (smirk) | 0.18 × 0.033 | too wide |
| grin / open | 0.22–0.42 × 0.10–0.17 with a white **teeth box** and ink dividers; O-mouth 0.19–0.21 × 0.24–0.29 | D-mouth 0.28×0.18 + tongue | ok-ish |
| mouth interior | **#54212a / #5c222b** | #5a1e28 | ok |
| nose / ears | none in front view. 3/4 view: a small nose tick on the facing side; hair wraps the back of the head | side view: skin-coloured bump ellipse (potato nose) | remove the bump |

## Bodies

Read by eye from gridded crops (±5 px, about ±3% HH). Measured to the head top under any hat.

| figure | total HH | chin → torso bottom (HH) | torso bottom → sole (HH) | torso width / W |
|---|---|---|---|---|
| woman 03_064.5 | 3.66 | 1.14 | 1.51 | 0.74 |
| bald man 04_031.5 | 3.5 | 1.05 | 1.48 | 0.90 |
| hat man 04_031.5 | ~3.4 | 1.12 | 1.39 | 0.97 |
| dad 10_012.0 | 3.3 | 0.90 | 1.39 | 0.85 |
| coat 18_015.0 | 3.45 | (coat) | — | 0.80 |
| cap guy 18_015.0 | 3.3 | 1.17 | 1.18 | 0.69 |
| walker 3/4 19_016.5 | 3.6 | 1.10 | 1.54 | 0.68 |
| uniform soldier 12_057.0 | ~3.6 | 1.06 | ~1.4 | 0.71 |
| robe 13_009.0 | 3.5 | 2.0 (robe) | 0.48 | 0.87 |
| sitting 12_003.0 | — | 1.23 | (sitting) | 0.58 |
| **adult median** | **3.5** (3.3–3.7) | **1.1** (0.9–1.23) | **1.4** (1.2–1.54) | **0.80** (0.58–0.97) |
| kids 03_033.0 (×3) | **2.7–3.0** | 0.7–1.0 | 1.0–1.15 | 0.47–0.84 |
| **ours, every adult** (`bodyFront`) | **2.7** | **0.83** | **0.86** | 0.77 |

Limbs (÷ W):

| part | reference | **ours** | gap |
|---|---|---|---|
| legs | **one ink stroke 0.05–0.08 W (median 0.055)**, no knees, slight curve, A-stance (feet ≈0.45 W apart, hips ≈0.3 W). Close-ups sometimes show a thin outlined tube of the same total width | tube 46 + ink rim 21.6 = **0.28 W** (on screen 35 px on a 124 px face) | **5× too thick** |
| arms | ink stroke **≈0.05 W**, start inside the torso sides, no shoulders or elbows | 40 + 21.6 = **0.25 W** | 5× |
| hands | **filled ink dots 0.08–0.15 W** (median ≈0.11), no fingers; props held by the dot | skin balls r24 + outline = **0.23 W** | 2× too big, wrong colour |
| feet | short round-capped strokes **0.15–0.25 W long, ≈0.07 W thick**, pointing outward (front) or forward (side) | boot ovals **0.39 × 0.26 W** | ~2× |
| neck | none; the head overlaps the torso top | none | ok |

Torso shape:
- **Reference:** a vertical **bean/capsule**. The top is narrower and hidden under the head. It is widest at 60–70% of its height, and the bottom is fully round (radius ≈ half the width). The outline has the same thick-thin behaviour as the head.
- **Ours:** a rounded rectangle with corner radius 58 (0.33 of the width), which reads boxy.

Torso shading (column profiles):
- Much stronger than on faces: from the lit side to the shadow side **1.0 → 0.55–0.66**, as a smooth gradient.
- About half the torsos have a **light rim** (0.8–0.97) just inside the shadow-side edge (robe 13_009, yellow 19_016.5, blue soldier 12_057).
- Ours: one flat colour plus a hard 30-unit darker band at the bottom (`shade 0.8`).

Clothing detail:
- At most about 5 elements per torso: buttons (dots ≈0.04–0.06 W), pocket, belt, tie, collar, stripes.
- Drawn as flat fills with thin inner lines (≈0.4× the outline).
- The uniformed soldier (12_057) has 4 brass dots, a dark belt with a small buckle, and a soft cap.
- Ours is the same level of detail (cross belts and 4 buttons). That part is fine.

Hats and props:
- Hats sit **low**, covering the top 25–40% of the head. Their base edge follows the skull as a shallow "smile" curve (sag ≈0.05 W). They tilt with the head, carry the same outline, and the brim sticks out on the facing side.
- Props are held by dot hands on thin arms, with props outlined at ≈0.6–1.0× weight.
- Our shako is a flat-bottom trapezoid wider than the head. Our rifle is a 22-unit tube with a 21.6 rim (0.18 W).

Poses:
- Torso lean 3–8°. Head tilt typically ±5° (3/4 views up to 19°).
- One arm usually doing something (pointing, holding, raised) while the other hangs.
- Feet turned outward. Bodies are rarely perfectly symmetric.
- Ours: upright and mirror-symmetric.

Ground shadows:
- Real 3D cast shadows of the cards (long at sunset, `04_031.5`), plus soft dark contact blobs under the feet (`03_033.0`).
- Spec taken from this: keep the 3D cast shadow and add a contact blob of 0.5 W × 0.06 W, alpha 0.3, blurred (lighting detail in `lighting.md`).

Side and 3/4 views:
- Features slide 0.1–0.15 W toward the facing side; there is a small nose tick; hair or hats wrap the back.
- The torso turns into a narrower bean (≈0.6 W).
- Legs are still two thin strokes, the far one darker.

