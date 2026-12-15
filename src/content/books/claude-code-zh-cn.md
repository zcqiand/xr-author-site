---
{
  "slug": "claude-code",
  "lang": "zh-cn",
  "title": "Claude Code 從入門到專案實踐",
  "subtitle": "從命令入門到 RPG 與財務系統雙專案交付",
  "series": "ai-agents",
  "asin": "B0H3M3B8GG",
  "market": "com",
  "format": "kindle",
  "buyLinks": [],
  "onSale": false,
  "cover": "/covers/claude-code-zh-cn.jpg",
  "description": "我非常高兴向你介绍这本书，它将帮助你掌握与 Claude Code 协同开发项目的方法，成为一名真正高效的代理式编码（Agentic Coding）实践者。Claude Code 不是\"下一个代码补全工具\"，它代表了 AI 辅助软件开发的一次范式跃迁——从帮你续写一行代码，到和你协同交付整个任务。它的能力横跨终端、IDE、SDK、API、Web 等多个入口，涉及大量命令、配置项、环境变量、权限规则、Hook、MCP 服务和 Agent SDK 接口。 这些能力强大，但也带来一个实际问题：命令散落在官方文档、更新日志和各处示例里，配置项之间互相影响，参数取值没有集中索引。",
  "faq": [],
  "toc": [
    {
      "part": "卷一　核心机制与基础命令",
      "items": [
        "第1章　Claude Code 概述与安装",
        "第2章　第一次会话与 CLI 基础",
        "第3章　交互模式、快速模式与命令",
        "第4章　故障排除与诊断",
        "第5章　上下文窗口管理",
        "第6章　记忆系统：CLAUDE.md 与自动记忆",
        "第7章　.claude 目录与项目配置",
        "第8章　检查点与会话管理",
        "第9章　环境变量与模型配置",
        "第10章　权限模式与自动模式",
        "第11章　沙箱与安全边界",
        "第12章　命令参考与自定义斜杠命令",
        "第13章　技能与输出样式",
        "第14章　工具参考与子代理"
      ]
    },
    {
      "part": "卷二　集成扩展与企业实践",
      "items": [
        "第15章　常见工作流与最佳实践",
        "第16章　Hooks：事件驱动的自动化",
        "第17章　MCP 协议：连接外部工具",
        "第18章　频道与插件创建",
        "第19章　插件市场与依赖管理",
        "第20章　调试配置与集成排查",
        "第21章　Agent SDK 概述与快速入门",
        "第22章　SDK 自定义工具与权限",
        "第23章　流式输出与错误处理",
        "第24章　会话管理与无头模式",
        "第25章　可观测性与成本追踪",
        "第26章　CI/CD 实战配置"
      ]
    },
    {
      "part": "卷三　实战一：从零创建一个项目的协同全流程",
      "items": [
        "第27章　需求规约与项目初始化",
        "第28章　架构决策与生成约束",
        "第29章　领域建模与数据库接入",
        "第30章　任务拆解与核心编码",
        "第31章　测试驱动与缺陷自动修复",
        "第32章　版本控制与提交管理",
        "第33章　本地构建与交付复盘"
      ]
    },
    {
      "part": "卷四　实战二：高约束项目从零到发布的协同与自动化",
      "items": [
        "第34章　安全基线与权限管控",
        "第35章　团队规范与自动化执法",
        "第36章　契约驱动与 API 协作",
        "第37章　演进重构与敏感护栏",
        "第38章　并行开发与子代理流水线",
        "第39章　无人值守与批量自动化",
        "第40章　CI/CD 门禁与发布流水线"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.2　从代码补全到代理式编码",
      "lang": "text",
      "code": "\n图1-1　三种 AI 编程范式的演进\n\nAnthropic 官方文档这样描述 Claude Code：它是一个 AI 驱动的编码助手，能帮你构建功能、修复 bug、自动化开发任务；它能理解你的整个代码库，跨多个文件和工具协作完成任务<!-- src:kp-001-01,official_doc -->。\n\n注意三个关键词：**理解整个代码库**、**跨多个文件**、**跨多个工具**<!-- src:kp-001-01,official_doc -->。把它们逐个拆开看：\n\n- \"理解整个代码库\"意味着它在回答你之前，会主动读项目里相关的源文件、配置、依赖清单，而不是只看你贴出来的那一段<!-- src:kp-001-01,official_doc -->。\n- \"跨多个文件\"意味着它可以一边改 `models.py`，一边同步更新 `tests/test_models.py`，一边在 `README.md` 里加说明<!-- src:kp-001-01,official_doc -->。\n- \"跨多个工具\"意味着它会调用 `Read`、`Write`、`Edit`、`Bash`、`Grep` 这一组内置工具去执行真实操作，也可以通过 MCP 协议接到你的数据库、Jira 上去<!-- src:kp-001-01,official_doc -->。\n\n这三把尺子也是判断\"某个任务能不能交给 Claude Code\"的标准<!-- src:kp-001-01,official_doc -->。\n\n这三个能力放在一起也意味着一件事：**一旦模型能访问 shell、文件系统、Git 和网络，风险就从\"回答得不好\"升级为\"执行造成真实破坏\"**<!-- src:src-004,reference_book -->。代码补全最多给你一段有 bug 的代码；对话式助手最多输出错误建议。但 agentic coding 可以直接 `rm -rf` 你的文件、推送错误的 commit 到 main、把密钥发给外部服务器。这就是为什么 Claude Code 不只是\"一个更聪明的助手\"——它背后有一套工程约束体系（权限、沙箱、Hook、上下文治理），确保这个强大的能力被安全地驾驭<!-- src:src-004,reference_book -->。\n\n为什么需要约束？因为模型是概率性的文本生成器，不是可靠的同事<!-- src:src-004,reference_book -->。你不应该把可靠性寄托在\"这次应该不会出错\"上，而应该把它构建进系统本身。OpenAI 的一个团队用五个月时间让编码智能体从零构建百万行代码的产品，其中没有一行代码是人工编写的——他们的结论是：**人类掌舵，智能体执行**<!-- src:src-006,other_materials -->。工程师的工作重心从\"写代码\"转向了\"设计环境、明确意图、构建反馈回路\"<!-- src:src-006,other_materials -->。本书后续章节会逐一展开 Claude Code 的安全机制——权限、沙箱、Hook、上下文治理、错误恢复——它们的共同目标是：**让一个不可靠但高效的组件安全地工作**<!-- src:src-004,reference_book -->。\n\n\n表1-1　三类 AI 编程工具的能力对比\n\n| 能力维度 | 代码补全 | 对话式助手 | Claude Code |\n|---|---|---|---|\n| 看见整个项目 | 否 | 否 | 是 |\n| 跨文件修改 | 否 | 否（只能输出建议） | 是 |\n| 直接执行命令 | 否 | 否 | 是 |\n| 接入外部工具 | 否 | 弱（插件） | 强（MCP 标准协议） |\n| 可被脚本化 | 否 | 弱 | 是（CLI + SDK） |\n| 多入口共享上下文 | 否 | 否 | 是 |\n\nClaude Code 的设计假设是：你不是来问问题的，**你是来交付一段任务的**[1]。给出一句完整、有边界、可验证的任务描述——比如\"为这个文件加上类型注解，并用 mypy 跑一遍\"——这才是它发挥最大价值的用法。\n\n这两类语句的差别可以用一张表压缩：\n\n表1-2　问答式输入与任务式输入对比\n\n| 维度 | 问答式（Q&A） | 任务式（Task） |\n|---|---|---|\n| 输入形态 | 提问、求解释 | 命令、定目标 |\n| 期望输出 | 文字答案、代码片段 | 真实代码改动、命令执行结果 |\n| 可验证性 | 难（人脑判断） | 易（看 diff、看测试是否通过） |\n| 是否触发工具 | 否 | 是（`Read` / `Edit` / `Bash` 等） |\n| 适合的工具 | 网页版聊天 | Claude Code |\n\n当你给的输入同时包含一个动词、一个边界条件、一个验收标准，它就从\"问答\"变成了\"任务\"，你也就开始真正使用 Claude Code 了。任务式输入之所以是 Claude Code 的核心用法，正是因为它触发了真实的工具执行——而**这套安全机制的存在正是为了确保这些执行是安全的**<!-- src:src-004,reference_book -->。\n\n```mermaid\nflowchart LR\n    A[你输入一句话] --> B{是问答还是任务?}\n    B -->|问答式| C[读文件 Glob/Grep] --> D[生成文字回答] --> E[直接显示]\n    B -->|任务式| F[读文件] --> G[生成代码改动 diff]\n    G --> H{等你审批}\n    H -->|A 接受| I[写入磁盘]\n    H -->|R 拒绝| J[重做]"
    },
    {
      "heading": "1.2　从代码补全到代理式编码",
      "lang": "text",
      "code": "\n图1-2　问答式与任务式输入在内部触发的两条路径\n\n从这一节起你就可以建立这种思维：把\"问\"换成\"做\"，把\"是什么\"换成\"请你去完成什么\"。这是从对话式助手用户成长为 agentic 工具用户的第一道分水岭。\n\n## 1.3　六种官方入口选型\n\nClaude Code 的底层引擎在所有入口上都一样——同一个模型、同一套工具、同一份调用约定<!-- src:kp-001-02,official_doc -->。你看到的终端、桌面、IDE 插件之间的差异，只是\"操作面\"的差异，不是\"能力本质\"的差异<!-- src:kp-001-02,official_doc -->。\n\n表1-3　Claude Code 的六类官方入口\n\n| 入口 | 适合场景 | 它特别擅长什么 |\n|---|---|---|\n| 终端 CLI | 终端原生工作流、脚本化、远程服务器 | 全部功能；Agent SDK、第三方模型供应商只在 CLI 上有<!-- src:kp-001-02,official_doc --> |\n| 桌面 App | 可视化审阅、并行多会话 | diff 查看器、应用内预览<!-- src:kp-001-02,official_doc --> |\n| VS Code 插件 | 不离开 VS Code 完成所有事情 | 内联 diff、集成终端、文件上下文同步<!-- src:kp-001-02,official_doc --> |\n| JetBrains 插件 | IntelliJ / PyCharm / WebStorm 用户 | diff 查看器、当前选区共享<!-- src:kp-001-02,official_doc --> |\n| Web | 长时间无人值守任务 | 跑在 Anthropic 云端，断开连接也接着干<!-- src:kp-001-02,official_doc --> |\n| Mobile | 不在电脑前时监控任务 | iOS / Android Claude App，配合 Remote Control 驱动电脑会话<!-- src:kp-001-02,official_doc --> |\n\n记住一句话：**CLI 是最完整的平台**<!-- src:kp-001-02,official_doc -->。脚本化、`-p` 非交互模式、Agent SDK 这些只有 CLI 上才有。本书绝大多数操作都以 CLI 为例，你在其他入口上也能照做。\n\n一个关键事实：**`CLAUDE.md`、`settings`、MCP 服务器在本地各入口之间共享**<!-- src:kp-001-02,official_doc -->。你在 CLI 里写好的配置，打开 VS Code 插件后立刻生效。但 Web 跑在 Anthropic 云端，**它读不到你本地的 `CLAUDE.md` 和 MCP 配置**——这是后面选择\"什么时候用 Web\"时最容易踩的坑<!-- src:kp-001-02,official_doc -->。\n\n```mermaid\nflowchart TB\n    subgraph Engine[同一个引擎]\n        CFG[CLAUDE.md / settings / MCP 配置]\n    end\n    CLI[终端 CLI] --- CFG\n    DT[桌面 App] --- CFG\n    VS[VS Code 插件] --- CFG\n    JB[JetBrains 插件] --- CFG\n    style CFG fill:#fff5b8"
    }
  ],
  "caseRepo": "https://github.com/zcqiand/claude-code-book",
  "caseRepos": [
    {
      "url": "https://github.com/zcqiand/lab-management-system-nextjs",
      "label": {
        "en": "Lab management system — real multi-tenant project",
        "zh": "实验室管理系统——真实多租户项目"
      }
    },
    {
      "url": "https://github.com/zcqiand/saas-identity-platform-nextjs",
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
> Claude Code 從入門到專案實踐 — 從命令入門到 RPG 與財務系統雙專案交付

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.com/dp/B0H3M3B8GG