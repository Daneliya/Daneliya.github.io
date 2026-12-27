---
url: /AIGC/AI应用开发/03.SpringAI/01.第一阶段：基础准备与概念入门/3_第3章_SpringAI入门.md
---

# 第 3 章：Spring AI 入门

## 学习目标

学完本章后，你将能够：

* 理解 Spring AI 项目的定位和作用
* 掌握 Spring AI 的核心功能和组件架构
* 了解主流 AI 模型提供商及其特点
* 明确 Spring AI 的工作流程
* 区分不同类型的 AI 模型及其适用场景
* 准备 Spring AI 开发环境
* 使用 Spring Initializr 创建 Spring AI 项目

Spring AI 是 Spring 生态系统中的新成员，它让 Java 开发者能够轻松地将 AI 能力集成到应用中。无需深厚的 AI 专业知识，也能构建智能应用。本章将帮助你迈出使用 Spring AI 的第一步。

## 3.1 Spring AI 是什么？解决什么问题？

Spring AI 是 Spring 团队推出的一个项目，旨在简化 AI 功能在 Spring 应用中的集成。它提供了一个统一的抽象层，使得开发者可以轻松地使用各种 AI 服务和模型，而无需关注底层实现细节。

### Spring AI 的定位与愿景

Spring AI 的核心理念是："使 AI 功能的整合变得简单且可访问，就像 Spring 框架为 Java 开发做的那样"。它不是要创建新的 AI 模型或算法，而是提供一种简单的方式来使用现有的 AI 技术。

Spring AI 框架主要解决了以下问题：

1. **复杂性封装**：隐藏与 AI 服务交互的复杂性，提供简洁的 API。
2. **统一接口**：为不同的 AI 提供商（如 OpenAI、Anthropic、本地模型等）提供统一的接口。
3. **技术整合**：将 AI 功能与 Spring 生态系统无缝集成。
4. **降低门槛**：使企业级开发者能够轻松采用 AI 技术。

```java
// 传统方式：直接调用特定 AI 提供商 API
OpenAiClient openAiClient = new OpenAiClient(apiKey);
CompletionResponse response = openAiClient.createCompletion("Tell me about Spring");

// Spring AI 方式：统一抽象接口
OpenAiChatModel chatModel = OpenAiChatModel.builder().openAiApi(OpenAiApi.builder().apiKey(apiKey).build()).build();
ChatClient chatClient = ChatClient.builder(chatModel).build();
String response = chatClient.prompt().user("Tell me about Spring").call().content();
// 可以轻松切换到其他提供商
// AnthropicChatModel anthropicModel = AnthropicChatModel.builder().apiKey(apiKey).build();
// ChatClient chatClient = ChatClient.builder(anthropicModel).build();
```

## 3.2 Spring AI 的核心功能与组件

Spring AI 提供了一套全面的组件和抽象，因此在 Spring 应用中使用 AI 功能非常简单。下面是 Spring AI 的主要组件：

### 模型抽象层

Spring AI 定义了统一的接口来访问不同的 AI 模型：

* **ChatClient**：用于与聊天模型交互，如 GPT、Claude 等。
* **EmbeddingClient**：用于生成文本嵌入向量。
* **ImageClient**：用于图像生成和处理。

```java
@Service
public class AIAssistantService {
    private final ChatClient chatClient;
    
    public AIAssistantService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String getAnswer(String question) {
        return chatClient.prompt().user(question).call().content();
    }
}
```

### 提示词管理

Spring AI 提供了强大的提示词管理功能：

* **PromptTemplate**：用于创建动态提示词模板。
* **SystemPromptTemplate**：专门用于系统消息的模板。
* **UserPromptTemplate**：用于用户消息的模板。

## 3.3 常见 AI 模型提供商介绍

Spring AI 支持多种 AI 模型提供商，每个提供商都有各自的特点和优势。下面是几个主要提供商的介绍：

### OpenAI

OpenAI 是最知名的 AI 模型提供商之一，提供了 GPT 系列模型。

**特点：**

* 强大的通用能力
* 丰富的 API 功能
* 支持文本生成、聊天、嵌入和图像生成

**Spring AI 中的使用：**

```java
@Bean
public ChatClient openAiChatClient(OpenAiChatModel chatModel) {
    return ChatClient.builder(chatModel).build();
}

@Bean
public OpenAiChatModel openAiChatModel(@Value("${spring.ai.openai.api-key}") String apiKey) {
    return OpenAiChatModel.builder()
        .apiKey(apiKey)
        .model("gpt-3.5-turbo")
        .build();
}
```

### Anthropic

Anthropic 提供的 Claude 模型以安全性和长上下文窗口著称。

**特点：**

* 擅长遵循复杂指令
* 更长的上下文窗口
* 对安全性和减少有害输出有特别关注

### Ollama

Ollama 让你能够在本地运行开源的大型语言模型，无需依赖云服务。

**特点：**

* 可在本地部署运行
* 支持多种开源模型（如 Llama、Mistral 等）
* 不产生 API 费用
* 适合对数据隐私有高要求的场景

### 其他支持的提供商

Spring AI 还支持或计划支持其他多种提供商：

* **Azure OpenAI**：微软的企业级 OpenAI 服务
* **Hugging Face**：开源模型社区
* **Google Vertex AI**：Google 的 AI 云服务
* **本地 Transformers 模型**：直接在应用中运行小型模型
* **AWS Bedrock**：亚马逊的 AI 基础模型服务

## 3.4 Spring AI 的工作流程

Spring AI 的工作流程可以简化为以下几个关键步骤：

1. **配置 AI 客户端**：设置必要的认证信息和选项。
2. **准备提示词**：构建用于 AI 模型的提示词。
3. **调用 AI 服务**：发送提示词并获取响应。
4. **处理响应**：解析和使用 AI 生成的内容。

### 代码示例：完整工作流程

以下是一个完整的工作流程示例：

```java
@RestController
@RequestMapping("/api/assistant")
public class AssistantController {
    private final ChatClient chatClient;
    
    public AssistantController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    @PostMapping("/chat")
    public ResponseEntity<Map<String, String>> chat(@RequestBody Map<String, String> request) {
        // 1. 提取用户输入
        String userMessage = request.get("message");

        // 2. 调用 AI 服务并处理响应
        String answer = chatClient.prompt()
                .system("你是编程导航的专业助手，专门帮助用户解决编程相关问题。请提供准确、实用的建议。")
                .user(String.format("请回答这个编程问题：%s", userMessage))
                .call()
                .content();

        // 3. 返回结果
        Map<String, String> responseBody = new HashMap<>();
        responseBody.put("response", answer);
        return ResponseEntity.ok(responseBody);
    }
}
```

## 3.5 不同类型的 AI 模型与适用场景

Spring AI 支持多种类型的 AI 模型，每种模型都有其适用的场景。了解这些差异对于选择合适的模型非常重要。

### 大型语言模型（LLM）

这是最常用的模型类型，主要用于文本生成和理解。

**适用场景：**

* 客户服务聊天机器人
* 内容生成（文章、描述、电子邮件等）
* 代码辅助和生成
* 知识问答系统

### 嵌入模型

用于将文本转换为数值向量，主要用于相似性搜索和信息检索。

**适用场景：**

* 语义搜索
* 文档检索
* 推荐系统
* 数据聚类和分类

### 多模态模型

这类模型能够处理多种类型的输入（如文本、图像、音频等）。

**适用场景：**

* 图像描述和分析
* 文本到图像生成
* 视觉问答系统
* 多媒体内容理解

## 3.6 开发环境准备与工具选择

在开始使用 Spring AI 之前，需要准备好开发环境并选择合适的工具。

### 基础开发环境

1. **Java 开发工具包**：
   * JDK 17 或更高版本（Spring AI 需要 Java 17+）
   * 设置 JAVA\_HOME 环境变量
2. **集成开发环境**：
   * IntelliJ IDEA（推荐，提供良好的 Spring 支持）
   * Eclipse 或 VS Code 也可以
3. **构建工具**：
   * Maven（推荐）或 Gradle

### Spring AI 相关配置

1. **API 密钥**：
   * 根据选择的 AI 提供商注册并获取 API 密钥
   * OpenAI：<https://platform.openai.com/>
   * Anthropic：<https://www.anthropic.com/product>
   * Azure OpenAI：通过 Azure 门户
2. **开发时注意事项**：
   * 不要将 API 密钥硬编码在代码中
   * 使用环境变量或配置服务存储密钥
   * 设置适当的请求速率限制，避免超出配额

```java
// 正确做法
@Bean
public ChatClient chatClient(OpenAiChatModel chatModel) {
    return ChatClient.builder(chatModel).build();
}

@Bean
public OpenAiChatModel openAiChatModel(@Value("${openai.api-key}") String apiKey) {
    return OpenAiChatModel.builder().apiKey(apiKey).build();
}
```

### 本地开发工具选择

1. **Ollama**：
   * 用于本地运行开源模型
   * 安装简单：`brew install ollama`（macOS）
   * 支持多种模型：Llama、Mistral、Falcon 等
   * 适合开发和测试阶段使用

```bash
# 安装 Ollama 并下载模型
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3

# 运行服务
ollama serve
```

## 3.7 动手练习：使用 Spring Initializr 创建 Spring AI 项目

通过实际操作，我们将创建一个基础的 Spring AI 项目，并验证配置是否正确。

### 步骤 1：使用 Spring Initializr 创建项目

1. 打开 [Spring Initializr](https://start.spring.io/)
2. 填写项目信息：
   * Project: Maven
   * Language: Java
   * Spring Boot: 3.2.x 或最新版本
   * Group: com.example
   * Artifact: spring-ai-demo
   * Name: spring-ai-demo
   * Package name: com.example.springaidemo
   * Java: 17 或更高版本
3. 添加以下依赖：
   * Spring Web
   * Spring AI (如果在列表中)
   * Lombok (可选，但推荐)
4. 点击"GENERATE"下载项目压缩包

### 步骤 2：添加 Spring AI 依赖

如果 Spring Initializr 没有提供 Spring AI 依赖，手动将其添加到 `pom.xml`：

```xml
<dependencies>
    <!-- 现有依赖 -->
    
    <!-- Spring AI -->
           <dependency>
            <groupId>org.springframework.ai</groupId>

            <artifactId>spring-ai-starter-model-openai</artifactId>

            <version>1.0.0</version>

        </dependency>

</dependencies>

```

### 步骤 3：创建 AI 服务

创建一个简单的 AI 服务类：

```java
@Service
public class AIAssistantService {

    private final ChatClient chatClient;
    
    @Autowired
    public AIAssistantService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String askQuestion(String question) {
        return chatClient.prompt()
            .system("你是编程导航的助手，擅长回答编程相关问题。")
            .user(question)
            .call()
            .content();
    }
}
```

### 练习题

#### 练习 1：创建一个简单的 AI 问答服务

扩展我们的示例项目，添加一个专门用于编程问题的 AI 助手服务。

```java
@Service
public class ProgrammingAssistantService {
    private final ChatClient chatClient;
    
    public ProgrammingAssistantService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String getCodeExample(String language, String task) {
        String systemMessage = String.format(
            "你是一位 %s 编程专家，请提供简洁但完整的代码示例。遵循最佳实践，并添加适量注释解释关键逻辑。",
            language
        );
        
        String userMessage = String.format("请用 %s 实现以下功能：%s", language, task);
        
        return chatClient.prompt()
            .system(systemMessage)
            .user(userMessage)
            .call()
            .content();
    }
}
```

> 引用来源：[Spring AI 教程 - 第 3 章：Spring AI 入门](https://www.codefather.cn/course/1952312570341150722/section/1952312570420842498)\
> 本站为个人知识库，仅供学习使用，不作商业用途；版权归原作者所有，如有侵权请联系删除。
