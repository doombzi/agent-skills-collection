# The Bridge That Fell for a Song — soundtrack cue sheet

All sound is original: synthesized in numpy/scipy by `sfx_gen.py` / `instruments.py`, placed by `sfx.py` / `music.py`, mixed by `mix.py`. Voice is `voice/voice.wav`, gain only — no EQ, compression, or pitch change.

Running `mix.py` regenerates this file in its long generated form, overwriting this sheet.

## Files and master loudness

- `mix.wav` — final mix, 48 kHz, stereo, 24-bit, 3,240,000 samples = 67.500 s.
- `stem_voice.wav` / `stem_music.wav` / `stem_sfx.wav` — stems at mix gain; they sum to the mix before the master limiter.
- Master (own BS.1770-4 meter): integrated **-15.0 LUFS**, true peak **-1.2 dBTP**, LRA 2.6 LU, max momentary -9.0 LUFS, max short-term -12.5 LUFS.
- Stems: voice -15.4 LUFS, music -25.8 LUFS, sfx -29.1 LUFS. Voice gain +1.20 dB, the same gain on every stem.
- Master limiter: 4x oversampled look-ahead, ceiling -1.2 dBTP; max gain reduction 1.45 dB, active (>0.1 dB) on 3.53% of samples, >0.5 dB on 0.63%.
- ffmpeg `ebur128` cross-check agrees: -15.0 LUFS integrated (threshold -25.0 LUFS), LRA 2.6 LU (threshold -35.0 LUFS, LRA low -16.2, high -13.6), true peak -1.2 dBFS.

## Voice on top: per-section loudness

LUFS, integrated per stem at mix gain. Bed = music + sfx; margin = voice − bed integrated over the section. Speech median / p10 are the median and 10th percentile of the 400 ms momentary margin (voice − bed) over windows centred on spoken words.

| section (shots) | time s | voice | music | sfx | bed | margin LU | speech median LU | speech p10 LU |
|---|---|---|---|---|---|---|---|---|
| hook (1) | 0.00-4.33 | -15.4 | -25.2 | -28.7 | -23.6 | 8.2 | 8.4 | 0.7 |
| town (2) | 4.33-9.43 | -15.5 | -25.7 | -29.6 | -24.2 | 8.7 | 9.6 | 2.5 |
| march (3) | 9.43-14.80 | -15.8 | -25.9 | -31.2 | -24.8 | 9.0 | 7.5 | 2.4 |
| bounce (4-5) | 14.80-21.43 | -15.4 | -25.6 | -32.0 | -24.7 | 9.2 | 8.7 | 4.6 |
| whistle (6) | 21.43-27.43 | -16.0 | -25.5 | -30.7 | -24.3 | 8.4 | 9.0 | 2.6 |
| groan (7) | 27.43-32.90 | -14.0 | -24.6 | -27.2 | -22.7 | 8.7 | 9.9 | 2.3 |
| snap+fall (8) | 32.90-37.80 | -15.1 | -29.0 | -24.3 | -24.2 | 9.1 | 9.0 | 2.6 |
| water (9-10) | 37.80-43.43 | -15.6 | -59.7 | -33.7 | -33.7 | 18.1 | 17.2 | 12.1 |
| sway (11) | 43.43-47.03 | -15.3 | -27.5 | -35.8 | -26.9 | 11.6 | 11.1 | 7.4 |
| swing (12) | 47.03-54.00 | -15.7 | -27.3 | -36.1 | -26.7 | 11.0 | 10.5 | 5.1 |
| march2 (13) | 54.00-57.83 | -15.2 | -25.7 | -31.8 | -24.8 | 9.6 | 9.8 | 5.9 |
| rule (14) | 57.83-62.10 | -14.3 | -26.5 | -28.7 | -25.0 | 10.7 | 10.3 | 1.1 |
| tourists (15) | 62.10-67.50 | -15.4 | -26.3 | -26.8 | -23.6 | 8.2 | 7.5 | 1.0 |

## Music map

Original march, Bb major, 120 bpm — a quarter note is a footfall.

Music target per section, LU under the voice after a -3 dB speech duck keyed from `words.json`: hook -9.5, town -10.5, march -10.0, bounce -10.0, whistle -9.5, tension -10.0, sway -12.0, swing -11.5, march2 -10.5, rule -11.5, tourists -11.0. Applied section gains (dB): hook -7.6, town -3.2, march -6.8, bounce -7.1, whistle -6.0, tension -6.2, sway -7.2, swing -6.5, march2 -4.9, rule -3.4, tourists -7.2, dropout -6.2.

Rides (music only, dB): 3.65-4.30 s -3.0, 26.95-27.36 s -2.0, 32.20-32.77 s -4.0, 61.25-61.98 s -3.0 — so quiet sentence-final words stay on top and the band blooms in the gaps after them. The hook's last two footfalls (3.5, 4.0) are also 3 dB lower in the SFX for “…walking across it.”

| time s | frame | music |
|---|---|---|
| 0.00 | 0 | hook: theme A1-A2 tutti, 7 whistlers, tuba/after-beats/snare; snare fill 3.0-4.3 under “across it.” |
| 4.33 | 130 | Bb button + light clash exactly on the white flash (frame 130), then the band is gone |
| 5.00 | 150 | story: theme A1-A2 light (glock + fife, tuba on 1/3, horns on 2/4, light snare) |
| 9.00 | 270 | full band: theme A3-A8 (cymbal), boots are the bass drum |
| 15.00 | 450 | tuba switches to bouncing octaves as the bridge starts bouncing |
| 21.00 | 630 | vamp bar, no melody: room for “Somebody starts whistling” |
| 22.25 | 668 | solo whistler: 3-note pickup D-Eb-F into theme A on 23.0 (in Bb, on the beat) |
| 23.75 | 712 | the column joins the whistling (8 more whistlers by 24.75) |
| 29.22 | 877 | whistlers falter one by one (pitch droops, 29.2-29.7): faces turn nervous |
| 29.50 | 885 | tension: F7 pedal, tuba eighths, snare drive |
| 31.00 | 930 | chromatic climb F7 - F#dim7 - Gm - G#dim7, glock ticking 16ths, snare roll crescendo |
| 33.00 | 990 | DEAD STOP on “Then,” — music silent through the bolt, the drop and the two-feet-deep joke |
| 43.43 | 1303 | warm return: pad Bb - Eb/Bb - Bb - F7, soft low brass, vibes pendulum on each sway extreme (84 bpm) |
| 47.24 | 1417 | music-box waltz (116 bpm, 3/4): one bar per swing cycle, pizzicato oom-pah-pah |
| 48.79 | 1464 | pushes 48.79 / 50.34 / 51.89 / 53.44 = downbeats (tiny triangle ting), melody climbs each bar |
| 53.62 | 1609 | music-box run up “higher and higher” into the march |
| 54.00 | 1620 | march returns soft and golden, 6 whistlers, theme A1-A2 |
| 58.85 | 1766 | snare roll pp-mf into the rule |
| 59.79 | 1794 | brass stab Bb + timpani on hammer blow 1 (“rule”), F on blow 2 (“Never”), Bb + cymbal on blow 3 (“step”) |
| 62.00 | 1860 | relaxed tourist version: swung, laid-back vibes melody, walking pizzicato bass, brushes |
| 67.00 | 2010 | final Bb chord on “tourists” (66.72-67.24), rings out, faded to silence at 67.5 |

## SFX

Level convention: every event has a naive level (LU vs the voice stem, as the event's max momentary loudness); applied = naive − 6 dB (standard mix rule) + distance/intensity offsets. Beds are integrated loudness, not reduced. “Mix LUFS” is the event's max momentary loudness in the final mix (voice stem = -15.4 LUFS integrated). Column sounds also get the camera-distance low-pass and more valley reverb.

358 events in all. Exact time, frame, description, naive/applied/mix level, and pan for each one are in the detail file; what follows is the pattern and the story-critical cues.

### Recurring events

| cue | count | times s | what | naive LU | applied LU | mix LUFS | pan |
|---|---|---|---|---|---|---|---|
| `stroll_step` | 147 | 62.021-67.413 | tourist footsteps, out of step (24 strollers, own pace each) | -9 | -25.0 to -20.9 | -41.0 to -36.3 | -0.38 to +0.64 |
| `stomp` | 78 | 0.000-57.500 | 74 boots in step; level follows camera distance (3-80 m) and a stomp multiplier of x1.00-x1.50 (x1.41-x1.50 in the hook, x1.00 from shot 2, rising again as the bounce builds) | -8 | -27.0 to -11.5 | -42.6 to -26.9 | 0.00 |
| `deck_flex` | 56 | 0.000-57.500 | deck flex whump + plank creak + hangers; bounce amplitude 0.02-0.54 tracks the bridge's bounce | -10 | -29.7 to -17.1 | -45.1 to -32.5 | 0.00 |
| `whoosh_cam` | 14 | 1.600-65.400 | camera moves (below) | -12 to -11 | -18.0 to -17.0 | -33.4 to -32.4 | 0.00 |
| `swing_squeak` | 9 | 47.628-53.828 | swing hanger squeak, forward/back, arc growing 6° to 50° | -12 | -25.4 to -18.0 | -40.7 to -33.4 | +0.15 |
| `whoosh_xfade` | 5 | 43.433-62.100 | crossfades: golden light 43.433, park 47.033, back to bridge 54.000, bank 57.833, rebuilt bridge 62.100 | -12 | -18.0 | -33.4 | 0.00 |
| `sway_creak` | 5 | 43.757-46.614 | bridge swaying by itself (0.7 Hz), long soft creak at each extreme | -12 | -18.0 | -34.8 | ±0.20 alternating |
| `bolt_strain` | 4 | 33.000-34.500 | bolt jerks with each footfall, metal strain creak 1/4 to 4/4 (close-up), rising | -12 to -9 | -18.0 to -15.0 | -33.4 to -30.4 | -0.15 |
| `swing_push` | 4 | 48.790-53.440 | pushes 1/4-4/4: hands on the back + chain jingle, on the waltz downbeats | -14 | -20.0 | -35.4 | +0.10 |
| `bolt_tick` | 3 | 34.310, 34.470, 34.570 | metal fatigue ticks before the snap | -14 | -20.0 | -35.4 | -0.15 |
| `groans` | 3 | 40.420, 41.950, 42.700 | hurt soldiers in the shallows (“ugh” / “ow”), first louder | -12, then -18 | -18.0, then -24.0 | -33.7, -39.8, -39.7 | 0.00 |
| `hammer_swish` | 3 | 59.700, 60.240, 61.600 | hammer swings before each blow | -20 | -26.0 | -41.4 | +0.30 |
| `hammer` | 3 | 59.790, 60.330, 61.690 | blows 1/3-3/3 nailing the sign: steel “tink” + board “thock” + post | -5, -5, -4 | -11.0, -11.0, -10.0 | -26.4, -26.4, -25.4 | +0.30 |
| `bolt_land` | 2 | 35.550, 35.670 | bolt halves land on the bank: tink, tink-tink | -16 | -22.0 | -37.4 | -0.50, +0.10 |

Camera whooshes (`whoosh_cam`): 1.600 push-in to the boots, 2.933 push-in at boot level, 9.433 wide to low front of the column, 14.800 cut to side view, 17.800 swing round to the faces, 21.433 push to the whistler's face, 23.900 crane up over the column, 27.433 low wide from behind, 32.900 whip to the anchor bolt, 35.400 crane out over the bridge, 56.167 drift in (golden march), 59.000 move to the sign, 63.500 move along the tourists, 65.400 crane out, ending.

### Ambience beds (integrated, not reduced)

| time s | frame | cue | what | naive/applied LU | mix LUFS |
|---|---|---|---|---|---|
| 0.000 | 0.0 | `amb_day` | daytime valley air: breeze, river below, sparrows, tower flags (shots 1-8) | -30.0 | -45.4 |
| 36.950 | 1108.5 | `amb_water` | river around the soldiers sitting in it: flow, babble, lapping, sloshes, drips (shots 9-10) | -19.0 | -34.4 |
| 43.300 | 1299.0 | `amb_golden` | golden-hour calm: soft breeze, blackbird phrases, faint crickets, distant river (shots 11-13) | -29.0 | -44.4 |
| 57.700 | 1731.0 | `amb_bank` | river bank: river close by, breeze, sparrows (shot 14) | -26.0 | -41.4 |
| 61.950 | 1858.5 | `amb_town` | town day air on the rebuilt bridge: breeze, sparrows, flags, river (shot 15) | -29.0 | -44.4 |

All beds pan centre.

### Story-critical cues

Time s (frame) — cue: what; naive → applied LU, mix LUFS, pan.

- 0.000 (0.0) — `chain_groan_hook`: chains groaning under the bouncing column (hook); -10 → -16.0, -31.4, pan -0.30.
- 4.333 (130.0) — `crowd_murmur`: townsfolk on both banks, murmur of ~22 voices, a few early hurrahs (shot 2); -10 → -16.0, -31.5, centre. `flash_whoosh`: reverse swell into the white flash + soft low whoomp; -5 → -11.0, -26.4, centre.
- 7.600 (228.0) — `crowd_cheer`: cheer on “pride of the whole town” — hurrahs, kids, applause swell; -6 → -12.0, -27.5, centre.
- 16.000 (480.0) — `bounce_first`: first big flex “boing” + long plank groan, the bridge starts bouncing (faces react 16.17); -10 → -20.0, -35.4, centre.
- 28.900 (867.0) — `chain_groan`: suspension chains groaning, rising in pitch and strength with each footfall (28.9 to snap); -6 → -12.0, -27.4, pan -0.35.
- 29.950 (898.5) — `chain_groan_swell`: chains groan out loud right after the word “groaning,” swelling on footfalls 30.0 + 30.5; -4 → -10.0, -25.4, pan -0.35.
- 34.620 (1038.6) — `bolt_snap`: crack + two halves ringing as they fly (Doppler drop) + release thunk + chain jolt; 0 → -6.0, -21.4, pan -0.20. `chain_whip`: snapped backstay whips up — swish + rattle along the chain + clank as it flops; -4 → -10.0, -25.4, pan -0.40.
- 34.870 (1046.1) — `column_halt`: column stops dead, boots scuff and shuffle; -16 → -22.0, -37.5, centre.
- 35.800 (1074.0) — `timber_tear`: near half tears loose, huge timber creak + splintering peaking as it lets go (DROP0 36.35); -6 → -12.0, -27.4, pan +0.10.
- 36.950 (1108.5) — the fall lands: `fall_air` air rush of the falling deck (accelerating DROP0 36.35 → DROP1 36.95; -8 → -14.0, -29.4), `splash_big` thump, slap, water body, bubble cloud, spray raining back, 6 sources along the deck (-2 → -8.0, -23.4), `wood_crack` deck slams the water, splintering crack + timber boom (-4 → -10.0, -25.4); all centre.
- 36.970 (1109.1) — `oofs`: 74 men landing in two feet of water, a dozen “oof” / “ugh” / “oh” / “ow”; -4 → -10.0, -25.4, centre.
- 37.050 (1111.5) — `debris`: planks and kit clattering into the shallows; -12 → -18.0, -33.4, centre.
- 62.000 (1860.0) — `town_murmur`: townsfolk chatting on the banks (shot 15); -11 → -17.0, -32.6, centre.

## Detail Files

- `~/workspace/custom-skills/cartoon-3d-short/templates/audio/cues-sfx-events.md` — the complete 358-event SFX table (time, frame, cue, description, naive/applied LU, mix LUFS, pan). Open it with `muse.read` when an exact per-event value is needed — e.g. a single stomp's camera distance, a deck flex's bounce amplitude, or one tourist footstep's pan.
