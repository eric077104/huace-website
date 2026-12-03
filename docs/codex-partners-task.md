# 任務：官網首頁新增「合作廠商」區塊

repo：/workspace/hc-website（Next.js + OpenNext Cloudflare）。請**只**動下列檔案，不要碰其他功能、不要 push。

## 設計來源（以此為準）
- `/workspace/hc-design/partners/PARTNERS-LAYOUT-SPEC.md`（§A）
- `/workspace/hc-design/partners/src/partners.css`（`/* ===== 合作廠商 ===== */` 起的規則，直接併入 `src/app/globals.css` 尾端）
- `/workspace/hc-design/partners/src/web-section.html`（標記範本）
先讀這三個檔再動手。預覽用的 `.ctx-above/.ctx-below`、@font-face、:root、body/h2/p/.container/.eyebrow/.h2/.sec-head/.body-copy 等基礎規則**不要**複製（站台已有）。

## 素材（已複製好，勿改檔）
`public/partners/`：chunghwa-telecom.png、kobayashi-hair.png、ikari-coffee.png、tocfs.png、huaguan.png（已去背透明）、bago.png。

## 實作要求
1. `src/content/seed.ts`（或同等位置）新增 `partners` 常數陣列（順序固定）：
   | name(alt) | file | tag | shape | tone | width/height（屬性用） |
   |---|---|---|---|---|---|
   | 中華電信 | chunghwa-telecom.png | 電信通訊 | std | — | 184×(依真實比例算，勿變形) |
   | 小林髮廊 | kobayashi-hair.png | 連鎖美髮 | wide | light | 200× |
   | 怡客咖啡 | ikari-coffee.png | 連鎖咖啡 | std | — | 184× |
   | 財團法人臺灣海洋保育與漁業永續基金會 | tocfs.png | 海洋保育 | ultrawide | light | 226× |
   | 華冠文理補習班 | huaguan.png | 文理教育 | square | — | 72×68 附近 |
   | 巴哥來了 | bago.png | 網路行銷 | round | — | 58×58 |
   `<img>` 的 width/height 屬性請依檔案真實像素比例設定（防 CLS、不變形）；可用 `<img>`（loading="lazy" decoding="async"），不必 next/image。
2. `src/components/Sections.tsx` 新增並 export `Partners` 元件（server component 即可），輸出（結構照 web-section.html）：
   `<section className="section-partners" id="partners" aria-labelledby="partners-title">` → `.container` → `.sec-head`（`.sec-title`：eyebrow「Clients & Partners <span className="accent">/ 06</span>」+ `<h2 className="h2" id="partners-title">合作廠商</h2>`；`.sec-aside keep-m`：`<p className="body-copy">與跨產業品牌攜手合作，涵蓋電信、美髮、餐飲、教育與公益。</p>`）→ `<ul className="partners-panel" role="list">` 6 個 `<li className="partner">`（`.partner-logo-box` > `img.partner-logo[data-shape][data-tone]` ；`<span className="partner-tag">`）→ `<p className="partners-note">名單不分先後；品牌名稱與商標屬各權利人所有。</p>`。
   - 卡片**不做連結**；不新增任何合作內容、成果、數據、「成功案例／服務實績」字樣。
   - 標題用 `CjkWords` 沿用站台慣例（若會造成手機斷行異常則直接純文字）。
3. `src/app/page.tsx`：在 `#solutions` section 之後、`<CTA/>` 之前插入 `<Partners/>`（同步 import）。
4. `src/app/globals.css` 尾端新增合作廠商樣式（移植 partners.css 的 `.section-partners`…手機 `@media (max-width:767px)` 部分）。注意：
   - 本站手機（<768）規則會把 `.section-dark/.section-light/.section-white` 強制改成深色 `#0B0F19`；**`.section-partners` 不可加進該覆寫清單**，手機版必須維持 `#F9FAFB` 淺色。
   - 站台全域 `.eyebrow` 預設是深底用色（`--on-dark-2`）、`.body-copy` 也是；在 `.section-partners` 內必須覆寫為淺底色：eyebrow `var(--on-light-3)`、`.accent` `var(--hc-blue)`、`.body-copy` `var(--on-light-2)`、h2 `var(--on-light-1)`。
   - 站台手機規則已處理 `.sec-head` 置中、隱藏 eyebrow、`.sec-aside.keep-m` 保留，請確認生效（手機不顯示 eyebrow、標題與副標置中）。
   - 全域有 `img{display:block;max-width:100%}`，確保不影響 LOGO 的 `max-width/max-height` 規格與 `object-fit:contain`。
   - 手機 2×3（`.partners-panel` 2 欄）、平板／桌機 3×2；各 `data-shape` 的 max-w/max-h 依 spec 三個斷點（≥900 / 768–899 / <768）。
   - 預設 `filter:grayscale(1) opacity(.72)`，`data-tone="light"` 用 spec 的 filter；hover 只放在 `@media (hover:hover)`；`prefers-reduced-motion` 關閉動畫。
   - `.partner` 卡片背景必須維持純白 `#FFFFFF`；華冠已是透明 PNG，不需 `data-bg="white"`。
   - 不得出現橫向捲軸；6 個 LOGO 無裁切、無變形、無陰影、無外框。
5. 不新增相依套件；不改 Sanity schema。

## 驗證與 commit
- 執行 `npm run lint`、`npm run typecheck`、`npm run build`，皆須通過。
- commit 只 add 這些檔案：`public/partners/*`、`src/components/Sections.tsx`、`src/app/page.tsx`、`src/app/globals.css`、`src/content/seed.ts`（若有動）、`docs/codex-partners-task.md`、`docs/codex-partners-result.md`。**不要** `git add -A`（工作樹有其他無關檔案）。
- commit message：`feat: add partners section to home page`。**不要 push。**
- 結果摘要寫入 `docs/codex-partners-result.md`（改了哪些檔、檢查結果）。
