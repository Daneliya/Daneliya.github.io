---
url: /AIGC/AI应用开发/03.SpringAI/01.第一阶段：基础准备与概念入门/2_第2章_Spring框架基础.md
---

# 第 2 章：Spring 框架基础

## 学习目标

学完本章后，你将能够：

* 理解框架的概念及其在软件开发中的重要性
* 了解 Spring 生态系统的主要组成部分
* 掌握 Spring Boot 的核心特性和优势
* 理解依赖注入和控制反转的基本原理
* 掌握 RESTful API 的设计理念和实现方法
* 熟悉 Spring 项目的基本结构和核心组件
* 搭建并运行第一个 Spring Boot 应用程序

Spring 框架是 Java 企业级应用开发的事实标准，掌握 Spring 不仅能让你更高效地开发应用，也是进入 Spring AI 领域的基础。本章将带你从零开始，建立对 Spring 的全面认识。

## 2.1 什么是框架？为什么使用框架？

### 框架的定义与作用

软件框架是一种抽象的、可重用的软件结构，它提供了通用功能和特定领域问题的解决方案。简单来说，框架就像是一个半成品的应用程序，提供了基本架构和通用功能，开发者只需专注于实现特定的业务逻辑。

框架与库（Library）的区别在于控制权的反转：

* 使用库时，开发者的代码调用库中的代码
* 使用框架时，框架的代码调用开发者的代码

```java
// 使用库的示例：开发者代码调用库函数
public void libraryExample() {
    // 开发者决定何时调用库中的方法
    String text = "编程导航欢迎你";
    System.out.println(StringUtils.capitalize(text)); // 使用 Apache Commons 库
}

// 使用框架的示例：框架调用开发者代码
@Component
public class FrameworkExample {
    // 框架决定何时调用此方法
    @PostConstruct
    public void init() {
        System.out.println("面试鸭系统初始化完成");
    }
}
```

### 为什么使用框架？

1. 提高开发效率：框架提供了许多预先实现的功能，避免了"重新发明轮子"，让开发者可以专注于业务逻辑。
2. 降低学习成本：团队成员可以遵循框架提供的规范和模式，更容易理解和维护彼此的代码。
3. 增强安全性：成熟的框架通常经过大量测试和广泛使用，能够避免常见的安全漏洞。
4. 提供最佳实践：框架通常融合了行业内的最佳实践和设计模式，使应用程序更加健壮。
5. 促进代码复用：框架鼓励模块化和组件化开发，增加代码的可复用性。
6. 简化复杂任务：诸如数据库访问、认证授权、缓存管理等复杂任务都可以通过框架简化实现。

### 框架的局限性

使用框架也有一些潜在的缺点：

1. 学习曲线：学习并掌握一个框架需要时间和精力。
2. 性能开销：框架的抽象层可能带来一些性能损失。
3. 灵活性限制：框架可能限制了某些特定实现方式。
4. 依赖风险：对框架的依赖可能导致版本兼容性问题。

尽管如此，在大多数企业级应用开发中，使用框架的好处远大于其缺点。

## 2.2 Spring 生态系统简介

Spring 框架诞生于 2003 年，由 Rod Johnson 创建，最初是作为 J2EE 的轻量级替代方案。经过多年发展，Spring 已经从一个简单的依赖注入容器发展成为一个庞大的生态系统。

### Spring 核心框架

Spring 核心框架是整个 Spring 生态系统的基础，它提供了依赖注入（DI）、面向切面编程（AOP）、事件机制、资源管理等核心功能。

```java
// Spring 核心框架示例：依赖注入
@Service
public class UserServiceImpl implements UserService {
    private final UserRepository userRepository;
    
    // 通过构造函数注入依赖
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Override
    public User findById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException("程序员鱼皮查询：用户不存在"));
    }
}
```

### Spring Boot

Spring Boot 简化了 Spring 应用的初始搭建和开发过程。它采用"约定优于配置"的原则，提供了自动配置、独立运行、内嵌服务器等特性，大大减少了开发者的工作量。

```java
// Spring Boot 应用示例
@SpringBootApplication
public class CodeFatherApplication {
    public static void main(String[] args) {
        SpringApplication.run(CodeFatherApplication.class, args);
        System.out.println("编程导航应用启动成功！");
    }
}
```

### Spring Data

Spring Data 简化了数据访问层的开发，提供了统一的 API 来访问不同类型的数据存储，包括关系型数据库、NoSQL 数据库、搜索引擎等。

```java
// Spring Data JPA 示例
@Repository
public interface ArticleRepository extends JpaRepository<Article, Long> {
    // 只需定义方法，无需实现
    List<Article> findByAuthorAndStatus(String author, String status);
    
    // 自定义查询
    @Query("SELECT a FROM Article a WHERE a.title LIKE %:keyword% OR a.content LIKE %:keyword%")
    List<Article> searchByKeyword(@Param("keyword") String keyword);
}
```

### Spring Security

Spring Security 提供了全面的安全解决方案，包括认证、授权、防护攻击等功能，可以保护 Web 应用、RESTful API 以及微服务。

```java
// Spring Security 配置示例
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/", "/home", "/register").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
                .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
                .and()
            .logout()
                .permitAll();
    }
}
```

### Spring Cloud

Spring Cloud 提供了一套工具，用于在分布式系统中快速构建微服务应用。它包含了服务发现、配置管理、断路器、智能路由、负载均衡等组件。

```java
// Spring Cloud 服务发现示例
@SpringBootApplication
@EnableDiscoveryClient
public class MianshiyaServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(MianshiyaServiceApplication.class, args);
    }
}
```

### Spring Integration 和 Spring Batch

Spring Integration 提供了企业集成模式的实现，用于连接不同系统和应用。Spring Batch 则专注于批处理操作，如数据迁移、ETL 任务等。

### Spring AI

Spring AI 是较新的成员，目的是简化人工智能和机器学习在 Spring 应用中的集成，使开发者能更容易地利用 AI 技术构建智能应用。

```java
// Spring AI 简单示例（后续章节将详细介绍）
@Service
public class ChatService {
    private final ChatClient chatClient;
    
    public ChatService(ChatClient chatClient) {
        this.chatClient = chatClient;
    }
    
    public String generateResponse(String prompt) {
        return chatClient.prompt().user(prompt).call().content();
    }
}
```

## 2.3 Spring Boot 的特点与优势

Spring Boot 已成为 Spring 生态系统中最受欢迎的项目之一，它简化了 Spring 应用的开发过程，让开发者能够快速创建可独立运行的、生产级的应用程序。

### Spring Boot 的核心特性

1. 自动配置：Spring Boot 能够基于类路径上的依赖、注解和属性设置，自动配置 Spring 应用所需的组件。

```java
// 添加依赖后，数据源会被自动配置
// 无需手动创建 DataSource、EntityManagerFactory 等
@SpringBootApplication
public class LaoyujianliFamilyMemberApplication {
    public static void main(String[] args) {
        SpringApplication.run(LaoyujianliFamilyMemberApplication.class, args);
    }
}
```

2. **起步依赖（Starter Dependencies）**：Spring Boot 提供了一系列的"起步依赖"，用于简化 Maven/Gradle 配置。例如，添加 `spring-boot-starter-web` 依赖，就会自动引入构建 Web 应用所需的所有相关库。

```xml
<!-- 示例：Spring Boot Web 起步依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>

    <artifactId>spring-boot-starter-web</artifactId>

</dependency>

```

3. 内嵌服务器：Spring Boot 应用可以内嵌 Tomcat、Jetty 或 Undertow 服务器，无需部署 WAR 文件。
4. Actuator：提供了生产就绪的监控和管理功能，如健康检查、指标收集、HTTP 跟踪等。

```java
// 访问 Actuator 端点
// GET /actuator/health
@RestController
public class ActuatorController {
    @GetMapping("/app-status")
    public String checkStatus() {
        RestTemplate restTemplate = new RestTemplate();
        String healthStatus = restTemplate.getForObject(
            "http://localhost:8080/actuator/health", String.class);
        return "剪切助手应用状态: " + healthStatus;
    }
}
```

5. 外部化配置：Spring Boot 支持在 application.properties 或 application.yml 文件中进行配置，也支持通过环境变量、命令行参数等方式覆盖默认配置。

```yaml
# application.yml 配置示例
server:
  port: 8088

spring:
  application:
    name: codefather-service
  datasource:
    url: jdbc:mysql://localhost:3306/codefather
    username: root
    password: ${DB_PASSWORD}
```

### Spring Boot 的优势

1. 快速开发：减少了配置和样板代码，加快了开发速度。
2. 独立运行：Spring Boot 应用可以打包成包含所有依赖的 JAR 文件，通过简单的 `java -jar` 命令运行。
3. 简化配置：采用"约定优于配置"的原则，大多数场景下只需很少的配置。
4. 生产就绪：提供了度量、健康检查和外部化配置等功能，方便在生产环境中运行和管理。
5. 无需代码生成：不需要生成代码或进行 XML 配置。
6. 易于集成：可以轻松集成各种第三方库和框架。

### Spring Boot vs 传统 Spring 开发

对比 Spring Boot 与传统 Spring 应用开发，可以更清晰地看到 Spring Boot 的优势：

**传统 Spring 应用开发：**

* 需要配置大量 XML 文件或 Java 配置类
* 需要显式配置第三方库和框架的整合
* 需要单独配置和部署应用服务器
* 需要手动管理依赖版本兼容性

**Spring Boot 开发：**

* 最小化配置（大多基于注解和自动配置）
* 通过起步依赖自动整合第三方库
* 内嵌服务器，无需单独部署
* 依赖版本由 Spring Boot 管理，减少兼容性问题

```java
// 传统 Spring 应用需要大量配置
// 对比：Spring Boot 应用
@SpringBootApplication
public class AlgorithmNavigationApplication {
    public static void main(String[] args) {
        // 一行代码启动整个应用
        SpringApplication.run(AlgorithmNavigationApplication.class, args);
        System.out.println("算法导航应用已启动");
    }
}
```

## 2.4 依赖注入与控制反转基本概念

依赖注入（Dependency Injection，DI）和控制反转（Inversion of Control，IoC）是 Spring 框架的核心概念。

### 控制反转（IoC）

控制反转是一种设计原则，它将传统上由应用程序代码直接控制的对象的创建和管理权交给了外部容器或框架。在传统编程中，对象负责创建和管理它所依赖的其他对象；而在 IoC 模式下，这种控制权被"反转了，对象接收它们所依赖的其他对象，而不是自己创建它们。\
**传统方式：**

```java
public class TraditionalUserService {
    // 用户服务自己创建和管理依赖
    private UserRepository userRepository = new JdbcUserRepository();
    
    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}
```

**IoC 方式：**

```java
public class IoCUserService {
    // 依赖由外部提供，不再由服务自己创建
    private UserRepository userRepository;
    
    // 通过构造函数接收依赖
    public IoCUserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public User findUser(Long id) {
        return userRepository.findById(id);
    }
}
```

### 依赖注入（DI）

依赖注入是实现 IoC 的一种具体方法，它是指将对象的依赖关系由外部容器在运行时动态地注入到对象中。Spring 框架提供了三种主要的依赖注入方式：

1. 构造函数注入：通过构造函数将依赖传递给对象。

```java
@Service
public class CodeCopyService {
    private final SnippetRepository snippetRepository;
    private final UserService userService;
    
    // 构造函数注入
    public CodeCopyService(SnippetRepository snippetRepository, UserService userService) {
        this.snippetRepository = snippetRepository;
        this.userService = userService;
    }
    
    public Snippet saveSnippet(String code, Long userId) {
        User user = userService.findById(userId);
        Snippet snippet = new Snippet(code, user);
        return snippetRepository.save(snippet);
    }
}
```

2. Setter 方法注入：通过 setter 方法将依赖传递给对象。

```java
@Service
public class ArticleService {
    private CommentRepository commentRepository;
    
    // Setter 方法注入
    @Autowired
    public void setCommentRepository(CommentRepository commentRepository) {
        this.commentRepository = commentRepository;
    }
    
    public List<Comment> getComments(Long articleId) {
        return commentRepository.findByArticleId(articleId);
    }
}
```

3. 字段注入：直接在字段上使用注解注入依赖。

```java
@Service
public class NotificationService {
    // 字段注入
    @Autowired
    private EmailSender emailSender;
    
    @Autowired
    private SMSSender smsSender;
    
    public void notifyUser(User user, String message) {
        emailSender.sendEmail(user.getEmail(), "来自编程导航的通知", message);
        smsSender.sendSMS(user.getPhone(), message);
    }
}
```

**注意**：虽然字段注入使用起来最为简便，但 Spring 团队推荐使用构造函数注入，因为它可以：

* 确保依赖不可变
* 确保必要的依赖在对象创建时就已存在
* 便于单元测试

### Spring 的 IoC 容器

Spring 框架中的 IoC 容器负责创建、配置和管理对象（在 Spring 中称为 Bean）及其依赖关系。Spring 提供了两种类型的 IoC 容器：

1. BeanFactory：最简单的容器，提供基本的 DI 支持。
2. ApplicationContext：扩展了 BeanFactory，增加了更多企业级功能，如事件发布、国际化支持、资源加载等。

在大多数场景下，我们使用 ApplicationContext，因为它提供了更丰富的功能。

```java
// 创建 ApplicationContext 的示例
// Java 
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// 从容器中获取 Bean
UserService userService = context.getBean(UserService.class);
userService.registerUser("编程导航新用户");
```

### Bean 的生命周期

在 Spring 容器中，Bean 有一个明确的生命周期：

1. 实例化：创建 Bean 的实例
2. 填充属性：设置 Bean 的属性值和依赖关系
3. 初始化前：调用 BeanPostProcessor 的 postProcessBeforeInitialization 方法
4. 初始化：调用 Bean 的初始化方法（@PostConstruct 注解的方法或实现 InitializingBean 接口的 afterPropertiesSet 方法）
5. 初始化后：调用 BeanPostProcessor 的 postProcessAfterInitialization 方法
6. 使用：Bean 可以被应用程序使用
7. 销毁：当容器关闭时，调用 Bean 的销毁方法（@PreDestroy 注解的方法或实现 DisposableBean 接口的 destroy 方法）

```java
@Component
public class DatabaseService {
    
    @PostConstruct
    public void init() {
        System.out.println("面试鸭数据库服务初始化...");
        // 执行初始化逻辑，如建立数据库连接
    }
    
    public void query(String sql) {
        System.out.println("执行查询: " + sql);
    }
    
    @PreDestroy
    public void cleanup() {
        System.out.println("面试鸭数据库服务关闭...");
        // 执行清理逻辑，如关闭数据库连接
    }
}
```

## 2.5 RESTful API 基础

RESTful API（Representational State Transfer API）是一种设计风格，用于构建分布式系统，特别是 Web 服务。它利用 HTTP 协议的特性，使 API 设计更加简洁、直观和可扩展。

### REST 的核心原则

1. 资源（Resources）：系统的核心是资源，每个资源都有一个唯一的标识符（URI）。
2. 表示（Representations）：资源可以有多种表示形式，如 JSON、XML、HTML 等。
3. 状态转移（State Transfer）：通过 HTTP 方法（GET、POST、PUT、DELETE 等）对资源执行操作。
4. 无状态（Stateless）：服务器不保存客户端状态，每个请求都包含了服务器处理该请求所需的全部信息。
5. 统一接口（Uniform Interface）：所有资源都遵循相同的接口约束。

### RESTful API 设计最佳实践

1. **使用 HTTP 方法表示操作**：
   * GET：获取资源
   * POST：创建新资源
   * PUT：更新资源（整体替换）
   * PATCH：部分更新资源
   * DELETE：删除资源
2. **使用 HTTP 状态码表示结果**：
   * 2xx：成功（如 200 OK、201 Created）
   * 3xx：重定向
   * 4xx：客户端错误（如 400 Bad Request、404 Not Found）
   * 5xx：服务器错误（如 500 Internal Server Error）
3. **使用名词复数表示资源集合**：
   * /users（而不是 /user）
   * /articles
   * /products
4. **使用子资源表示关系**：
   * /users/{id}/orders
   * /articles/{id}/comments
5. **使用查询参数进行过滤、排序和分页**：
   * /products?category=electronics
   * /users?sort=name
   * /articles?page=2\&size=10

### Spring Boot 中实现 RESTful API

Spring Boot 提供了强大的支持来构建 RESTful API。以下是一个简单的例子：

```java
@RestController
@RequestMapping("/api/articles")
public class ArticleController {
    
    private final ArticleService articleService;
    
    public ArticleController(ArticleService articleService) {
        this.articleService = articleService;
    }
    
    // 获取所有文章
    @GetMapping
    public List<Article> getAllArticles() {
        return articleService.findAll();
    }
    
    // 获取特定文章
    @GetMapping("/{id}")
    public ResponseEntity<Article> getArticleById(@PathVariable Long id) {
        return articleService.findById(id)
            .map(article -> ResponseEntity.ok(article))
            .orElse(ResponseEntity.notFound().build());
    }
    
    // 创建新文章
    @PostMapping
    public ResponseEntity<Article> createArticle(@RequestBody Article article) {
        Article savedArticle = articleService.save(article);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(savedArticle.getId())
            .toUri();
        return ResponseEntity.created(location).body(savedArticle);
    }
    
    // 更新文章
    @PutMapping("/{id}")
    public ResponseEntity<Article> updateArticle(@PathVariable Long id, @RequestBody Article article) {
        if (!articleService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        article.setId(id);
        Article updatedArticle = articleService.save(article);
        return ResponseEntity.ok(updatedArticle);
    }
    
    // 删除文章
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteArticle(@PathVariable Long id) {
        if (!articleService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        articleService.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 请求和响应格式

在 RESTful API 中，JSON 是最常用的数据交换格式。Spring Boot 通过 Jackson 库自动处理 JSON 序列化和反序列化。

请求示例：

```plain
POST /api/articles
Content-Type: application/json

{
  "title": "Spring Boot 实战",
  "content": "Spring Boot 让 Java 开发变得更简单...",
  "author": "程序员鱼皮",
  "tags": ["Spring", "Java", "教程"]
}
```

响应示例：

```plain
HTTP/1.1 201 Created
Location: /api/articles/123
Content-Type: application/json

{
  "id": 123,
  "title": "Spring Boot 实战",
  "content": "Spring Boot 让 Java 开发变得更简单...",
  "author": "程序员鱼皮",
  "tags": ["Spring", "Java", "教程"],
  "createdAt": "2023-05-20T10:30:00Z"
}
```

## 2.6 Spring 项目结构与组件

一个典型的 Spring Boot 项目遵循特定的目录结构和命名约定，这有助于保持代码的组织性和可维护性。

### 标准目录结构

```plain
my-spring-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── myapp/
│   │   │               ├── MySpringAppApplication.java  # 主应用类
│   │   │               ├── config/                      # 配置类
│   │   │               ├── controller/                  # 控制器
│   │   │               ├── model/                       # 实体类
│   │   │               ├── repository/                  # 数据访问层
│   │   │               ├── service/                     # 业务逻辑层
│   │   │               └── util/                        # 工具类
│   │   └── resources/
│   │       ├── application.yml                          # 应用配置
│   │       ├── static/                                  # 静态资源
│   │       └── templates/                               # 模板文件
│   └── test/                                            # 测试代码
├── pom.xml                                              # Maven 配置
└── README.md                                            # 项目文档
```

### 主要组件

1. Application 类：包含主方法，是应用程序的入口点。通常使用 `@SpringBootApplication` 注解。

```java
@SpringBootApplication
public class CodeCopyApplication {
    public static void main(String[] args) {
        SpringApplication.run(CodeCopyApplication.class, args);
    }
}
```

2. Controller（控制器）：处理 HTTP 请求，通常使用 `@Controller`、`@RestController` 注解。

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // 其他 CRUD 操作...
}
```

3. Service（服务）：包含业务逻辑，通常使用 `@Service` 注解。

```java
@Service
public class UserServiceImpl implements UserService {
    private final UserRepository userRepository;
    
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Override
    public User findById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
    }
    
    // 其他业务方法...
}
```

4. Repository（仓库）：负责数据访问，通常使用 `@Repository` 注解。

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    List<User> findByEmailContaining(String email);
}
```

5. Model（模型）：表示领域对象，通常是 JPA 实体。

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    
    @JsonIgnore
    private String password;
    
    // Getters, setters, constructors...
}
```

6. Configuration（配置）：提供 Bean 定义和应用配置，使用 `@Configuration` 注解。

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("https://www.codefather.cn")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowCredentials(true);
    }
}
```

### 依赖管理

Spring Boot 项目通常使用 Maven 或 Gradle 进行依赖管理。以下是一个常见的 Maven pom.xml 文件示例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    
    <parent>
        <groupId>org.springframework.boot</groupId>

        <artifactId>spring-boot-starter-parent</artifactId>

        <version>2.7.0</version>

    </parent>

    
    <groupId>cn.codefather</groupId>

    <artifactId>code-copy</artifactId>

    <version>0.0.1-SNAPSHOT</version>

    <name>code-copy</name>

    <description>代码小抄应用</description>

    
    <properties>
        <java.version>17</java.version>

    </properties>

    
    <dependencies>
        <!-- Web 应用依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>

            <artifactId>spring-boot-starter-web</artifactId>

        </dependency>

        
        <!-- 数据库访问依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>

            <artifactId>spring-boot-starter-data-jpa</artifactId>

        </dependency>

        <dependency>
            <groupId>mysql</groupId>

            <artifactId>mysql-connector-java</artifactId>

        </dependency>

        
        <!-- 工具依赖 -->
        <dependency>
            <groupId>org.projectlombok</groupId>

            <artifactId>lombok</artifactId>

            <optional>true</optional>

        </dependency>

        
        <!-- 测试依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>

            <artifactId>spring-boot-starter-test</artifactId>

            <scope>test</scope>

        </dependency>

    </dependencies>

    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>

                <artifactId>spring-boot-maven-plugin</artifactId>

            </plugin>

        </plugins>

    </build>

</project>

```

## 2.7 动手练习：创建并运行第一个 Spring Boot 应用

让我们通过创建一个简单的 Spring Boot 应用来巩固所学的知识。我们将构建一个提供 RESTful API 的"编程问答"应用程序。

### 准备工作

1. **安装必备工具**：
   * JDK 8 或更高版本
   * Maven 或 Gradle
   * IDE（如 IntelliJ IDEA、Eclipse 或 VS Code）
2. **创建项目**：
   * 访问 [Spring Initializr](https://start.spring.io/)
   * 选择 Maven 或 Gradle 项目
   * 选择 Java 语言和 Spring Boot 版本（如 2.7.x 或 3.1.x）
   * 填写项目元数据：
     * Group: cn.codefather
     * Artifact: programming-qa
     * Name: ProgrammingQA
     * Description: 编程问答平台
     * Package name: cn.codefather.programmingqa
   * 添加依赖：
     * Spring Web
     * Spring Data JPA
     * H2 Database（用于简化开发，无需安装数据库）
     * Spring Boot DevTools
   * 点击"Generate"下载项目
3. **导入项目**：
   * 解压下载的 zip 文件
   * 在 IDE 中导入项目

### 创建模型

首先，我们需要创建一个问题（Question）实体类：

```java
package cn.codefather.programmingqa.model;

import javax.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "questions")
public class Question {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String title;
    
    @Column(nullable = false, length = 2000)
    private String content;
    
    private String tags;
    
    @Column(nullable = false)
    private String author;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }
    
    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
    
    // Getters and setters
    
    public Long getId() {
        return id;
    }
    
    public void setId(Long id) {
        this.id = id;
    }
    
    public String getTitle() {
        return title;
    }
    
    public void setTitle(String title) {
        this.title = title;
    }
    
    public String getContent() {
        return content;
    }
    
    public void setContent(String content) {
        this.content = content;
    }
    
    public String getTags() {
        return tags;
    }
    
    public void setTags(String tags) {
        this.tags = tags;
    }
    
    public String getAuthor() {
        return author;
    }
    
    public void setAuthor(String author) {
        this.author = author;
    }
    
    public LocalDateTime getCreatedAt() {
        return createdAt;
    }
    
    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }
    
    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }
    
    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}
```

### 创建仓库

接下来，创建一个 QuestionRepository 接口用于数据访问：

```java
package cn.codefather.programmingqa.repository;

import cn.codefather.programmingqa.model.Question;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface QuestionRepository extends JpaRepository<Question, Long> {
    
    List<Question> findByAuthorOrderByCreatedAtDesc(String author);
    
    List<Question> findByTagsContainingOrderByCreatedAtDesc(String tag);
}
```

### 创建服务

然后，创建一个 QuestionService 类实现业务逻辑：

```java
package cn.codefather.programmingqa.service;

import cn.codefather.programmingqa.model.Question;
import cn.codefather.programmingqa.repository.QuestionRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class QuestionService {
    
    private final QuestionRepository questionRepository;
    
    public QuestionService(QuestionRepository questionRepository) {
        this.questionRepository = questionRepository;
    }
    
    public List<Question> findAllQuestions() {
        return questionRepository.findAll();
    }
    
    public Optional<Question> findQuestionById(Long id) {
        return questionRepository.findById(id);
    }
    
    public Question saveQuestion(Question question) {
        return questionRepository.save(question);
    }
    
    public void deleteQuestion(Long id) {
        questionRepository.deleteById(id);
    }
    
    public List<Question> findQuestionsByAuthor(String author) {
        return questionRepository.findByAuthorOrderByCreatedAtDesc(author);
    }
    
    public List<Question> findQuestionsByTag(String tag) {
        return questionRepository.findByTagsContainingOrderByCreatedAtDesc(tag);
    }
}
```

### 创建控制器

接下来，创建一个 REST 控制器处理 HTTP 请求：

```java
package cn.codefather.programmingqa.controller;

import cn.codefather.programmingqa.model.Question;
import cn.codefather.programmingqa.service.QuestionService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/questions")
public class QuestionController {
    
    private final QuestionService questionService;
    
    public QuestionController(QuestionService questionService) {
        this.questionService = questionService;
    }
    
    @GetMapping
    public List<Question> getAllQuestions() {
        return questionService.findAllQuestions();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<Question> getQuestionById(@PathVariable Long id) {
        return questionService.findQuestionById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    public ResponseEntity<Question> createQuestion(@RequestBody Question question) {
        Question savedQuestion = questionService.saveQuestion(question);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedQuestion);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<Question> updateQuestion(
            @PathVariable Long id, @RequestBody Question question) {
        return questionService.findQuestionById(id)
                .map(existingQuestion -> {
                    question.setId(id);
                    Question updatedQuestion = questionService.saveQuestion(question);
                    return ResponseEntity.ok(updatedQuestion);
                })
                .orElse(ResponseEntity.notFound().build());
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteQuestion(@PathVariable Long id) {
        return questionService.findQuestionById(id)
                .map(question -> {
                    questionService.deleteQuestion(id);
                    return ResponseEntity.noContent().<Void>build();
                })
                .orElse(ResponseEntity.notFound().build());
    }
    
    @GetMapping("/author/{author}")
    public List<Question> getQuestionsByAuthor(@PathVariable String author) {
        return questionService.findQuestionsByAuthor(author);
    }
    
    @GetMapping("/tag/{tag}")
    public List<Question> getQuestionsByTag(@PathVariable String tag) {
        return questionService.findQuestionsByTag(tag);
    }
}
```

### 配置应用

在 `src/main/resources/application.properties` 文件中添加以下配置：

```properties
# 应用名称
spring.application.name=programming-qa

# 数据库配置
spring.datasource.url=jdbc:h2:mem:programmingqa
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA 配置
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# H2 控制台配置
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# 服务器端口
server.port=8080
```

### 添加测试数据

创建一个 DataLoader 类来加载初始数据：

```java
package cn.codefather.programmingqa.config;

import cn.codefather.programmingqa.model.Question;
import cn.codefather.programmingqa.repository.QuestionRepository;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class DataLoader {
    
    @Bean
    public CommandLineRunner loadData(QuestionRepository questionRepository) {
        return args -> {
            // 添加一些示例问题
            Question q1 = new Question();
            q1.setTitle("Java 中如何高效处理大文件？");
            q1.setContent("我需要处理一个超过 1GB 的 CSV 文件，普通的 BufferedReader 似乎效率不高，有什么更好的方法吗？");
            q1.setTags("java,file-io,performance");
            q1.setAuthor("程序员鱼皮");
            questionRepository.save(q1);
            
            Question q2 = new Question();
            q2.setTitle("Spring Boot 自动配置原理");
            q2.setContent("想深入理解 Spring Boot 的自动配置机制，特别是 @EnableAutoConfiguration 注解是如何工作的？");
            q2.setTags("spring-boot,java,configuration");
            q2.setAuthor("面试鸭用户");
            questionRepository.save(q2);
            
            Question q3 = new Question();
            q3.setTitle("React 组件性能优化技巧");
            q3.setContent("在大型 React 应用中，我发现一些组件渲染很慢。除了使用 memo 和 useCallback，还有哪些优化技巧？");
            q3.setTags("react,javascript,performance");
            q3.setAuthor("老鱼简历");
            questionRepository.save(q3);
        };
    }
}
```

### 运行应用

1. 在 IDE 中运行主类 `ProgrammingQaApplication`
2. 或者使用命令行：

```plain
mvn spring-boot:run
```

### 测试 API

应用启动后，你可以使用 Postman、curl 或浏览器测试 API：

1. 获取所有问题：

```plain
GET http://localhost:8080/api/questions
```

2. 获取特定问题：

```plain
GET http://localhost:8080/api/questions/1
```

3. 创建新问题：

```plain
POST http://localhost:8080/api/questions
Content-Type: application/json

{
  "title": "如何在 Spring Boot 中集成 Redis 缓存？",
  "content": "我想在我的 Spring Boot 应用中使用 Redis 作为缓存解决方案，有什么推荐的最佳实践吗？",
  "tags": "spring-boot,redis,cache",
  "author": "算法导航"
}
```

4. 更新问题：

```plain
PUT http://localhost:8080/api/questions/1
Content-Type: application/json

{
  "title": "Java 中如何高效处理超大文件？",
  "content": "我需要处理一个超过 1GB 的 CSV 文件，普通的 BufferedReader 似乎效率不高，有什么更好的方法吗？推荐使用 NIO 吗？",
  "tags": "java,file-io,performance,nio",
  "author": "程序员鱼皮"
}
```

5. 删除问题：

```plain
DELETE http://localhost:8080/api/questions/3
```

6. 按作者查询问题：

```plain
GET http://localhost:8080/api/questions/author/程序员鱼皮
```

7. 按标签查询问题：

```plain
GET http://localhost:8080/api/questions/tag/java
```

### 访问 H2 控制台

你还可以通过浏览器访问 H2 控制台查看和操作数据库：

```plain
http://localhost:8080/h2-console
```

使用以下连接信息：

* JDBC URL: jdbc:h2:mem:programmingqa
* User Name: sa
* Password: (留空)

## 练习题

### 练习 1：添加问题点赞功能

修改 Question 实体，添加点赞计数功能，并实现相应的 API 接口。

```java
// 修改 Question 实体，添加 likes 字段
@Entity
@Table(name = "questions")
public class Question {
    // ... 现有代码 ...
    
    private int likes = 0;
    
    // Getter and setter for likes
    public int getLikes() {
        return likes;
    }
    
    public void setLikes(int likes) {
        this.likes = likes;
    }
}

// 在 QuestionService 中添加点赞方法
@Service
public class QuestionService {
    // ... 现有代码 ...
    
    public Question likeQuestion(Long id) {
        return questionRepository.findById(id)
                .map(question -> {
                    question.setLikes(question.getLikes() + 1);
                    return questionRepository.save(question);
                })
                .orElseThrow(() -> new RuntimeException("问题不存在"));
    }
}

// 在 QuestionController 中添加点赞接口
@RestController
@RequestMapping("/api/questions")
public class QuestionController {
    // ... 现有代码 ...
    
    @PostMapping("/{id}/like")
    public ResponseEntity<Question> likeQuestion(@PathVariable Long id) {
        try {
            Question likedQuestion = questionService.likeQuestion(id);
            return ResponseEntity.ok(likedQuestion);
        } catch (RuntimeException e) {
            return ResponseEntity.notFound().build();
        }
    }
}
```

### 练习 2：实现分页查询

修改问题列表接口，支持分页查询，避免一次返回过多数据。

```java
// 修改 QuestionRepository，继承 PagingAndSortingRepository
@Repository
public interface QuestionRepository extends JpaRepository<Question, Long>, 
                                           PagingAndSortingRepository<Question, Long> {
    // ... 现有代码 ...
    
    // 添加分页查询方法
    Page<Question> findAll(Pageable pageable);
}

// 修改 QuestionService
@Service
public class QuestionService {
    // ... 现有代码 ...
    
    public Page<Question> findQuestionsWithPagination(int page, int size) {
        return questionRepository.findAll(PageRequest.of(page, size, 
                Sort.by("createdAt").descending()));
    }
}

// 修改 QuestionController
@RestController
@RequestMapping("/api/questions")
public class QuestionController {
    // ... 现有代码 ...
    
    // 更新获取所有问题的方法，支持分页
    @GetMapping
    public Page<Question> getAllQuestions(
            @RequestParam(defaultValue = "0") int page, 
            @RequestParam(defaultValue = "10") int size) {
        return questionService.findQuestionsWithPagination(page, size);
    }
}
```

### 练习 3：添加回答功能

扩展应用，添加问题回答功能，包括创建回答实体，实现相关 API。

```java
// 创建 Answer 实体
@Entity
@Table(name = "answers")
public class Answer {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 2000)
    private String content;
    
    @Column(nullable = false)
    private String author;
    
    private int likes = 0;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "question_id", nullable = false)
    private Question question;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
    }
    
    // Getters and setters...
}

// 创建 AnswerRepository
@Repository
public interface AnswerRepository extends JpaRepository<Answer, Long> {
    List<Answer> findByQuestionIdOrderByCreatedAtDesc(Long questionId);
}

// 创建 AnswerService
@Service
public class AnswerService {
    
    private final AnswerRepository answerRepository;
    private final QuestionRepository questionRepository;
    
    public AnswerService(AnswerRepository answerRepository, 
                         QuestionRepository questionRepository) {
        this.answerRepository = answerRepository;
        this.questionRepository = questionRepository;
    }
    
    public Answer createAnswer(Long questionId, Answer answer) {
        return questionRepository.findById(questionId)
                .map(question -> {
                    answer.setQuestion(question);
                    return answerRepository.save(answer);
                })
                .orElseThrow(() -> new RuntimeException("问题不存在"));
    }
    
    public List<Answer> getAnswersByQuestionId(Long questionId) {
        return answerRepository.findByQuestionIdOrderByCreatedAtDesc(questionId);
    }
    
    // 其他方法...
}

// 创建 AnswerController
@RestController
@RequestMapping("/api/questions/{questionId}/answers")
public class AnswerController {
    
    private final AnswerService answerService;
    
    public AnswerController(AnswerService answerService) {
        this.answerService = answerService;
    }
    
    @GetMapping
    public List<Answer> getAnswers(@PathVariable Long questionId) {
        return answerService.getAnswersByQuestionId(questionId);
    }
    
    @PostMapping
    public ResponseEntity<Answer> createAnswer(
            @PathVariable Long questionId, @RequestBody Answer answer) {
        try {
            Answer createdAnswer = answerService.createAnswer(questionId, answer);
            return ResponseEntity.status(HttpStatus.CREATED).body(createdAnswer);
        } catch (RuntimeException e) {
            return ResponseEntity.badRequest().build();
        }
    }
    
    // 其他端点...
}
```

> 引用来源：[Spring AI 教程 - 第 2 章：Spring 框架基础](https://www.codefather.cn/course/1952312570341150722/section/1952312570387288065)\
> 本站为个人知识库，仅供学习使用，不作商业用途；版权归原作者所有，如有侵权请联系删除。
