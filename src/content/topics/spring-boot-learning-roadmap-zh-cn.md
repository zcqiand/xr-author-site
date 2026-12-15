---
slug: spring-boot-learning-roadmap
lang: zh-cn
title: "Spring Boot 学习路线 2026：从第一个 REST API 到生产级应用"
description: "2026 年学 Spring Boot 的分阶段路线图——先核心平台，再 Spring Data JPA 数据访问，然后安全与测试，最后生产部署，每阶段附明确的过关标准与书籍推荐。"
relatedBooks: ["spring-boot", "postgresql"]
---

2026 年，Spring Boot 仍是 Java 后端的默认选择——招聘市场也仍然点名要它。但多数教程止步于「Hello, REST」。这条路线图带你从第一个接口走到生产级应用，共四个阶段，每阶段有明确的过关标准。

## 阶段一 — 核心平台：依赖注入、自动配置、REST（2〜4 周）

先理解 Spring Boot *为什么*能工作，再背注解：

- 依赖注入与应用上下文——`@Component`、`@Service`、`@Bean` 到底做了什么。
- 自动配置如何决定装配内容，以及如何安全地覆盖它。
- 编写 REST 控制器：路由映射、参数校验、异常处理、DTO 边界。

过关标准：你能讲清楚从 `SpringApplication.run()` 到第一个 HTTP 响应之间发生了什么，而不是含糊带过。

## 阶段二 — 真实数据：Spring Data JPA 与 PostgreSQL（3〜5 周）

自学开发者最常见的缺口在这里，面试官也最爱在这里下钻：

- 实体映射与关联关系（以及什么时候*不该*用 `@OneToMany`）。
- Repository 抽象与自定义 JPQL/原生查询的边界。
- 事务：传播行为、回滚规则，以及引发 N+1 查询的懒加载陷阱。
- 用 Flyway 或 Liquibase 管理数据库迁移，弃用 `ddl-auto=update`。

这一阶段要搭配真实 PostgreSQL，不要用内存版 H2——内存库恰好把生产环境会暴露的问题（锁、迁移、连接池）全藏掉了。[Spring Boot 从入门到项目实践](/zh-cn/books/spring-boot/)与[PostgreSQL 开发者实战](/zh-cn/books/postgresql/)正是按成对使用来写的：一本造应用，一本讲应用底下的数据库，两本都以完整可运行项目收尾。

## 阶段三 — 安全与测试（2〜4 周）

- Spring Security 6：过滤器链、`SecurityFilterChain` Bean、面向 API 的 JWT 无状态认证。
- 测试金字塔：Mockito 单元测试、切片测试（`@DataJpaTest`、`@WebMvcTest`）、薄薄一层全量 `@SpringBootTest` 兜底。
- 用 Testcontainers 对真实 PostgreSQL 实例跑集成测试。

过关标准：项目有跑真实集成测试的绿色 CI 流水线，并且你能在不看博客抄作业的前提下加上基于令牌的认证。

## 阶段四 — 生产化课题（持续进行）

- 多环境配置 Profile 与密钥外置。
- Actuator、健康检查与指标。
- Docker 打包与部署。
- 可观测性基础：结构化日志与链路追踪。

## 常见错误

- **背注解代替理解模型。** Spring Boot 很大，但它是*自洽*的——吃透上下文与配置模型，注解自然就懂了。
- **学 JPA 不学 SQL。** 两者你都需要，ORM 不是替代品。
- **教程收集癖。** 一个做到生产的项目，胜过十个烂尾 demo。

想要一本书走完这条路线并内含两个完整项目，[Spring Boot 从入门到项目实践](/zh-cn/books/spring-boot/)就是为此而写；2026 年从零起步的话，框架与数据库并进（[PostgreSQL 开发者实战](/zh-cn/books/postgresql/)）是 Java 生态里回报率最高的组合。
