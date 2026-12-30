# BioAtlas 生物百科 — PWA 部署套件

## 部署步驟（GitHub 私人儲存庫 ＋ Cloudflare Pages）

1. **建立 GitHub 私人儲存庫**
   - 登入 GitHub → 建立新儲存庫（Repository）→ 可見性選 **Private（私人）**。
   - 將這個資料夾內的全部檔案（`index.html`、`manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png`）上傳到儲存庫根目錄。

2. **連結 Cloudflare Pages（免費）**
   - 登入 Cloudflare Dashboard → 左側選單 **Workers & Pages** → **Create** → **Pages** → **Connect to Git**。
   - 授權並選擇剛建立的私人 GitHub 儲存庫。
   - Build settings 全部留空（Framework preset 選 `None`，Build output directory 留空或填 `/`），直接按 **Save and Deploy**。
   - 幾十秒後即可取得永久的 `https://<專案名>.pages.dev` 網址。

3. **在手機 Chrome 安裝成 App**
   - 用手機 Chrome 開啟 `https://<專案名>.pages.dev`。
   - 點擊右上角 **⋮ → 安裝應用程式（或加到主畫面）**。
   - 安裝完成後即可從桌面滿版深綠葉子圖示開啟，並支援離線快取與本機 IndexedDB 儲存。

> **安全提醒**：本部署包已自動清空預設寫死的拍照識圖 API Key；如需使用拍照識圖，打開網頁後點擊「拍照識圖」再貼入你自己的 Pl@ntNet 或 Gemini API Key（只會存在你的裝置本機）。
