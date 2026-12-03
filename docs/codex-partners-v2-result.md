# 合作廠商 v2 任務結果

- `src/content/seed.ts`：合作廠商更新為指定順序的五家，加入對應官方連結與無障礙連結名稱。
- `src/components/Sections.tsx`：更新 `/ 05` 與副標文案；每張卡片改用原生外連結，圖片仍提供品牌全名 alt、尺寸與 lazy loading。
- `src/app/globals.css`：改用透明面板與卡片自身髮絲線。桌機以 6 欄、每張跨 2 欄排列，末列定位於第 2 與第 4 欄；手機以 4 欄排列，末張置中。依各斷點配置群組外角圓角，保留灰階、hover 還原、減少動態效果並加入鍵盤 focus 樣式。
- `public/partners/chunghwa-telecom.png`：移除不再使用的中華電信圖檔。

## 檢查

- `npm run lint`：通過（0 errors；有既有 `<img>` 最佳化提示）
- `npm run typecheck`：通過
- `npm run build`：通過（編譯及靜態頁面產生成功；有同一 `<img>` 最佳化提示）
