[English](https://github.com/Yippine/Yippine/blob/main/README.md) · **繁體中文**

# 嗨，我是義平（Yippine）

我做能真正上線的 AI Agent 系統，也在做 **Formula OS**：用精簡的公式管理上百個 Agent Skills，而不是把 Prompt 越寫越長。

近 5 年軟體開發，近 3 年帶領 AI 應用落地，做過醫療、金融和政府的專案。人在台灣。

## Formula OS

給 AI 的規則越多，它漏掉的也越多。Formula OS 把規則改寫成精簡公式，每個 Skill 都照「實體＋動作」命名，名字本身就是說明書。

| | 2026 年 6 月 | 2026 年 12 月 |
|---|---|---|
| Agent Skills | 226 個 | **513 個** |
| AI 每次開工要讀的 Skills 說明 | 25,388 字 | **21,468 字（−15%）** |

把金鑰寫進檔案、沒過測試就合併這類高風險動作，會在發生之前就被程式擋下。

程式碼還在整理，整理好就公開。在那之前，設計想法寫在這篇：**[Skills 從 226 個長到 513 個，AI 要讀的字反而少了 15%](https://yippine.github.io/fos/00-overview/)**

## 做過的系統

- **醫療資料交換中台**：把醫院系統的資料轉成 FHIR R4，通過 TW Core IG 驗證，已上線。
- **院內管理系統**：把紙本加 Excel 的作業換成 8 個模組，涵蓋排班、請假、公告簽核，並有角色權限控管。
- **多語言語音 ATM**：7 國語言語音提款，用 GPT-4o 辨識意圖，和實體 ATM 即時連線。2024 台北金融科技展展出。
- **多智能體防詐平台**：負責架構設計，每天分析 5,000 篇內容，由人做最後核放；靠多代理人分工，把模型 API 費用降了約 9 成。
- **多租戶 AI 客服平台**：100 家導入，有雲端和地端兩種版本。

以上的程式碼都不公開。公開的專案：

| 專案 | 做什麼 |
|---|---|
| [Corp-Insight](https://github.com/Yippine/Corp-Insight) | 查台灣企業資料與政府標案，附 AI 分析。Next.js、TypeScript、MongoDB |
| [QuizForge-AI](https://github.com/Yippine/QuizForge-AI) | iPAS AI 應用規劃師證照的刷題與模擬考網站，含錯題複習、Excel 匯入題庫。Vue、Supabase |
| [Eagle-Viewer](https://github.com/Yippine/Eagle-Viewer) | 用中文描述找圖、依人臉分群的個人圖庫瀏覽器，全部在本機執行。Python、ONNX Runtime、JavaScript |

## 常用技術

- **AI Agent**：Claude Code、Agent Skills、MCP、RAG、有人工核放的多代理人工作流
- **後端與資料**：Python、Java、Node.js、MySQL、Oracle
- **醫療資訊**：FHIR R4、TW Core IG
- **部署與資安**：Docker、Linux、Nginx、OWASP ZAP、Trivy、gitleaks

## 更多文章

部落格：**[yippine.github.io](https://yippine.github.io)**
