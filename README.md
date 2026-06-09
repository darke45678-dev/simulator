# OmniFlow Suite · 智慧雙軌系統模擬器 (Portfolio Simulator)

這個模擬器是基於先前為企業開發之「HR 與 CRM 雙核心系統」進行改寫的作品集展示版本。

為了解決原系統高度依賴企業後端基礎建設（Cloudflare Workers, Notion API, LINE Messaging API, Google Service Account）以及防止企業敏感資料洩漏，本版本被重構為**完全去敏感化、免部署、開箱即用**的「本地端模擬器」。

---

## 🎨 專案重構亮點 (Portfolio Refactoring Highlights)

1. **一鍵 Demo 體驗模式 (Zero-Setup Demo Mode)**
   - 整合了一鍵登入按鈕，點擊後會將系統切換為模擬狀態，自動在瀏覽器中植入完整的初始測試資料（員工名冊、客戶資料、歷史會議、請假記錄等）。
2. **無伺服器架構攔截 (Fetch Interception & Simulation)**
   - 使用自定義的 Mock Fetch 引擎攔截所有前端網路請求。這使本系統不需架設任何 API 伺服器，即可在本地端完全模擬與 Notion 資料庫讀寫、審核修改、查詢的過程。資料會動態保存在瀏覽器的 `localStorage` 中。
3. **LINE 推播視覺化模擬 (Visualized LINE Notifications)**
   - 模擬了 LINE 機器人在公司群組推播訊息的效果。當您在模擬器中提交「請假申請」或「報帳明細」時，右上角會彈出綠色的 LINE 訊息通知卡片，生動展示原系統之 LINE Bot 整合效果。
4. **AI 智慧功能模擬 (Mocked Gemini AI Pipelines)**
   - 模擬了 Gemini 模型在原系統中的語意辨識。當您點擊「AI 辨識」或上傳測試圖片時，系統會模擬 AI 運算延遲並自動解析出格式化的客戶資訊與發票費用項目。
   - 內置 AI 助理對話框，可模擬針對 HR/CRM 操作的智慧問答回覆。

---

## 🛠 原系統架構設計 (Original Production Architecture)

在實際生產環境中，本系統採用以下極簡高效的 Serverless 架構運行：

```
使用者（瀏覽器）
    │
    ├─→ 網頁代管：GitHub Pages (Static Frontend)
    │
    ├─→ 請假、報帳、簽到等 API 請求 (HTTPS + Access Key)
    │       ↓
    │   Cloudflare Workers (Edge Serverless API)
    │       ├─→ Notion API (資料庫與歷史備份存檔)
    │       ├─→ Gemini AI API (自動發票/名片/問卷分析)
    │       ├─→ Google Drive API (收據附件圖片上傳備份)
    │       └─→ LINE Messaging API (公司群組即時推播)
    │
    └─→ LINE Webhook 端點 (接收群組 @Bot 指令)
            └─→ Worker 攔截 → 讀取 Notion 資料回覆 LINE 群組
```

### 生產環境 LINE 群組指令表
原系統之 LINE Bot 可加入公司群組，透過標註 @Bot 觸發以下功能：
* `@Bot 今日請假` — 查詢今日請假人員
* `@Bot 評分 姓名 A/B/C` — 遠端更新 Notion 候選人評級
* `@Bot 客戶總覽` — 列出當前所有 CRM 客戶狀態
* `@Bot 跟進提醒` — 提醒本週需追蹤之客戶

---

## 📂 模擬器檔案目錄說明

* `index.html` — 模擬器的核心首頁。整合了 HR 模組（請假、報帳、入職、簽到、審核）與 CRM 模組（客戶總覽、新增、更新、批次 AI 匯入）的所有 UI 與 Mock 邏輯。
* `README.md` — 本說明文件。

*註：原專案中的 `HR-APP.html` 與 `crm.html` 已自動導向至統一的 `index.html` 整合介面。*
