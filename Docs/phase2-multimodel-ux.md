# DeepCode CLI - 第二阶段实施指南：多模型与体验

## 1. 目标
扩展 DeepCode CLI 的能力以支持多种 LLM 提供商 (OpenAI, Google) 并增强大型代码库的用户体验。
本阶段引入 **模型适配层 (Model Adapter Layer)** 并使用 **Repo Map (仓库地图)** 优化上下文管理。

## 2. 范围
- **模型适配器**: LLM 实例化的抽象接口。
- **提供商**:
  - `Anthropic` (Claude 3.5 Sonnet, Haiku)。
  - `OpenAI` (GPT-4o)。
  - `Google` (Gemini 1.5 Pro)。
- **上下文优化**:
  - `RepoMap`: 代码库结构的压缩树形表示，用于放入系统提示词中，减少初始 `ls -R` 的需求。
  - `Token Counting`: 在 CLI 中显示可见的成本估算。
- **增强 UI**: 更好的 Diff 视图、加载状态 (Spinner) 和错误报告。

## 3. 详细设计

### 3.1. 模型适配层 (`deepcode/llm/`)

#### 接口
```python
class ModelFactory:
    @staticmethod
    def create(provider: str, model_name: str = None, temperature: float = 0) -> BaseChatModel:
        ...
```

#### 配置
更新 `config.py` 以支持配置文件 (`~/.deepcode/config.yaml`):
```yaml
default_provider: openai
providers:
  anthropic:
    api_key: "sk-..."
    model: "claude-3-5-sonnet-latest"
  openai:
    api_key: "sk-..."
    model: "gpt-4o"
```

### 3.2. Repo Map 实现
与其完全依赖 `ls` 工具调用，不如将高层级地图注入到 Orchestrator 的上下文中。

*   **逻辑**:
    *   遍历目录树。
    *   遵循 `.gitignore`。
    *   生成树形字符串 (例如 `├── src/main.py`)。
    *   **优化**: 如果树太大 (> 200 行)，截断更深层级或仅关注顶层文件夹。
*   **集成**:
    *   更新 `Orchestrator` 系统提示词以包含："Current Repository Structure:\n{repo_map}"。
    *   这有助于 Orchestrator 规划 *去哪里* 寻找，而无需浪费轮次进行探索。

### 3.3. 增强 UI 组件

#### 改进的 Diff
当拦截 `write_file` 或 `edit_file` 时：
*   使用 `difflib` 生成统一的 diff。
*   使用 `rich.syntax.Syntax` 高亮显示 diff (新增为绿色，删除为红色)。
*   在批准提示中显示此内容。

#### Spinner 与流式传输
*   优化 Rich 中的 `Live` 显示。
*   清晰显示 "思考中..." 与 "执行工具中..." 的状态。
*   实时流式传输 LLM 文本 Token (如果提供商支持)。

## 4. 第二阶段检查清单
- [ ] 实现 `ModelFactory` 并与 `config.yaml` 集成。
- [ ] 添加 `langchain-openai` 和 `langchain-google-genai` 依赖。
- [ ] 实现 `RepoTreeGenerator` 工具类。
- [ ] 将 Repo Map 注入 Orchestrator 系统提示词。
- [ ] 升级中断 UI 以显示彩色 Diffs。
- [ ] 测试通过 CLI 标志切换提供商 (例如 `--model gpt-4o`)。

