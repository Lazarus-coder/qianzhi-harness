# Qianzhi-Harness

**简体中文 | [English](README.en.md)**

> **全新设计的轻薄嵌入式 Python Agent Harness（v0.2.0 · Apache-2.0 · Python 3.12+）。**

`qianzhi-harness` 抽离自千智（[Qianzhi](https://github.com/hqh0421/qianzhi)）AgentOS 平台的执行内核，专注于**轻薄、确定性、可进程内直嵌**：无需部署 PostgreSQL、Redis 或重型服务编排，核心仅依赖 `pydantic`、`httpx` 与 `aiosqlite`，即可直连 Ollama、OpenAI 兼容端点或自定义模型适配器，快速构建可控、可恢复的 Agent 应用。

---

## 核心特性

- **极简轻薄**：线性执行主循环 + 最小依赖（`pydantic`、`httpx`、`aiosqlite`），容易读懂、裁剪与嵌入任意 Python 项目。
- **五层确定性 Harness 管道**：按固定顺序 `repair → structure → context → summarization → memory` 装配中间件，内置悬空 `tool_calls` 自动修补、长输出头尾确定性截断、CJK 感知 token 估算与边界安全压缩。
- **弱模型友好与三档策略（`profiles.py`）**：提供 `guarded` / `balanced` / `autonomous` 三档模型能力配置；针对小参数或本地模型自动启用工具参数软报错自修、工具数上限（`ToolBudgetCapMiddleware`）与更高结构化自修次数。
- **嵌入式 SQLite 检查点与时间旅行**：内置 `SqliteAgentStore`（异步 WAL 模式），支持状态快照、人工审批挂起（HITL）与回放恢复。
- **四大标准执行范式**：统一内核之上开箱即用 `run_react`、`run_plan_and_execute`、`run_structured_step` 与 `run_verify_refine`。

Harness 提供执行与恢复原语，宿主应用仍负责权限、工具副作用、模型配置与真实流程验收。检查点不等同于进程崩溃后外部副作用的严格恰好一次保证。

---

## 架构总览

<p align="center">
  <img src="assets/architecture.svg" alt="Qianzhi-Harness 架构图" width="100%" />
</p>

---

## 模块概览

| 模块 | 职责与核心导出 |
| :--- | :--- |
| `engine/` | 轻薄线性执行内核：`AgentLoop`、`build_agent_loop`、`wire.py`（缓存友好报文）、`messages.py`、`ChatModelBase`、`HostTool`、`HarnessHook` / `HookPatch`、`Middleware`、`SuspendApproval` / `request_approval`、`InMemoryAgentStore` |
| `harness/` | 五层确定性装配：`HarnessStack`、`LAYER_ORDER`、`build_harness_stack`、`describe_stack`、`PatchToolCallsMiddleware`、`ContextMiddleware`、`SummarizationMiddleware`、任务分档步数预算与停滞检测 |
| `runtime.py` | 开箱即用运行时：`OpenAICompatibleChatModel`（基于 `httpx.AsyncClient`，内置 `408/409/429/5xx` 退避重试）、`BudgetGuardMiddleware`（软限收尾提示与重复/振荡熔断）、`create_harness_loop` |
| `sqlite_store.py` | `SqliteAgentStore`：异步 SQLite（WAL）快照、审批挂起与时间旅行存储 |
| `profiles.py` | 三档模型配置：`ConstraintProfile`、`ProfileConfig`、`ToolBudgetCapMiddleware`、`infer_profile_from_model`、`resolve_profile` |
| `guardrails.py` | `GuardrailMiddleware`、`GuardrailVerdict`、`TripwireTriggered`（支持 `raise` 与 `abort_message` 短路熔断） |
| `patterns.py` | 四大标准范式：`run_react`、`run_plan_and_execute`（`RequiredPlanMiddleware` / `DeferredToolMiddleware`）、`run_structured_step`（`OutputSchemaMiddleware` / `extract_structured_output`）、`run_verify_refine`（`VerifyVerdict` / `VerifyRefineResult`） |

---

## 安装

需要 **Python 3.12+**。

```powershell
# 从 GitHub 安装
pip install git+https://github.com/hqh0421/qianzhi-harness.git

# 或本地克隆开发安装
git clone https://github.com/hqh0421/qianzhi-harness.git
cd qianzhi-harness
pip install -e ".[dev]"
```

---

## 快速上手

### 1. 最小 ReAct Agent（直连 Ollama / OpenAI 兼容端点）

运行前请启动 Ollama 并确保相应模型可用。

```python
import asyncio
from qianzhi_harness import (
    OpenAICompatibleChatModel,
    SqliteAgentStore,
    run_react,
)


async def main() -> None:
    store = SqliteAgentStore(".qianzhi_agent.db")
    await store.setup()

    model = OpenAICompatibleChatModel(
        base_url="http://127.0.0.1:11434/v1",
        model="qwen2.5-coder:14b",
        api_key="ollama",
    )

    state = await run_react(
        model=model,
        prompt="用三句话总结如何保障 Agent 工具调用的幂等性。",
        checkpointer=store,
        thread_id="demo-001",
        profile="balanced",
        max_steps=6,
    )
    print(state["messages"][-1].content)


asyncio.run(main())
```

### 2. 工具调用 + 护栏熔断 + 弱模型档位（`guarded`）

```python
from typing import Any
from pydantic import BaseModel
from qianzhi_harness import (
    GuardrailMiddleware,
    GuardrailVerdict,
    HostTool,
    run_react,
)


class ProbeArgs(BaseModel):
    count: int


async def run_probe(args: dict[str, Any], scope: Any) -> str:
    return f"probed={args['count']}"


def block_oversized_probe(tool_name: str, args: dict[str, Any]) -> GuardrailVerdict:
    if tool_name == "probe" and args.get("count", 0) > 5:
        return GuardrailVerdict(allow=False, reason="count exceeds sandbox limit")
    return GuardrailVerdict(allow=True)


tool = HostTool(name="probe", description="Run bounded probe", args_schema=ProbeArgs, coroutine=run_probe)
guardrails = GuardrailMiddleware(tool_guardrails=[block_oversized_probe], fail_mode="abort_message")

# state = await run_react(model=model, prompt="...", tools=[tool], profile="guarded", guardrails=guardrails)
```

### 3. 结构化输出与自动自修（`run_structured_step`）

```python
from pydantic import BaseModel
from qianzhi_harness import run_structured_step


class ReviewVerdict(BaseModel):
    location: str
    reason: str
    safe: bool


# verdict: ReviewVerdict = await run_structured_step(
#     model=model,
#     prompt="Verify middleware.ts",
#     output_schema=ReviewVerdict,
#     profile="guarded",
# )
```

### 4. Plan-and-Execute 与 Verify-Refine

```python
from qianzhi_harness import VerifyVerdict, run_plan_and_execute, run_verify_refine

# 计划驱动执行（balanced/guarded 下自动注入 RequiredPlanMiddleware 强制写计划）
# state = await run_plan_and_execute(model=model, prompt="audit target", tools=[tool], profile="balanced")

# 生成 -> 确定性校验 -> 反馈自修闭环
async def generator(round_idx: int, feedback: str | None) -> str:
    return "bad-patch" if round_idx == 1 else "good-patch"

def verifier(candidate: str) -> VerifyVerdict:
    if candidate == "good-patch":
        return VerifyVerdict(ok=True, feedback="apply check passed")
    return VerifyVerdict(ok=False, feedback="missing hunk header")

# result = await run_verify_refine(generator=generator, verifier=verifier, max_rounds=3)
```

---

## 目录结构

```text
qianzhi-harness/
├── assets/
│   ├── architecture.svg    # 中文架构总览图
│   └── architecture.en.svg # 英文架构总览图
├── src/qianzhi_harness/
│   ├── engine/          # 线性执行内核、消息、报文、钩子、审批挂起与内存存储
│   ├── harness/         # 五层确定性 Harness 中间件栈、上下文修剪与预算控制
│   ├── guardrails.py    # 输入/工具护栏短路熔断器
│   ├── patterns.py      # ReAct / Plan-and-Execute / Structured / Verify-Refine
│   ├── profiles.py      # guarded / balanced / autonomous 模型能力档位
│   ├── runtime.py       # OpenAICompatibleChatModel、BudgetGuardMiddleware 与工厂函数
│   └── sqlite_store.py  # 异步 SQLite（WAL）持久化检查点存储
├── tests/               # 单元测试与 v0.2.0 范式/档位回归测试
├── pyproject.toml
├── LICENSE              # Apache License 2.0
├── README.md            # 中文
└── README.en.md         # 英文
```

---

## 开发与测试

```powershell
# 运行单元测试
pytest -v

# 代码风格检查（如已安装 ruff）
ruff check src tests
```

---

## 关联项目

- [千智（Qianzhi）AgentOS 平台](https://github.com/hqh0421/qianzhi)：提供工作区隔离、RBAC、RAG/OCR、代码沙箱、RPA 与可视化工作流的自托管 AgentOS 平台（平台授权与 SDK 独立）。

## 开源许可（License）

本项目基于 [Apache License 2.0](LICENSE) 开源发布。在遵守许可条款的前提下，你可以使用、修改、分发以及在商业项目中集成 `qianzhi-harness`。
