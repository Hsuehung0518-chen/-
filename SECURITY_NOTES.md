# Privacy / Security Notes

## v3 預設模式
- 沒有帳號。
- 沒有後端。
- 沒有雲端資料庫。
- 沒有 API Key。
- 簽到、回饋、主題與收藏狀態全部存在 `localStorage`。

這是刻意的「先安全試行」設計。缺點是清除瀏覽資料或換手機後，資料不會自動同步；所以提供 JSON 備份。

## 未來若加雲端
建議：Firebase Anonymous Auth / Supabase Auth + 最小化資料表。

只存：匿名 user id、日期、action id、feedback、unlocked card ids。
避免存：姓名、精確位置、疾病診斷、藥物清單、身分證字號。

任何 Secret / Admin key 必須放在 Server / Netlify Functions 環境變數，不可放在前端。
