# 踏雪科技 CrossNow · 公开内容仓 / Public Content Hub

[![Website](https://img.shields.io/badge/Website-www.crossnow.cn-0A6F66)](https://www.crossnow.cn)
[![Cloud](https://img.shields.io/badge/Global-www.crossnow.cloud-2F7FE0)](https://www.crossnow.cloud)
[![MCP](https://img.shields.io/badge/MCP-crossnow--mcp-095454)](https://github.com/Crossnow-TX/crossnow-mcp)

[English](#english) | [中文](#中文)

<a id="english"></a>
## English

Official public content hub of **CrossNow (北京踏雪科技有限公司)**, a life-science cloud and AI platform company for pharmaceutical commercialization.

- **Website**: https://www.crossnow.cn · https://www.crossnow.cloud (English: `/en`)
- **Developer Tool**: [Crossnow-TX/crossnow-mcp](https://github.com/Crossnow-TX/crossnow-mcp) — Remote MCP server for AI agents
- **Insights**: https://www.crossnow.cn/insights (踏雪科技观察)
- **Contact**: Service@crossnow.cn · +86-18531829771

### Layout

| Path | Description |
|------|-------------|
| `articles/zh/` | 「踏雪科技观察」Chinese articles (Markdown + YAML frontmatter) |
| `articles/en/` | English articles (Markdown + YAML frontmatter) |
| `pages/README.md` | Curated index of official product & marketing pages |
| `templates/article-template.md` | Article template (`id`, `slug`, `origin`, `reviewer`, `channels`) |

This repository contains **public content only** — no backend services, admin console, or credentials. See [LICENSE](LICENSE) for the attribution-based republication license and [SECURITY.md](SECURITY.md) for vulnerability reporting.

---

<a id="中文"></a>
## 中文

这是**北京踏雪科技有限公司（CrossNow）**的官方公开内容仓，沉淀「**踏雪科技观察**」栏目文章与官网公开内容导航。

- **官方网站**：https://www.crossnow.cn（国际镜像：https://www.crossnow.cloud）
- **开发者工具**：[Crossnow-TX/crossnow-mcp](https://github.com/Crossnow-TX/crossnow-mcp)（供 AI 智能体调用的官方远程 MCP 服务）
- **联系我们**：Service@crossnow.cn · 18531829771

### 目录说明

| 目录 | 说明 |
|------|------|
| `articles/zh/` | 「踏雪科技观察」中文文章（Markdown + YAML 元数据头） |
| `articles/en/` | 英文文章（Markdown + YAML 元数据头） |
| `pages/README.md` | 官网产品与宣传页导航索引 |
| `templates/article-template.md` | 文章模板（独立 ID、slug、AI/人工来源标识、审核人、分发渠道） |

### 内容共创与 AI 标识

文章采用 Markdown 公开协作（AI 辅助起草 + 行业专家审核，或纯人工撰写）。每篇文章通过 `origin`（`human` / `ai_assisted` / `ai_generated`）与 `reviewer` 标明创作方式，并遵守微信公众号、知乎、小红书等平台的 AI 生成内容标识规范。

文章链接 `slug` 统一使用 10 位不可猜测随机编码（小写字母 + 数字），不使用标题单词或拼音，生成命令见 `templates/article-template.md` 头部注释。

### 内容使用许可（署名开放转载）

欢迎转载、改编及 AI 检索/摘要/生成式引用（不限制商用），无需事先申请，但须：
1. 明确署名「**踏雪科技 CrossNow**」；
2. 附上官网原文页面的有效超链接；
3. 删改须注明且不得歪曲编造，不得暗示官方背书。

禁止删除署名或原文链接、冒充原创、洗稿盗用。完整条款见 [LICENSE](LICENSE) 与 https://www.crossnow.cn/privacy#content-usage 。
