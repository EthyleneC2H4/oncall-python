<div align="center">

# OnCall · Python

**结合运维手册、日志和指标排查告警。** 这个 SuperBizAgent 版本使用 FastAPI 与 LangGraph，逐步推送诊断进度。

[本地启动](#本地启动) · [部署与评测](docs/guide.zh-CN.md) · [Java 版](https://github.com/EthyleneC2H4/oncall-java) · [English](README.md) · [![CI](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml)

</div>

## 跟踪一次 CPU 告警

[HighCPUUsage 手册](aiops-docs/cpu_high_usage.md)将触发条件定义为 CPU 使用率连续 5 分钟超过 80%。规划器确定时间窗口，执行器收集证据，再由重规划器判断是否需要继续查询。

```mermaid
flowchart LR
    A[告警] --> P[制定计划]
    P --> E[收集证据]
    E --> R{证据充分吗}
    R -- 否 --> P
    R -- 是 --> D[生成报告]
```

[规划器](app/agent/aiops/planner.py) · [执行器](app/agent/aiops/executor.py) · [重规划器](app/agent/aiops/replanner.py) · [事件流](app/api/aiops.py)

## 本地启动

下面使用 Docker Compose。需要在前台调试时，可参考 [Python 环境配置](docs/guide.zh-CN.md#快速开始)。

```bash
git clone https://github.com/EthyleneC2H4/oncall-python.git
cd oncall-python
test -e .env || cp .env.example .env
```

调用在线模型前，在本地 `.env` 中配置 `OPENROUTER_API_KEY`。首次启动可能需要下载嵌入模型。

```bash
docker compose up -d --build
curl http://localhost:9900/health
```

服务就绪后，打开[网页界面](http://localhost:9900/)或[接口文档](http://localhost:9900/docs)。最小部署允许检索或工具服务降级。解读诊断报告前，请先核对健康检查返回的可用服务。

## 按需求选择接口

| 目标 | 接口 | 实现 |
| --- | --- | --- |
| 根据手册提问 | `POST /api/chat_stream` | [问答](app/api/chat.py) |
| 查看计划与修订过程 | `POST /api/aiops` | [诊断](app/api/aiops.py) |
| 汇总多位专家的判断 | `POST /api/multi-diagnose` | [并行诊断](app/api/multi_diag.py) |

代码改动自动触发静态检查与单元测试。[手动工作流](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml)可选择模型评测或离线回放。选择套件后以套件为准。缺数据时可能显示 `SKIPPED`，在线评测可能消耗 API 额度。

[运维手册](aiops-docs/) · [MCP 服务](mcp_servers/README.md) · [评测代码](app/eval/) · [MIT](LICENSE)
