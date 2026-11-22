# 場景畫風庫：同一個場景的 11 種畫風

> 2026-11-22 建。來源：Dex 提供的〈10 Claude Animation Styles〉教學文件（同一張「紅色敞篷車開過城市街道」的圖改成十種畫風，再做成動畫）。本檔是改寫整理，描述、prompt 與網頁做法用我們自己的話。原文沒有給每種畫風的歷史出處；下面「可借的出處」只寫本 skill 已查證過的條目（`aesthetics.md` 的 A 編號），寫「待查」的照核心原則 6，開工前先查一件代表作。
> S11 來源：Instagram @automance_ 的 Reel（2026-11-22）。
> 編號寫成 `S01`–`S11`，避免和配方 01–11、美學 A01–A20 撞號。

## 這份跟另外兩份的差別

| | 配方 `styles/01-11` | 美學 `aesthetics.md` A01–A20 | 本檔 S01–S10 |
|---|---|---|---|
| 是什麼 | 能玩的互動首頁做法 | 有出處的視覺語言 | 換到同一個場景上的「畫風」，每種都附動法 |
| 主要產出 | 單一 HTML | 配方的皮、brief 的參考 | 靜態畫面的 prompt＋動畫方向，組成一套風格包 |
| 誰在用 | 本 skill | 本 skill、探索模式 | 本 skill（當皮用）、`style-pack` skill（做風格包） |

和美學庫重疊的五種（S02、S04、S07、S08、S10）不重寫歷史，只補「放到場景上怎麼畫、怎麼動」。

## 共通：換畫風只換處理方式

- 構圖、主角數量、主角輪廓、畫面比例一律不動，只換線條、色彩、材質、光線。
- 一個畫風一句「看得見」的描述就夠；描述越長越容易和其他畫風混在一起。
- 動作要跟著這個畫風的「材料」動：粉筆是被畫出來的、像素是一格一格跳的、積木是卡進去的。

---

## 線條與發光

### S01 發光線稿 Glow Sketch
- **看得見**：純黑底；所有物件只剩細亮線，主角一條紅色發光輪廓；路燈與窗戶是暖金色光暈；城市輪廓線微微發亮。
- **動法**：光的強弱在呼吸；路燈偶爾閃一下；遠方窗戶一盞一盞小亮點輪流亮起。整體慢。
- **適合**：未來感解說、高對比動態圖、夜景。
- **可借的出處**：待查（相近：A08 合成波的霓虹與黑底）。
- **網頁做法**：SVG 線條＋`filter: drop-shadow` 疊兩層（一層細、一層寬而淡）做光暈；動畫只改 `opacity` 與光暈強度。
- **prompt**：`dark glow-sketch rendering: thin luminous outlines on pure black, the hero object outlined in glowing red, warm golden halos on lamps and windows, softly glowing skyline contours, elegant night-time mood`

### S08 極簡線條 Minimal Line
- **看得見**：大量留白；極細等寬線，只畫必要的幾何；全畫面一兩個強調光點，主角用一條紅線。
- **動法**：線條被描出來、淡入淡出；動作少、停頓多，留呼吸。
- **適合**：高級介面動效、品牌系統、抽象解說。
- **可借的出處**：A20 線條畫（Picasso、Matisse 的線描）。
- **網頁做法**：SVG `stroke-dasharray`＋`stroke-dashoffset` 描線；同一時間只畫一條。
- **prompt**：`minimal line-art: very thin uniform strokes, sparse geometry, generous negative space, only one or two accent lights, the hero object drawn as a single red line, premium design-system feel`

### S05 黑板粉筆 Chalkboard
- **看得見**：墨綠黑板底、有擦過的灰霧；白色粉筆線帶顆粒與斷續；只有一兩處上色（例如車燈、領帶）；可加手寫標註。
- **動法**：線一筆一筆畫出來；字照書寫順序出現；偶爾有粉塵。
- **適合**：教學、教程、課堂、簡化解說。
- **可借的出處**：待查。
- **網頁做法**：SVG 描線＋`feTurbulence`／`feDisplacementMap` 讓線緣粗糙；底色加一層低透明度雜訊。擋住後景的底色塊要跟著該物件的線一起出現（線畫到一半才淡入），不然線還沒畫，深色塊先浮出來（2026-11-22 實測）。
- **prompt**：`chalkboard drawing: dark green board with faint eraser smudges, white chalk outlines with grainy broken edges, color only on one or two accents, hand-lettered labels, educational and hand-drawn`

## 平面與印刷

### S02 漫畫 Comic Art
- **看得見**：粗黑外框；平塗高彩度色；網點陰影；畫面一角有說明框；可有速度線。
- **動法**：像翻格子一樣切換；字卡與狀聲詞「啪」地跳出；前後景小幅視差。節奏有力。
- **適合**：故事型社群內容、輕鬆的解說、普普視覺。
- **可借的出處**：A03 普普藝術（Lichtenstein 的網點與說明框）。
- **網頁做法**：`radial-gradient` 重複背景做網點；粗 `stroke`；切換用 `steps()` 或硬切。
- **prompt**：`comic-book art: bold black ink outlines, flat vibrant colors, halftone dot shading, a caption box in one corner, playful editorial comic feel, every object instantly readable`

### S07 扁平向量 Flat Vector
- **看得見**：圓潤簡化的形；平塗、色彩平衡；陰影是一塊深一階的色；乾淨外框或無外框；現代雜誌插畫感。
- **動法**：乾淨的滑入；前中後景分層視差；緩動整齊，像簡報。
- **適合**：簡報、新創、解說影片、乾淨的社群圖。
- **可借的出處**：A04 扁平 2D（Charley Harper、Kurzgesagt；每個物件三階色）。
- **網頁做法**：純 SVG 色塊；每層一個 `translateX` 視差速度。
- **prompt**：`flat vector illustration: smooth simplified shapes, balanced flat colors, simple one-step shadows, clean outlines, modern editorial style, minimal and presentation-ready`

## 遊戲與玩具

### S04 像素 Pixel Art
- **看得見**：像素格對齊；少色數；8／16 位元遊戲感，可加血條、分數等介面；主角小而好認。
- **動法**：一格一格跳，不補間；雲朵循環；介面元素閃爍。避免太滑順。
- **適合**：遊戲內容、復古活動、App 開場、懷舊動態。
- **可借的出處**：A17 像素風（KOF、Dave the Diver）；可疊配方 09。
- **網頁做法**：低解析 canvas 放大＋`image-rendering: pixelated`；動畫用 `steps()`。
- **prompt**：`clean pixel art: aligned to a strict pixel grid, limited palette, retro 8/16-bit game UI overlay, pixel clouds and skyline, a compact readable hero sprite, crisp composition`

### S06 早期 3D 主機風（PS2 時代）
- **看得見**：低多邊形、塊狀幾何；低解析度模糊貼圖；簡單打光；有點霧；整體是 2000 年前後主機遊戲的感覺。
- **動法**：遊戲攝影機式的移動；低多邊形物件旋轉；遊戲介面式的轉場。
- **適合**：懷舊遊戲剪輯、復古循環動畫、風格化廣告。
- **可借的出處**：A19 低多邊形（Timothy J. Reynolds、Kentucky Route Zero）是它的插畫版；本條要的是「當年硬體的粗糙」，不是精修的平塗切面。
- **網頁做法**：three.js 低面數模型＋小尺寸貼圖用 `NearestFilter`＋`flatShading`＋霧。
- **prompt**：`early-2000s console game look: low-poly chunky geometry, soft low-resolution textures, simple vertex lighting, light distance fog, nostalgic early-3D aesthetic, clean and iconic`

### S03 積木玩具（別名：樂高風）
- **看得見**：所有物件由凸點積木拼成；角色是方頭積木小人；高光亮、塑膠反光；顏色鮮明、像精修過的玩具攝影。
- **動法**：動作俐落、帶玩具感；輪子小幅轉；攝影機的動作像在拍桌上模型；新物件「卡」進去。
- **適合**：親子內容、產品示範、輕鬆的品牌視覺。
- **可借的出處**：待查。
- **⚠ 商標**：LEGO 是註冊商標。對外產出不用 LEGO 字樣、logo、凸點上的字、官方人偶的正式造型；prompt 寫「brick-built toy」，不寫品牌名。
- **網頁做法**：three.js 方塊＋圓柱凸點，物件以 `InstancedMesh` 排列；進場用彈跳的 `scale`。
- **prompt**：`brick-built toy diorama: every object assembled from studded plastic bricks, characters as blocky toy figures, glossy plastic highlights, bright saturated colors, polished toy-photography look (generic bricks, no brand marks)`

## 3D 與電影

### S09 CGI 電影感 CGI Motion
- **看得見**：精修的 3D 算圖；柔和電影光；表面有細微反射；淺景深；高級夜景氣氛。主角很亮麗但造型簡單。
- **動法**：攝影機緩慢漂移；高光在車身上滑過；光線從一側掃過。
- **適合**：高價產品廣告、精品短片、電影感動態。
- **可借的出處**：待查（相近：A07 Y2K 鉻金屬的反射規則）。
- **網頁做法**：three.js `MeshPhysicalMaterial`＋環境貼圖＋後製景深；動畫只動攝影機與燈。
- **prompt**：`polished CGI render: soft cinematic lighting, subtle reflections on smooth surfaces, shallow depth of field, premium night-city atmosphere, hero object glossy yet simple`

### S10 解說 3D Explainer 3D
- **看得見**：圓角造型；白天明亮光線；啞光、像玩具的材質；形狀簡單；親切、好懂。
- **動法**：柔和、圓潤的移動；物件動作清楚、一次一個；舞台式擺位。
- **適合**：SaaS 解說、教育動畫、親切的品牌內容。
- **可借的出處**：A05 黏土 3D（擠壓、圓潤）、A18 等距視角（舞台擺位）。
- **網頁做法**：three.js 圓角幾何（`RoundedBoxGeometry`）＋柔和陰影；緩動用 ease-in-out。
- **prompt**：`soft explainer-style 3D: rounded forms, bright daylight, matte toy-like materials, simple shapes, friendly approachable look, clean modern staging, easy to animate`

## 介面與字卡

### S11 浮卡逐字解說 Floating Card Explainer
- **看得見**：淺灰底，正中一圈很大的柔白光暈；白色圓角卡片帶大而淡的投影，浮在畫面中上；卡片上的分類標籤是白底小膠囊，說明句是黑底白字膠囊；畫面下方四分之一處只有一行字幕，關鍵字加粗；全片只有一個強調色（例如珊瑚橘），只留給行動呼籲那個字。直式 9:16。
- **動法**：旁白決定所有節拍。字幕一個詞一個詞進：從模糊、淺灰、略低的位置，約 0.15 秒變成清楚、深色、到位；一句 3～5 個詞，下一句開始時整句換掉。卡片彈出（縮放 0.92→1、淡入、一點點回彈），多張卡錯開 60～80ms；數字卡計數上升；清單卡逐項打勾；輸入框卡逐字打出提示句；開場與結尾用扇形疊起的卡片收束。
- **適合**：工具教學、功能介紹、Reels／Shorts 解說、課程宣傳。
- **可借的出處**：Instagram @automance_ 的 Reel（2026-11-22 讀取，推薦 lemo-opuscar 的那支）。版式本身的經典待查。
- **網頁做法**：整支片寫成 `render(t)` 純函數；逐字時間來自 whisper 的 word timestamps，每個詞的模糊（`filter: blur()`）、透明度、位移都由 t 算出；卡片只動 `transform` 與 `opacity`；背景是一層 `radial-gradient`。整句的每個詞一開始就排進版面（還沒念到的透明佔位），否則置中的字幕每多一個詞整行就跳一次（2026-11-22 實測）。範例：`tests/s11/index.html`，逐幀呼叫 `render(t)` 截圖再用 ffmpeg 合成。
- **prompt**：`clean vertical explainer frame: light grey background with a large soft white radial glow, floating white rounded cards with big soft shadows, small pill labels, one line of word-by-word captions in the lower quarter with key words in bold, a single coral accent`

---

## 一頁對照（挑畫風用）

| 編號 | 名稱 | 節奏 | 最該檢查 |
|---|---|---|---|
| S01 | 發光線稿 | 慢、呼吸 | 黑底上主角輪廓仍認得出 |
| S02 | 漫畫 | 有力、硬切 | 網點沒有蓋掉主角 |
| S03 | 積木玩具 | 俐落、彈 | 沒有品牌標記 |
| S04 | 像素 | 一格一格 | 沒有補間的滑順動作 |
| S05 | 黑板粉筆 | 書寫順序 | 上色處只有一兩個 |
| S06 | 早期 3D 主機 | 遊戲鏡頭 | 粗糙是刻意的，不是畫壞 |
| S07 | 扁平向量 | 整齊滑入 | 陰影只深一階 |
| S08 | 極簡線條 | 少、留白 | 同時只畫一條線 |
| S09 | CGI 電影感 | 漂移、光掃 | 造型沒有因為材質變複雜 |
| S10 | 解說 3D | 柔和、一次一個 | 光線是白天、材質是啞光 |
| S11 | 浮卡逐字解說 | 跟旁白逐詞走 | 字幕不蓋卡片；強調色只出現一次 |
