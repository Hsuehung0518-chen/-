# 健康結緣微智伴 v3 — Rewards Edition

**部署模式：本機測試 → GitHub 版本管理 → Netlify 連 GitHub 自動部署 → 分享 Netlify 網址。**

## 這一版完成什麼

- Mobile-first 四主鍵：今日 / 收藏 / 紀錄 / 說明
- 每日最多 1 次「有效簽到」計入獎勵
- 每 3 個不同日期的簽到完成 1 個循環
- 每完成 1 個循環解鎖 1 張精美健康隨身卡
- 內建 4 張 3D 壓克力收藏卡：04 睡眠、05 飯後走走、06 補水、07 呼吸舒壓
- 解鎖 3D 翻轉動畫
- 收藏冊鎖定 / 解鎖狀態
- 卡片可信來源入口
- 15 秒「動態健康微影片」Fallback
- Web Share：支援時可直接分享 PNG 卡片；否則分享 App URL
- 每日健康微行動 + 舒服 / 普通 / 太累回饋
- localStorage 本機隱私模式
- JSON 匯出 / 匯入備份
- PWA manifest + Service Worker + 離線頁
- 明亮 / 深色 / 高對比 + 三級字體
- `.ics` 每日簽到提醒
- Netlify 安全標頭、快取與 SPA redirect
- GitHub Pages fallback `.nojekyll`
- `?demo=1` 沙盤測試工具

## 30 秒本機測試

1. 雙擊 `index.html` 可測大部分功能。
2. PWA / Service Worker 必須透過 `http://localhost` 或 HTTPS 才會啟用。
3. 最簡單本機伺服器：

```bash
python -m http.server 8080
```

然後開啟 `http://localhost:8080/`。

### 快速測試解鎖

開：`http://localhost:8080/?demo=1`

設定頁會出現「沙盤測試工具」，可模擬增加過往簽到日，不影響一般分享網址。

## GitHub → Netlify

請看 `DEPLOY_NETLIFY.md`。

## 正式公開前注意

目前是 **Privacy-first 靜態試行版**：每位使用者的紀錄只存在自己的瀏覽器。
若未來要跨手機同步或找回收藏，才需要 Firebase / Supabase 匿名登入與雲端資料庫；請勿把 API Secret 放在前端。
