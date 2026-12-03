# 任務：合作廠商改為 5 家、加上官方連結、修好 Hairline Grid

repo：/workspace/hc-website。請只改本任務需要的檔案，**不要 push**。工作樹有其他無關 docs 變更，**不要 `git add -A`**。

先讀：`src/content/seed.ts`（`partners` 陣列）、`src/components/Sections.tsx`（`Partners`）、`src/app/globals.css`（`/* ===== 合作廠商 ===== */` 起至檔尾）。`src/app/page.tsx` 已插入 `<Partners/>`，通常不必改。

## 1. 資料：移除中華電信、補上連結

`src/content/seed.ts` 的 `partners` 改為以下 5 筆（順序固定）。刪除中華電信物件；為每筆加上 `href`（必要）與可選的 `ariaLabel`。保留既有 `shape` / `tone` / `width` / `height` / `file` / `tag`（中華電信以外）。

| name (alt) | file | tag | shape | tone | href |
|---|---|---|---|---|---|
| 小林髮廊 | kobayashi-hair.png | 連鎖美髮 | wide | light | https://www.instagram.com/showlin7116/ |
| 怡客咖啡 | ikari-coffee.png | 連鎖咖啡 | std | — | https://www.instagram.com/ikari_official_tw/ |
| 財團法人臺灣海洋保育與漁業永續基金會 | tocfs.png | 海洋保育 | ultrawide | light | https://www.facebook.com/863062020700704 |
| 華冠文理補習班 | huaguan.png | 文理教育 | square | — | https://www.instagram.com/hgschool999/ |
| 巴哥來了 | bago.png | 網路行銷 | round | — | https://www.hcbtw.com |

刪除不再使用的檔案：`public/partners/chunghwa-telecom.png`（`git rm`）。

## 2. `Partners` 元件文案與標記

- eyebrow 由 `/ 06` 改為 `/ 05`。
- 副標改為：「與跨產業品牌攜手合作，涵蓋美髮、餐飲、教育、公益與行銷。」
- 每張卡片改為可點擊：建議結構
  ```
  <li>
    <a className="partner" href={...} target="_blank" rel="noopener noreferrer"
       aria-label="前往{顯示名} {通道}（開新分頁）">
      <div className="partner-logo-box">...</div>
      <span className="partner-tag">...</span>
    </a>
  </li>
  ```
  aria-label 用：
  - 小林髮廊／怡客咖啡／華冠文理補習班：`前往{name} Instagram（開新分頁）`
  - 海漁：`前往財團法人臺灣海洋保育與漁業永續基金會 Facebook（開新分頁）`（用法定全名）
  - 巴哥來了：`前往巴哥來了官方網站（開新分頁）`
- `<img>` 的 `alt` 仍用品牌全名；保留 `loading="lazy"` `decoding="async"`、既有 width/height。
- 不做 TrackedLink（用原生 `<a>` 即可）。不新增合作內容、成果或數據。

## 3. Hairline Grid：5 張不能留下空框或破洞

現行面板是 `grid-template-columns: repeat(3, 1fr); gap: 1px; background: var(--line)`。5 張時第 6 格會變成線條底色的空洞，**必須避免**。

請改成「卡片等寬、最後一列置中」的乾淨剪影，**不要**用空白 `<li>` 去補格，也**不要**讓最後一列兩張被拉伸成 50% 寬（會與第一列不等寬）。

- **桌機／平板（≥768，維持 3 欄）** 剪影：
  ```
  [ 小林髮廊 | 怡客咖啡 | 海漁基金會 ]
       [ 華冠文理 | 巴哥來了 ]
  ```
  第 2 列兩張寬度與第 1 列單格相同，水平置中。
- **手機（<768，2 欄）** 剪影：
  ```
  [ 小林 | 怡客 ]
  [ 海漁 | 華冠 ]
      [ 巴哥 ]
  ```
  最後一張寬度與單格相同，水平置中。手機區塊維持 `#F9FAFB`，**.section-partners 不可加入** `.section-dark/.section-light/.section-white` 的深色覆寫清單。

實作建議（可採用同等效果的寫法）：
- 用 `flex-wrap` + `justify-content: center`，或 6 欄 grid（每卡 `span 2`，第 4、5 張分別放在 `2 / span 2`、`4 / span 2`）；手機則 4 欄、最後一張置中。
- **面板容器不要用「滿寬矩形 + gap 底色當內框線」**，否則最後一列兩側會露出灰色空洞。改為透明容器，髮絲線畫在卡片本身（例如 `box-shadow: 0 0 0 1px var(--line)` 或等價 border），列／欄之間保持 1px 細線視覺。
- 外角圓角 12px（`--r-lg`）只加在**可見群組的外角**：桌機第 1 張左上、第 3 張右上、第 4 張左下、第 5 張右下；手機第 1 張左上、第 2 張右上、最後一張左右下（第 3、4 張視連接情況處理外角，不要出現突兀缺角）。
- 可保留極淡 `box-shadow: 0 1px 3px rgba(17,24,39,.04)`，但不要因此出現完整的空矩形外框。
- 不斷點都不可出現橫向捲軸。

## 4. 連結樣式

- `a.partner`：`color: inherit; text-decoration: none; cursor: pointer;`，不要預設藍字或底線；標籤維持 `#6B7280`。
- 卡片背景仍純白 `#FFFFFF`。既有灰階 LOGO、`data-tone="light"`、`@media (hover:hover)` 時還原原色 + 上移 1px + 底色 `#F9FAFB`，以及 `prefers-reduced-motion`，全部保留並改掛在 `a.partner`（含 `:hover`）。
- 清楚的 `:focus-visible`（沿用站台 `2px solid var(--hc-cyan)` 或 `var(--hc-blue)`，`outline-offset` 可見即可），鍵盤可達。
- 華冠已是去背 PNG，不要加 `data-bg="white"`。

## 5. 驗證與 commit

- 執行 `npm run lint`、`npm run typecheck`、`npm run build`，皆須通過。
- 只 add：`src/content/seed.ts`、`src/components/Sections.tsx`、`src/app/globals.css`（若有改 page.tsx 也可）、`public/partners/chunghwa-telecom.png`（刪除）、`docs/codex-partners-v2-task.md`、`docs/codex-partners-v2-result.md`。
- commit message：`feat: link five partners and drop Chunghwa Telecom`
- **不要 push。**
- 結果寫入 `docs/codex-partners-v2-result.md`（改了哪些檔、格線做法、檢查結果）。
