<p align="center">
  <img src="public/yyc3-family.png" alt="YYC³ Family" width="100%" />
</p>

<h1 align="center">YYC³ 0379 World 底座 · 统一 AI 网关</h1>

<p align="center"><strong>0379 世界观内容工程与统一 AI 网关底座</strong></p>

<!-- yyc3:standard-badges -->
<p align="center">
  <a href="https://github.com/YYC-Cube/YYC3-Comic-0379-world/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/YYC-Cube/YYC3-Comic-0379-world/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="https://github.com/YYC-Cube/YYC3-Comic-0379-world/actions/workflows/deploy-pages.yml"><img src="https://img.shields.io/github/actions/workflow/status/YYC-Cube/YYC3-Comic-0379-world/deploy-pages.yml?branch=main&style=flat-square&label=Pages" alt="Pages"></a>
  <a href="https://0379-world.yyc3.top"><img src="https://img.shields.io/badge/site-0379-world.yyc3.top-00d4ff?style=flat-square&logo=githubpages&logoColor=white" alt="Live Site"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/YYC-Cube/YYC3-Comic-0379-world?style=flat-square" alt="License"></a>
  <a href="https://github.com/YYC-Cube/YYC3-Comic-0379-world"><img src="https://img.shields.io/github/last-commit/YYC-Cube/YYC3-Comic-0379-world?style=flat-square" alt="Last Commit"></a>
  <a href="https://github.com/YYC-Cube/YYC3-Comic-0379-world"><img src="https://img.shields.io/github/languages/top/YYC-Cube/YYC3-Comic-0379-world?style=flat-square" alt="Top Language"></a>
  <a href="https://github.com/YYC-Cube/YYC3-Comic-0379-world"><img src="https://img.shields.io/github/repo-size/YYC-Cube/YYC3-Comic-0379-world?style=flat-square" alt="Repo Size"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/version-v1.0.0-blue?style=flat-square" alt="Version"></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/contributions-welcome-orange?style=flat-square" alt="Contributing"></a>
  <a href="CODE_OF_CONDUCT.md"><img src="https://img.shields.io/badge/code_of_conduct-v2.1-red?style=flat-square" alt="Code of Conduct"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/security-policy-blueviolet?style=flat-square" alt="Security"></a>
</p>

> **_YYC³_**（YanYuCloudCube™ · 注册商标）
> _言启象限 | 语枢未来_
> **_Words Initiate Quadrants, Language Serves as Core for Future_**
> _万象归元于云枢 | 深栈智启新纪元_
> **_All things converge in cloud pivot; Deep stacks ignite a new era of intelligence_**

Python/FastAPI 底座工程：`agents/`、`app/`、`core/` 承载智能体、路由、MCP 工具与可观测性能力，面向 0379 世界内容的统一 AI 网关。

## ✨ 特性

- 统一 AI 网关与路由（`app/router/`：自适应、熔断、标签路由）
- MCP 工具与可观测性目录（`app/mcp_tools/`、`app/observability/`）
- 智能体与核心能力（`agents/`、`core/`）
- Python 回归测试（`tests/`）
- GitHub Pages 静态门户（0379-world.yyc3.top）

## 🚀 快速开始

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m compileall -q agents app core scripts tests
```

<!-- yyc3:architecture -->
## 🧭 图标可视化架构

```text
┌──────────────────────────────────────────────────────────────┐
│  🚪 网关入口层      FastAPI 应用 · 鉴权 / 路径归一中间件          │
├──────────────────────────────────────────────────────────────┤
│  🧭 路由与智能体    app/router（自适应/熔断/标签） · agents/      │
├──────────────────────────────────────────────────────────────┤
│  🧰 工具与核心层    app/mcp_tools · core/ · scripts/             │
├──────────────────────────────────────────────────────────────┤
│  📈 可观测与交付    app/observability · Dockerfile · CI · Pages   │
└──────────────────────────────────────────────────────────────┘
```

- **入口**：FastAPI 应用与 `core/api/middleware/` 中间件。
- **路由**：`app/router/adaptive.py`、`circuit_breaker.py`、`tag_routing.py`。
- **工具**：`app/mcp_tools/`、`app/observability/`、`scripts/`。

<!-- yyc3:dev-docs -->
## 📚 开发文档

| 文档 | 说明 |
| --- | --- |
| [00-项目现状审核报告](docs/yyc3-top-20261224/00-项目现状审核报告.md) | 基线、文档/CI/安全现状审核 |
| [01-任务规划与节点目标](docs/yyc3-top-20261224/01-任务规划与节点目标.md) | 目标、节点与验收标准 |
| [02-执行日志与进度跟踪](docs/yyc3-top-20261224/02-执行日志与进度跟踪.md) | 实施记录与验证证据 |
| [03-总结文档与状态同步](docs/yyc3-top-20261224/03-总结文档与状态同步.md) | 交付总结、残留与交接 |

社区规范：[贡献指南](CONTRIBUTING.md) · [行为准则](CODE_OF_CONDUCT.md) · [安全政策](SECURITY.md) · [许可证](LICENSE)

## 📄 许可证

[MIT](LICENSE) © 2026 YanYuCloudCube™（YYC³）

---

> ***YanYuCloudCube***
> *言启象限 | 语枢未来*
> *Words Initiate Quadrants, Language Serves as Core for Future*
> *万象归元于云枢 | 深栈智启新纪元*
