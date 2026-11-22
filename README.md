# 神經傳導 3D — v3.9.2 正式發布版（星艦藍）

## 最簡單上傳方式
本資料夾的 `index.html` 已內嵌全部三份 GLB 人體模型與返回首頁按鈕。
在 GitHub 既有儲存庫的根目錄，使用 **Add file → Upload files**，僅上傳 `index.html`，然後按 **Commit changes** 即可更新。原本其他檔案可以留著，沒有必要刪除。

**注意：GitHub 的 Upload files 不會自動解壓 ZIP。** 請不要直接把 ZIP 當成網站上傳。
若是建立全新儲存庫，請另外上傳 `CREDITS.md` 以保留來源授權聲明。

## 完整備份
本包同時保留 `models/` 三份原始模型、`home-button.js`、`CREDITS.md`，方便日後維護。網站實際執行由內嵌模型與內嵌首頁按鈕完成，不依賴根目錄的這些備份檔案。
Three.js 程式庫仍從外部 CDN 載入，因此首次啟動需要能連上網路。

## 正式版內容
- 12 條神經傳導路徑，分為意識、反射與自主神經延伸。
- 四個學習模式：自由觀察、挑戰、手術切斷、醫師診斷。
- 星艦藍深色 UI，左側三個獨立區塊，選定斷點／病人後對應的一體式藍色卡片。
- 原始人體模型保留、返回首頁浮動按鈕預設右下角。

## 檔案清單
- `index.html` — 可單檔上傳的網站（已內嵌三份 GLB）
- `CREDITS.md` — 第三方來源及授權資訊
- `home-button.js` — 獨立首頁按鈕備份
- `models/skin.glb`、`models/nerves.glb`、`models/organs.glb` — 原始 3D 模型備份
