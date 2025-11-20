# DeepCode CLI - 第三阶段实施指南：高级沙箱与 MCP

## 1. 目标
加强 DeepCode CLI 的安全态势和可扩展性。
本阶段将执行环境从宿主机转移到 **Docker 沙箱**，并添加对 **Model Context Protocol (MCP)** 的支持，以允许外部工具（数据库访问、浏览器等）。

## 2. 范围
- **沙箱**: 在 Docker 容器内执行 `run_shell` 和文件操作。
- **MCP 客户端**: 在 CLI 内实现 MCP 客户端以连接到外部 MCP 服务器。
- **架构更新**: 分离后端执行环境。

## 3. 详细设计

### 3.1. Docker 沙箱 (`deepcode/backend/docker.py`)

#### 概念
代替在宿主机上运行 `subprocess.run`，使用 `docker` python SDK。

#### 实现
1.  **容器生命周期**:
    *   在 CLI 启动时启动一个容器 (例如 `python:3.11-slim` 或自定义 Dev 镜像)。
    *   挂载当前工作目录 (根据策略为 ReadOnly 或 ReadWrite)。
    *   或者在同步回 Host 之前在临时卷中验证更改。
2.  **工具重写**:
    *   `run_shell`: 执行 `docker exec ...`。
    *   `read_file`/`write_file`: 通过 Docker 流或卷挂载进行读/写。
3.  **配置**:
    *   用户可以选择加入: `execution_mode: docker`。
    *   指定镜像: `sandbox_image: deepcode-env:latest`。

### 3.2. MCP 集成 (`deepcode/mcp/`)

#### 理由
允许用户自带工具 (例如 "查询我的 Postgres 数据库", "搜索 Brave")。

#### 实现
1.  **MCP 客户端**:
    *   使用 `langchain-mcp-adapters` 或 `mcp-sdk`。
    *   读取 MCP 配置 (例如与 Claude Desktop 兼容的 `mcp_config.json`)。
2.  **工具注入**:
    *   启动时，连接到配置的 MCP 服务器。
    *   将 MCP 工具 -> 转换为 LangChain 工具。
    *   将这些工具注入到 **Worker Agent** (或特定的 Sub-Agents)。
3.  **UI**:
    *   在启动横幅中显示已连接的 MCP 服务器。

### 3.3. 高级编排
使用 MCP 工具，编排器可能需要知道哪些工具可用。
*   更新 Orchestrator 提示词以感知 "外部工具"。

## 4. 第三阶段检查清单
- [ ] 添加 `docker` SDK 依赖。
- [ ] 实现实现 Tool 接口的 `DockerExecutor` 类。
- [ ] 添加执行模式配置 (Host vs Docker)。
- [ ] 实现 MCP Client 加载器。
- [ ] 使用标准 MCP 服务器 (例如 Filesystem, Memory) 进行测试。
- [ ] 最终安全审计。

