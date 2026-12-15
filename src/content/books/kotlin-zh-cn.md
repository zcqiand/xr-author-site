---
{
  "slug": "kotlin",
  "lang": "zh-cn",
  "title": "Kotlin 從入門到專案實踐",
  "subtitle": "Kotlin 2.4（K2 編譯器）+ Ktor 3 全路徑教程，從零基礎到雙企業級案例倉",
  "series": "backend",
  "asin": "B0HQ16BN7L",
  "market": "com",
  "format": "kindle",
  "buyLinks": [],
  "onSale": false,
  "cover": "/covers/kotlin-zh-cn.jpg",
  "description": "2026 年的 Kotlin，和 2018 年的 Kotlin 已经是两门不同的技术。 这是许多 Kotlin 学习者的共同处境。翻开市面现有的中文 Kotlin 图书，你大概率会遇到这样的场景： - 书里的语法示例停在 Kotlin 1.1-1.3 时代，与 2.x 编译器的行为和提示对不上 - 并发章节推荐的写法早被结构化并发取代，照着写会留下协程泄漏的隐患 - 想学服务端开发，书里却找不到任何一个现代 Kotlin Web 框架的完整项目 - 代码片段很多，完整项目很少，学完还是不知道怎么交付一个真实系统 问题不在于语言难学，而在于你手里的资料停在了五年前。",
  "faq": [],
  "toc": [
    {
      "part": "读者定位",
      "items": [
        "零基础或仅有少量编程经验（如一点 Java 基础）的初学者",
        "想从 Java 迁移到 Kotlin 的后端开发者",
        "无硬性编程前置，本书从环境搭建讲起",
        "有任意语言的入门经验（如一点 Java 基础）更顺",
        "基本的开发环境使用经验",
        "不假设你写过 Kotlin",
        "决策导向：每个技术点都给出适用场景与选型理由",
        "案例仓 clone 即跑、测试全绿、无第三方 API Key"
      ]
    },
    {
      "part": "第1章　为什么是 Kotlin：2.x 时代的生态位",
      "items": [
        "交付：能说清 Kotlin 解决什么问题、K2 编译器带来了什么，跑通第一个程序"
      ]
    },
    {
      "part": "第2章　开发环境与工程骨架：JDK 21 + IntelliJ + Gradle",
      "items": [
        "交付：建一个可运行的 Gradle Kotlin 工程，读懂 build.gradle.kts 与项目结构"
      ]
    },
    {
      "part": "第3章　变量、基本类型与字符串模板",
      "items": [
        "交付：掌握 val/var、类型推断、可空类型标注与字符串模板，能写类型正确的小程序"
      ]
    },
    {
      "part": "第4章　空安全：Kotlin 的第一道分水岭",
      "items": [
        "交付：掌握 ?.、?:、!!、let 的使用场景与 NPE 消除思路，给出安全调用决策框架"
      ]
    },
    {
      "part": "第5章　控制流与表达式化：when 的全部形态",
      "items": [
        "交付：掌握 when 的四种形态（带主语/不带/类型/区间）与表达式化思维，能替换复杂 if-else 链"
      ]
    },
    {
      "part": "第6章　函数与 Lambda：默认参数、高阶函数入门",
      "items": [
        "交付：掌握函数全形态与 lambda、函数类型、具名参数，能写接收回调的函数"
      ]
    },
    {
      "part": "第7章　集合与函数式操作：map/filter/reduce",
      "items": [
        "交付：掌握 List/Set/Map 操作符族与序列惰性求值，能对真实数据集做链式变换"
      ]
    },
    {
      "part": "第8章　卷一实战：命令行待办工具",
      "items": [
        "交付：独立交付一个带持久化的命令行待办清单工具（读文件/解析参数/输出）"
      ]
    },
    {
      "part": "第9章　类与对象：构造、init 与可见性",
      "items": [
        "交付：掌握主/次构造、init 块、属性与可见性修饰符，能设计封装合理的类"
      ]
    },
    {
      "part": "第10章　继承、接口与 open 的默认哲学",
      "items": [
        "交付：掌握 open/final 默认、接口默认实现与抽象类，能对「该不该可继承」给出理由"
      ]
    },
    {
      "part": "第11章　数据类、密封类与 object 三件套",
      "items": [
        "交付：掌握 data class/sealed class/object 的适用场景，能用密封类建模受限状态机"
      ]
    },
    {
      "part": "第12章　扩展函数与扩展属性",
      "items": [
        "交付：掌握扩展的解析规则与局限，能给第三方类型写安全扩展"
      ]
    },
    {
      "part": "第13章　泛型与委托：型变、reified 与属性委托",
      "items": [
        "交付：掌握 in/out 型变、reified 实化与 by/lazy 委托，能设计自己的泛型 API 与委托属性"
      ]
    },
    {
      "part": "第14章　运算符重载与作用域函数决策框架",
      "items": [
        "交付：掌握 operator/infix 与五个作用域函数的选择决策表，能对任意代码段选出正确写法"
      ]
    },
    {
      "part": "第15章　卷二实战：图书管理领域建模",
      "items": [
        "交付：用数据类/密封类/扩展完成一个带单元测试的领域模型小项目"
      ]
    },
    {
      "part": "第16章　异步之痛与协程心智模型：suspend",
      "items": [
        "交付：理解挂起 vs 阻塞的本质区别，掌握 suspend 函数与第一个协程（第二道分水岭）"
      ]
    },
    {
      "part": "第17章　结构化并发：作用域、Job 与异常",
      "items": [
        "交付：掌握 CoroutineScope/launch/async、取消传播与异常处理，能写不泄漏的并发代码"
      ]
    },
    {
      "part": "第18章　Flow：响应式数据流",
      "items": [
        "交付：掌握 cold flow/StateFlow/SharedFlow 的选型与操作符，能实现数据变更订阅"
      ]
    },
    {
      "part": "第19章　Java 互操作与迁移策略",
      "items": [
        "交付：掌握 Kotlin/Java 互调的平台类型、@Jvm 系列注解，能对既有 Java 类做增量迁移"
      ]
    },
    {
      "part": "第20章　Gradle 进阶与多模块工程",
      "items": [
        "交付：掌握 version catalog、多模块拆分与依赖收敛，能把单模块工程重构为多模块"
      ]
    },
    {
      "part": "第21章　测试：JUnit 与质量门控",
      "items": [
        "交付：掌握单元测试/参数化测试/断言风格，理解 ktfmt+detekt 静态门控流水线"
      ]
    },
    {
      "part": "第22章　Ktor 入门：第一个 HTTP 服务",
      "items": [
        "交付：从零起一个 Ktor 服务：路由、JSON 序列化、配置与热重载"
      ]
    },
    {
      "part": "第23章　数据访问：Exposed + PostgreSQL",
      "items": [
        "交付：掌握表定义、DSL 查询与事务边界，能对数据库做增删改查并写集成测试"
      ]
    },
    {
      "part": "第24章　认证与中间件：JWT、错误处理与日志",
      "items": [
        "交付：掌握 JWT 认证流水线、统一异常处理与结构化日志，能保护一组 API"
      ]
    },
    {
      "part": "第25章　卷三实战：迷你任务管理 API",
      "items": [
        "交付：独立交付一个带认证与持久化的完整 REST API（含测试）"
      ]
    },
    {
      "part": "第26章　Ktor 深入：架构决策与 Spring Boot 4 桥接",
      "items": [
        "交付：掌握分层架构/依赖注入/OpenAPI 决策框架，能把 Ktor 经验映射到 Spring Boot 4（Kotlin 2.2+ 基线），理解两栈差异与迁移路径"
      ]
    },
    {
      "part": "第27章　KMP 与 Compose Multiplatform 展望",
      "items": [
        "交付：理解 Kotlin 跨平台的能力边界与适用场景，能判断自己的项目该不该上 KMP"
      ]
    },
    {
      "part": "第28章　项目一启动：实验室管理系统需求与架构",
      "items": [
        "交付：完成需求梳理、架构设计与模块划分，建立项目一的工程骨架"
      ]
    },
    {
      "part": "第29章　项目一：数据模型与仓储层",
      "items": [
        "交付：落库核心数据模型与 Exposed 仓储层，含迁移与种子数据"
      ]
    },
    {
      "part": "第30章　项目一：检测业务模块与流程引擎",
      "items": [
        "交付：交付检测能力网核心 API 与跨模块协作流程，含角色权限控制"
      ]
    },
    {
      "part": "第31章　项目一：测试防线、门控与部署收官",
      "items": [
        "交付：建立四级门控与 CI 并容器化部署，全链路复盘与纪律交接"
      ]
    },
    {
      "part": "第32章　项目二启动：SaaS 多租户多应用身份平台设计",
      "items": [
        "交付：完成多租户架构设计与租户隔离方案选型"
      ]
    },
    {
      "part": "第33章　项目二：租户管理与数据隔离",
      "items": [
        "交付：交付租户生命周期管理与行级数据隔离实现"
      ]
    },
    {
      "part": "第34章　项目二：认证、SSO 与 RBAC 菜单授权",
      "items": [
        "交付：交付自签 JWT 双令牌认证、单点登录链路与角色-权限-菜单矩阵"
      ]
    },
    {
      "part": "第35章　全书收官：从语言到工程",
      "items": [
        "交付：一条代表性请求全链路点名回访，纪律交接清单交付，能力地图收束"
      ]
    },
    {
      "part": "附录",
      "items": [
        "附录 A：开发环境搭建与常见问题排查",
        "附录 B：术语表",
        "附录 C：案例仓运行指南",
        "附录 D：混淆对速查索引（P01-P15）"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.3 K2 编译器：1.x 与 2.x 的代际分水岭",
      "lang": "text",
      "code": "\n这段代码在 1.x 的老编译器（K1）和 2.x 的 K2 下输出完全一致：一行「你好，Kotlin」。真正的差异发生在你看不见的地方：编译器干活的过程，以及 IDE 帮你改代码时的体验。两代工具链的体验差异逐环节对照如表 1-2 所示。\n\n表1-2　同一程序在 1.x 与 2.x 工具链下的体验差异\n\n| 关注点 | 1.x 时代（K1） | 2.x 时代（K2） |\n|--------|----------------|----------------|\n| 编译速度 | 增量编译尚可，大项目全量编译明显偏慢 | 编译管线重写后速度提升显著，大项目体感尤其明显 |\n| 错误诊断 | 报错信息有时含糊，偶有指向不准的误报 | 报错位置与原因更精准，误报明显减少 |\n| IDE 分析 | 代码补全与高亮偶尔卡顿、滞后于输入 | 编辑器分析与编译器共享同一套前端，响应更快更一致 |\n| 多平台管线 | 各目标平台编译链路割裂，维护成本高 | 统一的前端架构让多平台（JVM/JS/Native）共用一套分析基础 |\n\n这张表不必逐格背下来，抓住一个判断就够：K1 与 K2 的差别不是「多了一个功能」，而是「同一套语言，底下换了一台更快的分析机器」。也正因为 K2 的前端与 IDE 共享实现，你在编辑器里看到的红色波浪线，和命令行编译报的错，说的是同一件事——这个一致性在 1.x 时代是保证不了的。\n\n对初学者还有一层实际影响：越新的工具链，报错越「说人话」。你后面几章必然会写出编译不过的代码（这是好事），K2 给出的诊断信息能让你更快定位到自己错在哪一行、错在哪个类型上。\n\n编译器的代际差，最终都折算成开发者的等待时间。概念账到这里算清了，下一节把这台新机器真正点着：跑通你的第一个 Kotlin 程序。\n\n## 1.4 跑通你的第一个 Kotlin 程序\n\n本节不急着搭建完整的工程环境（那是第 2 章的事），先用命令行编译器把一段代码真正跑起来——亲眼看到输出，比理解十个概念都重要。\n\n开工前先备齐两样东西：\n\n- **JDK 21**：Kotlin 最终运行在 JVM 上，编译和运行都离不开它；\n- **Kotlin 命令行编译器 kotlinc（2.4.x）**：本章只用它做编译，获取与安装方式在第 2 章有完整步骤，此处不再展开。\n\n两样就绪后，按下面的结构建好目录。先建目录再写代码，是为了从第一个程序起就习惯 Gradle 的标准布局——这个布局第 2 章搭工程时原样沿用，现在熟悉一次即可。\n\n```text {title=\"第一个 Kotlin 程序的目录结构（Gradle 标准布局的雏形）\"}\nhello/\n└── src/\n    └── main/\n        └── kotlin/\n            └── hello/\n                └── HelloKotlin.kt"
    },
    {
      "heading": "1.4 跑通你的第一个 Kotlin 程序",
      "lang": "text",
      "code": "\n目录树里 `src/main/kotlin` 是 Gradle 约定的源码根目录，其下的 `hello/` 与代码中的包名对应。接下来写源码。\n\n```kotlin {title=\"代码清单1-2 HelloKotlin.kt——第一个完整的 Kotlin 程序\"}\npackage hello\n\nimport java.time.LocalDate\nimport kotlin.KotlinVersion\n\nfun main() {\n    // Kotlin 1.3 起 main 可以不写 args 参数，这行省略是合法的；\n    // 本章用不到命令行输入，少写一个参数就少解释一个概念\n    //\n    // KotlinVersion.CURRENT 读的是随 jar 一起打包的 Kotlin 运行库版本：\n    // 用它而非硬编码字符串，是为了确认「跑起来的」确实是新运行库，\n    // 而不是源码里写死的自我介绍\n    val runtimeVersion = KotlinVersion.CURRENT.toString()\n\n    // 用 java.time.LocalDate 而非老的 Date 类：\n    // 后者的大多数构造器与方法自 JDK 1.1 起就被标记为过时，\n    // 官方推荐用 java.time 包替代，新代码没有理由再碰它\n    val today = LocalDate.now()\n\n    println(\"Hello, Kotlin $runtimeVersion!\")\n    println(\"今天：$today\")\n    println(\"JVM 版本：${System.getProperty(\"java.version\")}\")\n}"
    }
  ],
  "caseRepo": "https://github.com/zcqiand/kotlin-book",
  "caseRepos": [],
  "videos": [],
  "mirrorOf": "zh-tw"
}
---
> Kotlin 從入門到專案實踐 — Kotlin 2.4（K2 編譯器）+ Ktor 3 全路徑教程，從零基礎到雙企業級案例倉

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.com/dp/B0HQ16BN7L