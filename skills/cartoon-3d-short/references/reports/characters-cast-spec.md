# Characters: cast drawing spec in full (detail for characters.md)

Colours, the v2 face library, front/side construction and per-character fitting for the bridge
cast (riflemen, officer, kid, parent, townsfolk), on the 600x1000 design canvas, soles at y=975.
Open this file when drawing or adjusting one of those characters. The default face has since moved
on: rail/diorama use face v3.3 "emote" + head v3 (see `bible/characters.md`, approved 2026-11-18);
bridge/palace still draw this v2 face. Builds, head contour and line weights are in `characters.md`.
Hair and hats below are story/period choices; the default character is bald (2026-11-18).

## Colours

| role | hex | note |
|---|---|---|
| INK | **#241726** | replaces #221f2e; reference core is #201628–#2f1d28 |
| skins (fills) | **#ffe2c2, #f5c9a0, #ecd0b6, #c99067** | must land at luma ≥0.85 on screen |
| skin shadow | `mul(skin, [0.96, 0.86, 0.84])`, e.g. #ffe2c2 → #f5c2a3 | soft crescent only |
| optional pale "townsfolk white" head | #fbf8f4 / shadow `mul(…, [0.92, 0.90, 0.96])` = #e7dfea | lavender |
| rifle-green coatee | **#357650** | shadow `mul(…, SH_CLOTH)` = #234e3b |
| cross belts | **#f1efe6**, rim INK 1.8u | white belts |
| rifleman buttons | #d9dde0 (pewter) | officer: #e8c45a (brass) |
| trousers / leg strokes | #3d4440 → stroke #2f2b32 | — |
| boots / feet | INK | kid: #f4f1ea with ink rim |
| shako | body **#3a3d47**, shadow #24262d, peak #16171b, badge #c9ccd2, tuft #2b7a4b; officer band #e8c45a | lighter than black so the plum outline reads |
| officer sash | #c0353a | moustache #4a3020 |
| kid | jacket #f08a2c, pants #3b5b9a, cap #e2453c (brim ×0.8) | — |
| parent | coat #7b5ac9, hair #5a3b2a, shoes #5a3b2a | — |
| mouth / tongue / sclera / sweat | #5a1e28 / #e86e78 / #ffffff / #9fd4ff | — |
| CHEEK #f3aa98 | **not used** | the reference has no blush |

## Face library (v2)

Layout:
- Eyes at x = cx + 7u·facing ± 13u (shock: ±12u), y = cy.
- Brows at y = cy − 20u.
- Mouth at x = cx + 8u·facing, y = cy + 20u.

Brow numbers are `[inner, outer]` offsets in u; + = down.

| expr | eyes | brows | mouth |
|---|---|---|---|
| neutral | **lidded** half-disc (rx 7u, ry 6u under an 18u lid line) | [0, −1] | dash 11u, tilted 0.8u (smirk) |
| stern | lidded | **[+3, −2]** (V) | frown arc 13×3.5u |
| grin | happy ∩ arcs 16×6u | [−3, −3] | D 24×8u + white teeth band 3u |
| laugh | squeeze > < | [−4, −4] | open D 32×11u + tongue |
| whistle | closed dashes | [−2, −4] | small "o" 7×8u, shifted +4u |
| nervous | small ovals 6×9u | **[−3, +2]** (worried) | wave 18u, amplitude 1.5u; sweat drop |
| shock | **white circles 22u almost touching**, pupils r3u | raised arcs −7u | tall O 18×22u |
| relief | happy ∩ | [−2, +1] | wide smile arc 22×6u |
| relief_open | happy ∩ | [−2, +1] | D 24×8u |
| dazed | spirals r≈8u | [−3, +2] | small wave |
| pained | squeeze (back eye) + lidded (front eye) | [−3, +2] | teeth box 24×8u, 3 dividers |
| smile | dot ovals 7.6×11u | [0, −1] | smirk arc 14×4u |
| smile_closed | happy ∩ | [0, −1] | smile arc 16×4.5u |
| lick | dot ovals, look sideways | [0, −1] | smile + tongue 7×9u at the corner |

Across all expressions: no blush, no catchlights. Optional per-character quirk: the facing-side brow sits 2u higher (skeptical).

## Body construction, front view

Draw order:
1. Legs and feet.
2. Both arms and their dot hands. They come out from behind the bean; draw an arm after the torso only when the hand is in front of the body (holding a prop).
3. Torso: shaded fill → clothing clipped to the torso → ink ring.
4. Head: shaded fill → ink ring.
5. Hat.
6. Face, drawn last so brows can overlap a brim.

Placement:
- Hips at torsoBot − 0.12 HH, x ±15u; feet at x ±22u.
- Arms hang **outside** the bean, as in the reference:
  - shoulder at (±0.85·Ta, chin + 0.12 HH),
  - elbow at ±(1.12·Ta + 4u), y + 0.48 HH,
  - hand 3u further out, at chin + 1.04 HH.
- Arms placed inside the torso vanish behind it; keep them outside the bean.
- Torso blob: `a = (tw/2)·W/1.06, b = (torsoBot − (chin − 0.25 HH))/2, nTop 2.2, nBot 2.6, egg +0.12, asym 0.04·facing`.
- Body lean: rotate everything above the hips 3–6° (marchers alternate ±2° with the step).

## Side view (`bodySide`)

- **Head:** same blob with asym +0.12 and rot +3°.
- **Face:** one eye at hx + 27u, y = hy (lidded or dot). Brow is a taper from [ex−7u, ey−20u] to [ex+8u, ey−21u]. Mouth is a dash from [hx+26u, hy+21u] to [hx+36u, hy+20u]. Optional nose tick from [hx+44u, hy+4u] to [hx+47u, hy+9u] to [hx+43u, hy+10u] at 3u. **No skin bump nose and no ear.**
- **Torso:** bean with a = 0.31 W, egg +0.10, asym +0.06 (belly forward), lean +4° when marching.
- **Legs:** thigh = shin = 0.72 HH (160), stroke 5.8u. Far leg is `mix(pants, INK, 0.75)`, near leg 0.55. Feet are 16u strokes pointing forward; march kinematics are unchanged by this spec.
- **Arm:** one 5.2u stroke of length 0.95 HH, swinging ±30°, ending in a dot hand.
- **Shako:** trapezoid with the peak as a forward wedge (16u long) and the tuft at the front-top.

## Shading layer

- **Head:**
  - flat fill, then a soft crescent: the shape filled with the shadow colour, then a copy shifted toward the light by 0.30R in the base colour with `blur(0.09R)`, clipped to the shape;
  - this gives full shadow only in the outer ~30% on the far side and fades by ±75–110°;
  - multipliers SH_SKIN [0.96, 0.86, 0.84] or SH_WHITE [0.92, 0.90, 0.96].
- **Torso:**
  - same method but broader: shift 0.55R, blur 0.18R, SH_CLOTH [0.64, 0.66, 0.74];
  - optional rim light: a 2u sliver along the shadow-side edge in `mix(jacket, #ffffff, 0.45)` at 55% alpha.
- **Light direction:**
  - `light` = canvas angle the key light comes from, worked out per shot in cast.ts and quantised to 45°;
  - the outline's thick side follows `thickAngle(light)`.
- **Grain:**
  - not measurable in the reference;
  - if wanted, at most 2% multiply noise clipped to the shapes; default **off**.
- **Not a hard cel step:** the measured edge is soft.

## Fitting the cast into the rules

**Riflemen (1831):**
- Adult build. Coatee bean #357650 with white cross belts:
  - two 5.5u bands from the shoulder top (±0.75·Ta at chin − 0.05 HH) to the opposite hip (±0.8·Ta at torsoBot − 0.1 HH),
  - clipped to the torso, so they wrap the bean;
  - a small 7u pewter plate where they cross is optional.
- 4 pewter buttons r 2.2u, spaced 0.2 HH, shifted 2u toward the facing side.
- Legs are dark trouser strokes; feet are ink strokes.
- **Shako:**
  - base sits **0.25 HH below the crown**, half-width 46u, base edge sags 3u (follows the skull);
  - bell top half-width 52u, height 0.56 HH (≈124);
  - black-felt fill #3a3d47 with a crescent shadow; peak is a half-ellipse 34u × 0.045 HH, #16171b;
  - badge is a 6u bugle ring #c9ccd2; green tuft r 7u on top;
  - tilts with the head ±2° extra.
  - Under any brimmed hat the brows drop to −17u, matching the reference (police cap 10_018: brows at −0.15 W). The face is drawn after the hat.
- **Rifle:** wood band 5u (#7a4b2a, rim 1.5u) from (300+30u, torsoBot − 0.05 HH) up past the crown by 0.35 HH. Steel band 2.4u (#8d949c) over the top 40%. The front dot-hand sits on the stock at 45% of its height.
- Moustache variants (skins 1 and 3): two tapered commas 9u long each, 4u→1.5u, #4a3426 / #2a201a, total width ≈0.36 W (the pre-spec ones were 0.53 W).

**Officer:**
- Stout build, same face rules.
- `shako_tall`: height 0.66 HH, gold band 0.06 HH at 0.07 HH below the top, brass badge.
- Crimson sash: a 0.13 HH band at torsoBot − 0.32 HH, clipped to the bean, with the knot hanging on the facing side.
- Sword: a 3u silver band (rim 1.2u) from the back hip, angled 25°.
- Handlebar moustache: two tapers of 10u each, 5u→1.5u, #4a3020.
- Stern default: lidded eyes with a V brow.

**Kid:**
- Kid build (2.85 HH). Orange bean torso 0.72 W, blue trouser strokes, white shoe strokes (with a 1.5u ink rim).
- **Cap:**
  - dome = the head's own crown above 0.30 HH, pushed out by 3%, in #e2453c;
  - front peak is a half-ellipse 32u × 0.06 HH, ×0.8 shade, shifted 4u toward the facing side;
  - no side wedge brim: it covers one eye.
- `swingKid`: with the kid build the hip is at y ≈ 975 − 1.0·216 − 0.12·216 ≈ 733, so the seat offset is `rope + 20 − 733·0.92`.

**Parent:**
- Adult build, purple coat bean, brown shoes.
- Hair: the head's crown above 0.42 HH pushed out by 3%, #5a3b2a, with 3 scallops on the lower edge and 1–2 ink strands at 1.2u. The part sits on the facing side.

**Townsfolk:**
- Adult build, coat colours per outfit, skins from the SKINS list above.
- **Top hat:** base 0.31 W half-width, seated 0.22 HH below the crown; 0.8 HH tall with a slight flare; brim ellipse 0.45 W × 0.05 HH; band = coat ×0.9.
- **Bonnet:** a blob 1.15× the head drawn behind it, a 7u brim band arc over the forehead, and a 2u ribbon under the chin.
- **Dress:** a bell bean (`egg +0.35`, nBot 3) from chin − 0.2 HH down to 0.35 HH above the soles, with two short ink ankle strokes below.

