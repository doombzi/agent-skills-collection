# Textures — integration changes

Detail file for `textures.md`: exact `world.ts` / `build.ts` edits as of the study (line numbers will drift; match by symbol), including the water and sky shaders and per-light water colours. Open when installing the recipe.

## `world.ts` changes (file and lines as of this study)

1. **Deck top, line 194.** Change the uv to `ZS.flatMap((z) => [0, z / 2, 2.5, z / 2])`. On line 209, change the
   material to `lam("planksHD", () => ({ map: planksHD() }))`. Afterwards set `map.anisotropy = 16` (WebGL clamps it).
2. **Deck side, line 209.** Give `this.deckSide` its own `lam("deckSide", () => ({ map: beamHD() }))`. Do not swap
   `M.wood`: posts, ribs, rails and the sign use box UVs, and the 7-timber layout would be wrong there. Lift `M.wood`
   itself by editing `beam()`:
   - base `#6b4428` becomes `#a8743f`;
   - strokes `rgba(40,22,12,.45) lw 2` become `rgba(85,48,20,.16) lw 2-3`.
   This keeps any wood above L* 25 in shade.
3. **Materials, lines 127-134.**
   - `M.grass` uses `grassHD()`, `M.cobble` uses `cobbleHD()`.
   - `M.wall` uses `stoneHD("wallHD", ["#c9bcaa","#bfb19f","#d1c5b4","#b8aa97"], "#958776")`.
   - `M.cope` uses `stoneHD("copeHD", ["#e6dccd","#ddd3c3","#ece4d6","#d6cbba"], "#aea293")`.
   - `M.tower` uses `stoneHD("towerHD")`, which defaults to the tower colours.
   - **`M.iron` colour `#2c2f36` becomes `#4b5468`.**
   - Line 217: `chainM` map is `rep(chainHD(), 1, 1)`.
4. **Water, lines 185-188, plus the per-frame line about 283** (`this.waterMap.offset.set(...)`): replace the material with this shader:

```ts
const wNear = waterNear(), wFar = waterFar();
for (const t of [wNear, wFar]) { t.colorSpace = THREE.NoColorSpace; t.anisotropy = 16; t.needsUpdate = true; }
this.WU = {
  wNear: { value: new THREE.Color() }, wMid: { value: new THREE.Color() }, wFar: { value: new THREE.Color() },
  wCrest: { value: new THREE.Color() }, wTrough: { value: new THREE.Color() }, wGlint: { value: new THREE.Color() },
  wNearTex: { value: wNear }, wFarTex: { value: wFar }, wTime: { value: 0 },
};
const waterM = new THREE.MeshLambertMaterial({ transparent: true, opacity: 0.9 });
waterM.onBeforeCompile = (sh) => {
  Object.assign(sh.uniforms, this.WU);
  sh.vertexShader = sh.vertexShader
    .replace("#include <common>", "#include <common>\nvarying vec3 vWP;")
    .replace("#include <project_vertex>", "#include <project_vertex>\nvWP = (modelMatrix * vec4(transformed, 1.0)).xyz;");
  sh.fragmentShader = sh.fragmentShader
    .replace("#include <common>", `#include <common>
varying vec3 vWP;
uniform vec3 wNear, wMid, wFar, wCrest, wTrough, wGlint;
uniform sampler2D wNearTex, wFarTex;
uniform float wTime;`)
    .replace("#include <map_fragment>", `
  vec3 V = vWP - cameraPosition;
  float d = length(V);
  float dep = asin(clamp(-V.y / d, 0.0, 1.0));        // depression angle of the view ray
  float f = 1.0 - smoothstep(0.0, 0.42, dep);         // 1 at the horizon .. 0 at 24 deg down (spreads over the frame)
  vec3 c = mix(mix(wNear, wMid, smoothstep(0.0, 0.55, f)), wFar, smoothstep(0.55, 1.0, f));
  vec2 p = vWP.xz + vec2(0.35 * wTime, 0.0);          // slow river, 0.35 m/s along +x
  vec4 mk = mix(texture2D(wNearTex, p / 8.0), texture2D(wFarTex, p / 40.0 + 0.37), smoothstep(25.0, 90.0, d));
  c = mix(c, wTrough, mk.g * 0.6);
  c = mix(c, wCrest, mk.r * 0.7);
  c = mix(c, wGlint, mk.b * (0.3 + 0.5 * f));
  diffuseColor.rgb = c;`);
};
const wm = new THREE.Mesh(quadUp(-900, 900, -30, 30, 1, 1, -D0), waterM);
// per frame: this.WU.wTime.value = t; and set the six colours from the light preset (table below)
```

Water colours per light; day and golden values were checked in the CPU preview (see Prototype check in `textures.md`):

| Preset | wNear | wMid | wFar | wCrest | wTrough | wGlint |
|---|---|---|---|---|---|---|
| day | #0c5a8c | #1679ad | #2a9cc8 | #5fcfe6 | #0a4774 | #e8fbff |
| golden | #23306a | #3e5594 | #b98a9e | #d9a088 | #1a2350 | #ffe2b0 |

5. **Sky, lines 102-107 and 279.** Use 4 stops by elevation in place of `mix(hor, top, pow(h, .55))`:

```ts
this.skyMat = new THREE.ShaderMaterial({
  uniforms: { c0: { value: new THREE.Color() }, c1: { value: new THREE.Color() }, c2: { value: new THREE.Color() },
              c3: { value: new THREE.Color() }, e: { value: new THREE.Vector3() } },
  vertexShader: "varying vec3 vP; void main(){ vP = normalize(position); gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }",
  fragmentShader: `uniform vec3 c0, c1, c2, c3; uniform vec3 e; varying vec3 vP;
    void main(){ float el = asin(clamp(vP.y, -1.0, 1.0));
      vec3 c = mix(c0, c1, smoothstep(0.0, e.x, el));
      c = mix(c, c2, smoothstep(e.x, e.y, el));
      c = mix(c, c3, smoothstep(e.y, e.z, el));
      gl_FragColor = vec4(c, 1.0); }`,
  side: THREE.BackSide, depthWrite: false, fog: false,
});
// per frame (replaces top/hor): const S = SKY[s.light]; const u = this.skyMat.uniforms;
// S.c.forEach((h, i) => u["c" + i].value.set(h)); u.e.value.set(...S.e.map((deg) => (deg * Math.PI) / 180));
```

   Keep `L.fog` for the fog. Its colour should sit near `c0` of the active preset: day #d8ecf7, golden #ffd08a.

6. **Clouds, line 119 and lines 282-283.** Build two sets: `cloudHD(i % 4, CLOUD_DAY)` and `cloudHD(i % 4, CLOUD_GOLD)`.
   Swap the map per light, and drop the `#ffd6b8` multiply tint. The sprite aspect stays 2:1 (w, w/2).

## `build.ts` changes

- Lines 204-205, 300-301: change `facade(...)` to `facadeHD(...)`, keeping the same options.
- Line 196: change `roof(col)` to `roofHD(col, col === "#5b6470")`.
  - Lift the roof palette in `STYLES` towards the reference: #b5503c to #d27a62, #8a4a3a to #b8644f, #a35a3a to #c9775a,
    #6b5a7a to #8e7aa0, slate #5b6470 to #8f97a8.
  - The reference terracotta measures #dc8872 / #c87563, and slate #bdbfc6 / #9292a4.
- Line 286: change the church tower `stone("tstone", ...)` to `stoneHD("tstoneHD", ["#e2d8c2","#d6cbb2","#ece3cf","#cfc4aa"], "#a99d8b")`.
