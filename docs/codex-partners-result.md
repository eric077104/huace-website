# 官網首頁「合作廠商」區塊實作結果

## 修改內容

- `src/content/seed.ts`：新增固定順序的 6 家合作廠商資料，圖片尺寸屬性依 `public/partners/` 真實比例設定。
- `src/components/Sections.tsx`：新增並匯出 `Partners`，含指定的標題、副標、六個純展示 LOGO 與名單註記。
- `src/app/page.tsx`：在 Solutions 與 CTA 之間插入合作廠商區塊。
- `src/app/globals.css`：尾端新增合作廠商桌機、平板及手機樣式，淺底文字配色、灰階 LOGO 與 hover／減少動態處理。
- `public/partners/*`：使用已提供的六張素材，未修改素材檔。

## 檢查結果

- `npm run lint`：通過；一項 Next.js 原生 `<img>` 效能提醒（本需求指定可使用 `<img>`）。
- `npm run typecheck`：通過。
- `npm run build`：通過。

未新增相依套件，未修改 Sanity schema。未 push。
