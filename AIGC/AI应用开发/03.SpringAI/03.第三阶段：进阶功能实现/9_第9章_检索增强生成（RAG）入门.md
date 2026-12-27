---
url: /AIGC/AI应用开发/03.SpringAI/03.第三阶段：进阶功能实现/9_第9章_检索增强生成（RAG）入门.md
---

# 第 9 章：检索增强生成（RAG）入门

## 学习目标

学完本章后，你将能够：

* 理解检索增强生成（RAG）模式的基本概念和应用场景
* 掌握文档处理与分块策略的最佳实践
* 构建基础的 ETL（提取-转换-加载）管道
* 使用 RAG Advisors 实现检索增强生成功能
* 运用技巧优化检索质量
* 识别和解决 RAG 系统常见的问题

检索增强生成（RAG）是一种强大的 AI 应用模式，它结合了检索系统和生成式 AI 的优势，使模型能够基于检索到的相关信息生成更准确、更可靠的回答。本章主要介绍 RAG 的基本原理和实现方法。

## 9.1 RAG 模式介绍与应用场景

### RAG 的基本概念

检索增强生成（Retrieval-Augmented Generation，RAG）是一种混合 AI 架构，它将检索系统与生成式 AI 模型结合起来。工作流程如下：

1. 将知识库文档转换为向量表示并存储
2. 当收到用户查询时，检索最相关的文档片段
3. 将检索到的文档作为上下文，连同用户查询一起发送给 AI 模型
4. AI 模型基于检索到的信息生成回答

RAG 的核心优势在于它结合了两种技术的优点：检索系统的准确性和生成模型的灵活性。

### RAG 与传统方法的对比

| 特性 | 纯生成式 AI | 传统检索系统 | RAG |
| --- | --- | --- | --- |
| 回答灵活性 | 高 | 低 | 高 |
| 信息准确性 | 可能有幻觉 | 高 | 高 |
| 信息更新 | 受训练数据限制 | 可以持续更新 | 可以持续更新 |
| 知识范围 | 广泛但浅 | 专注但深 | 可以专注且深 |
| 回答可溯源 | 困难 | 容易 | 容易 |

### RAG 的应用场景

RAG 在多种场景中表现出色：

1. **企业知识库**：将公司文档、政策、产品手册等转化为智能问答系统，如面试鸭的面试问题解析。
2. **技术支持**：基于技术文档创建智能助手，帮助用户解决问题，如编程导航的问题解答。
3. **法律和合规**：解读和回答关于法律文件、合同和规章制度的问题。
4. **教育和培训**：创建基于教材和课程内容的学习助手。
5. **个性化内容**：基于用户文档（如笔记、电子邮件）提供个性化的建议和回答。

## 9.2 文档处理与 ETL 管道

想实现 RAG，第一步需要处理和准备文档，将其转换为适合检索的格式。Spring AI 提供了一套完整的 ETL（提取-转换-加载）组件来简化这一过程。

### ETL 管道的组成部分

一个完整的 RAG ETL 管道通常包括以下步骤：

1. **提取 (Extract)**：从各种来源加载文档
2. **转换 (Transform)**：清理、分块和向量化文档
3. **加载 (Load)**：将向量化的文档存入向量数据库

### DocumentReader：文档提取

Spring AI 提供了多种 DocumentReader 实现，可以从不同来源和格式读取文档：

* `JsonReader`：解析 JSON 数据
* `TextReader`：读取纯文本文件
* `MarkdownReader`：读取 Markdown 文件
* `PDFReader`：读取 PDF 文件
* `HtmlReader`：解析 HTML 内容
* `TikaDocumentReader`：使用 Apache Tika 读取多种格式

示例代码：使用 TextReader 读取文本文件：

```java
public List<Document> loadDocuments(String directoryPath) {
    TextReader reader = new TextReader();
    reader.setRecursive(true);
    
    Resource resource = new FileSystemResource(directoryPath);
    return reader.get(resource);
}
```

### DocumentTransformer：文档转换

DocumentTransformer 负责处理和转换文档，主要包括以下几类：

#### 1. 文本分块器（TextSplitter）

分块器负责将长文本切分为适合嵌入的片段：

```java
// 创建基于Token的分块器
TextSplitter splitter = new TokenTextSplitter();
splitter.setChunkSize(512);  // 设置块大小
splitter.setChunkOverlap(50);  // 设置重叠大小

// 处理文档
List<Document> documents = loadDocuments("./data");
List<Document> splitDocuments = splitter.apply(documents);
```

#### 2. 元数据增强器（MetadataEnricher）

元数据增强器可以为文档添加额外的元数据信息：

```java
// 创建关键字元数据增强器
KeywordMetadataEnricher keywordEnricher = new KeywordMetadataEnricher();
keywordEnricher.setMetadataKey("keywords");

// 创建摘要元数据增强器
SummaryMetadataEnricher summaryEnricher = new SummaryMetadataEnricher(chatClient);
summaryEnricher.setMetadataKey("summary");

// 处理文档
List<Document> enrichedDocuments = keywordEnricher.apply(splitDocuments);
enrichedDocuments = summaryEnricher.apply(enrichedDocuments);
```

#### 3. 内容格式化器（ContentFormatter）

ContentFormatter 可以重新格式化文档内容，例如移除多余的空白或HTML标签：

```java
ContentFormatter formatter = new ContentFormatter();
formatter.setFormatType(ContentFormatter.FormatType.MARKDOWN);

List<Document> formattedDocuments = formatter.apply(enrichedDocuments);
```

### DocumentWriter：文档存储

DocumentWriter 负责将处理后的文档存储到目标位置：

```java
// 存储到文件
FileDocumentWriter fileWriter = new FileDocumentWriter("./processed-documents");
fileWriter.accept(formattedDocuments);

// 存储到向量数据库
VectorStoreWriter vectorStoreWriter = new VectorStoreWriter(vectorStore);
vectorStoreWriter.accept(formattedDocuments);
```

## 9.3 向量存储与检索

向量存储是 RAG 系统的核心组件，它存储文档的向量表示并提供相似性搜索功能。

### VectorStore 接口

Spring AI 提供了统一的 `VectorStore` 接口，它扩展了 `DocumentWriter` 接口：

```java
public interface VectorStore extends DocumentWriter {
    // 获取向量存储的名称
    default String getName() {
        return this.getClass().getSimpleName();
    }
    // 添加文档到向量存储
    void add(List<Document> documents);
    // 实现DocumentWriter接口
    default void accept(List<Document> documents) {
        this.add(documents);
    }
    // 根据ID列表删除向量
    void delete(List<String> idList);
    // 使用过滤表达式删除向量
    void delete(Filter.Expression filterExpression);
    // 使用字符串过滤表达式删除向量
    default void delete(String filterExpression) {
        SearchRequest searchRequest = SearchRequest.builder().filterExpression(filterExpression).build();
        Filter.Expression textExpression = searchRequest.getFilterExpression();
        Assert.notNull(textExpression, "Filter expression must not be null");
        this.delete(textExpression);
    }
    // 使用搜索请求进行相似度搜索
    @Nullable
    List<Document> similaritySearch(SearchRequest request);
    // 使用查询字符串进行相似度搜索
    @Nullable
    default List<Document> similaritySearch(String query) {
        return this.similaritySearch(SearchRequest.builder().query(query).build());
    }
    // 获取原生客户端
    default <T> Optional<T> getNativeClient() {
        return Optional.empty();
    }
    // 构建器接口
    public interface Builder<T extends Builder<T>> {
        T observationRegistry(ObservationRegistry observationRegistry);
        T customObservationConvention(VectorStoreObservationConvention convention);
        T batchingStrategy(BatchingStrategy batchingStrategy);
        VectorStore build();
    }
}
```

### SearchRequest

`SearchRequest` 是一个构建器类，用于创建相似性搜索请求：

```java
SearchRequest request = SearchRequest.builder()
    .query("Spring框架如何处理依赖注入？")
    .topK(5)  // 返回前5个结果
    .similarityThreshold(0.7f)  // 设置相似度阈值
    .filterExpression("metadata.category == '技术文档'")  // 设置过滤条件
    .build();

List<Document> results = vectorStore.similaritySearch(request);
```

### 支持的向量数据库

Spring AI 支持多种向量数据库，包括：

1. **内存向量库**：用于测试和小型应用

```java
// 创建内存向量存储
EmbeddingModel embeddingModel = new OpenAiEmbeddingModel("text-embedding-3-small");
InMemoryVectorStore vectorStore = InMemoryVectorStore.builder()
    .embeddingModel(embeddingModel)
    .build();
```

2. **Redis 向量库**：利用 Redis 的高性能特性

```java
// 创建 Redis 向量存储
RedisVectorStore vectorStore = RedisVectorStore.builder()
    .embeddingModel(embeddingModel)
    .redisTemplate(redisTemplate)
    .indexName("document-index")
    .build();
```

3. **PostgreSQL 向量库**：使用 PGVector 扩展

```java
// 创建 PostgreSQL 向量存储
PgVectorStore vectorStore = PgVectorStore.builder()
    .embeddingModel(embeddingModel)
    .jdbcTemplate(jdbcTemplate)
    .build();
```

4. **其他支持的向量数据库**：Milvus、Elasticsearch、Chroma、Pinecone、Weaviate 等。

## 9.4 实现 RAG 系统

### 查询处理与优化

Spring AI 提供了一系列组件，用于优化用户查询，提高检索质量：

#### 1. 查询转换器（QueryTransformer）

查询转换器可以重写或增强用户查询：

```java
// 查询重写转换器
RewriteQueryTransformer rewriteTransformer = new RewriteQueryTransformer(chatClient);
String enhancedQuery = rewriteTransformer.transform("怎么学Java？");

// 翻译查询转换器
TranslationQueryTransformer translationTransformer = new TranslationQueryTransformer(chatClient, Locale.ENGLISH);
String translatedQuery = translationTransformer.transform("如何实现单例模式？");

// 压缩查询转换器
CompressionQueryTransformer compressionTransformer = new CompressionQueryTransformer(chatClient);
String compressedQuery = compressionTransformer.transform("请详细解释Spring框架中的依赖注入机制...");
```

#### 2. 查询扩展器（QueryExpander）

查询扩展器可以生成多个查询变体，提高检索命中率：

```java
MultiQueryExpander multiQueryExpander = new MultiQueryExpander(chatClient);
List<String> queryVariants = multiQueryExpander.expand("如何优化MySQL查询？");
```

### 文档检索

#### 1. DocumentRetriever 接口

`DocumentRetriever` 是检索文档的核心接口：

```java
public interface DocumentRetriever {
    List<Document> retrieve(String query);
}
```

主要实现是 `VectorStoreDocumentRetriever`：

```java
// 创建向量存储文档检索器
VectorStoreDocumentRetriever retriever = VectorStoreDocumentRetriever.builder()
    .vectorStore(vectorStore)
    .k(5)  // 检索前5个结果
    .build();

List<Document> documents = retriever.retrieve("Spring Boot自动配置原理");
```

#### 2. DocumentJoiner

`DocumentJoiner` 负责合并来自多个来源的文档：

```java
ConcatenationDocumentJoiner joiner = new ConcatenationDocumentJoiner();
Document combinedDocument = joiner.join(documents);
```

### RAG Advisors

Spring AI 提供了高级的 RAG Advisor 组件，简化 RAG 系统实现：

#### 1. QuestionAnswerAdvisor

`QuestionAnswerAdvisor` 提供了检索文档并构建 AI 提示的基本功能：

```java
// 创建问答顾问
QuestionAnswerAdvisor advisor = QuestionAnswerAdvisor.builder()
    .chatClient(chatClient)
    .retriever(retriever)
    .build();

// 回答问题
QaResponse response = advisor.answer("Spring Boot的核心特性有哪些？");
System.out.println("回答: " + response.getText());

// 获取来源文档
List<RetrievalResult> retrievalResults = response.getRetrievalResults();
```

#### 2. RetrievalAugmentationAdvisor

`RetrievalAugmentationAdvisor` 提供了更灵活的 RAG 实现，可以自定义查询转换器和文档检索器：

```java
// 创建检索增强顾问
RetrievalAugmentationAdvisor ragAdvisor = RetrievalAugmentationAdvisor.builder()
    .chatClient(chatClient)
    .queryTransformer(rewriteTransformer)
    .retriever(retriever)
    .build();

// 回答问题
String answer = ragAdvisor.retrieve("什么是微服务架构？")
    .thenApply(ragAdvisor::generateAnswer)
    .getText();
```

#### 3. ContextualQueryAugmenter

`ContextualQueryAugmenter` 可以在上下文为空时处理边缘情况，并允许自定义错误消息：

```java
// 创建上下文查询增强器
ContextualQueryAugmenter augmenter = ContextualQueryAugmenter.builder()
    .emptyContextPromptTemplate("找不到相关信息，请告诉用户：{query}")
    .contextPromptTemplate("基于以下信息回答问题：\n\n{context}\n\n问题：{query}")
    .build();

String prompt = augmenter.augment("Spring WebFlux是什么？", retrievalResults);
```

> 引用来源：[Spring AI 教程 - 第 9 章：检索增强生成(RAG)入门](https://www.codefather.cn/course/1952312570341150722/section/1952312570534088705)\
> 本站为个人知识库，仅供学习使用，不作商业用途；版权归原作者所有，如有侵权请联系删除。
