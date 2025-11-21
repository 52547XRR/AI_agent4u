# Qwen Agent - 基于通义千问的智能 Agent 系统

一个基于阿里云通义千问大模型的智能 Agent 框架，支持工具调用、历史对话记忆和自主决策能力。本项目在官方开源代码基础上进行了 API 适配优化，提供了可直接运行的完整实现。

## 📋 项目概述

本项目实现了一个遵循 ReAct（Reasoning + Acting）范式的智能 Agent 系统，能够：
- **自主决策**：根据用户问题自主判断是否需要调用外部工具
- **工具集成**：集成 Tavily 搜索引擎，支持实时信息检索
- **对话记忆**：维护多轮对话历史，提供上下文感知的交互体验
- **错误处理**：内置重试机制，提高系统稳定性

## 🏗️ 项目结构

```
Project4CV/
├── QW_agent/          # 官方开源基础代码
│   ├── qwen-agent.py  # 原始 Agent 实现
│   ├── vllm_server.py # 本地模型服务（可选）
│   └── prompt_utils.py # Prompt 构建工具
│
└── QW_agent2/         # 优化改进版本（可直接运行）
    ├── agent.py       # 新版 API 实现（推荐）
    ├── agent1.py      # 旧版 API 实现
    └── qwen-agent.py  # 适配后的原始实现
```

## ✨ 核心特性

### 1. ReAct 推理框架
实现了完整的 ReAct（Reasoning and Acting）模式，Agent 能够：
- **思考（Thought）**：分析问题并规划解决步骤
- **行动（Action）**：选择合适的工具执行操作
- **观察（Observation）**：处理工具返回结果
- **回答（Final Answer）**：基于观察结果生成最终答案

### 2. 工具调用能力
- 集成 **Tavily 搜索引擎**，支持实时信息检索
- 可扩展的工具框架，便于添加新的工具能力
- 自动工具匹配和参数解析

### 3. 对话历史管理
- 维护最近 10 轮对话历史
- 支持上下文感知的多轮交互
- 智能历史截断，优化 token 使用

### 4. API 适配优化
- **新版实现**（`agent.py`）：使用 `dashscope` SDK，简化配置（仅需 `APP_ID` 和 `API_KEY`）
- **旧版兼容**（`agent1.py`）：支持 `broadscope_bailian` SDK
- 自动错误处理和重试机制

## 🛠️ 技术栈

- **大语言模型**：阿里云通义千问（Qwen-200B）
- **框架**：LangChain（工具集成）
- **Python SDK**：
  - `dashscope`（新版推荐）
  - `broadscope_bailian`（旧版兼容）
- **工具**：Tavily Search API

## 📦 环境配置

### 1. 安装依赖

```bash
pip install dashscope langchain-community
# 或使用旧版 API
pip install broadscope-bailian langchain-community
```

### 2. 配置 API 密钥

#### 新版 API（推荐）
```bash
export APP_ID="your_app_id"
export API_KEY="your_api_key"
```

#### 旧版 API
```bash
export ACCESS_KEY_ID="your_access_key_id"
export ACCESS_KEY_SECRET="your_access_key_secret"
export AGENT_KEY="your_agent_key"
export APP_ID="your_app_id"
```

#### Tavily 搜索 API（可选）
```bash
export TAVILY_API_KEY="your_tavily_api_key"
```

### 3. 获取 API 凭证

**阿里云百炼平台配置步骤：**
1. 在 [RAM 访问控制台](https://ram.console.aliyun.com/users) 创建用户并获取 AccessKey
2. 为用户添加百炼访问权限（`AliyunSFMFullAccess` 或 `AliyunSFMReadOnlyAccess`）
3. 在 [百炼平台](https://bailian.console.aliyun.com/) 创建应用，获取 `app_id`
4. 为新版 API：在应用设置中获取 `api_key`
5. 为旧版 API：获取 `agent_key` 并配置用户权限

## 🚀 快速开始

### 使用新版 API（推荐）

```bash
cd QW_agent2
python agent.py
```

### 使用旧版 API

```bash
cd QW_agent2
python agent1.py
```

### 运行原始实现

```bash
cd QW_agent2
python qwen-agent.py
```

## 💡 使用示例

```
query: 今天北京的天气怎么样？
---等待LLM返回...
---LLM返回---
Thought: 用户询问北京的天气，这是一个实时信息查询，我需要使用搜索引擎获取最新天气信息。
Action: tavily_search_results_json
Action Input: {"query": "北京今天天气"}
Observation: [搜索结果...]
Thought: 我已经获取到北京的天气信息，现在可以给出最终答案。
Final Answer: 根据最新信息，今天北京天气...
```

## 🔧 核心实现

### Agent 执行流程

1. **问题接收**：接收用户查询
2. **Prompt 构建**：整合工具描述、历史对话和当前问题
3. **LLM 推理**：模型生成思考过程和行动决策
4. **工具执行**：解析 Action 并调用相应工具
5. **结果整合**：将工具结果反馈给模型继续推理
6. **答案生成**：模型基于完整信息生成最终答案

### 关键代码片段

```python
def agent_execute(query, chat_history=[]):
    agent_scratchpad = ''
    while True:
        # 构建包含工具和历史对话的 Prompt
        prompt = prompt_tpl.format(...)
        
        # LLM 推理
        response = llm(prompt)
        
        # 解析响应：判断是工具调用还是最终答案
        if 'Final Answer:' in response:
            return final_answer
        else:
            # 执行工具并继续循环
            tool_result = execute_tool(action, action_input)
            agent_scratchpad += response + tool_result
```

## 📈 项目亮点

- ✅ **完整的 ReAct 实现**：遵循标准的 Agent 推理范式
- ✅ **生产级代码质量**：包含错误处理、重试机制和日志输出
- ✅ **API 版本兼容**：同时支持新旧两版阿里云 API
- ✅ **可扩展架构**：易于添加新的工具和功能
- ✅ **实用性强**：可直接运行，适合学习和二次开发

## 📝 注意事项

- 确保已正确配置所有必要的环境变量
- Tavily API Key 为可选，但建议配置以启用搜索功能
- 对话历史默认保留最近 10 轮，可在代码中调整
- 新版 API 使用更简单，推荐优先使用

## 📄 许可证

本项目基于官方开源代码进行改进，请遵循原项目的许可证要求。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进本项目。

---

**开发者**：基于阿里云通义千问官方 Agent 代码优化改进

