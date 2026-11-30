---
{
  "slug": "spring-boot",
  "lang": "zh-cn",
  "title": "Spring Boot 從入門到專案實踐",
  "subtitle": "掌握 Spring Boot 3.x + Java 21企業級開發：從自動配置到生產級多租戶架構",
  "series": "backend",
  "asin": "B0H3Y8YPWK",
  "market": "com",
  "format": "kindle",
  "buyLinks": [],
  "onSale": false,
  "cover": "/covers/spring-boot-zh-cn.jpg",
  "description": "在 2024 年的一个企业级项目中，我们需要将一个传统的 Spring MVC 应用逐步迁移到 Spring Boot 3.x。项目不大，但踩的坑不少：自动配置不生效、ComponentScan 边界问题、事务传播行为踩坑、Docker 容器化后连接池配置失效……每个问题都花了几个小时甚至几天才解决。 这些问题的根源在于：市面上的 Spring Boot 书籍大多基于2.x 版本编写，而 Spring Boot 3.x 带来了革命性的变化——Java 17+ 成为底线、Java 21 成为主流、Spring Framework 6.x 带来了新的注解和配置方式、虚拟线程等新特性正在改变我们编写并发代码的方式。 这本书，就是我踩过这些坑之后的经验总结。",
  "faq": [],
  "toc": [
    {
      "part": "卷一　入门与基础（第001-009章）",
      "items": [
        "Spring Boot 概述与定位",
        "安装与初始化",
        "项目初始化（Spring Initializr）",
        "自动配置原理解析",
        "Bean 与依赖注入",
        "配置管理",
        "Spring Boot Starter 依赖",
        "日志与调试",
        "健康检查与端点"
      ]
    },
    {
      "part": "卷二　Web 开发与数据处理（第010-018章）",
      "items": [
        "REST API 设计原则",
        "@RestController 与@RequestMapping",
        "请求参数处理",
        "响应处理与数据转换",
        "表单验证与 BindingResult",
        "异常处理与@ControllerAdvice",
        "跨域配置",
        "拦截器与过滤器",
        "WebSocket 实时通信"
      ]
    },
    {
      "part": "卷三　数据访问与持久化（第019-027章）",
      "items": [
        "Spring Data JPA 快速上手",
        "实体映射与注解",
        "Repository 接口与自定义查询",
        "事务管理",
        "Redis 缓存应用",
        "MongoDB 非关系型数据",
        "数据库连接池",
        "数据初始化与数据库迁移（Flyway/Liquibase）",
        "卷三综合项目：数据访问层"
      ]
    },
    {
      "part": "卷四　安全、部署与可观测性（第028-036章）",
      "items": [
        "Spring Security 认证授权",
        "JWT 与 Token",
        "OAuth2社交登录",
        "Docker 容器化",
        "Docker Compose 多容器编排",
        "Kubernetes 部署基础",
        "Actuator 监控端点",
        "Micrometer 可观测性配置",
        "JVM 调优与性能分析"
      ]
    },
    {
      "part": "卷五　案例一：建筑工程实验室管理系统（第037-046章）",
      "items": [
        "项目立项与需求分析：从检测业务到功能清单",
        "架构设计：分层架构与数据模型骨架",
        "检测字典管理：专项、检测项目与参数的实体设计",
        "接样登记与流程状态机：提交、退回与流转历史",
        "检测记录管理：数据录入、更新与结果改判",
        "报告审核流程：审核提交与流程服务设计",
        "统计汇总接口：报告汇总与状态聚合查询",
        "检测标准目录：标准、参数界面与连接表设计",
        "Docker 部署实战：镜像构建与 VPS 交付脚本",
        "项目总结：从需求到交付的全链路复盘"
      ]
    },
    {
      "part": "卷六　案例二：SaaS 统一身份管理系统（第047-056章）",
      "items": [
        "多租户架构设计：租户模型与数据层落点",
        "平台租户管理与应用订阅：Admin API 设计",
        "成员管理与密码登录：JWT 签发与失败锁定",
        "租户上下文与数据隔离：TenantContext 实现行级隔离",
        "OAuth2 授权码模式：authorize 与 token 端点实现",
        "OAuth 应用管理：client 注册、元数据与启停",
        "审计基建：时间戳拦截器与审计字段规范",
        "菜单与权限矩阵：角色授权与有效菜单查询",
        "Docker 部署与交付物：从镜像到 VPS 上线",
        "项目总结：SaaS 身份平台的复盘与运维清单"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.2.2 Spring Boot 为什么能解决这些问题",
      "lang": "text",
      "code": "\n**正确认知：**\n\nSpring Boot 本质上是 Spring Framework 的**一层自动化封装**。它的核心价值在于：\n\n表1-2　Spring Boot 核心能力\n\n| 核心能力 | 作用 |\n|---------|------|\n| 起步依赖（Starter）| 引入一个 `spring-boot-starter-web`，所有相关依赖自动引入且版本经过匹配 |\n| 自动配置（Auto-configuration）| 启动时自动检测 classpath，按约定自动配置 DataSource、Tomcat 等 |\n| 嵌入式服务器 | 一个可执行 JAR 内置嵌入式 Tomcat，无需手动安装配置 |\n\nSpring Boot 在 Spring 生态中的位置：\n\n```text {title=\"Spring 生态分层示意图\"}\n┌─────────────────────────────────────────────────────────────┐\n│                      Spring 生态                             │\n│  ┌───────────────────────────────────────────────────────┐  │\n│  │                    Spring Boot                        │  │\n│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐  │  │\n│  │  │ Auto-config│ │  Starters   │ │ Embedded Server │  │  │\n│  │  └─────────────┘ └─────────────┘ └─────────────────┘  │  │\n│  └───────────────────────────────────────────────────────┘  │\n│  ┌───────────────────────────────────────────────────────┐  │\n│  │              Spring Framework                          │  │\n│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │  │\n│  │  │   Core    │ │   MVC    │ │   Data   │ │Security│  │  │\n│  │ └──────────┘ └──────────┘ └──────────┘ └────────┘  │  │\n│  └───────────────────────────────────────────────────────┘  │\n└─────────────────────────────────────────────────────────────┘"
    },
    {
      "heading": "1.2.2 Spring Boot 为什么能解决这些问题",
      "lang": "text",
      "code": "\n**为什么先讲动机？** 很多初学者跳过\"为什么\"直接搜索\"Spring Boot 教程\"，发现配置少了很多，以为这就是\"简化\"，但并不理解 Spring Boot 在背后做了什么。后果是：**当自动配置失效时，完全不知道怎么排查**。\n\n<!-- src:kp-001-02 -->\n\n### 1.2.3 你真的需要 Spring Boot 吗？\n\n表1-3　Spring MVC 与 Spring Boot 选型对比\n\n| 场景 | 推荐方案 | 理由 |\n|-----|---------|------|\n| 项目需要精确控制每一个 Bean 的创建过程 | 传统 Spring MVC | 自动配置屏蔽了太多细节 |\n| 项目必须运行在老版本 Spring（3.x）上 | 传统 Spring MVC | Spring Boot 3.x 最低支持 Spring Framework 6.x（Java 17+） |\n| 团队对 Spring Boot 完全陌生且没有学习时间 | 传统 Spring MVC | 盲目上手只会增加风险 |\n| 遗留系统，需要逐步迁移而非重写 | 渐进式迁移 | Spring Boot 可以无缝集成 |\n| 新项目启动，需要快速出 MVP | Spring Boot | — |\n| 希望专注业务逻辑而非基础设施 | Spring Boot | — |\n| 需要构建微服务架构 | Spring Boot（通过 Spring Cloud） | — |\n| 希望 CI/CD 流程更顺畅 | Spring Boot（单 JAR 部署） | — |\n\n**对于本书的目标读者（具备 Java 基础，想学习 Spring Boot 企业级开发）**，直接使用 Spring Boot。你来这里的目的就是学习如何\"交付生产级应用\"，而不是纠结于 XML 配置文件的语法。\n\n<!-- src:kp-001-01 -->\n\n---\n\n## 1.3　动手做一遍\n\n### 1.3.1 使用 Spring Initializr 创建项目\n\nSpring Initializr（[start.spring.io](https://start.spring.io)）是 Spring 官方提供的项目初始化工具，可以生成完整的 Spring Boot 项目骨架。\n\n**步骤 1：访问 Spring Initializr**\n\n打开浏览器，访问 **https://start.spring.io**\n\n**步骤 2：填写项目元数据**\n\n表1-4　Spring Initializr 项目元数据\n\n| 字段 | 值 | 说明 |\n|-----|---|------|\n| Project | `Maven` | 本书统一使用 Maven 作为构建工具 |\n| Language | `Java` | — |\n| Spring Boot | `3.4.x` | 最新稳定版 |\n| Group | `com.example` | 公司域名反写 |\n| Artifact | `demo` | 项目名称，全小写 |\n| Dependencies | `Spring Web` | 点击 Add dependencies 添加 |\n\n**步骤 3：生成并解压项目**\n\n点击 **GENERATE** 下载 `demo.zip`，解压后结构如下：\n\n```text {title=\"demo 项目目录结构\"}\ndemo/\n├── pom.xml\n├── src/\n│   ├── main/\n│   │   ├── java/com/example/demo/\n│   │   │   └── DemoApplication.java",
      "note": "… excerpt truncated (66 lines total) — see the book for the full listing."
    }
  ],
  "caseRepo": "https://github.com/zcqiand/spring-boot-book",
  "caseRepos": [
    {
      "url": "https://github.com/zcqiand/lab-management-system-springboot",
      "label": {
        "en": "Lab management system — real multi-tenant project",
        "zh": "实验室管理系统——真实多租户项目"
      }
    },
    {
      "url": "https://github.com/zcqiand/saas-identity-platform-springboot",
      "label": {
        "en": "SaaS identity platform — real production project",
        "zh": "SaaS 身份认证平台——真实生产项目"
      }
    }
  ],
  "videos": [],
  "mirrorOf": "zh-tw"
}
---
> Spring Boot 從入門到專案實踐 — 掌握 Spring Boot 3.x + Java 21企業級開發：從自動配置到生產級多租戶架構

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.com/dp/B0H3Y8YPWK