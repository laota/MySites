# 廖昱旻（Laota）｜個人品牌形象與職涯交流網頁

單檔、零外部相依（Zero-Dependency）的響應式個人品牌與職涯履歷網頁，以原生 HTML5、CSS3 與 Vanilla JavaScript 建置，呈現近 10 年後端架構、區塊鏈基礎設施與 AI 工程化（AI Harness）實戰經驗。

- **LinkedIn**：[https://www.linkedin.com/in/laota/](https://www.linkedin.com/in/laota/)
- **Email**：`laota8032@gmail.com`

---

## 核心特色

- **單檔零依賴架構**：所有樣式、互動邏輯與多語系資料皆封裝於 `index.html`，無需打包工具或前端框架即可直接開啟與部署。
- **繁中 / 英文雙語即時切換**：支援 `zh-Hant` 與 `en` 即時切換，並同步更新 `<title>`、Open Graph / Twitter Meta 標籤與 JSON-LD 結構化資料（`Person`、`ProfilePage`、`FAQPage`），兼顧 SEO 與 GEO / AEO 可讀性。
- **深色 / 淺色主題切換**：透過 CSS 變數與 `data-theme` 屬性切換深淺色視覺風格。
- **技能領域篩選**：支援依「全部技能」、「後端與系統架構」、「資料庫與雲端維運」、「AI 工程與自動化」即時篩選技能卡片。
- **合作洽詢彈窗（Modal）**：
  - 支援表單驗證、常見信箱網域拼字提醒與送出期間按鈕鎖定防連點。
  - 可透過 Google Apps Script Web App（`/exec`）端點送出洽詢、一鍵開啟 `mailto:` 郵件草稿，或複製完整表單內容至剪貼簿。
- **一鍵複製與背景音樂控制**：提供信箱與職涯簡介一鍵複製功能，以及背景音樂播放／暫停切換。

---

## 專案結構

```text
.
└── index.html    # 包含 HTML 結構、JSON-LD 結構化資料、CSS 主題樣式與 Vanilla JS 互動邏輯
