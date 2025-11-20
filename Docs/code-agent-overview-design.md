# DeepCode CLI - High-Level Design Document

## 1. 产品概述 (Overview)

**DeepCode CLI** 是一款基于终端的智能编程 Agent 工具。它利用 `DeepAgents` 框架的规划与执行能力，帮助开发者在本地代码库中解决复杂的编程任务。

与传统的 "Chat with Codebase" 工具不同，DeepCode CLI 定位于 **Agentic Workflow**：它不仅仅是回答问题，而是能够**主动探索项目、规划任务步骤、安全地执行代码修改**，并在遇到错误时进行自我修正。

### 核心理念
1.  **深度规划 (Deep Planning)**: 利用 `DeepAgents` 的 `TodoListMiddleware` 进行任务拆解，而非单步死循环。
2.  **上下文隔离 (Context Isolation)**: 通过通用子智能体 (General Sub-Agent) 处理具体繁杂任务，保持主线程上下文清晰。
3.  **原生感知 (Native Awareness)**: 直接在宿主机环境运行，通过 Agentic Search (grep/ls/read) 感知项目结构，无需预构建索引。
4.  **安全可控 (Human-in-the-Loop)**: 敏感操作（Shell 执行、文件写入）必须经过用户审批。

---

## 2. 核心架构 (Architecture)

系统主要由四层组成：**CLI 前端**、**Agent 编排层**、**工具与后端层**、**模型适配层**。

```mermaid
graph TD
    User[User / Terminal] <--> CLI[CLI Frontend (Rich/Typer)]
    CLI <--> Orch[Orchestrator Agent (The Boss)]
    
    subgraph "DeepAgents Framework"
        Orch -- "Delegates Task" --> Worker[General Worker Agent (The Hand)]
        Worker -- "Returns Result" --> Orch
        
        Orch o-- Plan[TodoList Middleware]
        Worker o-- FS[Filesystem Middleware]
    end
    
    subgraph "Tooling & Backend"
        Tools[Tools Registry]
        Tools --> FileOps[File System Ops]
        Tools --> ShellOps[Shell Command Ops]
        
        Safety[Safety Interceptor] -.-> ShellOps
        Safety -.-> FileOps
    end
    
    subgraph "Model Layer"
        Adapter[LLM Adapter Layer]
        Adapter --> Claude[Anthropic Claude]
        Adapter --> OpenAI[OpenAI GPT]
        Adapter --> Gemini[Google Gemini]
    end
    
    Orch --> Adapter
    Worker --> Adapter
```

---

## 3. 模块详细设计

### 3.1. Agent 编排策略 (Orchestration)

利用 `DeepAgents` 的 `subagents` 机制，但摒弃按职能硬编码子 Agent 的方式，采用 **动态派发** 模式。

#### A. 主编排器 (Orchestrator Agent)
*   **角色**: 技术主管 (Tech Lead)。
*   **职责**:
    1.  理解用户的高层需求（如 "重构登录模块"）。
    2.  维护全局 `TodoList`。
    3.  **不直接** 修改代码或浏览繁杂日志。
    4.  根据当前 Todo，向 Worker 派发具体任务。
*   **System Prompt 重点**: 强调规划能力，强制要求在执行复杂任务前先生成计划。

#### B. 通用工作者 (General Worker Sub-Agent)
*   **角色**: 全栈工程师 (Full-stack Developer)。
*   **职责**: 执行主编排器下发的具体指令。
*   **特点**:
    *   这是一个配置了所有必要工具（文件读写、Shell 执行）的通用 Sub-Agent。
    *   **上下文隔离**: Worker 运行完任务后，仅向 Orchestrator 返回**最终结论**或**摘要**。Worker 运行过程中的大量 `cat`, `ls`, `grep` 中间过程不会污染 Orchestrator 的上下文。
    *   **任务驱动**: 通过 Orchestrator 下发的 Prompt 来约束当前 Worker 的行为（例如："你现在的任务是作为测试人员运行 pytest 并分析错误"）。

### 3.2. 工具系统 (Tool System)

工具集通过 MCP (Model Context Protocol) 或 LangChain Tool 接口实现。

| 工具类别 | 工具名称 | 描述 | 安全级别 |
| :--- | :--- | :--- | :--- |
| **探索 (Explorer)** | `list_dir` | 列出目录结构 (自动忽略 .gitignore) | 低 |
| | `grep_search` | 全局正则搜索字符串 | 低 |
| | `glob_search` | 文件名模式匹配搜索 | 低 |
| | `read_file` | 读取文件内容 | 低 |
| **编辑 (Editor)** | `write_file` | 覆盖/创建文件 | **高 (需审批)** |
| | `edit_file` | 替换文件片段 (Search & Replace) | **高 (需审批)** |
| **执行 (Shell)** | `run_shell` | 在宿主机终端执行命令 | **极高 (需审批)** |
| **记忆 (Memory)** | `save_note` | 保存长期记忆到 StoreBackend | 低 |

### 3.3. 安全机制 (Safety & Human-in-the-Loop)

鉴于代码直接在宿主机执行，必须实现严格的安全拦截。

1.  **Interrupt Logic**:
    *   利用 LangGraph 的 `interrupt_on` 功能。
    *   当 Agent 决定调用 `run_shell`, `write_file`, `edit_file` 等高危工具时，工作流暂停。
    *   CLI 界面展示即将执行的命令/变更 Diff。
    *   用户输入 `y` 继续，输入 `n` 拒绝，或输入文本进行反馈修正。

2.  **Path Confinement (路径限制)**:
    *   基于 `FilesystemBackend`，将 Agent 的文件操作严格限制在 `project_root` 目录下。
    *   禁止访问 `../` 或绝对路径跳出项目范围。

### 3.4. 模型适配层 (Model Adapter)

为了支持多模型，设计一个轻量级适配层。

*   **Interface**: `create_llm(provider: str, model_name: str, **kwargs)`
*   **Providers**:
    *   `anthropic`: 默认适配 (Claude 3.5 Sonnet)，针对 Coding 能力优化。
    *   `openai`: 适配 GPT-4o。
    *   `google`: 适配 Gemini 1.5 Pro。
*   **配置**: 支持通过 `~/.deepcode/config.yaml` 或环境变量配置 API Key 和首选模型。

---

## 4. 工作流示例 (Workflow Walkthrough)

**场景**: 用户输入 "帮我修复 utils.py 里的日期解析 Bug，并添加测试用例"。

1.  **Orchestrator**: 接收指令。
    *   调用 `TodoList` 工具创建计划：
        1. 复现 Bug。
        2. 修复代码。
        3. 添加测试。
        4. 验证修复。
    *   *Action*: 委派任务给 Worker -> "阅读 utils.py 并分析日期解析逻辑"。

2.  **Worker (Instance 1)**:
    *   调用 `read_file('utils.py')`。
    *   分析代码，发现逻辑漏洞。
    *   返回结果给 Orchestrator: "发现 Bug 在第 45 行..."。
    *   *Worker 销毁，释放 Token 上下文。*

3.  **Orchestrator**:
    *   更新状态。
    *   *Action*: 委派任务给 Worker -> "编写一个复现脚本 `reproduce_issue.py` 并运行"。

4.  **Worker (Instance 2)**:
    *   调用 `write_file('reproduce_issue.py')` -> **触发 CLI 拦截** -> 用户批准。
    *   调用 `run_shell('python reproduce_issue.py')` -> **触发 CLI 拦截** -> 用户批准。
    *   返回执行结果 (报错堆栈)。

5.  **Orchestrator**:
    *   *Action*: 委派任务给 Worker -> "修复 utils.py"。

... (循环直到任务完成)

---

## 5. 技术栈选型

*   **Framework**: Python 3.10+
*   **Agent Core**: LangChain, LangGraph, DeepAgents
*   **CLI UI**: `Typer` (命令行参数), `Rich` (高亮显示, Markdown渲染, Loading Spinner)
*   **Config**: `Pydantic Settings` (加载 .env 和 yaml)

## 6. 迭代路线图 (Roadmap)

*   **Phase 1 (MVP)**:
    *   实现基础 Orchestrator + General Worker 结构。
    *   实现 Host 文件系统工具 + Shell 工具。
    *   实现 CLI 交互与 Human-in-the-Loop 审批。
    *   仅支持 Claude 3.5 Sonnet。
*   **Phase 2**:
    *   引入模型适配层 (OpenAI/Gemini)。
    *   增强 Diff 显示体验。
    *   增加 `repo_map` (精简的项目结构树) 以减少 Token 消耗。
*   **Phase 3**:
    *   支持 Docker Sandbox 执行环境。
    *   支持 MCP 协议挂载外部工具。

