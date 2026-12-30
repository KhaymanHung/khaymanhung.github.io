# KhaymanHung.github.io — 部署與首頁擴充交接（HANDOFF）

- **線上首頁**：https://khaymanhung.github.io/
- **分支與倉庫**：`main`（推送後約 1～2 分鐘生效）

## 新增遊戲或網頁步驟
1. **建立子目錄並放入建置成品**：在倉庫根目錄建立 `<project-dir>/`，只放入靜態輸出（如 `dist/` 的內容，需含 `index.html`），勿放入原始碼或 `node_modules`。
2. **確認相對路徑**：前端框架（如 Vite）建置前需設定 `base: './'`，避免子路徑下資源 404。
3. **在首頁加入連結**：編輯根目錄 [index.html](./index.html) 的 `PROJECTS` 陣列，新增一筆物件：
   ```js
   {
     id: "project-id",
     title: "作品名稱",
     description: "一句話簡介",
     category: "遊戲", // 或 "工具與練習" 等，會自動產生篩選鈕
     tags: ["標籤1", "標籤2"],
     path: "./<project-dir>/",
     cover: "", // 選填：相對路徑封面圖，留空則顯示 gradient + icon
     icon: "🎮",
     accent: "#f0b865",
     gradient: "linear-gradient(135deg, #1f2937 0%, #374151 100%)"
   }
   ```
4. **提交並推送**：執行 `git add .`、`git commit -m "Add <project-dir>"`、`git push origin main`。

## 關鍵限制
- 保留根目錄 `.nojekyll`，避免 GitHub Pages 忽略底線開頭的靜態檔案。
- 首頁維持零建置依賴（純靜態單檔 `index.html`），不引入需打包的前端框架。
