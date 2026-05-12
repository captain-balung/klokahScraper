# Project: 族語E樂園繪本摘要資料爬蟲 (僅限中文)

## 1. 專案目標 (Objective)
撰寫 Python 爬蟲程式，自動抓取「族語E樂園」繪本平台 (https://web.klokah.tw/pbc/) 的繪本「介紹頁面」資料。
**⚠️ 重要限制：僅需擷取繪本的中文摘要與中文基本資訊，不需要抓取任何族語翻譯，也不需要進入閱讀器去爬取逐頁的繪本內容文字。**

## 2. 目標網址結構分析 (Target Analysis)
- 鎖定繪本資訊介紹頁，網址特徵通常為帶有 ID 參數的進入頁（例如：`index.php?id={ID}` 或 `info.php?id={ID}`）。

## 3. 技術棧與執行策略 (Tech Stack & Strategy)
- **語言：** Python 3.10+
- **核心套件：** 使用 `requests` + `BeautifulSoup4` 即可應付靜態 HTML 抓取。
- **API 優先：** 在寫爬蟲邏輯前，請先檢查是否有回傳繪本基本資訊的 JSON 格式後端 API（可從 Network 面板觀察）。若有，優先使用 API 獲取資料。

## 4. 目標資料結構 (Data Schema)
我們只需要提取以下基本與中文欄位：
- `book_id`: 繪本 ID (來自 URL 參數或系統編號)
- `book_title_zh`: 繪本中文名稱
- `summary_zh`: 內容簡介 (中文)
- `cover_image_url`: 封面圖片連結 (若頁面有提供)

## 5. 防護機制與邊界處理 (Edge Cases)
- 遇到 HTTP 404、頁面不存在或無效的書本 ID 時，請自動 `continue` 至下一筆，並記錄錯誤 ID 至 `error.log`。
- 每個請求間加入 `time.sleep(1, 2)` 的隨機延遲，避免對伺服器造成負擔。
- 請略過任何導向「開始閱讀」或進入逐頁閱讀器的連結。

## 6. 輸出格式 (Output Format)
- 將結果統一儲存為 `klokah_book_summaries_zh.json`。
- 必須設定 `ensure_ascii=False` 與 UTF-8 編碼，確保中文字元能被正確寫入與儲存。