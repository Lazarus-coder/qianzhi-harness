# Qianzhi-Harness

**English** | [简体中文](README.zh-CN.md)

> **A thin, embeddable Python Agent Harness (v0.2.0 · Apache-2.0 · Python 3.12+).**

qianzhi-harness extracts the execution core from the [Qianzhi](https://github.com/hqh0421/qianzhi) AgentOS platform. Designed for lightweight, deterministic, in-process integration, its core depends only on pydantic, httpx and aiosqlite. Build controlled, recoverable agents against Ollama, OpenAI-compatible endpoints or a custom model adapter without deploying PostgreSQL, Redis or a heavyweight orchestration service.

---

## Core features

- **Minimal footprint:** a linear execution loop and minimal dependencies (pydantic, httpx, aiosqlite), easy to understand, adapt and embed in Python applications.
- **Five-layer deterministic Harness pipeline:** middleware is assembled in a fixed order: repair → structure → context → summarization → memory. Built-in support includes dangling tool-call repair, deterministic head/tail truncation of long outputs, CJK-aware token estimation and boundary-safe compression.
- **Models with varying capabilities and three profiles (profiles.py):** guarded / balanced / autonomous. The lower-capability or local model profile supports soft tool-argument errors and repair, a tool-count cap (ToolBudgetCapMiddleware), and more structural repair attempts.
- **Embedded SQLite checkpoints and time travel:** SqliteAgentStore (asynchronous WAL mode) supports snapshots, suspension for human approval (HITL), replay and restoration.
- **Four standard execution patterns:** run_react, run_plan_and_execute, run_structured_step and run_verify_refine on a shared core.

The Harness supplies execution and recovery primitives; host applications remain responsible for authorization, tool-side effects, model configuration, and validation of their end-to-end workflows. A checkpoint is not a guarantee of exactly-once external side effects after a crash.

---

## Architecture

<p align="center">
  <img src="assets/architecture.en.svg" alt="Qianzhi-Harness architecture diagram" width="100%" />
</p>

---

## Modules

| Module | Responsibilities and core exports |
| :--- | :--- |
| engine/ | Lightweight linear execution core: AgentLoop, build_agent_loop, wire.py (cache-friendly messages), messages.py, ChatModelBase, HostTool, HarnessHook / HookPatch, Middleware, SuspendApproval / request_approval, InMemoryAgentStore |
| harness/ | Five-layer deterministic assembly: HarnessStack, LAYER_ORDER, build_harness_stack, describe_stack, PatchToolCallsMiddleware, ContextMiddleware, SummarizationMiddleware, tiered step budgets and stall detection |
| runtime.py | Ready-to-use runtime: OpenAICompatibleChatModel (httpx.AsyncClient, backoff retries for 408/409/429/5xx), BudgetGuardMiddleware (soft-limit finishing hint, repetition/oscillation breaker), create_harness_loop |
| sqlite_store.py | SqliteAgentStore: asynchronous SQLite (WAL) snapshots, approval suspension and time-travel storage |
| profiles.py | Three model profiles: ConstraintProfile, ProfileConfig, ToolBudgetCapMiddleware, infer_profile_from_model, resolve_profile |
| guardrails.py | GuardrailMiddleware, GuardrailVerdict, TripwireTriggered (raise and abort_message short-circuit modes) |
| patterns.py | Four standard patterns: run_react, run_plan_and_execute (RequiredPlanMiddleware / DeferredToolMiddleware), run_structured_step (OutputSchemaMiddleware / extract_structured_output), run_verify_refine (VerifyVerdict / VerifyRefineResult) |

---

## Installation

Requires **Python 3.12+**.

```powershell
# Install from GitHub
pip install git+https://github.com/hqh0421/qianzhi-harness.git

# Or clone and install in editable mode
git clone https://github.com/hqh0421/qianzhi-harness.git
cd qianzhi-harness
pip install -e ".[dev]"
```

---

## Quick start

### 1. Minimal ReAct Agent (Ollama / OpenAI-compatible endpoints)

Start Ollama and ensure the selected model is available before running.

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
        prompt="Summarize how to ensure idempotent agent tool calls in three sentences.",
        checkpointer=store,
        thread_id="demo-001",
        profile="balanced",
        max_steps=6,
    )
    print(state["messages"][-1].content)


asyncio.run(main())
```

### 2. Tool calls, guardrails and the guarded profile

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

### 3. Structured output and automatic repair (run_structured_step)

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

### 4. Plan-and-Execute and Verify-Refine

```python
from qianzhi_harness import VerifyVerdict, run_plan_and_execute, run_verify_refine

# Plan-driven execution (balanced/guarded profiles insert RequiredPlanMiddleware)
# state = await run_plan_and_execute(model=model, prompt="audit target", tools=[tool], profile="balanced")

# Generate -> deterministic verification -> feedback and repair
async def generator(round_idx: int, feedback: str | None) -> str:
    return "bad-patch" if round_idx == 1 else "good-patch"

def verifier(candidate: str) -> VerifyVerdict:
    if candidate == "good-patch":
        return VerifyVerdict(ok=True, feedback="apply check passed")
    return VerifyVerdict(ok=False, feedback="missing hunk header")

# result = await run_verify_refine(generator=generator, verifier=verifier, max_rounds=3)
```

---

## Repository layout

```text
qianzhi-harness/
├── assets/
│   ├── architecture.svg    # Chinese architecture overview
│   └── architecture.en.svg # English architecture overview
├── src/qianzhi_harness/
│   ├── engine/          # Linear core, messages, wire protocol, hooks, approval suspension, memory store
│   ├── harness/         # Five-layer middleware stack, context trimming and budgets
│   ├── guardrails.py    # Input/tool guardrail circuit breakers
│   ├── patterns.py      # ReAct / Plan-and-Execute / Structured / Verify-Refine
│   ├── profiles.py      # guarded / balanced / autonomous model profiles
│   ├── runtime.py       # OpenAICompatibleChatModel, BudgetGuardMiddleware and factories
│   └── sqlite_store.py  # Asynchronous SQLite (WAL) checkpoint storage
├── tests/               # Unit tests and v0.2.0 pattern/profile regression tests
├── pyproject.toml
├── LICENSE              # Apache License 2.0
├── README.md            # English
└── README.zh-CN.md      # Chinese
```

---

## Development and testing

```powershell
# Run unit tests
pytest -v

# Check code style (if ruff is available)
ruff check src tests
```

---

## Related projects

- [Qianzhi AgentOS platform](https://github.com/hqh0421/qianzhi): self-hosted AgentOS platform with workspace isolation, RBAC, RAG/OCR, code sandboxes, RPA and visual workflows. The platform license is tracked separately from this SDK.

## License

This SDK is distributed under the [Apache License 2.0](LICENSE). You may use, modify, distribute and integrate qianzhi-harness in commercial applications subject to the license terms.
