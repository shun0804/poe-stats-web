# POE 裝備統計助手（V3.3.3 GitHub Pages 同步版）

單檔前端《流亡黯道 1 (Path of Exile 1)》PoB 匯出碼解析、英翻中與台服官方市集一鍵搜尋工具。支援 **GitHub Pages 自動同步 `./data/` 資料庫**。

## 目錄結構

```text
.
├── index.html                          # 網站主程式（V3.3.3）
├── README.md                           # 本說明文件
├── .gitignore
└── data/
    ├── official/                       # 官方 Trade API 資料庫（4 檔）
    │   ├── stats_en.json
    │   ├── stats_tw.json
    │   ├── items_en.json
    │   └── items_tw.json
    └── repoe/                          # RePoE 遊戲資料庫（支援 .min.json 或 .json，共 8 檔）
        ├── stat_translations_en.min.json
        ├── stat_translations_tw.min.json
        ├── uniques_en.min.json
        ├── uniques_tw.min.json
        ├── base_items_en.min.json      # 已包含全部裝備、藥水與酊劑基底名稱
        ├── base_items_tw.min.json
        ├── gems_en.min.json
        └── gems_tw.min.json
```

## 快速部署至 GitHub Pages

1. **建立 GitHub Repository**（設為 Public 即可免費使用 GitHub Pages）。
2. **下載並放入資料庫 JSON**：
   - **官方 Trade API**（開啟連結後按 `Ctrl + S` 存檔並重新命名放入 `data/official/`）：
     - `stats_en.json`：`https://www.pathofexile.com/api/trade/data/stats`
     - `stats_tw.json`：`https://pathofexile.tw/api/trade/data/stats`
     - `items_en.json`：`https://www.pathofexile.com/api/trade/data/items`
     - `items_tw.json`：`https://pathofexile.tw/api/trade/data/items`
   - **RePoE 資料庫**（至 `https://repoe-fork.github.io/` 的 `poe1 data export` 分別下載英文版與 `Traditional Chinese/` 繁中版，改名後放入 `data/repoe/`；同時支援 `.min.json` 與 `.json`）：
     - `stat_translations_en.min.json` / `stat_translations_tw.min.json`
     - `uniques_en.min.json` / `uniques_tw.min.json`
     - `base_items_en.min.json` / `base_items_tw.min.json`（涵蓋裝備基底與魔法藥水／酊劑基底名稱）
     - `gems_en.min.json` / `gems_tw.min.json`
3. **上傳至 GitHub 並開啟 GitHub Pages**：
   - 到儲存庫的 **Settings → Pages → Build and deployment**。
   - Source 選擇 **Deploy from a branch**，Branch 選擇 `main` / `/ (root)` 儲存，等 1–2 分鐘即可分享網址。

## 日後更新資料

- 更新 `data/` 內的 JSON 檔案並推送至 GitHub 後，既有用戶只要打開網站右上角「**🌐 官方與 RePoE 資料庫**」並點擊「**🔄 立即同步 ./data/ 資料庫**」，即可強制拉取最新版本並更新瀏覽器快取。
