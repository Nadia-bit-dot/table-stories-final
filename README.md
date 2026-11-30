# Table Stories — 料理靈感手冊

第九週補交作業：建立自己的 `AGENTS.md`，讓 AI 能依照規則持續擴充網站。

## Demo
部署 GitHub Pages 後，在此加入正式網站網址：`https://<username>.github.io/table-stories/`

## Features
- 靜態 HTML / CSS / JavaScript，適合 GitHub Pages。
- 首頁、四篇完整食譜頁面、分類篩選與響應式版面。
- `AGENTS.md` 明確規範檔案結構、視覺風格、內容欄位、開發流程與檢查標準。
- 料理視覺採用本地幾何風插畫，並非真實料理照片；來源記錄於 `IMAGE_SOURCES.md`。

## Files
- `index.html`：首頁與食譜卡片
- ``：獨立食譜頁
- `style.css`：共用視覺樣式
- `app.js`：分類篩選
- `AGENTS.md`：AI 可重複使用的開發規範

## How to extend
例如請 AI「新增番茄燉飯」：先讀 `AGENTS.md`，再複製現有食譜頁面，填寫份量、時間、食材、步驟與提醒，將檔案存入 `tomato-risotto.html`，最後新增首頁卡片、測試分類及連結。若資料未確認，不可聲稱實際試作。

## Extension log
- v1: 建立網站、三篇食譜、共用樣式與分類功能。
- v1: 三篇食譜使用相同頁面契約，示範可重複的內容格式。
- v2: 依 `AGENTS.md` 的新增食譜流程，建立 `tomato-risotto.html`、新增首頁快速料理卡片、加入本地 SVG 插畫、更新圖片來源與開發規範。
- v2 檢查：程式化檢查所有站內連結與圖片路徑、首頁卡片與分類欄位；手機版實際瀏覽器測試仍需使用者確認。

## AI collaboration disclosure
網站架構、範例內容、HTML/CSS/JavaScript 與 `AGENTS.md` 由 AI 協助起草。繳交前請自行閱讀、測試並記錄你的修改與理解，依課程規定揭露 AI 協助情況。

## Illustration update
Replaced CSS abstract dish placeholders with three approved geometric food illustrations, stored locally as WebP files. Updated the homepage, all recipe pages, and the image rules in AGENTS.md. See `IMAGE_SOURCES.md` for provenance.
