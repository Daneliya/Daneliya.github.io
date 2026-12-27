---
url: /AIGC/AI应用开发/03.SpringAI/02.第二阶段：基础功能实现/5_第5章_第一个SpringAI应用.md
---

# 第 5 章：第一个 Spring AI 应用

## 学习目标

学完本章后，你将能够：

* 理解 Spring AI 项目的基本结构
* 掌握应用配置文件的设置方法
* 熟悉 ChatClient 接口的使用
* 创建控制器处理 AI 相关的 HTTP 请求
* 实现简单的文本生成功能
* 处理 AI 调用中的常见错误
* 构建一个完整的 AI 问答应用

完成基础环境搭建后，是时候创建我们的第一个 Spring AI 应用了。本章将带你一步步构建一个简单但功能完整的 AI 问答应用，通过实践来掌握 Spring AI 的基本使用方法。

## 5.1 Spring AI 项目结构详解

Spring AI 项目遵循标准的 Spring Boot 项目结构，同时包含一些特定于 AI 功能的组件。让我们首先了解一个典型的 Spring AI 项目结构。

### 基本目录结构

```plain
my-spring-ai-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/myapp/
│   │   │       ├── MySpringAiApplication.java     # 主应用类
│   │   │       ├── config/                        # 配置类
│   │   │       │   └── AiConfig.java              # AI 相关配置
│   │   │       ├── controller/                    # 控制器
│   │   │       │   └── ChatController.java        # 处理聊天请求
│   │   │       ├── service/                       # 服务层
│   │   │       │   └── AiService.java             # AI 服务
│   │   │       ├── model/                         # 数据模型
│   │   │       │   ├── ChatRequest.java           # 请求模型
│   │   │       │   └── ChatResponse.java          # 响应模型
│   │   │       └── exception/                     # 异常处理
│   │   │           └── AiServiceException.java    # AI 服务异常
│   │   └── resources/
│   │       ├── application.properties             # 应用配置
│   │       └── static/                            # 静态资源
│   └── test/                                      # 测试代码
└── pom.xml                                        # Maven 配置
```

### 核心组件说明

1. **主应用类**：标准的 Spring Boot 应用入口，使用 `@SpringBootApplication` 注解。

```java
@SpringBootApplication
public class MySpringAiApplication {
    public static void main(String[] args) {
        SpringApplication.run(MySpringAiApplication.class, args);
    }
}
```

2. **AI 配置类**：配置 AI 客户端和相关设置。

```java
@Configuration
public class AiConfig {
    
    @Bean
    public ChatClient openAiChatClient(OpenAiChatModel chatModel) {
        return ChatClient.builder(chatModel)
            .build();
    }
}
```

3. **AI 服务类**：封装 AI 功能逻辑。

```java
@Service
public class AiService {
    
    private final ChatClient chatClient;
    
    public AiService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String generateResponse(String prompt) {
        return chatClient.prompt().user(prompt).call().content();
    }
}
```

4. **控制器**：提供 HTTP 接口。

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {
    
    private final AiService aiService;
    
    public ChatController(AiService aiService) {
        this.aiService = aiService;
    }
    
    @PostMapping
    public ChatResponse chat(@RequestBody ChatRequest request) {
        String response = aiService.generateResponse(request.getMessage());
        return new ChatResponse(response);
    }
}
```

## 5.2 配置文件(application.properties)设置

Spring AI 的配置主要通过 `application.properties` 或 `application.yml` 文件进行管理。以下是一些常用的配置项：

### 基本配置

```properties
# 应用基本配置
server.port=8080
spring.application.name=spring-ai-demo

# OpenAI 配置
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-3.5-turbo
spring.ai.openai.chat.temperature=0.7
spring.ai.openai.chat.top-p=1.0
spring.ai.openai.chat.max-tokens=2000

# 超时设置
spring.ai.timeout.connect=60000
spring.ai.timeout.read=60000
```

### 使用 YAML 格式的配置

许多开发者喜欢使用 YAML 格式的配置文件，因为它更加清晰和层次化：

```yaml
server:
  port: 8080

spring:
  application:
    name: spring-ai-demo
  
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat:
        model: gpt-3.5-turbo
        temperature: 0.7
        top-p: 1.0
        max-tokens: 2000
    
    timeout:
      connect: 60000
      read: 60000
```

### 多环境配置

在实际开发中，通常需要为不同环境（开发、测试、生产）提供不同的配置：

```properties
# 开发环境配置 (application-dev.properties)
spring.ai.openai.chat.model=gpt-3.5-turbo
spring.ai.logging.enabled=true

# 生产环境配置 (application-prod.properties)
spring.ai.openai.chat.model=gpt-4
spring.ai.logging.enabled=false
```

然后在主配置文件中指定当前激活的配置文件：

```properties
spring.profiles.active=dev
```

## 5.3 创建控制器处理 HTTP 请求

在 Web 应用中，我们需要创建控制器来处理前端或其他服务发送的 HTTP 请求。以下是一个完整的 AI 聊天控制器示例：

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {
    
    private final AiService aiService;
    
    public ChatController(AiService aiService) {
        this.aiService = aiService;
    }
    
    @PostMapping
    public ResponseEntity<ChatResponse> chat(@RequestBody ChatRequest request) {
        try {
            String response = aiService.generateResponse(request.getMessage());
            ChatResponse chatResponse = new ChatResponse(response);
            return ResponseEntity.ok(chatResponse);
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ChatResponse("处理请求时出错：" + e.getMessage()));
        }
    }
    
    @PostMapping("/stream")
    public SseEmitter streamChat(@RequestBody ChatRequest request) {
        SseEmitter emitter = new SseEmitter(300000L); // 5分钟超时
        
        try {
            aiService.streamResponse(request.getMessage(), emitter);
        } catch (Exception e) {
            emitter.completeWithError(e);
        }
        
        return emitter;
    }
}

// 请求和响应模型
public class ChatRequest {
    private String message;
    
    // getters, setters, constructors
}

public class ChatResponse {
    private String content;
    private LocalDateTime timestamp;
    
    public ChatResponse(String content) {
        this.content = content;
        this.timestamp = LocalDateTime.now();
    }
    
    // getters, setters
}
```

### 流式响应处理

对于流式响应，服务层需要相应的实现：

```java
@Service
public class AiService {
    
    private final ChatClient chatClient;
    
    // ... 其他代码 ...
    
    public void streamResponse(String prompt, SseEmitter emitter) {
        Prompt chatPrompt = new Prompt(new UserMessage(prompt));
        
        chatClient.stream(chatPrompt)
            .subscribe(
                // 处理每个响应块
                chunk -> {
                    try {
                        String content = chunk.getResult().getOutput().getContent();
                        if (content != null && !content.isEmpty()) {
                            emitter.send(SseEmitter.event().data(content));
                        }
                    } catch (IOException e) {
                        emitter.completeWithError(e);
                    }
                },
                // 处理错误
                error -> emitter.completeWithError(error),
                // 处理完成
                () -> emitter.complete()
            );
    }
}
```

## 5.4 实现简单的文本生成功能

现在我们实现一些具体的文本生成功能。

### 1. 内容摘要生成器

```java
@Service
public class SummaryService {
    
    private final ChatClient chatClient;
    
    public SummaryService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String summarizeText(String text, int maxWords) {
        String prompt = String.format(
            "请将以下文本总结为不超过 %d 个字的摘要：\n\n%s",
            maxWords, text
        );
        
        return chatClient.prompt().user(prompt).call().content();
    }
}
```

### 2. 代码解释器

````java
@Service
public class CodeExplainerService {
    
    private final ChatClient chatClient;
    
    public CodeExplainerService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String explainCode(String code, String language) {
        String systemPrompt = "你是代码小抄的代码解释专家，请详细解释以下代码的功能和关键部分";
        
        return chatClient.prompt()
            .system(systemPrompt)
            .user(String.format("```%s\n%s\n```", language, code))
            .call()
            .content();
    }
}
````

### 3. 个性化邮件生成器

```java
@Service
public class EmailGeneratorService {
    
    private final ChatClient chatClient;
    
    public EmailGeneratorService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String generateEmail(String recipient, String subject, String keyPoints, String tone) {
        String prompt = String.format(
            "请生成一封发给%s的邮件，主题是"%s"。\n" +
            "需要包含的要点：%s\n" +
            "语气风格：%s",
            recipient, subject, keyPoints, tone
        );
        
        return chatClient.prompt().user(prompt).call().content();
    }
}
```

## 5.5 错误处理与异常管理

与 AI 服务交互时，可能会遇到各种错误，如 API 限制、超时、响应解析错误等。

### 定义自定义异常

```java
// 基础 AI 服务异常
public class AiServiceException extends RuntimeException {
    
    public AiServiceException(String message) {
        super(message);
    }
    
    public AiServiceException(String message, Throwable cause) {
        super(message, cause);
    }
}

// 具体异常类型
public class AiTokenLimitExceededException extends AiServiceException {
    
    public AiTokenLimitExceededException(String message) {
        super(message);
    }
}

public class AiTimeoutException extends AiServiceException {
    
    public AiTimeoutException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 异常处理服务

```java
@Service
public class AiService {
    
    private final ChatClient chatClient;
    private final int maxRetries;
    
    public AiService(ChatClient chatClient, @Value("${ai.max-retries:3}") int maxRetries) {
        this.chatClient = chatClient;
        this.maxRetries = maxRetries;
    }
    
    public String generateResponseWithRetry(String prompt) {
        int attempts = 0;
        
        while (attempts < maxRetries) {
            try {
                return chatClient.prompt().user(prompt).call().content();
            } catch (Exception e) {
                attempts++;
                
                // 如果是最后一次尝试，抛出异常
                if (attempts >= maxRetries) {
                    if (e instanceof ResourceAccessException) {
                        throw new AiTimeoutException("AI 服务请求超时", e);
                    } else {
                        throw new AiServiceException("调用 AI 服务失败", e);
                    }
                }
                
                // 否则等待后重试
                try {
                    Thread.sleep(1000 * attempts); // 指数退避
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new AiServiceException("重试过程被中断", ie);
                }
            }
        }
        
        throw new AiServiceException("超过最大重试次数");
    }
}
```

### 全局异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    private static final Logger logger = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    
    @ExceptionHandler(AiServiceException.class)
    public ResponseEntity<ErrorResponse> handleAiServiceException(AiServiceException e) {
        logger.error("AI 服务异常", e);
        
        ErrorResponse errorResponse = new ErrorResponse(
            "AI_SERVICE_ERROR",
            e.getMessage()
        );
        
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(errorResponse);
    }
    
    @ExceptionHandler(AiTokenLimitExceededException.class)
    public ResponseEntity<ErrorResponse> handleTokenLimitException(AiTokenLimitExceededException e) {
        logger.error("令牌限制异常", e);
        
        ErrorResponse errorResponse = new ErrorResponse(
            "TOKEN_LIMIT_EXCEEDED",
            "输入内容过长，请缩短后重试"
        );
        
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errorResponse);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception e) {
        logger.error("未处理的异常", e);
        
        ErrorResponse errorResponse = new ErrorResponse(
            "INTERNAL_SERVER_ERROR",
            "服务器内部错误"
        );
        
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(errorResponse);
    }
}

// 错误响应模型
public class ErrorResponse {
    private String code;
    private String message;
    private LocalDateTime timestamp = LocalDateTime.now();
    
    public ErrorResponse(String code, String message) {
        this.code = code;
        this.message = message;
    }
    
    // getters, setters
}
```

## 5.6 项目实战：构建一个 AI 问答应用

我们将本章所学内容整合起来，构建一个完整的 AI 问答应用。

### 步骤 1：创建项目

使用 Spring Initializr 创建一个新项目，包含以下依赖：

* Spring Web
* Spring AI OpenAI
* Lombok

### 步骤 2：配置应用

在 `application.properties` 中添加配置：

```properties
server.port=8080
spring.application.name=面试鸭-AI助手

# OpenAI 配置
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.model=gpt-3.5-turbo
spring.ai.openai.chat.temperature=0.7
spring.ai.openai.chat.max-tokens=1500

# 会话设置
app.chat.history-size=10
```

### 步骤 3：创建数据模型

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Message {
    private String role; // "user" 或 "assistant"
    private String content;
    private LocalDateTime timestamp = LocalDateTime.now();
}

@Data
@NoArgsConstructor
@AllArgsConstructor
public class ChatRequest {
    private String message;
    private String sessionId;
}

@Data
@NoArgsConstructor
@AllArgsConstructor
public class ChatResponse {
    private String message;
    private List<Message> history;
    private LocalDateTime timestamp = LocalDateTime.now();
}
```

### 步骤 4：实现会话管理服务

```java
@Service
public class ChatSessionService {
    
    @Value("${app.chat.history-size:10}")
    private int historySize;
    
    // 使用内存存储会话（生产环境应使用持久化存储）
    private final Map<String, List<Message>> chatSessions = new ConcurrentHashMap<>();
    
    public List<Message> getSessionHistory(String sessionId) {
        return chatSessions.getOrDefault(sessionId, new ArrayList<>());
    }
    
    public void addMessage(String sessionId, Message message) {
        List<Message> history = chatSessions.computeIfAbsent(
            sessionId, k -> new ArrayList<>()
        );
        
        history.add(message);
        
        // 限制历史记录大小
        if (history.size() > historySize * 2) { // 保留用户和助手消息对
            history = history.subList(history.size() - historySize * 2, history.size());
            chatSessions.put(sessionId, history);
        }
    }
    
    public String createNewSession() {
        String sessionId = UUID.randomUUID().toString();
        chatSessions.put(sessionId, new ArrayList<>());
        return sessionId;
    }
}
```

### 步骤 5：实现 AI 服务

```java
@Service
public class MianshiyaAiService {
    
    private final ChatClient chatClient;
    private final ChatSessionService sessionService;
    
    public MianshiyaAiService(ChatClient chatClient, ChatSessionService sessionService) {
        this.chatClient = chatClient;
        this.sessionService = sessionService;
    }
    
    public ChatResponse processChat(ChatRequest request) {
        // 获取会话 ID，如果为空则创建新会话
        String sessionId = request.getSessionId();
        if (sessionId == null || sessionId.isEmpty()) {
            sessionId = sessionService.createNewSession();
        }
        
        // 保存用户消息
        Message userMessage = new Message("user", request.getMessage());
        sessionService.addMessage(sessionId, userMessage);
        
        // 构建提示，包含历史记录
        List<Message> history = sessionService.getSessionHistory(sessionId);
        
        // 调用 AI 获取回答
        String aiResponse = chatClient.prompt()
            .system("你是面试鸭平台的智能助手，专长于回答编程和求职相关的问题。给出准确、简洁且有帮助的回答，必要时提供代码示例。")
            .user(request.getMessage())
            .call()
            .content();
        
        // 保存 AI 回答
        Message assistantMessage = new Message("assistant", aiResponse);
        sessionService.addMessage(sessionId, assistantMessage);
        
        // 构建并返回响应
        return new ChatResponse(
            aiResponse,
            sessionService.getSessionHistory(sessionId),
            LocalDateTime.now()
        );
    }
    
    private List<AbstractMessage> buildMessages(String sessionId) {
        List<Message> history = sessionService.getSessionHistory(sessionId);
        List<AbstractMessage> messages = new ArrayList<>();
        
        // 添加系统消息
        messages.add(new SystemMessage(
            "你是面试鸭平台的智能助手，专长于回答编程和求职相关的问题。" +
            "给出准确、简洁且有帮助的回答，必要时提供代码示例。"
        ));
        
        // 添加历史消息（最近的几条）
        int startIndex = Math.max(0, history.size() - 6); // 最多保留3轮对话
        for (int i = startIndex; i < history.size(); i++) {
            Message msg = history.get(i);
            if ("user".equals(msg.getRole())) {
                messages.add(new UserMessage(msg.getContent()));
            } else if ("assistant".equals(msg.getRole())) {
                messages.add(new AssistantMessage(msg.getContent()));
            }
        }
        
        return messages;
    }
}
```

### 步骤 6：实现接口

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {
    
    private final MianshiyaAiService aiService;
    
    public ChatController(MianshiyaAiService aiService) {
        this.aiService = aiService;
    }
    
    @PostMapping
    public ResponseEntity<ChatResponse> chat(@RequestBody ChatRequest request) {
        ChatResponse response = aiService.processChat(request);
        return ResponseEntity.ok(response);
    }
}
```

### 步骤 7：创建简单的前端页面（可选）

在 `src/main/resources/static` 下创建 `index.html`：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>面试鸭 AI 助手</title>

    <style>
        body {
            font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        .chat-container {
            border: 1px solid #ddd;
            border-radius: 8px;
            min-height: 400px;
            padding: 10px;
            margin-bottom: 20px;
            overflow-y: auto;
        }
        .message {
            margin-bottom: 10px;
            padding: 8px 12px;
            border-radius: 18px;
            max-width: 70%;
        }
        .user-message {
            background-color: #e3f2fd;
            margin-left: auto;
        }
        .assistant-message {
            background-color: #f1f1f1;
            margin-right: auto;
        }
        .input-container {
            display: flex;
            gap: 10px;
        }
        #messageInput {
            flex: 1;
            padding: 10px;
            border-radius: 4px;
            border: 1px solid #ddd;
        }
        button {
            padding: 10px 20px;
            background-color: #4caf50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
    </style>

</head>

<body>
    <h1>面试鸭 AI 助手</h1>

    <div id="chatContainer" class="chat-container"></div>

    <div class="input-container">
        <input type="text" id="messageInput" placeholder="输入你的问题...">
        <button id="sendButton">发送</button>

    </div>

    <script>
        let sessionId = '';
        
        document.getElementById('sendButton').addEventListener('click', sendMessage);
        document.getElementById('messageInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });
        
        function sendMessage() {
            const messageInput = document.getElementById('messageInput');
            const message = messageInput.value.trim();
            
            if (message) {
                // 显示用户消息
                appendMessage('user', message);
                messageInput.value = '';
                
                // 发送到服务器
                fetch('/api/chat', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({
                        message: message,
                        sessionId: sessionId
                    })
                })
                .then(response => response.json())
                .then(data => {
                    // 显示 AI 回复
                    appendMessage('assistant', data.message);
                    // 保存会话 ID
                    if (data.sessionId) {
                        sessionId = data.sessionId;
                    }
                })
                .catch(error => {
                    console.error('Error:', error);
                    appendMessage('assistant', '抱歉，发生了错误，请稍后重试。');
                });
            }
        }
        
        function appendMessage(role, content) {
            const chatContainer = document.getElementById('chatContainer');
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${role}-message`;
            messageDiv.textContent = content;
            chatContainer.appendChild(messageDiv);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }
    </script>

</body>

</html>

```

### 步骤 8：启动应用并测试

1. 确保设置了 `OPENAI_API_KEY` 环境变量
2. 运行应用：`mvn spring-boot:run`
3. 访问 <http://localhost:8080> 进行测试

> 引用来源：[Spring AI 教程 - 第 5 章：第一个 Spring AI 应用](https://www.codefather.cn/course/1952312570341150722/section/1952312570601197570)\
> 本站为个人知识库，仅供学习使用，不作商业用途；版权归原作者所有，如有侵权请联系删除。
