[English](https://github.com/Yippine/Yippine/blob/main/README.md) · **繁體中文**

# 我是義平（Yippine）。我在打造一顆 AI 大腦，有一天也會做出它的機器人身體。

它現在靠 **513 個 Skills** 運作，用精簡的公式串起來，而不是把 Prompt 越寫越長。

<p align="center">
  <a href="https://youtu.be/qparPiPFSN0"><img src="assets/overview-zh-TW.jpg" width="100%" alt="觀看影片：技能從 226 到 513，AI 要讀的字反而少 15%（Formula OS 總覽，5 分鐘）"></a>
</p>

<p align="center">
  <b><a href="https://youtu.be/qparPiPFSN0">看 5 分鐘總覽影片</a></b> ·
  <b><a href="https://yippine.github.io/fos/00-overview/">讀文章</a></b> ·
  <b><a href="https://www.youtube.com/@yippine-ai">YouTube 頻道</a></b>
</p>

## Formula OS

給 AI 的規則越多，它漏掉的也越多。Formula OS 把規則改寫成精簡的公式。

| 半年的變化 | 2026 年 6 月 | 2026 年 12 月 |
|---|---|---|
| Agent Skills | 226 個 | **513 個** |
| AI 每次開工要讀的字 | 25,388 字 | **21,468 字（−15%）** |

- **名字就是說明書**：每個 Skill 都照「實體＋動作」命名，AI 不用查表也猜得到該用哪一個。
- **一個 AI 帶其他 AI**：2026 年 12 月 8 日這一天，一台機器上跑了 102 個 AI 工作窗，55 個是主對話，47 個是它們派出去的子代理。
- **最後一關交給程式**：把金鑰寫進檔案、沒過測試就合併，都會在發生之前被擋下。

程式碼還在整理，整理好就公開。

## 沒有鏡頭，全是程式

沒有攝影機，也沒有現成素材的短片。每一格畫面都由程式算出來，程式是和 AI 一起寫的。

<p align="center">
  <a href="https://youtube.com/shorts/18ruYO8jbL0"><img src="assets/short-last-ark.jpg" width="23%" alt="The Last Ark"></a>
  <a href="https://youtube.com/shorts/qCfKUV27lZ8"><img src="assets/short-whale-moon.jpg" width="23%" alt="The Whale Who Swam to the Moon"></a>
  <a href="https://youtube.com/shorts/bZlrckeKzX0"><img src="assets/short-one-equation.jpg" width="23%" alt="One Equation"></a>
  <a href="https://youtube.com/shorts/4Qcc9zxWjaM"><img src="assets/short-cyberpunk-city.jpg" width="23%" alt="Cyberpunk City"></a>
</p>

<p align="center"><b><a href="https://www.youtube.com/playlist?list=PLLIrWIOFPsS4">看全部 27 支</a></b></p>

## 精選作品

### [Eagle-Viewer](https://github.com/Yippine/Eagle-Viewer)
用中文描述畫面就能找到圖，還能依人臉分群。全部在自己的電腦上執行，人臉分群用 NumPy 寫成，不靠 PyTorch 或 OpenCV。

### [Corp-Insight](https://github.com/Yippine/Corp-Insight)
一站查台灣企業資料與政府標案，附 AI 分析。我是主要開發者。Next.js、TypeScript、MongoDB。[展示影片](https://youtu.be/EMedbGk9KlI)

### [QuizForge-AI](https://github.com/Yippine/QuizForge-AI)
iPAS AI 應用規劃師證照的刷題與模擬考網站，含錯題複習、Excel 匯入題庫。Vue、Supabase。

沒有公開程式碼的，還有 FHIR R4 醫療資料交換、會說 7 種語言的語音 ATM、多代理人防詐。

## 全部公開作品

<details>
<summary><b>展開全部 35 個</b></summary>

**AI 應用**

- [Corp-Insight](https://github.com/Yippine/Corp-Insight)：台灣企業資料與政府標案查詢，附 AI 分析
- [Eagle-Viewer](https://github.com/Yippine/Eagle-Viewer)：用描述找圖、依人臉分群
- [QuizForge-AI](https://github.com/Yippine/QuizForge-AI)：iPAS AI 應用規劃師刷題與模擬考
- [Auto-Code](https://github.com/Yippine/Auto-Code)：把規劃、寫程式、測試串起來的 Claude Code MCP Server
- [Rapid-Minutes-Export](https://github.com/Yippine/Rapid-Minutes-Export)：把 Whisper 逐字稿轉成 Word、PDF 會議紀錄
- [AI-OmniPilot](https://github.com/Yippine/AI-OmniPilot)：多模型 AI 聊天側邊欄原型
- [Fairy-Tale-Factory](https://github.com/Yippine/Fairy-Tale-Factory)：團隊專題：用 Django 做的童話產生器
- [AWS-Hackathon-TSIB-Dataset](https://github.com/Yippine/AWS-Hackathon-TSIB-Dataset)：AWS 黑客松的金融詐欺偵測 Notebook
- [Gen-Ai-Web-Samples](https://github.com/Yippine/Gen-Ai-Web-Samples)：生成式 AI 網頁小品，含 GPT ATM
- [OpenCode-Demo](https://github.com/Yippine/OpenCode-Demo)：用公式契約讓 AI 產生的部落格
- [AI-Dev-Blog](https://github.com/Yippine/AI-Dev-Blog)：用 AI 自動化開發的全端部落格

**工具**

- [Mermaid-Render](https://github.com/Yippine/Mermaid-Render)：可互動、可逐步播放的 Mermaid 圖表
- [Canvas-Verse](https://github.com/Yippine/Canvas-Verse)：收藏 AI 生成 HTML、JSX 作品的畫廊
- [MPV-GeomUX](https://github.com/Yippine/MPV-GeomUX)：mpv 播放器的平移、縮放、旋轉與循環控制
- [Infinite-Space](https://github.com/Yippine/Infinite-Space)：類 Notion 的工作區原型
- [Checkinly](https://github.com/Yippine/Checkinly)：匯入 Excel 的出勤儀表板原型
- [Smart-Sync-Manager](https://github.com/Yippine/Smart-Sync-Manager)：用隨身碟同步多台裝置的規格
- [Markdown-Image-Downloader](https://github.com/Yippine/Markdown-Image-Downloader)：下載 Markdown 裡的圖片
- [Taiwan-Finance-Scraper](https://github.com/Yippine/Taiwan-Finance-Scraper)：台灣財經資料擷取
- [AI-IDE-Profile](https://github.com/Yippine/AI-IDE-Profile)：我的 Cursor、Kiro 設定檔

**Frappe 應用**

- [QuizForge-Frappe](https://github.com/Yippine/QuizForge-Frappe)：幫 Frappe LMS 加上 Excel 匯題、練習與考試
- [Bazi-Yijing](https://github.com/Yippine/Bazi-Yijing)：八字與易經排盤

**遊戲與 3D**

- [Sudoku-Scout](https://github.com/Yippine/Sudoku-Scout)：能用相機掃描題目、自動筆記的 Android 數獨
- [Cube-Play](https://github.com/Yippine/Cube-Play)：瀏覽器裡的 3D 魔術方塊
- [Dot-Hunter](https://github.com/Yippine/Dot-Hunter)：小精靈風格的迷宮遊戲
- [Gaming-Setup-Visualizer](https://github.com/Yippine/Gaming-Setup-Visualizer)：電競桌燈光的 3D 配置工具
- [EyeCare-Web](https://github.com/Yippine/EyeCare-Web)：20-20-20 護眼提醒與眼睛運動
- [Arithmetic-Practice](https://github.com/Yippine/Arithmetic-Practice)：四則運算練習與成績分析

**小型範例與筆記**：[Bolt-Explorer](https://github.com/Yippine/Bolt-Explorer)、[GPT5-Demo-Playground](https://github.com/Yippine/GPT5-Demo-Playground)、[GenAI-Chat-Starter-LangChain](https://github.com/Yippine/GenAI-Chat-Starter-LangChain)、[Nodejs-Demo-Hub](https://github.com/Yippine/Nodejs-Demo-Hub)、[Gui-Demo-Collection](https://github.com/Yippine/Gui-Demo-Collection)、[Asset-Cards-Engine](https://github.com/Yippine/Asset-Cards-Engine)、[Cognitive-Asset-Engine](https://github.com/Yippine/Cognitive-Asset-Engine)

</details>

## 繼續看

- **部落格**：[yippine.github.io](https://yippine.github.io)，Formula OS 是怎麼一個坑一個坑長出來的
- **YouTube**：[AI 大腦](https://www.youtube.com/playlist?list=PLFY1JUjbDtcI)，AI 怎麼思考、記憶、動手做事，每支約 3 分鐘
