# 香港玩家 SillyTavern API 與防坑檢查清單

1. **避開香港 IP 地區封鎖**：
   - OpenAI、Anthropic（Claude）及 Google AI Studio 官方直連對香港 IP 設限，建議優先經 OpenRouter 或直連支援香港嘅 DeepSeek，詳見 [香港 API 區域限制實測](https://sillytavern.hk/articles/hk-api-direct-access-guide/)。
2. **無傳統信用卡儲值方案**：
   - 可使用 ZA Bank / Mox 等香港虛擬銀行扣賬卡做一次性預付儲值並關閉自動增值，實測對照見 [香港虛擬銀行卡買 API 指南](https://sillytavern.hk/articles/hk-virtual-bank-card-api-payment/)。
3. **夜晚 21:00–01:00 避開卡頓與 429**：
   - 準備主力＋備援兩套模型預設，並控制 Context 長度，排障步驟見 [解決卡頓與 429 報錯實戰](https://sillytavern.hk/articles/fix-slow-reply-and-rate-limit-hk/)。
4. **想零設定香港直連開聊**：
   - 可先看 [香港平台橫向對比](https://sillytavern.hk/compare/)，或直接於 [Velorimi 繁中版](https://velorimi.com/zh-tw/?utm_source=github_awesome_zh) 免費試聊。
