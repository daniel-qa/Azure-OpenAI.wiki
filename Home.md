# Azure OpenAI 

[#](https://learn.microsoft.com/zh-tw/azure/ai-services/openai/)

```
using Azure.AI.OpenAI;
using Azure;

const string endpoint = "https://aclassopenai.openai.azure.com/";
const string key = "6bxxxxxxxxxxxxxxxxxxxxxxx36";
const string deploymentName = "gpt-4o-mini";

var client = new OpenAIClient(
    new Uri(endpoint),
    new AzureKeyCredential(key)
);

var chatCompletionsOptions = new ChatCompletionsOptions
{
    DeploymentName = deploymentName,
    Messages =
    {
        new ChatRequestSystemMessage("你是有帮助的AI助手"), // 系统角色设定
        new ChatRequestUserMessage("解释量子力学基础") // 用户输入
    },
    Temperature = 0.7f,
    MaxTokens = 800,
    NucleusSamplingFactor = 0.95f
};

Response<ChatCompletions> response = await client.GetChatCompletionsAsync(chatCompletionsOptions);
ChatResponseMessage result = response.Value.Choices[0].Message;
Console.WriteLine(result.Content);

Console.WriteLine("Finish");
```




