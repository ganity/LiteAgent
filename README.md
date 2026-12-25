# eduforge-lite-agent

轻量级异步 Agent 框架，直接调用 Anthropic Messages API 实现 tool-use 循环。

设计目标：替代 `claude_agent_sdk`（每请求启动 Node.js 子进程，~200MB/进程），以 asyncio task 方式运行（~3-5MB/任务），将服务端并发上限从 ~10 提升到 100+。

---

## 安装

```bash
pip install eduforge-lite-agent
# 或从源码安装
pip install -e /path/to/lite-agent
```

**依赖**：仅 `anthropic>=0.40.0`（内含 httpx）。Python ≥ 3.11。

---

## 快速开始

```python
import asyncio
from lite_agent import Agent

agent = Agent(
    model="claude-sonnet-4-6",
    system_prompt="You are a helpful coding assistant.",
    working_dir="/tmp/workspace",
    api_key="sk-ant-...",
)

async def main():
    result = await agent.run("Write a hello world Python script.")
    print(result.content)

asyncio.run(main())
```

### 流式输出

```python
async for event in agent.stream("Fix the bug in main.py"):
    if event.type == "text_delta":
        print(event.data, end="", flush=True)
    elif event.type == "tool_use_start":
        print(f"\n[{event.data['name']}...]")
    elif event.type == "turn_complete":
        print(f"\nDone in {event.data['turns']} turns.")
```

---

## 核心概念

### Agent

主入口类，组装 Provider、工具、Hook，暴露 `run()` 和 `stream()` 两个方法。

```python
agent = Agent(
    provider="anthropic",          # 或传入 Provider 实例
    model="claude-sonnet-4-6",
    system_prompt="...",
    tools=[my_tool],               # 追加到内置工具之后
    working_dir="/tmp/work",       # 文件操作沙箱目录
    hooks=[MyHook()],
    max_turns=50,
    max_tokens=8192,
    api_key="...",
    auth_token="...",              # Claude Code / 网关场景可用
    base_url="...",                # 支持代理/自定义端点
    timeout=120,                   # Provider 请求超时（秒）
    max_retries=2,                 # Provider 重试次数
    include_builtin_tools=True,    # 是否包含内置文件工具
)

result: AgentResult = await agent.run(prompt)
# result.content          — 最终文本输出
# result.tool_calls_count — 工具调用总次数
# result.turns            — 循环轮数
# result.stop_reason      — StopReason.END_TURN / MAX_TOKENS / TOOL_USE / MAX_TURNS / ABORTED
# result.usage            — 模型 usage（input/output tokens）
# result.messages         — 运行结束后的消息列表
# result.events           — 事件轨迹（便于调试/评估）
```

### 认证方式

`AnthropicProvider` / `Agent(provider="anthropic")` 支持以下认证来源：

- 显式 `api_key=...`
- 显式 `auth_token=...`
- 环境变量 `ANTHROPIC_API_KEY`
- 环境变量 `ANTHROPIC_AUTH_TOKEN`
- 环境变量 `ANTHROPIC_BASE_URL`

示例：使用兼容网关 + Bearer Token

```bash
export ANTHROPIC_AUTH_TOKEN="sk-..."
export ANTHROPIC_BASE_URL="https://your-gateway.example.com/apps/anthropic"
```

```python
agent = Agent(
    model="glm-5",
    auth_token=os.getenv("ANTHROPIC_AUTH_TOKEN"),
    base_url=os.getenv("ANTHROPIC_BASE_URL"),
)
```

### Tool

工具协议（Protocol）：

```python
class Tool(Protocol):
    name: str
    description: str
    input_schema: dict[str, Any]   # JSON Schema
    category: ToolCategory          # READ_ONLY | WRITE
    async def call(self, input: dict[str, Any], ctx: ToolContext) -> str: ...
```

`ToolCategory` 决定并发策略：
- `READ_ONLY` — 同批次工具并发执行（`asyncio.gather`）
- `WRITE` — 串行执行，防止文件竞争

### @tool 装饰器

最简单的自定义工具注册方式，自动从函数签名推断 `input_schema`：

```python
from lite_agent import tool, ToolCategory

@tool(name="validate", description="Validate format", category=ToolCategory.READ_ONLY)
async def validate_format(script: str, ctx: ToolContext) -> str:
    result = my_validator.check(script)
    return json.dumps(result)

agent = Agent(tools=[validate_format], ...)
```

支持同步和异步函数。参数 `ctx`/`context` 自动注入 `ToolContext`，不出现在 schema 中。

### Hook

Pre/Post 工具调用拦截器：

```python
from lite_agent import Hook, HookContext, HookResult

class BlockDangerousWrite:
    @property
    def event(self) -> str:
        return "pre_tool_use"

    @property
    def matcher(self) -> str:
        return "Write|Edit"          # 正则，匹配工具名

    async def execute(self, ctx: HookContext) -> HookResult:
        if "/etc" in ctx.tool_input.get("file_path", ""):
            return HookResult(action="block", message="Cannot write to /etc")
        return HookResult(action="continue")
```

`HookResult.action` 取值：
- `"continue"` — 放行（可附带 `modified_input` 修改输入）
- `"block"` — 拒绝执行，`message` 作为错误返回给 LM
- `"modify"` — 用 `modified_input` 替换原始输入后放行

多个 Hook 链式执行：`block` 立即终止链，`modify` 的结果传入下一个 Hook。

`post_tool_use` 也支持修改输出：

```python
class CleanToolOutput:
    @property
    def event(self) -> str:
        return "post_tool_use"

    @property
    def matcher(self) -> str:
        return "Read"

    async def execute(self, ctx: HookContext) -> HookResult:
        cleaned = (ctx.tool_output or "").strip()
        return HookResult(action="modify", modified_output=cleaned)
```

### Provider

可扩展的 LLM 后端协议：

```python
class Provider(Protocol):
    async def create_message(
        self,
        messages: list[dict],
        system: str,
        tools: list[dict],
        **kwargs,
    ) -> AsyncIterator[StreamChunk]: ...
```

内置 `AnthropicProvider`，可实现此协议接入 OpenAI 等其他后端。

---

## 内置工具

| 工具 | 名称 | 类别 | 说明 |
|------|------|------|------|
| `FileReadTool` | `Read` | READ_ONLY | 读取文件，带行号，支持 offset/limit |
| `FileWriteTool` | `Write` | WRITE | 原子写入（temp + rename），自动创建父目录 |
| `FileEditTool` | `Edit` | WRITE | 精确字符串替换，支持引号规范化回退，唯一性检查 |
| `ListTool` | `List` | READ_ONLY | 列出目录内容，支持递归 |
| `GlobTool` | `Glob` | READ_ONLY | 使用 glob 模式查找文件/目录 |
| `GrepTool` | `Grep` | READ_ONLY | 正则搜索，优先用 ripgrep，回退到 Python re |
| `MkdirTool` | `Mkdir` | WRITE | 创建目录 |
| `CopyTool` | `Copy` | WRITE | 复制文件 |
| `MoveTool` | `Move` | WRITE | 移动/重命名文件 |

所有文件操作路径均受 `working_dir` 沙箱约束，路径逃逸抛出 `PermissionError`。

`FileEditTool` 的 `old_string` 查找逻辑（参考 CC-Source `findActualString`）：
1. 精确匹配
2. 引号规范化后重试（处理 `"` `"` `'` `'` 等弯引号）
3. 均失败则返回错误

---

## 工具并发编排

参考 CC-Source `partitionToolCalls` 模式：

```
[Read, Read, Write, Read, Read]
 └─ 并发批次 ─┘  └串行┘ └─ 并发批次 ─┘
```

连续的 `READ_ONLY` 工具合并为一个并发批次（`asyncio.gather`），`WRITE` 工具单独串行执行。最大并发数默认 10，可通过 `execute_tools_orchestrated(max_concurrency=N)` 调整。

---

## Agent 循环

参考 CC-Source `queryLoop` 模式：

```
while True:
    1. 调用 LM API（流式）
    2. 累积 text_delta / tool_use_start / input_json_delta / tool_use_end
    3. 无工具调用 → yield turn_complete → return
    4. 执行工具（并发编排 + Hook）
    5. 追加 assistant message + tool_results message
    6. 继续循环
```

支持 `abort_event`（`asyncio.Event`）随时中止循环，`max_turns` 防止无限循环。

---

## StreamEvent 类型

| type | data | 说明 |
|------|------|------|
| `text_delta` | `str` | LM 输出文本片段 |
| `tool_use_start` | `{"id": str, "name": str}` | 工具调用开始 |
| `tool_result` | `{"name": str, "result": str}` | 工具执行结果（截断至200字符） |
| `turn_complete` | `{"turns": int, "tool_calls": int}` | 正常结束 |
| `max_turns_reached` | `{"turns": int}` | 达到最大轮数 |
| `aborted` | `None` | abort_event 触发 |

---

## CLAUDE.md 支持

`Agent` 支持自动发现并加载：

- `.claude/CLAUDE.md`
- `.claude/claude.md`
- `CLAUDE.md`
- `claude.md`

搜索范围：`working_dir` 及其父目录。

相关参数：

- `include_claude_md=True`
- `claude_md_paths=[...]`：显式指定路径
- `claude_md_injection_mode="user" | "system"`

推荐：

- `user`：更接近 Claude Code 的项目指令注入语义
- `system`：更适合希望将项目规则直接并入 system prompt 的场景

```python
agent = Agent(
    system_prompt="You are a coding assistant.",
    working_dir="/repo",
    include_claude_md=True,
    claude_md_injection_mode="user",
)
```

---

## 并发使用

```python
import asyncio

async def run_one(prompt: str, working_dir: str) -> str:
    agent = Agent(
        model="claude-sonnet-4-6",
        system_prompt=SYSTEM_PROMPT,
        tools=MY_TOOLS,
        working_dir=working_dir,
    )
    result = await agent.run(prompt)
    return result.content

# 20 个并发任务，每个 ~3-5MB，总计 ~100MB
tasks = [run_one(p, f"/tmp/work_{i}") for i, p in enumerate(prompts)]
results = await asyncio.gather(*tasks)
```

每个 `Agent` 实例独立持有 `ToolContext`（含独立 `working_dir` 和 `abort_event`），天然隔离，无共享状态。

---

## 项目结构

```
src/lite_agent/
├── __init__.py          # 公开 API 导出
├── agent.py             # Agent 主类
├── loop.py              # Agent 循环核心（run_agent_loop）
├── orchestration.py     # 工具并发编排（partition_tool_calls）
├── types.py             # 核心类型（ToolContext, StreamEvent, AgentResult...）
├── providers/
│   ├── base.py          # Provider Protocol + StreamChunk
│   └── anthropic.py     # Anthropic Messages API 流式实现
├── tools/
│   ├── base.py          # Tool Protocol
│   ├── registry.py      # @tool 装饰器
│   └── builtin/
│       ├── read.py      # FileReadTool
│       ├── write.py     # FileWriteTool
│       ├── edit.py      # FileEditTool
│       ├── grep.py      # GrepTool
│       └── _utils.py    # atomic_write, normalize_quotes, find_actual_string
└── hooks/
    ├── base.py          # Hook Protocol + HookContext + HookResult
    └── runner.py        # run_pre_hooks / run_post_hooks
```

---

## 测试

```bash
uv venv && uv pip install -e ".[dev]"
.venv/bin/python -m pytest tests/ -v
# 54 passed in 0.2s
```

测试覆盖：orchestration、builtin tools（Read/Write/Edit/Grep）、hook system、agent loop（mock provider）、@tool decorator。

在线 smoke test（可选，需要真实兼容端点凭证）：

```bash
ANTHROPIC_API_KEY=... \
ANTHROPIC_BASE_URL=... \
LITE_AGENT_LIVE_MODEL=... \
uv run pytest tests/test_provider_live.py -q
```

也支持 `ANTHROPIC_AUTH_TOKEN` 代替 `ANTHROPIC_API_KEY`。

---

## 对比脚本

仓库内置了一个对比入口：

```bash
python scripts/compare_lite_vs_claude.py --help
```

典型用途：

- 对比 `lite-agent` 与 `claude code`
- 复用同一个 `workdir`
- 记录文件改动、usage、耗时、最终产物

示例：

```bash
uv run python scripts/compare_lite_vs_claude.py \
  --prompt-file /tmp/prompt.txt \
  --system-prompt-file /tmp/system.txt \
  --workdir /path/to/project \
  --skip-claude
```

---

## 与 claude_agent_sdk 的对比

| 维度 | claude_agent_sdk | lite-agent |
|------|-----------------|------------|
| 运行方式 | Node.js 子进程（Claude Code CLI） | asyncio task（直接 API） |
| 内存/请求 | ~200MB | ~3-5MB |
| 并发上限 | ~10（受内存限制） | 100+（受 API rate limit） |
| 启动延迟 | 2-5秒（进程启动） | <100ms |
| 工具注册 | MCP 协议（独立进程） | Python 函数（同进程） |
| Hook 系统 | HookMatcher + 复杂 hookSpecificOutput | Hook Protocol + HookResult |
| 文件工具 | Claude Code 内置（Write/Edit/Read/Grep） | 内置 Python 实现（同等功能） |
| 系统提示 | system_prompt + setting_sources（加载 CLAUDE.md） | system_prompt（需手动合并） |
| 工具白名单 | allowed_tools / disallowed_tools | 注册即可用（无白名单机制） |

**已知差异**（见 `DESIGN.md` 详细分析）：
- Hook 拦截工具时，lite-agent 返回 `is_error=True`；SDK 可返回成功结果（`toolResult`）
- 无 `setting_sources` 自动加载 CLAUDE.md，需调用方手动合并到 `system_prompt`
- 无 `allowed_tools` / `disallowed_tools` 过滤机制
- `HookContext` 不含 `working_dir`，需通过闭包或 `tool_input` 传递
