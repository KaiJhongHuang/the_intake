# AI工作流日報 — 2026-12-28
> 涵蓋範圍：2026-12-27 06:00 ~ 2026-12-28 06:00 (TST)

> 📌 Claude 摘要：週末假期極靜，新發布幾乎停滯。Things 3.26 MCP整合持續獲大量報導，Claude與ChatGPT可直接管理待辦事項；Willison連結Alex Chan脫離GitHub改用靜態託管引發開發者自主權討論；Google SpannerCG獨立測試結果喜憂參半；HN出現美國AI模型下載身分驗證法案討論。

## 🧠 Prompt 技巧 & 使用心得

[1] **Willison連結靜態Git託管文**：12/27轉發Alex Chan將公開專案從GitHub遷至靜態站點，以Git唯讀HTTP協定提供clone。([來源](https://simonwillison.net/2026/Dec/27/git-repos-static/))

[2] **SpannerCG獨立測試喜憂參半**：Medium實測Google SpannerCG對adk-python repo，圖查詢與grep消耗token相近，優勢僅在呼叫鏈問題。([來源](https://levelup.gitconnected.com/googles-spannercg-didn-t-keep-claude-off-the-wrong-code-path-0e62ba02ee46))

## 🔧 工作流整合案例

[3] **Things 3.26 MCP公測上線**：Mac本機伺服器可讀寫待辦，雲端伺服器僅可新增，支援Claude、ChatGPT、Grok。([來源](https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/))

[4] **Oxium MCP行動自動化**：Rust開源框架內建MCP伺服器，支援Android/iOS，10工具可供AI代理操控手機App。([來源](https://dev.to/mstieblov/oxium-open-source-rust-powered-mobile-automation-framework-9gc))

[5] **Claude Code v2.1.358聖誕小修**：12/24釋出，修正Windows Git Bash下auto mode對rm指令的檢查行為。([來源](https://www.havoptic.com/r/claude-code-2.1.358))

## 🛠️ 新工具 & 套件

[6] **Google Flow Agent早期預覽**：單一對話生成60秒多鏡頭影片含旁白與配樂，限AI Ultra訂閱者桌面使用。([來源](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/))

[7] **Second Brain for AI 4.2**：開源記憶層，讓Claude/ChatGPT/Cursor跨session保留語意記憶，部署於Cloudflare Workers。([來源](https://www.producthunt.com/posts/second-brain-for-ai))

[8] **GitHub趨勢12/27**：hermes-agent穩居276K星；Agent-Reach單日+1897星達125K；Moltskin-Browser反偵測瀏覽器+370星。([來源](https://startupcorners.com/digest/devtools-digest-2026-12-27))

## 💬 社群熱門討論

[9] **HN：美法案擬要求下載AI模型驗證身分**：TRACE Act要求平台對特定國家模型實施KYC，開源陣營強烈反對。([來源](https://thenextweb.com/news/open-source-ai-coalition-congress-trace-act-hugging-face))

[10] **HN持續辯論Anthropic opt-out與RL**：隱私政策是否允許將opt-out對話轉為RL環境，Anthropic尚未正式回應。([來源](https://groundtruth.day/news/anthropic-privacy-policy-opt-out-rl-environment-question-unanswered.html))

[11] **ANT週末休市收$157.05**：12/24收盤價，盤後$157.86，52週區間$73.85–$161.87，市值約$2.15T。([來源](https://finance.yahoo.com/quote/ANT/))
