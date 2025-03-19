# Chat Completions API 和  AI 助手 (Assistants API)


**Responses API** 會取代 Assistants API

另外，OpenAI还希望从基本原则出发，为这些工具设计最佳的API。

2023年推出的Chat Completions和GPT-3.5 Turbo中，所有的API交互都仅限于文本输入和输出。

此后，OpenAI又引入了多模态功能，包括图像、音频。




***


 主要功能   | 聊天完成 (Chat Completions) | AI 助手 (Assistants API) |
|------------|----------------------------|--------------------------|
| **用途**   | 生成基於對話的 AI 回應       | 提供更複雜、可持續的 AI 助手 |
| **交互方式** | 單次請求獲取回應（stateless） | 可管理多輪對話，具有持久性（stateful） |
| **記憶功能** | 需手動傳遞完整對話歷史       | 內建「執行緒」，可記住上下文 |
| **工具使用** | 需自行處理額外功能（如函數調用） | 原生支持工具（如代碼解釋器、文件處理） |
| **適合場景** | **快速生成對話回應，如即時聊天** | 需要**長期對話**、上下文管理或更複雜任務的 AI 助手 。 <br>客戶服務助手、知識庫檢索、**自動化工作流程**等 |
| **模型調用方法** | `client.chat.completions.create` (直接與模型對話)       | `client.beta.threads.create_and_run` (透過 Assistant 互動)      |
| **API 金鑰/端點配置** | 硬編碼 (不安全) 或環境變數                          | 環境變數 (安全), .env                                    