# DeepCode CLI - 第一阶段实施指南：MVP 核心

## 1. 目标
构建 DeepCode CLI 的最小可行性产品 (MVP)。
本阶段重点是建立核心的 **Orchestrator (编排器) + General Worker (通用执行者)** 架构，实现基于 `Typer` 和 `Rich` 的基础 CLI 界面，并启用带有人机介入 (HITL) 验证的安全宿主机执行。

## 2. 范围
- **Agent 架构**: Orchestrator (规划者) -> General Sub-Agent (执行者)。
- **工具集**:
  - 读取/写入/编辑文件。
  - 运行 Shell 命令 (宿主机)。
  - 基础搜索 (ls, grep)。
- **安全性**: 对敏感工具 (`write_file`, `edit_file`, `run_shell`) 实现 `interrupt_on` 拦截。
- **UI**: 带有 Markdown 渲染的交互式 CLI 循环 (REPL)。
- **模型**: 初期硬编码支持 `ChatAnthropic` (Claude 3.5 Sonnet)。

## 3. 详细设计

### 3.1. 项目结构
```bash
deep-agent-cli/
├── deepcode/
│   ├── __init__.py
│   ├── main.py              # 入口点 (Typer 应用)
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── orchestrator.py  # 主 Agent 定义
│   │   ├── worker.py        # 子 Agent 定义
│   │   ├── tools.py         # 工具定义 (FS, Shell)
│   │   └── utils.py
│   ├── ui/
│   │   ├── __init__.py
│   │   ├── console.py       # Rich 控制台设置
│   │   └── render.py        # 消息渲染逻辑
│   └── config.py            # 设置管理
├── pyproject.toml           # 依赖管理
└── README.md
```

### 3.2. Agent 实现细节

#### A. 工具定义 (`deepcode/agent/tools.py`)
我们将使用 `langchain_core.tools` 实现工具。
*   **上下文**: 必须验证所有文件路径，确保它们在 `os.getcwd()` 范围内。
*   **关键工具**:
    *   `read_file(path: str)`: 返回内容。
    *   `write_file(path: str, content: str)`: **拦截目标 (INTERRUPT TARGET)**。
    *   `run_shell(command: str)`: **拦截目标 (INTERRUPT TARGET)**。返回 stdout/stderr。
    *   `list_dir(path: str)`: 返回文件树 (尽可能遵循 .gitignore)。

#### B. Worker Agent (`deepcode/agent/worker.py`)
*   **类型**: `create_agent` (标准 ReAct 或 Tool-calling agent)。
*   **Prompt**: "你是一名熟练的开发人员。执行编排器给出的任务。你可以使用文件和 Shell 工具。使用它们来调查或修改代码。"
*   **输出**: 总结所采取行动的最终响应字符串。

#### C. Orchestrator Agent (`deepcode/agent/orchestrator.py`)
*   **类型**: `create_deep_agent`。
*   **中间件 (Middleware)**:
    *   `TodoListMiddleware`: 用于管理计划。
    *   `SubAgentMiddleware`: 用于生成 Worker agent。
*   **SubAgent 配置**:
    *   将 `worker_agent` 注册为动态 sub-agent。
*   **Prompt**: "你是一名技术主管 (Technical Lead)。分析用户的请求。将其分解为待办事项列表 (todo list)。将执行步骤委派给 'developer_worker'。不要自己修改文件；始终进行委派。"

### 3.3. 人机介入 (HITL) 流程
使用 `langgraph` 检查点 (`MemorySaver`) 和 `interrupt_on`。

1.  **拦截 (Interception)**:
    配置图 (Graph) 以在 `write_file` 和 `run_shell` 上中断。
2.  **用户界面 (User Interface)**:
    在 CLI 循环 (`main.py`) 中，检查流中的 `__interrupt__` 事件。
3.  **展示 (Presentation)**:
    *   对于 `write_file`: 显示 Diff (使用 `rich.syntax`)。
    *   对于 `run_shell`: 显示即将执行的命令。
4.  **决策 (Decision)**:
    *   提示用户: `[y]es (是) / [n]o (否) / [e]dit instructions (编辑指令)`。
    *   根据决策更新状态。

### 3.4. CLI 循环 (`deepcode/main.py`)
*   初始化 `Typer`。
*   加载环境变量 (API Keys)。
*   启动 `Rich` 控制台。
*   **主循环**:
    *   `user_input = Prompt.ask(...)`
    *   `agent.stream(..., config={"thread_id": session_id})`
    *   处理流式 Token/事件。
    *   处理中断 (Interrupts)。

## 4. 第一阶段检查清单
- [ ] 设置包含 `langgraph`, `langchain-anthropic`, `typer`, `rich` 的 Poetry/pip 项目。
- [ ] 实现具有路径安全检查的 `Tools` 模块。
- [ ] 实现 `Worker` agent 定义。
- [ ] 使用 `DeepAgents` 实现 `Orchestrator`。
- [ ] 构建带有中断处理的主 CLI 循环。
- [ ] 验证基本流程："创建一个 hello world python 文件并运行它"。

