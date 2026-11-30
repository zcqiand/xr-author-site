---
{
  "slug": "spring-boot",
  "lang": "zh-tw",
  "title": "Spring Boot 從入門到專案實踐",
  "subtitle": "掌握 Spring Boot 3.x + Java 21企業級開發：從自動配置到生產級多租戶架構",
  "series": "backend",
  "asin": "B0H3Y8YPWK",
  "market": "com",
  "format": "kindle",
  "buyLinks": [],
  "onSale": true,
  "cover": "/covers/spring-boot-zh-tw.jpg",
  "description": "在 2024 年的一個企業級項目中，我們需要將一個傳統的 Spring MVC 應用逐步遷移到 Spring Boot 3.x。項目不大，但踩的坑不少：自動配置不生效、ComponentScan 邊界問題、事務傳播行為踩坑、Docker 容器化後連接池配置失效……每個問題都花了幾個小時甚至幾天才解決。 這些問題的根源在於：市面上的 Spring Boot 書籍大多基於2.x 版本編寫，而 Spring Boot 3.x 帶來了革命性的變化——Java 17+ 成為底線、Java 21 成為主流、Spring Framework 6.x 帶來了新的註解和配置方式、虛擬線程等新特性正在改變我們編寫併發代碼的方式。 這本書，就是我踩過這些坑之後的經驗總結。",
  "faq": [],
  "toc": [
    {
      "part": "卷一　入門與基礎（第001-009章）",
      "items": [
        "Spring Boot 概述與定位",
        "安裝與初始化",
        "項目初始化（Spring Initializr）",
        "自動配置原理解析",
        "Bean 與依賴注入",
        "配置管理",
        "Spring Boot Starter 依賴",
        "日誌與調試",
        "健康檢查與端點"
      ]
    },
    {
      "part": "卷二　Web 開發與數據處理（第010-018章）",
      "items": [
        "REST API 設計原則",
        "@RestController 與@RequestMapping",
        "請求參數處理",
        "響應處理與數據轉換",
        "表單驗證與 BindingResult",
        "異常處理與@ControllerAdvice",
        "跨域配置",
        "攔截器與過濾器",
        "WebSocket 實時通信"
      ]
    },
    {
      "part": "卷三　數據訪問與持久化（第019-027章）",
      "items": [
        "Spring Data JPA 快速上手",
        "實體映射與註解",
        "Repository 接口與自定義查詢",
        "事務管理",
        "Redis 緩存應用",
        "MongoDB 非關係型數據",
        "數據庫連接池",
        "數據初始化與數據庫遷移（Flyway/Liquibase）",
        "卷三綜合項目：數據訪問層"
      ]
    },
    {
      "part": "卷四　安全、部署與可觀測性（第028-036章）",
      "items": [
        "Spring Security 認證授權",
        "JWT 與 Token",
        "OAuth2社交登錄",
        "Docker 容器化",
        "Docker Compose 多容器編排",
        "Kubernetes 部署基礎",
        "Actuator 監控端點",
        "Micrometer 可觀測性配置",
        "JVM 調優與性能分析"
      ]
    },
    {
      "part": "卷五　案例一：建築工程實驗室管理系統（第037-046章）",
      "items": [
        "項目立項與需求分析：從檢測業務到功能清單",
        "架構設計：分層架構與數據模型骨架",
        "檢測字典管理：專項、檢測項目與參數的實體設計",
        "接樣登記與流程狀態機：提交、退回與流轉歷史",
        "檢測記錄管理：數據錄入、更新與結果改判",
        "報告審核流程：審核提交與流程服務設計",
        "統計彙總接口：報告彙總與狀態聚合查詢",
        "檢測標準目錄：標準、參數界面與連接表設計",
        "Docker 部署實戰：鏡像構建與 VPS 交付腳本",
        "項目總結：從需求到交付的全鏈路復盤"
      ]
    },
    {
      "part": "卷六　案例二：SaaS 統一身份管理系統（第047-056章）",
      "items": [
        "多租戶架構設計：租戶模型與數據層落點",
        "平臺租戶管理與應用訂閱：Admin API 設計",
        "成員管理與密碼登錄：JWT 簽發與失敗鎖定",
        "租戶上下文與數據隔離：TenantContext 實現行級隔離",
        "OAuth2 授權碼模式：authorize 與 token 端點實現",
        "OAuth 應用管理：client 註冊、元數據與啟停",
        "審計基建：時間戳攔截器與審計字段規範",
        "菜單與權限矩陣：角色授權與有效菜單查詢",
        "Docker 部署與交付物：從鏡像到 VPS 上線",
        "項目總結：SaaS 身份平臺的復盤與運維清單"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.2.2 Spring Boot 為什麼能解決這些問題",
      "lang": "text",
      "code": "\n**正確認知：**\n\nSpring Boot 本質上是 Spring Framework 的**一層自動化封裝**。它的核心價值在於：\n\n表1-2　Spring Boot 核心能力\n\n| 核心能力 | 作用 |\n|---------|------|\n| 起步依賴（Starter）| 引入一個 `spring-boot-starter-web`，所有相關依賴自動引入且版本經過匹配 |\n| 自動配置（Auto-configuration）| 啟動時自動檢測 classpath，按約定自動配置 DataSource、Tomcat 等 |\n| 嵌入式服務器 | 一個可執行 JAR 內置嵌入式 Tomcat，無需手動安裝配置 |\n\nSpring Boot 在 Spring 生態中的位置：\n\n```text {title=\"Spring 生態分層示意圖\"}\n┌─────────────────────────────────────────────────────────────┐\n│                      Spring 生態                             │\n│  ┌───────────────────────────────────────────────────────┐  │\n│  │                    Spring Boot                        │  │\n│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐  │  │\n│  │  │ Auto-config│ │  Starters   │ │ Embedded Server │  │  │\n│  │  └─────────────┘ └─────────────┘ └─────────────────┘  │  │\n│  └───────────────────────────────────────────────────────┘  │\n│  ┌───────────────────────────────────────────────────────┐  │\n│  │              Spring Framework                          │  │\n│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │  │\n│  │  │   Core    │ │   MVC    │ │   Data   │ │Security│  │  │\n│  │ └──────────┘ └──────────┘ └──────────┘ └────────┘  │  │\n│  └───────────────────────────────────────────────────────┘  │\n└─────────────────────────────────────────────────────────────┘"
    },
    {
      "heading": "1.2.2 Spring Boot 為什麼能解決這些問題",
      "lang": "text",
      "code": "\n**為什麼先講動機？** 很多初學者跳過\"為什麼\"直接搜索\"Spring Boot 教程\"，發現配置少了很多，以為這就是\"簡化\"，但並不理解 Spring Boot 在背後做了什麼。後果是：**當自動配置失效時，完全不知道怎麼排查**。\n\n<!-- src:kp-001-02 -->\n\n### 1.2.3 你真的需要 Spring Boot 嗎？\n\n表1-3　Spring MVC 與 Spring Boot 選型對比\n\n| 場景 | 推薦方案 | 理由 |\n|-----|---------|------|\n| 項目需要精確控制每一個 Bean 的創建過程 | 傳統 Spring MVC | 自動配置屏蔽了太多細節 |\n| 項目必須運行在老版本 Spring（3.x）上 | 傳統 Spring MVC | Spring Boot 3.x 最低支持 Spring Framework 6.x（Java 17+） |\n| 團隊對 Spring Boot 完全陌生且沒有學習時間 | 傳統 Spring MVC | 盲目上手只會增加風險 |\n| 遺留系統，需要逐步遷移而非重寫 | 漸進式遷移 | Spring Boot 可以無縫集成 |\n| 新項目啟動，需要快速出 MVP | Spring Boot | — |\n| 希望專注業務邏輯而非基礎設施 | Spring Boot | — |\n| 需要構建微服務架構 | Spring Boot（通過 Spring Cloud） | — |\n| 希望 CI/CD 流程更順暢 | Spring Boot（單 JAR 部署） | — |\n\n**對於本書的目標讀者（具備 Java 基礎，想學習 Spring Boot 企業級開發）**，直接使用 Spring Boot。你來這裡的目的就是學習如何\"交付生產級應用\"，而不是糾結於 XML 配置文件的語法。\n\n<!-- src:kp-001-01 -->\n\n---\n\n## 1.3　動手做一遍\n\n### 1.3.1 使用 Spring Initializr 創建項目\n\nSpring Initializr（[start.spring.io](https://start.spring.io)）是 Spring 官方提供的項目初始化工具，可以生成完整的 Spring Boot 項目骨架。\n\n**步驟 1：訪問 Spring Initializr**\n\n打開瀏覽器，訪問 **https://start.spring.io**\n\n**步驟 2：填寫項目元數據**\n\n表1-4　Spring Initializr 項目元數據\n\n| 字段 | 值 | 說明 |\n|-----|---|------|\n| Project | `Maven` | 本書統一使用 Maven 作為構建工具 |\n| Language | `Java` | — |\n| Spring Boot | `3.4.x` | 最新穩定版 |\n| Group | `com.example` | 公司域名反寫 |\n| Artifact | `demo` | 項目名稱，全小寫 |\n| Dependencies | `Spring Web` | 點擊 Add dependencies 添加 |\n\n**步驟 3：生成並解壓項目**\n\n點擊 **GENERATE** 下載 `demo.zip`，解壓後結構如下：\n\n```text {title=\"demo 項目目錄結構\"}\ndemo/\n├── pom.xml\n├── src/\n│   ├── main/\n│   │   ├── java/com/example/demo/\n│   │   │   └── DemoApplication.java",
      "note": "… excerpt truncated (66 lines total) — see the book for the full listing."
    }
  ],
  "caseRepo": "https://github.com/zcqiand/spring-boot-book",
  "caseRepos": [
    {
      "url": "https://github.com/zcqiand/lab-management-system-springboot",
      "label": {
        "en": "Lab management system — real multi-tenant project",
        "zh": "實驗室管理系統——真實多租戶項目"
      }
    },
    {
      "url": "https://github.com/zcqiand/saas-identity-platform-springboot",
      "label": {
        "en": "SaaS identity platform — real production project",
        "zh": "SaaS 身份認證平臺——真實生產項目"
      }
    }
  ],
  "videos": []
}
---
> Spring Boot 從入門到專案實踐 — 掌握 Spring Boot 3.x + Java 21企業級開發：從自動配置到生產級多租戶架構

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.com/dp/B0H3Y8YPWK