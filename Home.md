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


[# overview](https://learn.microsoft.com/zh-tw/azure/ai-services/openai/overview)

[# Assistants API (Preview) runs reference](https://learn.microsoft.com/zh-tw/azure/ai-services/openai/assistants-reference-runs?tabs=python#create-thread-and-run)

* [Azure OpenAI 紹介](https://github.com/daniel-qa/Azure-OpenAI/wiki/Azure-OpenAI-%E7%B4%B9%E4%BB%8B)

* [**如何使用 Azure OpenAI 的 key**](https://github.com/daniel-qa/Azure-OpenAI/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-Azure-OpenAI-%E7%9A%84-key)



