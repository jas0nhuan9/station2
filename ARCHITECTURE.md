# 系統架構 — 春風駅 / Harukaze Station

本文件說明 `harukaze-station.html` 的內部結構：程式分區、資料結構、幾何建構管線、
每一幀的資料流，以及列車／車門／日夜／粒子等子系統的設計。

---

## 1. 系統概觀

這是一個**零建置的單頁 3D 應用**：一份 HTML 檔內含四層。

```mermaid
flowchart TB
  subgraph Page["harukaze-station.html"]
    A["HTML 結構<br/>canvas / HUD / loading 遮罩"]
    B["CSS<br/>玻璃卡片 · 日夜主題變數 · 響應式"]
    C["importmap<br/>three@0.160.0 (unpkg)"]
    D["ES Module<br/>場景建構 + 動畫迴圈"]
  end

  A --> D
  B --> D
  C --> D

  D --> E["Three.js<br/>WebGLRenderer"]
  E --> F["OutlineEffect<br/>外框 pass"]
  F --> G["Canvas 2D 貼圖<br/>(執行時生成)"]
  G --> E
```

### 設計原則

| 原則 | 落實方式 |
| --- | --- |
| 單檔交付、可直接開啟 | 無 bundler、無相對資源 `fetch`；CDN 以 importmap 載入 |
| 完全程序化 | 幾何只用 primitive；貼圖只用 `<canvas>` 2D API |
| 每次載入完全相同 | 全域 PRNG `mulberry32(20260401)`，不使用 `Math.random()` |
| 低 draw call | 靜態幾何依材質合併；動態物件用 `InstancedMesh` |
| 可讀的平面風格 | `toNonIndexed()` + `computeVertexNormals()` + 3 階 toon ramp + 反向法線外框 |
| 狀態集中 | 全域 `STATE` / `PHASE` / `DOOR` / `CROSSING` 等單一來源 |

---

## 2. 載入順序與啟動流程

```mermaid
sequenceDiagram
  participant HTML
  participant Failsafe as 前置 script
  participant Module as type="module"
  participant CDN as unpkg.com

  HTML->>Failsafe: 設定 __harukazeReady=false，9 秒計時器
  HTML->>Module: importmap 生效後執行
  Module->>CDN: import three / OrbitControls / OutlineEffect / BufferGeometryUtils
  CDN-->>Module: 模組程式碼
  Module->>Module: 建立 14 張 canvas 貼圖、註冊 57 個材質與 bucket
  Module->>Module: 建立 renderer / scene / camera / 燈光 / OutlineEffect
  Module->>Module: buildAll() → 幾何、合併、加入 scene
  Module->>Module: buildPetals() / buildGlows() / wireUI()
  Module->>Module: resize()（依長寬比設定相機距離）
  Module->>HTML: __harukazeReady = true
  Module->>HTML: 220 ms 後淡出 #loading
  Module->>Module: requestAnimationFrame(frame)
  Note over Failsafe: 若 9 秒內旗標仍為 false，<br/>把遮罩文字改為連線錯誤提示
```

重點：

- `window.__harukazeReady` 是**唯一的載入握手訊號**，前置 script 只看它。
- 模組頂層（module scope）依序完成「常數 → 貼圖 → 材質 → 幾何」，
  因此執行到 `buildAll()` 時所有 `MATERIALS` 都已存在。
- 若 CDN 失敗，模組根本不會執行，遮罩就會停在錯誤訊息。

---

## 3. 程式分區總表

模組內以 `/* ==== N. … ==== */` 分成 12 區：

| # | 區段 | 職責 | 主要符號 |
| --- | --- | --- | --- |
| 0 | Layout constants | 世界尺寸與配置 | `BLOCK` `HILL_X` `BORE` `TRACK` `PLAT` `ROAD` `CYCLE` `PETAL_COUNT` `TREES` |
| 1 | Seeded randomness | 固定亂數與數學工具 | `mulberry32` `rand` `rnd` `pick` `clamp` `lerp` `smooth` |
| 2 | Canvas texture factory | 14 個貼圖繪製函式 | `createCanvas` `canvasTexture` `make*Texture` `makeSky` `paintSky` |
| 3 | Materials | toon ramp、材質註冊、裁剪面 | `GRADIENT` `TEX` `MATERIALS` `BUCKETS` `UNIQUE` `defineMaterial` `clipPlanes` |
| 4 | Static geometry builder | 幾何工具 + 場景各部件 | `add` `box` `span` `cyl` `blob` `gableRoof` `wireSpan` `uniquePlane` `inTransform` `buildBlock` … `buildScatter` |
| 5 | Scene / camera / lights | 渲染器、相機、光源、外框 | `renderer` `scene` `camera` `controls` `effect` `sun` `hemi` `ambient` `NIGHT_LIGHTS` |
| 6 | The train | 車體、車門口袋、門葉 | `TRAIN` `DOORWAY` `DOOR` `buildTrain` `buildDoorLeaves` `doorOpenAt` `updateDoors` |
| 7 | Build & merge | 建場景、合併靜態幾何 | `buildAll` |
| 8 | Sakura petals | 花瓣粒子 | `PETALS` `buildPetals` `updatePetals` |
| 9 | Glow haloes | 夜間光暈與點光源 | `GLOW` `GLOWS` `addGlow` `buildGlows` |
| 10 | Animation state | 列車、平交道、日夜 | `START_X` `STOP_X` `END_X` `PHASE` `STATE` `trainXAt` `updateTrain` `updateMode` |
| 11 | UI + responsive | 按鈕事件、相機取景 | `ui` `portraitAmount` `fitDistance` `resize` `wireUI` |
| 12 | Go | 啟動與主迴圈 | `buildAll()` … `frame()` |

> 依賴方向是單向的：區段 4 只依賴 0–3；區段 6 只依賴 0 與 3；區段 10–12 依賴全部。
> 少數例外是刻意安排的「後置註冊」：例如 `LAMP_POINTS` 由區段 4 填入、區段 9 才消費。

---

## 4. 核心資料結構

### 4.1 三張材質表

```js
MATERIALS : Map<key, { material, cast, receive }>   // 材質與陰影旗標
BUCKETS   : Map<key, BufferGeometry[]>              // 待合併的靜態幾何
UNIQUE    : Map<string, Mesh>                       // 需要獨立材質的平面（招牌、時鐘…）
```

`defineMaterial(key, color, opts)` **同時**建立材質與開啟一個 bucket，這是「一個材質 → 一個合併 mesh」的基礎。
`uniquePlane()` 則把單獨的 `PlaneGeometry` 收進 `UNIQUE`，給站名板、時鐘、販賣機面板等使用（它們需要各自的貼圖）。

### 4.2 動態系統狀態

| 物件 | 內容 | 更新者 |
| --- | --- | --- |
| `STATE` | `night`（0–1 實際值）、`nightTarget`、`cycle`（0–32 s）、`reduceMotion` | `updateMode` / `updateTrain` / UI |
| `PHASE` | `hide 1.5`、`arrive 8.5`、`dwell 15.0`、`depart 22.0` | 唯讀 |
| `CROSSING` | `arms[]`、`active`、`blink`、`angle`、`target` | `updateTrain` |
| `DOOR` | `leaves[16]`、`meshes{body,glass,stripe,seam}`、`progress`、幾何常數 | `updateDoors` |
| `PETALS` | `mesh`、`items[460]`、`dummy` | `updatePetals` |
| `GLOWS` | `lamps[]`、`red[]`、`head[]`（Sprite 陣列） | `updateMode` / `updateTrain` |

`DOOR.progress` 是**快取**：只有開門量變動時才重寫 instance matrix，停靠期間的靜止幀幾乎零成本。

### 4.3 世界座標

單位約為公尺（1 unit ≈ 1 m），Y 軸向上，軌道沿 X 軸，月台在 `-z` 側。

```
BLOCK   x ∈ [-26, 26]   z ∈ [-11, 11]   y ∈ [-9, 0]
hill    |x| > 17.5 由梯田山丘佔滿整個 z
track   z = 0，軌距 1.435，枕木頂 0.36
platform x ∈ [-13, 5]   z ∈ [-7.2, -2.8]   top 1.15
station  x ∈ [-1.5, 6.5] z ∈ [-10.2, -7.4] 屋脊 4.55
road     x ∈ [8, 14]，平交道前後各設一組遮斷機 (x = 7.1 / 14.9, z = ±3.8)
```

---

## 5. 幾何建構管線

```mermaid
flowchart LR
  P["primitive<br/>Box / Cylinder / Icosahedron<br/>Plane / Tube"] --> F["toNonIndexed()"]
  F --> T["applyMatrix4(local)<br/>+ currentTransform"]
  T --> N["computeVertexNormals()<br/>（平面感）"]
  N --> B["BUCKETS[key].push(geo)"]
  B --> M["mergeGeometries()"]
  M --> S["單一 Mesh + MATERIALS[key]"]
```

關鍵設計：

1. **一律平面著色**：`toNonIndexed()` 讓每個三角形擁有自己的法線，
   配合 3 階 toon ramp 得到硬邊的低多邊形質感。
2. **世界座標烘焙**：所有靜態幾何在建構時就套用世界矩陣，mesh 本體留在原點，
   因此可以任意合併、不影響效能。`inTransform()` 提供局部座標系
   （旋轉、縮放的房子與樹），內部用 `currentTransform` 疊乘。
3. **宣告式工具**：

| 函式 | 用途 |
| --- | --- |
| `span(key, x0, x1, y0, y1, z0, z1)` | 由 min/max 定義盒體（建築的主力） |
| `box(key, sx, sy, sz, x, y, z, ry, rx, rz)` | 中心 + 尺寸 + 歐拉角 |
| `cyl(key, rTop, rBot, h, …)` | 圓柱（欄杆、樹幹、電桿） |
| `blob(key, r, x, y, z, detail)` | `IcosahedronGeometry`（樹冠、灌木、岩塊） |
| `gableRoof(...)` | 對稱山牆屋頂（兩片斜面 + 屋脊） |
| `wireSpan(a, b, sag)` | 二次貝茲 + `TubeGeometry` 的垂墜電線 |
| `uniquePlane(key, …)` | 帶獨立材質的貼圖平面 |

4. **合併策略**：`buildAll()` 最後走訪 `BUCKETS`，把每個材質的所有幾何
   `mergeGeometries(geoms, false)` 成一個 mesh，並套用該材質註冊的 `castShadow` / `receiveShadow`。
   合併後 `mesh.name = key` 方便除錯。

### 5.1 各部件的建構順序

`buildAll()` 依下列順序呼叫（順序不影響結果，只影響閱讀時的心智模型）：

```
貼圖材質（站房招牌、站名板、隧道名板、時鐘、踏切牌、販賣機×2、草地）
草皮平面（單獨 mesh，接收陰影）
buildBlock → buildTrack → buildTunnels → buildPlatform → buildStation
→ buildShelter → buildPlatformFurniture → buildRoad → buildVillage
→ buildVegetablePatch → buildFences → buildWires → buildTrees
→ buildScatter → buildCrossing → buildTrain
→ 合併所有 bucket → 加入所有 UNIQUE mesh
```

> `buildCrossing()` 會**直接**把遮斷桿的 `Group` 加進 scene（因為它們需要獨立旋轉），
> 其他所有靜態物件都走 bucket；`buildTrain()` 則是另一組獨立 bucket（見 §7）。

---

## 6. 材質、著色與外框

### 6.1 Toon ramp

```js
ramp = [86, 162, 244]                  // 陰影 / 中間調 / 亮部
DataTexture(ramp, 3, 1, RedFormat)     // NearestFilter，無 mipmap
```

以 `RedFormat` 單通道資料作為 `gradientMap`，`MeshToonMaterial` 會依 `dot(N, L)` 取樣出三段色階。

### 6.2 材質分類（57 個 key）

| 群組 | 例子 | 備註 |
| --- | --- | --- |
| 地形 | `soilSurface` `soil` `earth` `rock` `ballast` `asphalt` | 貼圖 + `RepeatWrapping`，多數 `cast:false` |
| 永久軌道 | `sleeper` `rail` `wire` | |
| 混凝土 / 站體 | `concrete` `platform` `platformEdge` `tactile` `wallCream` `roofTeal` … | |
| 綠意 | `trunk` `pink` `pinkLight` `leaf` `leafDark` `crop` | `leaf*` 疊一層 `foliage` 斑駁貼圖 |
| 設備 | `metal` `plasticRed` `plasticBlue` `white` `yellowPost` `lampGlass` `redLampA/B` | `lampGlass` / `redLamp*` 帶 emissive 供夜間調整 |
| 列車 | `trainBody` `trainStripe` `trainRoof` `trainGlass` `trainSkirt` `trainGear` `trainInterior` `headlamp` | 全部掛 `clippingPlanes` |

### 6.3 列車穿隧的裁剪

```js
clipPlanes = [
  new Plane(new Vector3(-1,0,0),  HILL_X - 0.05),   // 擋住 x > 17.45
  new Plane(new Vector3( 1,0,0),  HILL_X - 0.05),   // 擋住 x < -17.45
];
renderer.localClippingEnabled = true;
material.clipShadows = true;   // 否則隧道外會出現「列車形狀的影子」
```

`OutlineEffect` 會把 `clippingPlanes` 複製給外框材質，所以列車的輪廓線也會一起被裁掉；
`InstancedMesh` 的門葉同樣套用，因為裁剪面掛在材質而非物件上。

### 6.4 外框

```js
new OutlineEffect(renderer, {
  defaultThickness: 0.0026, defaultColor: [0.05, 0.06, 0.11], defaultAlpha: 0.92,
})
effect.render(scene, camera)   // 取代 renderer.render
```

- 條件：物件需有 `isMesh` 與 normals → 所有幾何都 `computeVertexNormals()`。
- 個別物件可用 `userData.outlineParameters = { visible: false }` 關閉
  （例如 460 片花瓣與隧道內壁）。
- 成本：每個 mesh 會多一次繪製，所以「mesh 數量」才是真正的預算指標。

---

## 7. 電車與車門系統

### 7.1 車體：外皮 + 口袋 + 內核

為了讓門葉「滑進車體內部」而不是浮在外面，車體被做成雙層：

```
      z
  -1.35 ┬ 外皮外表面 ─────────────────
  -1.33 ┤ 外皮內表面      2 cm 外皮
  -1.305┤  ◀── 門葉中心（0.04 厚）       ◀── 口袋 10 cm
  -1.285┤      門葉背面
  -1.23 ┤ 內核表面（車室）
        │
   0    └ 車體中心（寬 2.70，長 9.20）
```

常數集中在 `DOORWAY` 與 `DOOR`：

| 常數 | 值 | 意義 |
| --- | --- | --- |
| `DOORWAY.centre` | 3.35 | 門洞距車廂中心的距離（每節車兩個門洞） |
| `DOORWAY.halfW` | 0.58 | 門洞半寬（總寬 1.16） |
| `DOORWAY.y0 / y1` | 1.14 / 3.04 | 門洞下緣 / 上緣 |
| `DOORWAY.skin` | 0.02 | 外皮厚度 |
| `DOORWAY.pocket` | 0.10 | 口袋深度 |
| `DOOR.depth` | 1.305 | 門葉中心的 z 絕對值（前表面 1.325，距外皮內面 5 mm） |
| `DOOR.slide` | 0.60 | 每片門葉的行程 |
| `DOOR.leafW / leafH` | 0.60 / 1.92 | 單片門葉尺寸 |
| `DOOR.seamW` | 0.022 | 對縫處的深色密封條寬度 |

外皮被切成「門洞周圍的環」，並在車廂兩端與上方封住口袋；
門洞內側貼一片深色 `trainInterior` 當作玄關內裝，開門時看到的就是它。
粉紅腰帶在外皮與門葉上各自延續，關門時看起來是一整條。

### 7.2 門葉與繪製

- 每節車 **2 個門洞 × 2 片門葉 × 2 側 = 8 片**，兩節共 **16 片**。
- 16 片共用 4 個 `InstancedMesh`：`body` / `glass` / `stripe` / `seam` → 4 個 draw call。
- `DOOR.leaves[]` 每筆記錄 `{ x, dir, side, opens, edge }`：

| 欄位 | 意義 |
| --- | --- |
| `x` | 關閉時的中心 x（車廂局部座標） |
| `dir` | 開啟時的滑動方向（左葉 −1、右葉 +1） |
| `side` | −1 = 月台側、+1 = 對側 |
| `opens` | `side < 0`；對側門恆為關閉 |
| `edge` | 對縫側 +1 / −1，用來把密封條放在兩片門葉相接處 |

### 7.3 開門曲線

```js
doorOpenAt(cycle)          // 0 → 1 → 0
t = cycle - (PHASE.arrive + 0.45)     // 8.95 s 起算
  0 ≤ t < 0.85            smoothstep 開啟
  0.85 ≤ t < 2.85         全開（停留 2.0 秒）
  2.85 ≤ t < 3.70         smoothstep 關閉
  t ≥ 3.70                關閉
```

`updateDoors(cycle)` 只在 `open` 數值改變時重算 16 組矩陣，
並把四張 instance matrix 標記 `needsUpdate`。
每片門葉的位置是 `x = leaf.x + dir * slide * open`，`z = side * depth`，
所以左右兩側完全鏡像，只有 `-z` 側真的會動。

---

## 8. 時間軸與狀態機

`STATE.cycle` 以 32 秒為週期循環（`dt` 夾在 0.05 s 以內，避免分頁切回時跳很大）。

| 階段 | 時間 (s) | 列車 x | 平交道 | 車門 |
| --- | --- | --- | --- | --- |
| hide | 0 – 1.5 | −28（隧道內） | 1.0 起進入作動 | 關 |
| arrive | 1.5 – 8.5 | −28 → −5（smoothstep） | 遮斷桿放下 | 關 |
| dwell | 8.5 – 15.0 | −5 | 放下、紅燈交錯閃 | 8.95 開 → 9.80 全開 → 11.80 關 → 12.65 關閉 |
| depart | 15.0 – 22.0 | −5 → +28 | 22.8 前仍在作動 | 關 |
| tail | 22.0 – 32.0 | +28 | 22.8 後靜止 | 關 |

- `trainXAt(cycle)` 是純函式：只依 `cycle` 回傳 x，方便重播與除錯。
- 平交道狀態 `active = cycle > 1.0 && cycle < 22.8`；
  遮斷桿目標角 `0`（放下）或 `1.32 rad`（抬起），以 `angle += (target−angle) * min(1, dt*1.5)` 內插。
- 紅燈以 `floor(blink * 1.7) % 2` 決定哪一側亮，兩側 `emissiveIntensity` 互補；
  夜間再加上 additive 光暈的透明度。
- 列車頭燈光暈只在夜間且 `|x| < 19` 時顯示（避免在隧道內發光）。

---

## 9. 每一幀的資料流

```mermaid
flowchart TB
  R["requestAnimationFrame(frame)"] --> D["dt = min(clock.getDelta(), 0.05)"]
  D --> T["updateTrain(dt)<br/>cycle · 位置 · 車門 · 平交道 · 頭燈"]
  T --> M["updateMode(dt)<br/>night 內插 · 天空 · 燈光 · 材質 emissive"]
  M --> P["updatePetals(t, dt, drift)"]
  P --> C["controls.update()<br/>阻尼 + 自動環繞"]
  C --> O["effect.render(scene, camera)<br/>陰影＋顏色＋外框"]
  O --> R
```

更新順序是刻意的：

1. **`updateTrain` 先寫 `STATE.cycle`**，後續系統都讀同一個 `cycle`，不會有半帧誤差。
2. **`updateMode` 在燈光之後**，讓 `night` 值同時套用到天空、太陽、材質 emissive 與點光源。
3. **花瓣最後**，因為它與其他系統無依賴，純粹是位置積分。
4. **`controls.update()`** 必須在 render 前，阻尼才會生效。

`STATE.reduceMotion` 只影響兩處：`updatePetals` 的 `drift` 傳 0，以及啟動時關閉 `autoRotate`。
列車、平交道、車門仍照常播放（不讓場景變成靜止畫面）。

---

## 10. 日夜系統

`STATE.night` 是 0（白天）到 1（夜晚）的連續值，`updateMode()` 以 `dt * 2.2` 逼近 `nightTarget`，
所有視覺都以這個值做線性插值：

| 對象 | 白天 | 夜晚 |
| --- | --- | --- |
| 天空 canvas | 藍→粉橘漸層 | 疊上深藍漸層 + 300 顆星 + 月亮光暈 |
| `sun.intensity` | 2.5 | 0.42 |
| `sun.color` | 暖白 HSL(0.11, .55, .94) | 冷藍 HSL(0.63, .45, .72) |
| `hemi` | 0.95，天藍 / 草綠 | 0.22，藍紫 / 深灰 |
| `ambient` | 0.28 | 0.16 |
| `window` emissive | 0 | 1.25 |
| `trainGlass` / `trainInterior` | 0 | 0.85 / 0.55 |
| `lampGlass` / `headlamp` | 0 | 2.0 / 1.4 |
| 6 盞 `PointLight` | 隱藏 | 強度 × `night` |
| `GLOW`（光暈群組） | 隱藏 | 顯示，透明度 0.85×`night` |

天空不是換貼圖，而是**同一張 canvas 重繪**：`paintSky(TEX.sky, night)` 每次都先畫白天漸層，
再以 `globalAlpha = night` 疊上夜色、星星與月亮，最後 `skyTexture.needsUpdate = true`。
好處是只有一個 texture、一條連續的過渡曲線。

`document.body.classList.toggle('night')` 只負責 CSS 變數（卡片、按鈕配色），與 3D 過渡同步。

---

## 11. 粒子系統（櫻花）

```js
計數      460
幾何      PlaneGeometry(0.2, 0.26)，DoubleSide，alphaTest 0.35
材質      MeshToonMaterial + petal 貼圖（白色漸層花瓣，材質染成粉色）
更新      y -= fall·dt；x += (0.30 + sin(t·0.7+φ)·0.5·sway)·dt；z += cos(t·0.45+φ)·0.26·sway·dt
重生      y < −2.6 → 回到 y ∈ [11, 14]、x/z 重新散布
```

- 單一 `InstancedMesh`（`DynamicDrawUsage`、`frustumCulled = false`）→ 1 個 draw call。
- 每片有 `fall / sway / phase / spin / tilt / scale`，旋轉以三個不同頻率的三角函數疊加，
  看起來像翻飛而不是轉盤。
- 外框關閉：`mat.userData.outlineParameters = { visible: false }`，避免 460 個反向法線殼互相穿插。

---

## 12. 相機與自適應

```js
portraitAmount() = clamp((1.15 − aspect) / 0.85, 0, 1)     // 0 = 寬螢幕, 1 = 直式手機
fitDistance()    = clamp(max(R/sin(vFov/2), R/sin(hFov/2)) * 0.90, 38, 140)
                   R = 26 − 3·portraitAmount()
```

- 相機 `fov 42`、`near 0.5`、`far 700`；`OrbitControls` 限制 `phi ∈ [0.2, 0.505π]`，
  避免翻到土塊下方看見破口。
- `resize()` 每次都更新 renderer 尺寸與 `min/maxDistance`，
  但**只有在 `aspect` 變化超過 0.04 時**才重新計算球座標——
  這樣手機瀏覽器工具列滑出／收合時，不會搶走使用者正在操作的視角。
- 直式螢幕會把極角往 0.78 rad 靠（更接近俯視地圖），並略微縮小取景半徑。

---

## 13. UI 與事件

| 元素 | 行為 |
| --- | --- |
| `#btn-day` | 切換 `STATE.nightTarget`、`body.night`、`aria-pressed`、圖示 ☀/☾ 與文字 Day/Night |
| `#btn-orbit` | 切換 `controls.autoRotate`，同步 `aria-pressed` |
| `#btn-train` | `STATE.cycle = 0`，並重播 `pulse` 動畫（`void offsetWidth` 強制 reflow） |
| canvas `pointerdown` | 停止自動環繞（`reduceMotion` 時不攔截） |

`wireUI()` 只在啟動時呼叫一次；所有狀態都直接寫進全域物件，沒有額外的 store 或事件匯流排。
`#loading` 的淡出由 `setTimeout(..., 220)` 觸發，確保第一帧已經畫出來。

---

## 14. 效能策略與量測

| 策略 | 效果 |
| --- | --- |
| 靜態幾何合批 | 57 個材質 bucket → 幾乎一材質一 mesh（全場 76 個 mesh） |
| 平面著色 + 少量頂點 | 單一 pass 約 2.2 萬三角形 |
| 單一方向光陰影 | 2048² shadow map，`PCFSoftShadowMap`，`bias −0.0006`、`normalBias 0.035` |
| InstancedMesh | 花瓣 460 → 1 call；門葉 16 → 4 call |
| 材質狀態快取 | `DOOR.progress` 不變就不重寫矩陣；`updateMode` 在 `night ≈ target` 時直接 return |
| 像素比上限 | `setPixelRatio(min(devicePixelRatio, 2))` |
| 貼圖比例 | 草地 1024×512、道路 256×1024，其餘多為 128–512，全部 `RepeatWrapping` |
| 動態 culling | 花瓣 `frustumCulled = false`（本來就散落全場）；其他 mesh 正常剔除 |

### 14.1 每帧的三個 pass

`renderer.info` 每次 `render()` 會自動重置，因此直接讀只會看到**最後一個 pass**；
量測時要 `info.autoReset = false`。關閉重置後（1440×820、白天）的實際結果：

| pass | draw calls | 三角形 | 說明 |
| --- | --- | --- | --- |
| 陰影 | 68 | 17,370 | 只有 `castShadow` 的 mesh，2048² 地圖 |
| 顏色 | 84 | 22,178 | 全部可見物件（含花瓣 instance） |
| 外框 | 79 | — | `OutlineEffect` 的鏡像殼，跳過無輪廓物件 |
| **合計** | **約 231** | **約 39.5k** | 夜間再加 14 個光暈 sprite（約 259 calls） |

僅列車的除錯視角（其餘物件隱藏）為 12 calls，用來單獨檢查車門與輪廓。
以上為 SwiftShader 軟體渲染的參考值，並非 GPU 上限。

---

## 15. 擴充指南

**加一個靜態物件**

1. 在對應的 `build*()` 裡用 `span` / `box` / `blob` 加幾何，傳入已存在的材質 key。
2. 若需要新顏色，先在區段 3 用 `defineMaterial('myKey', 0xRRGGBB)` 註冊（會自動開 bucket）。
3. 位置要避開：`|z| < 2.95`（軌道）、月台範圍、道路 x 8–14、`|x| > 17.2`（山丘）。
   `buildScatter()` 內的 `blocked()` 就是這份禁建清單，可直接沿用。

**加一個帶貼圖的平面**（招牌／面板）

1. 在區段 2 寫一個 `makeXxxTexture()`，回傳 canvas。
2. 在 `buildAll()` 開頭 `defineMaterial('xxx', 0xffffff, { map: canvasTexture(makeXxxTexture()), side: DoubleSide })`。
3. 用 `uniquePlane('xxx', x, y, z, w, h, ry, rx)` 放進場景。

**改列車時刻**

- 只改 `PHASE` 四個值即可；記得同步 `CYCLE`（總長）與 `updateTrain()` 內平交道的 ±0.5 / +0.8 緩衝，
  以及 `doorOpenAt()` 的起算點 `PHASE.arrive + 0.45`。

**改車門樣式**

- 門洞尺寸 → `DOORWAY`；門葉尺寸／行程 → `DOOR.leafW`、`leafH`、`slide`。
- 若加寬門洞，需同時調整 `DOORWAY.centre`（避免兩門洞重疊）與外皮切段陣列
  `[[xa, d1-hole], [d1+hole, d2-hole], [d2+hole, xb]]`。

**換風格（非 toon）**

- `GRADIENT` 與 `OutlineEffect` 是兩個開關：移除 `gradientMap` 即回到一般 Lambert 感；
  停用 `effect.render` 改回 `renderer.render` 就沒有外框。

---

## 16. 設計取捨

| 取捨 | 原因 |
| --- | --- |
| 單檔而非多模組 | 需求是「雙擊即開」；避免 `file://` 下的模組路徑與 CORS 問題 |
| 貼圖全部 canvas 生成 | 完全自足、可程式化微調（例如草地的落花位置跟著 `TREES`） |
| 靜態幾何烘焙世界座標 | 讓合併變得簡單，代價是無法個別移動靜態物件 |
| 用裁剪面而非縮放／移動列車 | 幾何不需拆分，穿隧時不會有半截車身露在洞口 |
| 車門做成口袋結構 | 門葉真的藏在車體內，開門時不會有面板浮在車外 |
| 只有月台側開門 | 符合單側月台的現實，也省下另一側的狀態處理 |
| `STATE.cycle` 用累加而非 `clock.elapsedTime` | 按 **Train** 可以立即重置，且不受分頁暫停影響 |
| 減少動態時仍播放列車 | 場景的敘事主體是列車，全靜止會讓作品失去重點 |
| 沒有音效 | 影格預算與「單檔、免互動授權」的取捨（自動播放政策） |

---

## 17. 已知限制

- **需要網路**：Three.js 由 CDN 載入，離線無法啟動（有 9 秒錯誤提示）。
- **需要 WebGL 2**：無 fallback 渲染路徑。
- **CJK 依賴系統字型**：canvas 文字用系統日文字型，缺字型會出現方塊。
- **單一執行個體**：所有狀態都是模組層級單例，不支援同一頁多個場景。
- **除錯鉤子**：正式檔沒有暴露 `window.__scene` 等物件；
  驗證時是複製一份並在模組尾端掛上參考（`__scene` `__renderer` `__door` `__train` `__state`）。
