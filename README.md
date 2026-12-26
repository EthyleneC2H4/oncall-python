<div align="center">

# OnCall · Python

**Investigate an alert with a runbook, logs and metrics.** This FastAPI and LangGraph implementation of SuperBizAgent streams the investigation as it runs.

[Local setup](#local-setup) · [Deployment guide](docs/guide.md) · [Java edition](https://github.com/EthyleneC2H4/oncall-java) · [简体中文](README.zh-CN.md) · [![CI](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml)

</div>

## Follow a CPU alert

The [HighCPUUsage runbook](aiops-docs/cpu_high_usage.md) starts when CPU use stays above 80% for five minutes. In a single investigation, the planner identifies the time window, the executor gathers evidence and the replanner checks whether another step is needed.

```mermaid
flowchart LR
    A[Alert] --> P[Plan]
    P --> E[Gather evidence]
    E --> R{Enough evidence?}
    R -- No --> P
    R -- Yes --> D[Report]
```

[Planner](app/agent/aiops/planner.py) · [Executor](app/agent/aiops/executor.py) · [Replanner](app/agent/aiops/replanner.py) · [Event stream](app/api/aiops.py)

## Local setup

Start with Docker Compose. The [Python setup](docs/guide.md#quick-start) also supports a foreground development server.

```bash
git clone https://github.com/EthyleneC2H4/oncall-python.git
cd oncall-python
test -e .env || cp .env.example .env
```

Set `OPENROUTER_API_KEY` in your local `.env` before using live model calls. The first start may download local embedding weights.

```bash
docker compose up -d --build
curl http://localhost:9900/health
```

Once the API is ready, open [the web UI](http://localhost:9900/) or [the API explorer](http://localhost:9900/docs). The minimal stack can start with degraded retrieval or tool access. Check the health response before interpreting a diagnosis.

## Choose a route

| Goal | Endpoint | Source |
| --- | --- | --- |
| Ask a runbook question | `POST /api/chat_stream` | [Chat](app/api/chat.py) |
| Follow a plan and its revisions | `POST /api/aiops` | [Diagnosis](app/api/aiops.py) |
| Compare specialist findings | `POST /api/multi-diagnose` | [Parallel diagnosis](app/api/multi_diag.py) |

Code changes run lint and unit tests. [Manual runs](https://github.com/EthyleneC2H4/oncall-python/actions/workflows/ci.yml) can select a model evaluation or an offline replay. A selected suite overrides the mode. Missing data can produce `SKIPPED`. Live evaluations may use API credits.

[Runbooks](aiops-docs/) · [MCP services](mcp_servers/README.md) · [Evaluation code](app/eval/) · [MIT](LICENSE)
