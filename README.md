<h1 align="center">Hi, I'm 李佳欣 (ljxpython) 👋</h1>

<p align="center">
  <b>AI 应用工程师 & 全栈开发者</b><br/>
  <sub>Agent 工程化 | LangGraph 运行时 | RAG 与评测体系 | 全栈交付</sub>
</p>

<p align="center">
  <a href="README_EN.md">English</a> | <b>中文</b>
</p>

<p align="center">
  <a href="https://ljxpython.github.io/ai-agent-platform-docs/" target="_blank"><img src="https://img.shields.io/badge/架构官网-ai--agent--platform--docs-4f46e5"/></a>
  <a href="https://github.com/ljxpython/ai-agent-platform" target="_blank"><img src="https://img.shields.io/github/stars/ljxpython/ai-agent-platform?style=social"/></a>
  <a href="https://www.bilibili.com/video/BV1hFW36LEDv/" target="_blank"><img src="https://img.shields.io/badge/Bilibili-1080P%20实测-00A1D6?logo=bilibili&logoColor=white"/></a>
  <a href="https://www.coder-ljx.cn:8825/" target="_blank"><img src="https://img.shields.io/badge/Blog-coder--ljx.cn-0ea5e9"/></a>
  <a href="https://komarev.com/ghpvc/?username=ljxpython" target="_blank"><img src="https://komarev.com/ghpvc/?username=ljxpython&label=Profile%20Views&color=blue"/></a>
</p>

---

### 👋 关于我

我是一名偏理想主义的 Agent 应用开发工程师。早年做全栈和工程质量相关工作的经历，让我对系统稳定性和边界问题比较敏感——写 AI 应用时也总想把核心链路打磨扎实，把防护、性能和可观测一步步补齐，而不是停留在能跑通的 Demo。

这个领域变化很快，我也一直在持续学习、拆解优秀开源项目的设计。手上的几个开源项目都在用心长期维护，很希望能和行业里的前辈与同行多交流思路、一起探讨。

- **当前主力**：[企业级 AI Agent 平台 (`ai-agent-platform`)](https://github.com/ljxpython/ai-agent-platform) 与配套 [架构知识库官网](https://ljxpython.github.io/ai-agent-platform-docs/)
- **深耕方向**：LangGraph 多智能体编排、上下文与状态持久化、AI 网关预算治理、Agent 评测打擂与全链路追踪

---

### 🎯 关注方向与技术栈

| 领域 | 常用技术与工具 |
|---|---|
| **AI / Agent 工程** | `LangGraph` `LangChain` `MCP` `DeepEval` `LightRAG` `MLflow` `Langfuse` `OpenAI / DeepSeek / Claude` |
| **全栈与存储** | `Python 3.13` `FastAPI` `TypeScript` `Vue 3` `Next.js / Fumadocs` `PostgreSQL` `Redis` `Docker` |
| **可观测与交付** | `Grafana` `Prometheus` `Loki` `GitHub Actions` `Kubernetes` `PyTest` `Vitest` `Playwright` |

---

### 🌟 代表性项目

#### 🤖 Agent 工程与平台底座

| 项目 | 说明 |
|---|---|
| [**ai-agent-platform**](https://github.com/ljxpython/ai-agent-platform) | 企业级 AI Agent 平台底座：控制面（双层 RBAC / 网关预算与 429 熔断 / 60s Delegation JWT）+ 执行面（LangGraph / GraphHarbor 增量存储 / 上下文防爆与循环刹车）+ Vue 3 工作台 + 评测打擂中心（DeepEval / Position Swap）+ 知识库中心（LightRAG）。 |
| [**ai-agent-platform-docs**](https://github.com/ljxpython/ai-agent-platform-docs) | `ai-agent-platform` 的在线架构官网与文档站（[点击访问](https://ljxpython.github.io/ai-agent-platform-docs/)）：收录 5 张交互式架构图谱、25 篇企业级 Agent 架构理论与源码实证文章。 |
| [**graphharbor**](https://github.com/ljxpython/graphharbor) | 面向生产环境的 LangGraph Agent Server，提供 PostgreSQL 增量 Checkpoint 持久化与 Redis 分布式 Worker 调度。 |
| [**datapulse-assistant**](https://github.com/ljxpython/datapulse-assistant) | 交互式商业智能研报画布（Text-to-SQL + AST 只读沙箱 + 凭据加密密柜，TypeScript）。 |
| [**rag-anything-use**](https://github.com/ljxpython/rag-anything-use) | RAG-Anything 多模态检索封装与工程实践。 |

#### 📖 源码深潜与工程工具

| 项目 | 说明 |
|---|---|
| [**deepseek-harness-study**](https://github.com/ljxpython/deepseek-harness-study) | DeepSeek Harness 与 Cordis 微内核架构源码研学笔记。 |
| [**pi-agent-study**](https://github.com/ljxpython/pi-agent-study) / [**langgraph-deepagents-study**](https://github.com/ljxpython/langgraph-deepagents-study) | 主流 Agent 运行时与 DeepAgents 架构拆解笔记。 |
| [**gpt-image-gen**](https://github.com/ljxpython/gpt-image-gen) | 基于 OpenAI-compatible Images API 的信息图、架构图与图标生成工具集。 |
| [**ai-study-template**](https://github.com/ljxpython/ai-study-template) / [**knowledge-site-template**](https://github.com/ljxpython/knowledge-site-template) | 通用源码研学模板与 Markdown-first 静态知识站模板。 |

#### 🧪 测试工程实践（历史沉淀，持续维护）

| 项目 | 说明 |
|---|---|
| [**pytest_framework**](https://github.com/ljxpython/pytest_framework) / [**locust_framework**](https://github.com/ljxpython/locust_framework) | 自动化测试框架与性能压测框架。 |
| [**test_platform**](https://github.com/ljxpython/test_platform) / [**flask_platform_srv**](https://github.com/ljxpython/flask_platform_srv) | 测试管理平台（TypeScript 前端 + Flask 后端）。 |

---

### 🙌 交流与合作

- 欢迎围绕 Agent 工程化、LangGraph 二次开发、评测体系或测试平台提 Issue / Discussions 交流。
- 个人微信：

<img src="/assets/image-20250531212549739.png" alt="微信二维码" width="260"/>

---

### 📊 GitHub 数据

<p>
  <img height="165" src="https://streak-stats.demolab.com?user=ljxpython" />
</p>

---

### 🆕 最近动态
<!--START_SECTION:activity-->
- [ai-agent-platform](https://github.com/ljxpython/ai-agent-platform) — 发布 `v0.7.0`：新增企业智能办公多 Agent 样板、运行时容灾护栏、评测打擂升级并重构文档
- [ai-agent-platform-docs](https://github.com/ljxpython/ai-agent-platform-docs) — 上线 Fumadocs 架构官网，支持交互式架构图谱、Mermaid 放大预览与 25 篇架构知识库
- [ai-knowledge-deck](https://github.com/ljxpython/ai-knowledge-deck) — AI 工程与架构知识卡片整理
- [datapulse-assistant](https://github.com/ljxpython/datapulse-assistant) — 交互式 BI 研报画布（Text-to-SQL + AST 只读沙箱）
<!--END_SECTION:activity-->
