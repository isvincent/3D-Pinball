# 3D 太空軍校生彈珠台 合集（Space Cadet Pinball Arcade）

四款以 **Three.js** 打造的 3D 太空軍校生彈珠台（Space Cadet Pinball）網頁遊戲合集。
每款遊戲皆已加入 **RWD 響應式設計** 與 **PWA（漸進式網頁應用）** 設定，可直接以瀏覽器遊玩，也能「加入主畫面 / 安裝」成為獨立 App 離線使用。

線上入口頁：[`index.html`](index.html)（四款遊戲的選單首頁）

## 📁 專案結構

```
3D web/
├── index.html              # 首頁：遊戲合集入口（遊戲選單）
├── manifest.json           # 首頁的 PWA manifest
├── sw.js                    # 首頁的 Service Worker（離線快取）
├── icons/                  # 所有 PWA 圖示（192×192 / 512×512）
│   ├── site-192.png / site-512.png     # 首頁圖示
│   ├── web1-192.png / web1-512.png     # 版本一圖示
│   ├── web2-192.png / web2-512.png     # 版本二圖示
│   ├── web3-192.png / web3-512.png     # 版本三圖示
│   └── web4-192.png / web4-512.png     # 版本四圖示
├── web1/                   # 版本一：Space Cadet 指揮廳
│   ├── index.html
│   ├── manifest.json
│   └── sw.js
├── web2/                   # 版本二：Space Cadet 3D Pinball
│   ├── index.html
│   ├── manifest.json
│   └── sw.js
├── web3/                   # 版本三：星際指揮艦橋
│   ├── index.html
│   ├── manifest.json
│   └── sw.js
├── web4/                   # 版本四：Space Cadet 指揮廳（變體）
│   ├── index.html
│   ├── manifest.json
│   └── sw.js
└── README.md
```

每個遊戲資料夾都是獨立可運作的單元（各自的 `index.html` + `manifest.json` + `sw.js`），
`icons/` 內的圖示以相對路徑 `../icons/...` 被各遊戲的 manifest 引用。

## 🎮 收錄遊戲

| 版本 | 資料夾 | 標題 | 特色 |
|---|---|---|---|
| 1 | `web1/` | Space Cadet 指揮廳 | 任務系統、軍階晉升、多視角鏡頭、角色互動對話 |
| 2 | `web2/` | Space Cadet 3D Pinball | 藍銀金屬質感面板、GSAP 動畫過場、完整 HUD |
| 3 | `web3/` | 星際指揮艦橋 | 霓虹艦橋風格、角色對話彈窗、可折疊 HUD 列 |
| 4 | `web4/` | Space Cadet 指揮廳（版本四） | 與版本一同系列的變體，獨立存檔與最高分紀錄 |

共同技術：`Three.js`（r128，含 OrbitControls）、`Tailwind CSS`、`Tone.js`（音效 / BGM）、部分版本含 `GSAP` 動畫。

## 📱 RWD 響應式設計

每個頁面都包含：

- `viewport` meta 設定（含 `viewport-fit=cover`，支援瀏海 / 全面屏裝置）
- Tailwind 的 `sm:` 響應式斷點，依桌機 / 平板 / 手機調整字級與版面
- 3D 畫布（Three.js renderer）在 `resize` 事件中即時重新計算相機比例與渲染尺寸
- `100dvh`（動態視窗高度）支援，避免行動瀏覽器網址列造成版面跳動
- 直向（portrait）手機會顯示「建議轉為橫向遊玩」提示（可一鍵關閉，不影響繼續直向操作）
- 小螢幕（≤ 480px）進一步縮減面板內距，維持可讀性與可點擊面積

## 📦 PWA（漸進式網頁應用）設定

每個頁面皆包含：

- `<link rel="manifest">` 指向對應的 `manifest.json`（定義名稱、圖示、顯示模式 `standalone`、主題色等）
- `apple-touch-icon`、`apple-mobile-web-app-*` 等 iOS 安裝所需 meta 標籤
- `theme-color` / `color-scheme` 設定，呼應遊戲的深色太空介面
- 自動註冊的 `sw.js` Service Worker：
  - 以 **cache-first、網路更新快取** 策略快取核心檔案（HTML、manifest、圖示）
  - 支援離線開啟已造訪過的頁面
  - 版本更新時自動清除舊快取（`CACHE_NAME` 內含版本號）

> 外部 CDN 資源（Tailwind、Three.js、Google Fonts、Tone.js、GSAP）仍需網路下載；
> Service Worker 只快取本機靜態檔案，確保頁面骨架可離線開啟。

安裝方式：使用 Chrome / Edge（桌機或 Android）開啟任一頁面，網址列會出現「安裝」圖示；
iOS Safari 則可用「分享 → 加入主畫面」。

## 🚀 本機預覽

不需建置工具，直接以瀏覽器開啟 `index.html` 即可（部分瀏覽器對 `file://` 下的 Service Worker
與部分 API 有限制，建議使用簡易本機伺服器）：

```powershell
# 於專案根目錄執行，使用 Python 內建伺服器
python -m http.server 8080
```

接著開啟 `http://localhost:8080`。

## ☁️ 部署到 GitHub（GitHub Pages）

1. 建立 GitHub 儲存庫並將本資料夾內容全部上傳（保留上方的資料夾結構）。
2. 於儲存庫 `Settings → Pages`，Source 選擇 `main` 分支、根目錄 `/ (root)`。
3. 發布後即可透過 `https://<你的帳號>.github.io/<儲存庫名稱>/` 開啟首頁，
   並分別以 `.../web1/`、`.../web2/`、`.../web3/`、`.../web4/` 進入各版本遊戲。

## 🕹️ 操作方式（通用）

- 鍵盤：`Z` / `A` / `←` 控制左擋板，`/` / `D` / `→` 控制右擋板
- 長按 `空白鍵` 或 `↓`：拉動發射桿並放開發射彈珠
- `Shift` 或 `X`：輕推機台（Nudge，過度使用會觸發 TILT）
- 滑鼠 / 觸控拖曳：旋轉鏡頭視角；滾輪 / 雙指：縮放
- 遊戲內建操作說明彈窗（❓ 說明 / 點擊角色互動）提供完整圖文教學
