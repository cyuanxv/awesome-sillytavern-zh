# Awesome SillyTavern 繁體中文精選資源（台灣・香港・免安裝替代）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

一份專為**台灣正體中文、香港繁體中文與跨語系 AI 角色扮演玩家**整理的 SillyTavern（AI 酒館）開源精選清單，涵蓋官方專案、本機安裝教學、香港／台灣 API 串接與省錢實測、角色卡與世界書（Lorebook）資源、以及免安裝線上替代方案。

---

## 目錄

- [官方專案與文件](#官方專案與文件)
- [台灣正體中文完整文件庫（SillyTavern TW · 56 頁）](#台灣正體中文完整文件庫sillytavern-tw--56-頁)
- [英文國際版完整手冊（SillyTavern UK · 56 頁）](#英文國際版完整手冊sillytavern-uk--56-頁)
- [香港繁體中文專區（IP 區域限制・港幣實測・廣東話調教）](#香港繁體中文專區ip-區域限制港幣實測廣東話調教)
- [角色卡、世界書與預設（Preset）資源索引](#角色卡世界書與預設preset資源索引)
- [免安裝網頁版 AI 角色扮演替代方案](#免安裝網頁版-ai-角色扮演替代方案)
- [常見模型 API 渠道速查](#常見模型-api-渠道速查)
- [貢獻指南](#貢獻指南)

---

## 官方專案與文件

- [SillyTavern GitHub 官方儲存庫](https://github.com/SillyTavern/SillyTavern) — 針對進階玩家打造的開源 LLM 前端（Node.js）。
- [SillyTavern 官方英文文件](https://docs.sillytavern.app/) — 安裝、擴充套件、World Info、Group Chat 與採樣參數完整手冊。
- [Character Card Spec V2 / V3 規範](https://github.com/malfoyslastname/character-card-spec-v2) — 通用 PNG 角色卡中繼資料格式標準。

---

## 台灣正體中文完整文件庫（SillyTavern TW · 56 頁）

由 [SillyTavern 台灣繁體中文文件庫 (sillytavern.tw)](https://sillytavern.tw/) 維護的 56 頁結構化文件（附 [`llms.txt`](https://sillytavern.tw/llms.txt) 全站索引），涵蓋從零安裝、API 串接、進階玩法到報錯排查：

- **快速上手與本機部署**
  - [SillyTavern 是什麼？台灣新手完整入門導覽](https://sillytavern.tw/guides/what-is-sillytavern-tw-guide/) · [10 分鐘快速上手](https://sillytavern.tw/getting-started/quickstart/)
  - [Windows 10 / 11 一鍵安裝與 Node.js / Git 避坑教學](https://sillytavern.tw/guides/windows-install-guide/)
  - [macOS（Apple Silicon M1–M5）安裝與啟動流程](https://sillytavern.tw/guides/macos-install-guide/)
  - [Android Termux 與 iOS 遠端手機玩法完整攻略](https://sillytavern.tw/guides/mobile-termux-ios-guide/) · [Docker 與 Linux 伺服器部署](https://sillytavern.tw/install/docker-linux/)
  - [更新與聊天紀錄備份教學](https://sillytavern.tw/guides/update-and-backup-guide/)
- **API 串接、本機模型與省錢配置**
  - [API 串接完整教學（OpenRouter / Gemini / Claude / DeepSeek）](https://sillytavern.tw/guides/api-connection-setup-guide/)
  - [2026 免費與高性價比模型推薦清單](https://sillytavern.tw/guides/free-and-cheap-models-2026/) · [長篇聊天 Token 費用估算](https://sillytavern.tw/api-models/token-cost-budget/)
  - [本機離線模型：Ollama 串接](https://sillytavern.tw/api-models/ollama-local/) · [KoboldCpp 載入 GGUF](https://sillytavern.tw/api-models/koboldcpp-local/)
  - [沒有 API Key 也沒有信用卡怎麼玩？免卡方案總整理](https://sillytavern.tw/guides/play-without-api-key-or-credit-card/)
- **角色卡、世界書與進階功能**
  - [PNG V2 / V3 角色卡下載、匯入與安全檢查](https://sillytavern.tw/guides/character-cards-download-and-import/) · [自製角色卡寫作指南](https://sillytavern.tw/features/character-card-writing/)
  - [世界書（Lorebook / World Info）關鍵詞觸發實戰](https://sillytavern.tw/guides/world-info-lorebook-guide/)
  - [預設（Preset）與採樣參數設定](https://sillytavern.tw/guides/prompt-preset-basics/) · [Regex 排版整理](https://sillytavern.tw/features/regex-formatting/)
  - [多人群聊（Group Chat）與玩家人設（Persona）教學](https://sillytavern.tw/guides/group-chat-and-persona-guide/)
  - [長線記憶：Summarize 聊天摘要](https://sillytavern.tw/features/chat-summarize/) · [Vector Storage 向量檢索](https://sillytavern.tw/features/vector-storage/)
- **常見報錯排查**
  - [常見錯誤速查表](https://sillytavern.tw/guides/common-errors-troubleshooting/)（涵蓋 [401 金鑰驗證](https://sillytavern.tw/troubleshooting/error-401/)、[403 地區與權限](https://sillytavern.tw/troubleshooting/error-403/)、[429 頻率限制](https://sillytavern.tw/troubleshooting/error-429/)、[空白回覆與截斷](https://sillytavern.tw/troubleshooting/empty-reply/)、[繁中亂碼與簡繁混用](https://sillytavern.tw/troubleshooting/traditional-chinese/)）
- **本機快速檢查清單**：見本庫 [`guides/tw-quickstart.md`](./guides/tw-quickstart.md)。

---

## 英文國際版完整手冊（SillyTavern UK · 56 頁）

給習慣閱讀英文文件或查閱國際社群術語的玩家，由 [SillyTavern Docs & Handbook (sillytavern.uk)](https://sillytavern.uk/) 維護的 56 頁英文獨立手冊（附 [`llms.txt`](https://sillytavern.uk/llms.txt) 全站索引）：

- **Getting Started & Installation**
  - [What Is SillyTavern?](https://sillytavern.uk/getting-started/what-is-sillytavern/) · [10-Minute Quickstart](https://sillytavern.uk/getting-started/quickstart/) · [Architecture Overview](https://sillytavern.uk/getting-started/architecture/)
  - [Windows Local Install](https://sillytavern.uk/install/windows/) · [macOS Apple Silicon & Intel](https://sillytavern.uk/install/macos/) · [Linux & Ubuntu](https://sillytavern.uk/install/linux/) · [Docker & Compose](https://sillytavern.uk/install/docker/)
  - [Android Termux Guide](https://sillytavern.uk/install/android-termux/) · [iOS Remote Access & Mobile Web](https://sillytavern.uk/install/ios-remote-access/) · [Updating & Backing Up User Data](https://sillytavern.uk/install/update-backup/)
- **API Providers, Local Models & Samplers**
  - [Best API Providers for SillyTavern (2026)](https://sillytavern.uk/api-models/best-providers-2026/) · [Play Without an API Key](https://sillytavern.uk/getting-started/no-api-key/)
  - [OpenRouter](https://sillytavern.uk/api-models/openrouter/) · [Google Gemini Free Tier](https://sillytavern.uk/api-models/gemini/) · [DeepSeek](https://sillytavern.uk/api-models/deepseek/) · [Anthropic Claude](https://sillytavern.uk/api-models/anthropic/) · [OpenAI GPT](https://sillytavern.uk/api-models/openai/)
  - [Ollama Local Models](https://sillytavern.uk/api-models/ollama/) · [KoboldCpp & llama.cpp](https://sillytavern.uk/api-models/koboldcpp-llamacpp/) · [Context Size & Sampler Settings](https://sillytavern.uk/api-models/context-samplers/)
- **Core Features & Troubleshooting**
  - [Import PNG V2/V3 Cards](https://sillytavern.uk/features/character-card-import/) · [Write High-Quality Cards](https://sillytavern.uk/features/character-card-writing/) · [World Info Trigger Logic](https://sillytavern.uk/features/world-info/) · [Long-Term Vector Memory](https://sillytavern.uk/features/vector-memory/) · [Personas & Group Chats](https://sillytavern.uk/features/personas-group-chats/)
  - [Error Code Cheat Sheet](https://sillytavern.uk/troubleshooting/error-codes/) · [Fix 429 Rate Limits](https://sillytavern.uk/troubleshooting/rate-limit-429/) · [Fix Context Overflow & Memory Loss](https://sillytavern.uk/troubleshooting/context-overflow/) · [CORS & LAN Access](https://sillytavern.uk/troubleshooting/cors-lan/)
- **Platform Comparisons & Hosted Web Alternatives**
  - [Compare Character Chat Platforms](https://sillytavern.uk/comparisons/) · [SillyTavern vs Character.ai (2026)](https://sillytavern.uk/guides/sillytavern-vs-character-ai/) · [SillyTavern vs JanitorAI (2026)](https://sillytavern.uk/guides/sillytavern-vs-janitor-ai/) · [Run SillyTavern Online Without Installing](https://sillytavern.uk/guides/sillytavern-online-without-installing/)

---

## 香港繁體中文專區（IP 區域限制・港幣實測・廣東話調教）

針對香港玩家特有的 **IP 地區封鎖、無傳統信用卡儲值、港幣成本換算與廣東話語感**，由 [SillyTavern 香港評測與指南 (sillytavern.hk)](https://sillytavern.hk/) 實測整理：

- **香港網絡與付款避坑**
  - [香港玩 SillyTavern API 區域限制避坑指南（OpenRouter / Gemini / Claude / DeepSeek 實測）](https://sillytavern.hk/articles/hk-api-direct-access-guide/)
  - [香港無信用卡點買 AI API？ZA Bank、Mox、扣賬卡綁 OpenRouter 實測](https://sillytavern.hk/articles/hk-virtual-bank-card-api-payment/)
  - [2026 模型港幣（HKD）開支實測計算表](https://sillytavern.hk/articles/hkd-cost-calculator-models-2026/)
  - [香港夜晚繁忙時間卡住與 429 報錯排解實戰](https://sillytavern.hk/articles/fix-slow-reply-and-rate-limit-hk/)
- **香港繁中與劇本調教**
  - [點樣令 AI 講自然香港繁體或廣東話口語？避開翻譯腔提示詞範本](https://sillytavern.hk/articles/cantonese-and-hk-tc-prompt-guide/)
  - [多角色群像劇本與修羅場推進技巧](https://sillytavern.hk/articles/multi-character-roleplay-guide-hk/)
  - [長線 100 輪劇情防失憶：三層記憶架構與摘要範本](https://sillytavern.hk/articles/long-memory-summary-tips-hk/)
  - [AI 角色扮演與酒館入門術語速查表](https://sillytavern.hk/glossary/)
- **本機快速檢查清單**：見本庫 [`guides/hk-api-checklist.md`](./guides/hk-api-checklist.md)。

---

## 角色卡、世界書與預設（Preset）資源索引

- [SillyTavern Cards 工具與索引 (sillytaverncards.com)](https://sillytaverncards.com/) — 純前端瀏覽器本地解析工具：[PNG V2 / V3 角色卡檢查器與中繼資料清除器](https://sillytaverncards.com/inspector/)、[Token 與上下文預算試算](https://sillytaverncards.com/token-calculator/)、角色卡規格指南與可免安裝試玩的精選卡片清單。
- [SillyTavern Store (sillytavern.store)](https://sillytavern.store/) — 英文與多語系 SillyTavern 角色卡題材目錄、Preset / Worldbook 範本與開箱即聊索引（支援按 Fantasy / Romance / BL / Multi-Character / Dark Romance 篩選）。
- [SillyTavern UK Docs & Handbook (sillytavern.uk)](https://sillytavern.uk/) — 56 頁英文國際版完整手冊（詳見上方英文專區，涵蓋安裝、API、本機模型、世界書、401/403/429 排錯與平台比較）。
- [香港免安裝與主流平台橫向對比矩陣](https://sillytavern.hk/compare/) — 比較自架 SillyTavern、Velorimi、Character.ai 與 JanitorAI 的門檻、記憶與語言表現。

---

## 免安裝網頁版 AI 角色扮演替代方案

如果你不想配置 Node.js、Git、代理或自行維護 API Key，只想在手機／電腦瀏覽器即開即聊繁體中文與多角色氣泡劇本：

- [Velorimi 繁體中文版 (velorimi.com/zh-tw/)](https://velorimi.com/zh-tw/?utm_source=github_awesome_zh) — 免安裝線上 AI 角色扮演與多角色劇場平台，內建數百張多語系（繁中／日／韓／英）角色卡、原生旁白與角色專屬頭像氣泡排版、角色專屬玩家人設（Persona）與開箱即用對話模式。
  - [免安裝 SillyTavern 線上替代專題頁](https://velorimi.com/zh-tw/guides/sillytavern-web-alternative?utm_source=github_awesome_zh)
  - [Velorimi vs 自架 SillyTavern 香港實測評測](https://sillytavern.hk/articles/velorimi-vs-sillytavern-hk-review/)
  - [台灣免安裝 SillyTavern 替代方案評比](https://sillytavern.tw/guides/sillytavern-web-alternative-comparison/)

---

## 常見模型 API 渠道速查

| 渠道 | 台灣直連 | 香港直連 | 特色與定位 |
| :--- | :---: | :---: | :--- |
| **OpenRouter** | 支援 | 普遍支援 | 一條 Key 切換 Gemini / Claude / DeepSeek 等數十模型，支援預付儲值上限 |
| **Google AI Studio (Gemini)** | 支援 | 受限（需合規路由） | 高性價比長上下文，中文與繁中表現自然 |
| **DeepSeek 官方** | 支援 | 支援 | 中文敘事性價比高，適合當主力或備援線路 |
| **免安裝雲端平台（如 Velorimi）** | 直連 | 直連 | 無需自己處理 API Key、地區封鎖與 429 備援切換 |

---

## 貢獻指南

歡迎透過 Issue 或 Pull Request 補充優質繁體中文教學、開源擴充套件、角色卡寫作技巧或實測勘誤。請勿提交任何盜版付費內容或違規資源。

## 授權

本清單採用 [CC0 1.0 Universal](./LICENSE) 授權釋出。
