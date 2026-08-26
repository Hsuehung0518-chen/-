# GitHub + Netlify 小白部署指南

## A. 解壓後先測試
1. 解壓 ZIP。
2. 建議用本機 HTTP 測試：在資料夾開啟終端機，執行 `python -m http.server 8080`。
3. 瀏覽器開 `http://localhost:8080/`。
4. 要快速驗證解鎖流程，改開 `http://localhost:8080/?demo=1`。

## B. 上傳 GitHub
1. GitHub → New repository。
2. Repository 建議設為 Private（若你的 Netlify 方案可連 Private repo）或依分享需求設 Public。
3. 把本 ZIP **解壓後的所有檔案** 放在 repository 根目錄；不是再多包一層資料夾。
4. 確認根目錄可以直接看到 `index.html`、`netlify.toml`、`manifest.webmanifest`。
5. Commit。

## C. Netlify 連 GitHub
1. Netlify → Add new site / Import an existing project。
2. 選 GitHub → 選剛才 repository。
3. 這是純靜態專案，不需要 build command。
4. Publish directory 使用 `.`；`netlify.toml` 已設定。
5. Deploy。

完成後，每次你 push GitHub，Netlify 會自動重新部署。

## D. 分享網址
分享 **Netlify 產生的 HTTPS 網址**，不要分享 GitHub repository URL。

建議在 Netlify → Domain management 把亂碼站名改成容易辨識名稱，例如：
- `wellness-companion-xxx.netlify.app`
- `health-pocket-card-xxx.netlify.app`

## E. 正式上線自檢
- 手機開 Netlify URL。
- 今日簽到可操作。
- `?demo=1` 可以沙盤模擬 3 次簽到解鎖。
- 收藏卡 04–07 圖片正常。
- 15 秒微影片按鈕會播放動態卡片。
- 分享按鈕在手機能開系統分享面板。
- 設定 → 下載 `.ics` 可加入每日提醒。
- 關網路重新開啟已瀏覽頁面，確認 PWA 離線 fallback。

## F. 不要做
- 不要把 OpenAI / Gemini / Firebase Admin 等 Secret 寫進 `app.js`。
- 不要把健康內容寫成「保證治療」「一定降壓」「一定不失智」。
- 不要把使用者簽到、健康回饋偷偷送到分析平台。若未來加入分析，必須先說清楚。
