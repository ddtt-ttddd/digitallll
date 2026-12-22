EXCEL實戰：了解統計應用・GitHub Pages 版
檔案
檔案	用途
index.html	平台主頁
config.js	設定（目前只有選填的 AI 服務網址）
worker.js	（選用）讓 AI 助教連到 Claude API 的 Cloudflare Worker
放上 GitHub Pages
GitHub 右上「＋」→「New repository」，名稱例如 excel-stats，選 Public，按「Create repository」。
點「uploading an existing file」，把 index.html 和 config.js 拖進去，按「Commit changes」。
「Settings」→「Pages」→ Source 選「Deploy from a branch」，Branch 選 main、/(root)，按「Save」。
等 1～2 分鐘，網址會出現在同一頁上方：https://你的帳號.github.io/excel-stats/
登入方式
輸入任何電子郵件與密碼（至少 4 個字）即可。第一次輸入就是註冊，之後同一組信箱要用同一個密碼。
註冊時身分選「教師」，就會看到「老師」後台。
勾「保持登入」，下次打開不用再登入；沒勾則關掉分頁就登出。
所有紀錄都存在這台電腦的瀏覽器，換電腦或清除瀏覽資料會不見。這是示範用的登入，不是真正的帳號系統。
（選用）開啟真正的 AI 助教
未設定時是「示範模式」。要用真正的 AI：到 Cloudflare 建立 Worker 貼上 worker.js，加入 Secret ANTHROPIC_API_KEY，再把 Worker 網址填到 config.js 的 AI_ENDPOINT。API 金鑰不要寫進任何上傳到 GitHub 的檔案。
