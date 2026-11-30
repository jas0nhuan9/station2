# 春風駅 / Harukaze Station

一座可互動的 **低多邊形 3D 立體透視模型（diorama）**：位於鄉間的春日小車站。
兩節編成的普通列車從隧道鑽出、在月台停靠、開門、關門、駛入另一側隧道；
平交道的紅燈交錯閃爍、遮斷桿升降，櫻花花瓣持續飄落。

整個作品是**單一 HTML 檔**，不依賴任何模型檔或圖片檔：
所有幾何都由 Three.js 的 primitive 組合而成，所有貼圖（草地、柏油路、站名板、時鐘、自動販賣機、天空…）都在執行時用 `<canvas>` 手繪。

---

## 專案介紹

| 項目 | 內容 |
| --- | --- |
| 類型 | 互動式 3D 場景 / 網頁藝術作品 |
| 技術 | Three.js r160（ES Module + importmap，CDN 載入） |
| 檔案 | `harukaze-station.html`（單檔，約 1,840 行，模組約 71 KB） |
| 建置 | 不需要。沒有 bundler、沒有 `node_modules` |
| 資源 | 無外部模型、無外部圖片、無外部字型 |
| 規模 | 76 個 mesh + 5 個 InstancedMesh；每帧三個繪製 pass（陰影 / 顏色 / 外框） |
| 語言 | 畫面文案為英文；程式註解為英文 |

場景由一個「漂浮的土塊」構成：上方是草皮、下方依序是土壤／黃土／岩層，
斷面可以清楚看到分層。土塊兩端是綠色梯田狀山丘，各開一個混凝土隧道口；
軌道貫穿兩座山，中間是月台、站房、平交道、產業道路、電線桿、電車線、聚落與菜園。

---

## 快速開始

### 需求

- 支援 **WebGL 2** 的現代瀏覽器（Chrome / Edge / Safari / Firefox 近兩年版本）
- **可連上網路**（Three.js 由 `unpkg.com` 的 CDN 載入）
- 系統需具備日文字型（macOS / Windows / 多數 Linux 桌面版皆有）才能正確顯示「春風駅」等漢字

### 啟動

**方式一：直接雙擊**

```
harukaze-station.html
```

不需要伺服器。因為 Three.js 是從 `https://unpkg.com` 載入的 ES Module，
在 `file://` 下也能正常運作（不涉及本機相對路徑的 `fetch` 或 `type="module"` 檔案）。

**方式二：本機靜態伺服器（若瀏覽器政策較嚴格）**

```bash
cd /path/to/station2
python3 -m http.server 8000
# 開啟 http://127.0.0.1:8000/harukaze-station.html
```

載入時會顯示「Building 春風駅…」遮罩；若 9 秒內 Three.js 仍未啟動，
遮罩會改為提示「Could not load three.js — check your connection.」。

---

## 操作說明

| 操作 | 效果 |
| --- | --- |
| 滑鼠拖曳 / 單指拖曳 | 旋轉視角（OrbitControls） |
| 滾輪 / 雙指捏合 | 縮放（有最小／最大距離限制） |
| 點擊畫面 | 停止自動環繞，交還控制權 |
| **Day / Night** | 日夜交叉淡入淡出（約 2 秒） |
| **Orbit** | 開關自動緩慢環繞 |
| **Train** | 立即重播列車循環（列車重新從隧道出發） |

畫面左下角是標題卡，右下角是玻璃質感的工具列；手機寬度（≤ 640 px）時工具列移到右上角。

---

## 功能一覽

### 場景內容

- **漂浮土塊**：草皮 + 三層地層（土壤、黃土、岩層），側面有隨機岩塊
- **軌道**：道碴、枕木、雙軌，貫穿整個土塊
- **兩座綠色隧道**：三層梯田狀山丘，混凝土門框、側翼擋土牆、隧道名板「春風隧道」
- **月台**：混凝土月台、黃色導盲磚、端部護欄、西端坡道
- **候車亭**：四柱開放式、波浪鐵皮屋頂、懸吊時鐘（停在十點十分）、木條長椅
- **站房**：奶油色牆面、青色山牆屋頂（屋簷伸到月台上方）、山牆與斜面各有「春風駅」招牌
- **月台設施**：兩台自動販賣機（冷／熱）、分類垃圾桶、站名板（あおば ↔ はるかぜ ↔ みなみ）、三盞月台燈
- **平交道**：黃白警示柱、交叉警標（X）、「踏切注意」牌、紅色閃爍燈、可升降的遮斷桿（含配重）
- **道路**：柏油路橫跨軌道、邊線、虛線、停止線、黃色網格禁停區、路面「止まれ」
- **生活感細節**：電線桿與下垂電線、電車線（懸鏈線 + 吊線）、五棟聚落民宅、菜園、木柵欄、灌木叢
- **櫻花樹**：11 棵，多面體樹幹 + 粉色球體堆疊的蓬鬆樹冠，樹下草皮繪有落花

### 動畫與互動

- **32 秒列車循環**：隱藏 → 進站 → 停靠 6.5 秒 → 離站 → 再次隱藏
- **車門**：停靠時月台側車門向兩側滑開，停留 2 秒後關閉；另一側車門恆為關閉
- **平交道連動**：列車接近前遮斷桿放下、紅燈左右交錯閃爍；列車離去後升起
- **460 片櫻花花瓣**：單一 `InstancedMesh`，風吹擺盪、翻轉、落地後重生
- **自動環繞**：預設緩慢繞行，任何拖曳或點擊都會交還控制權

### 日夜模式

- 天空是同一個 canvas 重新繪製並在晝夜之間交叉淡化（含 300 顆星與月亮）
- 建築窗戶、列車車窗與車廂內部、月台燈、街燈、平交道紅燈、列車頭燈會發光
- 夜間加入 6 盞點光源與 additive 光暈 sprite
- 太陽顏色、強度與半球光同步過渡到月光

### 品質與效能

- **卡通著色**：3 階 `MeshToonMaterial` 漸層（`DataTexture` + `RedFormat`）
- **手繪輪廓線**：`OutlineEffect` 反向法線外框
- **軟陰影**：單一方向光 + `PCFSoftShadowMap`（2048²）
- **合批**：靜態幾何依材質合併，整場景僅數十個 mesh
- **固定隨機**：`mulberry32(20260401)`，每次載入場景完全一致
- **響應式**：桌機、平板、手機（390 × 844 已驗證）
- **無障礙**：尊重 `prefers-reduced-motion`（關閉自動環繞與花瓣飄移，列車與號誌仍運作）、按鈕有 `aria-pressed` 與可見焦點框

---

## 技術摘要

| 主題 | 做法 |
| --- | --- |
| 模組載入 | `<script type="importmap">` 指向 `three@0.160.0`，模組內 `import` |
| 著色 | `MeshToonMaterial` + 3 色 ramp，全部幾何 `toNonIndexed()` 後重算法線以取得平面感 |
| 輪廓 | `OutlineEffect`（thickness 0.0026、深藍黑、alpha 0.92） |
| 貼圖 | 14 個 `<canvas>` 繪製函式（草地、道路、招牌、時鐘、販賣機、鐵皮、光暈、花瓣、天空…） |
| 合批 | `MATERIALS` / `BUCKETS` / `UNIQUE` 三張 Map + `mergeGeometries` |
| 列車穿隧 | 材質層級 `clippingPlanes`（±17.45），`clipShadows = true`，`localClippingEnabled` |
| 車門 | 車體做「外皮 + 內核 + 10 cm 口袋」的雙層結構，門葉以 4 個 `InstancedMesh` 在口袋內滑動 |
| 粒子 | 460 個 instance，`DynamicDrawUsage`，單一 draw call |
| 光暈 | additive `Sprite` + 徑向漸層 canvas |
| 相機 | `OrbitControls`（damping、極角限制）+ 自訂 `fitDistance()` 依視窗長寬比重算距離 |

---

## 檔案結構

```
station2/
├── harukaze-station.html   ← 全部內容：CSS、HUD、importmap、ES Module
├── README.md               ← 本文件（介紹、功能、啟動方式）
└── ARCHITECTURE.md         ← 系統架構、模組、資料流程
```

單檔內部分成 12 個區段（詳見 `ARCHITECTURE.md`）：

```
0.  Layout constants      世界尺寸、月台、道路、樹的位置
1.  Seeded randomness      mulberry32 + 常用數學工具
2.  Canvas texture factory  所有貼圖繪製
3.  Materials             toon ramp、材質註冊、批次
4.  Static geometry builder add/box/span/cyl/blob/gableRoof/wireSpan
5.  Scene / camera / lights / outline
6.  The train             車體、車門口袋、門葉
7.  buildAll()            建場景 + 合併靜態幾何
8.  Sakura petals         460 個 instance 的飄落
9.  Glow haloes           夜間光暈與點光源
10. Animation state       列車、平交道、日夜
11. UI + responsive       按鈕、視窗自適應
12. Go                    build → resize → frame loop
```

---

## 實測數據

以 Chromium（SwiftShader 軟體渲染）在 1440×820 量測，`renderer.info` 關閉自動重置後逐 pass 統計：

| 指標 | 白天 | 夜間 |
| --- | --- | --- |
| 顏色 pass | 84 calls / 22.2k 三角形 | 98 calls / 22.2k 三角形 |
| 陰影 pass | 68 calls | 68 calls |
| 外框 pass | 79 calls | 93 calls |
| **每帧合計** | **約 231 calls** | **約 259 calls** |
| 三角形（顏色＋陰影） | 39,548 | 39,576 |
| 場景物件的 mesh 數 | 76 mesh + 5 `InstancedMesh` | 同左，另加 14 個光暈 sprite |
| 測試解析度 | 1440×820、390×844（手機） | 同左 |
| Console 錯誤 | 0 | 0 |

> `renderer.info.render.calls` 每個 pass 會自動重置，因此直接讀取只會看到最後一個 pass 的數字；
> 上表是關閉自動重置後累加／分開量測的結果。
> 外框 pass 只畫有輪廓的 mesh，所以比顏色 pass 少幾個（花瓣與隧道內壁已關閉外框）。

---

## 已知限制

- **必須連網**：Three.js 由 CDN 取得；離線開啟會停在載入遮罩並顯示錯誤提示。
- **需要 WebGL 2**：不支援的環境沒有 fallback 畫面。
- **漢字依賴系統字型**：canvas 內用 `"Hiragino Sans", "Yu Gothic", Meiryo, "Noto Sans JP"` 等系統字型繪製「春風駅」「止まれ」，若系統缺少 CJK 字型會出現方塊。
- **無音效**：平交道與列車都是純視覺。
- **單一敘事**：只有一組列車循環（32 秒），沒有場景編輯器或時間軸控制。
- **無持久化**：重新整理即回到預設（白天、自動環繞、列車於隱藏階段）。

---

## 常見問題

**Q：點開只看到「Building 春風駅…」不動？**
A：CDN 被擋或離線。換網路，或把 `unpkg.com/three@0.160.0/...` 下載到本機後改寫 importmap。

**Q：畫面全黑但 UI 正常？**
A：顯卡／瀏覽器未提供 WebGL 2。試試關閉硬體加速以外的設定，或換 Chrome。

**Q：列車一直不出現？**
A：列車在每個循環的前 1.5 秒與後段都在隧道內（被裁剪面隱藏）。按 **Train** 可以立刻重播。

**Q：看不到車門打開？**
A：車門只在月台側（面向 `-z`）開啟，且時間點是循環的第 8.95～12.65 秒；把鏡頭轉到月台那一側會最清楚。
