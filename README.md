# AI Foundation Toolkit

## 项目简介

本项目是一个面向大模型开发与AI框架学习的综合性工具集，涵盖机器学习/深度学习原理实现、主流框架使用、Agent开发、RAG系统构建以及开源大模型私有化部署等内容。

## 项目结构

```
ai-foundation-toolkit/
├── README.md
├── requirements.txt
├── .gitignore
├── config/
│   └── model_config.yaml
├── docs/
│   ├── ml_foundations.md
│   ├── deep_learning.md
│   ├── transformer_architecture.md
│   ├── langchain_agent.md
│   ├── rag_system.md
│   └── private_deployment.md
├── src/
│   ├── __init__.py
│   ├── ml_basics/
│   │   ├── __init__.py
│   │   ├── linear_regression.py
│   │   ├── logistic_regression.py
│   │   ├── decision_tree.py
│   │   └── svm.py
│   ├── deep_learning/
│   │   ├── __init__.py
│   │   ├── mlp_pytorch.py
│   │   ├── cnn_pytorch.py
│   │   ├── rnn_pytorch.py
│   │   ├── training_utils.py
│   │   └── data_pipeline.py
│   ├── transformer/
│   │   ├── __init__.py
│   │   ├── self_attention.py
│   │   ├── multi_head_attention.py
│   │   ├── positional_encoding.py
│   │   ├── transformer_block.py
│   │   └── mini_transformer.py
│   ├── langchain_agent/
│   │   ├── __init__.py
│   │   ├── agent_basic.py
│   │   ├── agent_with_tools.py
│   │   ├── rag_pipeline.py
│   │   ├── prompt_templates.py
│   │   └── memory_manager.py
│   ├── model_deployment/
│   │   ├── __init__.py
│   │   ├── local_model_loader.py
│   │   ├── api_server.py
│   │   ├── model_quantization.py
│   │   └── inference_client.py
│   └── utils/
│       ├── __init__.py
│       ├── logger.py
│       ├── config_loader.py
│       └── metrics.py
├── tests/
│   ├── __init__.py
│   ├── test_ml_basics.py
│   ├── test_transformer.py
│   ├── test_agent.py
│   └── test_deployment.py
├── examples/
│   ├── train_mnist.py
│   ├── run_agent.py
│   ├── rag_demo.py
│   └── deploy_local_model.py
└── scripts/
    ├── setup_env.sh
    └── download_model.sh
```

## 核心模块说明

### 1. 机器学习基础 (`src/ml_basics/`)

从零实现经典机器学习算法，深入理解原理：
- 线性回归（梯度下降、正规方程）
- 逻辑回归（分类任务）
- 决策树（信息增益、剪枝）
- 支持向量机（核技巧）

### 2. 深度学习框架 (`src/deep_learning/`)

基于 PyTorch 的完整深度学习工具链：
- MLP/CNN/RNN 模型实现
- 训练循环、验证、早停
- 数据加载与增强
- 学习率调度、正则化

### 3. Transformer 架构 (`src/transformer/`)

深入理解并动手实现 Transformer 核心组件：
- 自注意力机制（Self-Attention）
- 多头注意力（Multi-Head Attention）
- 位置编码（Positional Encoding）
- 完整 Mini Transformer 训练

### 4. LangChain Agent (`src/langchain_agent/`)

大模型应用开发框架：
- Agent 定义与执行循环
- 工具注册与调用
- RAG 检索增强生成
- 记忆管理与 Prompt 工程

### 5. 模型私有化部署 (`src/model_deployment/`)

开源大模型本地部署方案：
- 模型加载与推理
- API 服务封装（FastAPI）
- 量化压缩（INT8/INT4）
- 推理客户端

## 快速开始

### 环境准备

```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# 安装依赖
pip install -r requirements.txt
```

### 运行示例

```bash
# 训练一个简单的 Transformer
python examples/train_mnist.py

# 运行 Agent 示例
python examples/run_agent.py

# 启动本地模型 API 服务
python examples/deploy_local_model.py
```

## 技术栈

| 类别 | 技术 |
|------|------|
| 深度学习框架 | PyTorch, TensorFlow |
| 大模型框架 | LangChain, LlamaIndex |
| 模型部署 | FastAPI, vLLM, Ollama |
| 数据处理 | NumPy, Pandas, scikit-learn |
| 可视化 | Matplotlib, TensorBoard |
| 测试 | pytest |

## 学习路径建议

1. **基础夯实**：从 `ml_basics` 开始，手写算法理解数学本质
2. **框架上手**：通过 `deep_learning` 模块掌握 PyTorch 训练流程
3. **核心突破**：在 `transformer` 中实现注意力机制，理解大模型基石
4. **应用开发**：使用 `langchain_agent` 构建 Agent 和 RAG 系统
5. **工程落地**：通过 `model_deployment` 完成私有化部署

## 开源模型支持

- Qwen (通义千问)
- ChatGLM
- Baichuan
- Llama 系列
- Mistral 系列

## 贡献指南

欢迎提交 Issue 和 Pull Request。请确保：
- 代码通过 `pytest tests/`
- 新功能包含对应文档
- 遵循 PEP8 代码规范

## License

MIT License
