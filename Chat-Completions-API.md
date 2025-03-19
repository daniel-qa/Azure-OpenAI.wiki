# Chat Completions API


**在 OpenAI 的 Chat Completion API 中，messages 陣列中的第一個 system 訊息主要用來指導 AI 的行為**，

而 user 訊息才是觸發 AI 回應的內容。因此，當你的 messages 內容如下時：

```
{
  "messages": [
    {"role": "system", "content": "說明生成式 AI"},
    {"role": "user", "content": "今天天氣好嗎?"}
  ]
}
```
API 會根據 user 提供的問題「今天天氣好嗎?」來產生一個回應，但 system 訊息並不會直接生成輸出。它只是設定 AI 的回答風格或限制，例如可以改為：

```
{
  "messages": [
    {"role": "system", "content": "你是一個幽默的 AI 助手"},
    {"role": "user", "content": "告訴我一個笑話"}
  ]
}
```
這樣 AI 可能會回應一個幽默的笑話。

如果你的意思是 API 沒有回應，那可能需要檢查：

是否有正確調用 OpenAI 的 API（如 https://api.openai.com/v1/chat/completions）。

是否有提供 model（例如 "model": "gpt-4"）。

是否有適當設定 temperature、max_tokens 等參數。

