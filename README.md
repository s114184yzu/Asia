# ASIA CULTURE｜亞洲文化探索之旅

## 開啟方式
1. 解壓縮 ZIP。
2. 使用 Visual Studio Code 開啟 `ASIA_CULTURE_FINAL` 資料夾。
3. 安裝 VS Code 擴充功能 Live Server（若尚未安裝）。
4. 在 `index.html` 按右鍵，選擇 **Open with Live Server**。

## 專案結構
- `index.html`：網站結構
- `style.css`：視覺設計與響應式版面
- `script.js`：國家資料、搜尋、圖庫、燈箱與測驗互動
- `images/`：八國圖片素材
- `sources.md`：參考來源與圖片說明

網站使用原生 HTML、CSS、JavaScript；Google Fonts 需連線載入，圖片均使用本地檔案。

## 新增功能（Digital Passport & Festival Calendar）

- **亞洲文化探索護照**：導覽列與右下角浮動按鈕都可開啟護照；進入國家頁面閱讀內容後，按「完成探索並挑戰」回答該國文化小測驗，答對即可收集印章。
- **印章收藏**：顯示八國收集進度；完成狀態會透過 `localStorage` 保存在目前瀏覽器。
- **探索家認證**：收集八枚印章後解鎖，可輸入姓名並下載 PNG 證書。
- **亞洲節慶年曆**：提供 12 個月份總覽、月份滑桿、季節篩選與國家篩選；節慶卡片可連到對應國家介紹。
- 節慶日期可能依農曆、陰陽曆、地區或天候而變動，網站以常見月份作為探索索引，並在頁面標示日期彈性。

### 使用方式

解壓縮 ZIP 後，以 VS Code 開啟 `ASIA_CULTURE_FINAL` 資料夾，直接用瀏覽器開啟 `index.html` 即可。若要讓不同裝置共享進度，需要另行加入後端帳號系統；目前進度只保存在同一瀏覽器的 localStorage。
