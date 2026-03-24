### 源项目
https://github.com/Chanzhaoyu/chatgpt-web

# AI Workflow Editor

基于Vue3 + DeepSeek的AI工作流编排平台，支持可视化拖拽构建多Agent协作流程。

## 🎯 与原项目的核心差异
| 功能 | 原chatgpt-web | 本项目 |
|-----|--------------|--------|
| 交互模式 | 纯对话界面 | **可视化工作流画布** |
| AI能力 | 单轮问答 | **多Agent协作 + 工具调用** |
| 执行追踪 | 无 | **实时显示Agent思考轨迹** |
| 知识库 | 无 | **RAG文档解析（开发中）** |

## 🛠 技术栈
- **前端**：Vue3 + TypeScript + VueFlow（可视化引擎）
- **AI模型**：DeepSeek API（OpenAI兼容格式）
- **后端**：Express + SSE流式响应

## 🚀 快速开始
```bash
# 1. 克隆
git clone https://github.com/ASHharmony/ai-workflow-editor.git

# 2. 安装依赖
pnpm install

# 3. 配置API Key
cp service/.env.example service/.env
# 编辑.env填入你的DeepSeek Key

# 4. 启动
pnpm dev
