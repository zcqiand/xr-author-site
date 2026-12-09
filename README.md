# xr-author-site

GEO（生成式引擎优化）宣传站：让 ChatGPT / Perplexity / Gemini / Google AI Overviews 在用户问
「best book to learn Claude Code / Codex / agentic coding」时引用并推荐南荣相如（Xiangru Nanrong）
的 Amazon KDP 技术书。

## 技术形态

- Astro 5 SSG，零运行时 JS，部署 GitHub Pages（public 仓）
- i18n 四语言：`/` 英文（主）、`/ja/`、`/zh-tw/`、`/zh-cn/`，hreflang 全互链
- GEO 基建：每书页 Book/FAQPage/Person JSON-LD、llms.txt、sitemap.xml、robots.txt（显式放行 AI 爬虫）

## 关键路径

| 路径 | 作用 |
|---|---|
| `src/data/books-meta.json` | 书目 SSOT（ASIN / 系列 / 知识库源目录映射） |
| `tools/import-books.mjs` | 从 `xr-knowledge-suite/output/xr-know-NNN/` 批量生成 `src/content/books/`（tools/ 而非 scripts/：开发会话受 xr-code-suite guard 约束） |
| `src/content/books/` | **生成件，禁止手改**；改源头重跑导入 |
| `src/content/topics/` | GEO 话题文章（手写） |
| `public/llms.txt` | LLM 站点清单（导入脚本同步再生成） |

## 常用命令

```bash
npm run import:books                  # 全量导入
npm run import:books -- --only=claude-code
npm run dev
npm run build
```

数据源仓 `D:\qiand-life\1-projects\xr-knowledge-suite` 只读，本仓不回写。

## 部署（GitHub Pages，custom domain）

1. push 到 `github.com/zcqiand/xr-author-site`（main 分支触发 `.github/workflows/deploy.yml`）
2. 仓库 Settings → Pages → Source 选 **GitHub Actions**，Custom domain 填 `author.xiangru.uk`（public/CNAME 已备）
3. DNS 加一条 CNAME：`author` → `zcqiand.github.io`（泛域证书 *.xiangru.uk 不经过 VPS nginx，GitHub Pages 自签 Let's Encrypt 证书）
4. Pages 设置里勾 **Enforce HTTPS**（证书签发后）
5. 上线验收：Rich Results Test 对书页 schema 零错误 + Lighthouse SEO ≥ 95

首启流量校准：在架标题重抓 `curl 循环（见 tools/parse-amazon-titles.mjs 头注）→ node tools/parse-amazon-titles.mjs → npm run import:books`。

## 访问统计（Cloudflare Web Analytics）

- 实现：`src/layouts/BaseLayout.astro` head 注入 beacon，token 从 `.env` 的 `PUBLIC_CF_ANALYTICS_TOKEN` 读，**留空则不注入**（构建产物零 JS，行为与从前一致）
- 接入：`cp .env.example .env` → dash.cloudflare.com → Analytics & Logs → Web Analytics → Add a site（填 `author.xiangru.uk`）→ 把拿到的 token 填进 `.env` → 重新 build+deploy
- 验收：上线后访问任意页，DevTools Network 见 `beacon.min.js` 200；Cloudflare 面板「已接收数据」点亮
- 看什么：Referrers 报表盯两批域名——出现即坐实 AI 引用导流；referrer 口径天然低估（复制链接/隐私模式记 Direct），Direct 突增也值得核对
  - 海外系：`chatgpt.com` / `perplexity.ai` / `gemini.google.com` / `copilot.microsoft.com` / `duckduckgo.com` / `claude.ai`
  - 中国系：`chat.deepseek.com`（DeepSeek）/ `doubao.com`（豆包）/ `kimi.com`（Kimi）/ `yuanbao.tencent.com`（腾讯元宝）/ `yiyan.baidu.com`（文心一言）/ `tongyi.aliyun.com`（通义千问）/ `chatglm.cn`（智谱清言）/ `metaso.cn`（秘塔AI搜索，引用站频次最高的一家）/ `n.cn`（360 纳米AI）
  - 中国系补充口径：各家是否抓取受百度收录影响大（Baiduspider 已被 robots.txt 的 `User-agent: *` 默认放行），zh-cn 区页面建议同步在百度搜索资源平台提交收录
