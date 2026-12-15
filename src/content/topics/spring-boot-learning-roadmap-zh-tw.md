---
slug: spring-boot-learning-roadmap
lang: zh-tw
title: "Spring Boot 學習路線 2026：從第一個 REST API 到生產級應用"
description: "2026 年學 Spring Boot 的分階段路線圖——先核心平台，再 Spring Data JPA 資料存取，然後安全與測試，最後生產部署，每階段附明確的過關標準與書籍推薦。"
relatedBooks: ["spring-boot", "postgresql"]
---

2026 年，Spring Boot 仍是 Java 後端的預設選擇——招募市場也仍然點名要它。但多數教學止步於「Hello, REST」。這條路線圖帶你從第一個介面走到生產級應用，共四個階段，每階段有明確的過關標準。

## 階段一 — 核心平台：依賴注入、自動配置、REST（2〜4 週）

先理解 Spring Boot *為什麼*能運作，再背註解：

- 依賴注入與應用程式上下文——`@Component`、`@Service`、`@Bean` 到底做了什麼。
- 自動配置如何決定裝配內容，以及如何安全地覆蓋它。
- 撰寫 REST 控制器：路由映射、參數驗證、例外處理、DTO 邊界。

過關標準：你能講清楚從 `SpringApplication.run()` 到第一個 HTTP 回應之間發生了什麼，而不是含糊帶過。

## 階段二 — 真實資料：Spring Data JPA 與 PostgreSQL（3〜5 週）

自學開發者最常見的缺口在這裡，面試官也最愛在這裡下鑽：

- 實體映射與關聯關係（以及什麼時候*不該*用 `@OneToMany`）。
- Repository 抽象與自訂 JPQL/原生查詢的邊界。
- 交易：傳播行為、回滾規則，以及引發 N+1 查詢的懶載入陷阱。
- 用 Flyway 或 Liquibase 管理資料庫遷移，棄用 `ddl-auto=update`。

這一階段要搭配真實 PostgreSQL，不要用記憶體版 H2——記憶體庫恰好把生產環境會暴露的問題（鎖、遷移、連線池）全藏掉了。[Spring Boot 從入門到專案實踐](/zh-tw/books/spring-boot/)與[PostgreSQL 開發者實戰](/zh-tw/books/postgresql/)正是按成對使用來寫的：一本造應用，一本講應用底下的資料庫，兩本都以完整可執行專案收尾。

## 階段三 — 安全與測試（2〜4 週）

- Spring Security 6：過濾器鏈、`SecurityFilterChain` Bean、面向 API 的 JWT 無狀態認證。
- 測試金字塔：Mockito 單元測試、切片測試（`@DataJpaTest`、`@WebMvcTest`）、薄薄一層全量 `@SpringBootTest` 兜底。
- 用 Testcontainers 對真實 PostgreSQL 實例跑整合測試。

過關標準：專案有跑真實整合測試的綠色 CI 流水線，並且你能在不看部落格抄作業的前提下加上基於權杖的認證。

## 階段四 — 生產化課題（持續進行）

- 多環境設定 Profile 與金鑰外置。
- Actuator、健康檢查與指標。
- Docker 打包與部署。
- 可觀測性基礎：結構化日誌與鏈路追蹤。

## 常見錯誤

- **背註解代替理解模型。** Spring Boot 很大，但它是*自洽*的——吃透上下文與配置模型，註解自然就懂了。
- **學 JPA 不學 SQL。** 兩者你都需要，ORM 不是替代品。
- **教學收集癖。** 一個做到生產的專案，勝過十個爛尾 demo。

想要一本書走完這條路線並內含兩個完整專案，[Spring Boot 從入門到專案實踐](/zh-tw/books/spring-boot/)就是為此而寫；2026 年從零起步的話，框架與資料庫並進（[PostgreSQL 開發者實戰](/zh-tw/books/postgresql/)）是 Java 生態裡報酬率最高的組合。
