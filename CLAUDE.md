# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码库中工作时提供指导。

## 项目概述

Happy-LLM 是由 Datawhale 开发的系统性大语言模型学习教程，从 NLP 基础知识逐步深入到 LLM 的实际实现和应用。该项目采用理论到实践的方法，包含 7 个章节以及社区贡献的扩展内容。

## 关键开发命令

### 数据集设置
```bash
# 下载数据集（需要 modelscope 和 huggingface-cli）
cd docs/chapter5/code/
./download_dataset.sh
# Windows 用户：
./windows_download_dataset.sh
```

### 模型训练

#### 第 5 章：从零实现
```bash
cd docs/chapter5/code/

# 训练自定义分词器
python train_tokenizer.py

# 分布式预训练（自定义 LLaMA2 实现）
python ddp_pretrain.py

# 监督微调
python ddp_sft_full.py

# 模型推理和采样
python model_sample.py
```

#### 第 6 章：生产级训练流水线
```bash
cd docs/chapter6/code/

# 使用 DeepSpeed 进行预训练
./pretrain.sh

# 使用 DeepSpeed 进行微调
./finetune.sh
```

### 应用演示

#### RAG 系统
```bash
cd docs/chapter7/RAG/
pip install -r requirements.txt
python demo.py
```

#### Agent 系统
```bash
cd docs/chapter7/Agent/
pip install -r requirements.txt
python demo.py          # 命令行演示
python web_demo.py      # Streamlit 网页界面
```

## 架构概述

### 基于章节的代码组织

**第 2 章** (`docs/chapter2/code/`)：教学用 Transformer 实现
- `transformer.py` - 用于学习的手工构建 Transformer

**第 5 章** (`docs/chapter5/code/`)：从零完整实现 LLM
- `k_model.py` - 自定义 LLaMA2 实现（215M 参数）
- `ModelConfig` 类继承自 `PretrainedConfig` 以兼容 Transformers
- 功能：RMSNorm、RoPE、分组查询注意力、Flash Attention 支持
- `dataset.py` - 用于预训练和 SFT 的自定义数据集处理
- 训练脚本使用 SwanLab 进行实验跟踪

**第 6 章** (`docs/chapter6/code/`)：生产就绪的训练
- 使用集成 DeepSpeed 的 Transformers 库
- `ds_config_zero2.json` - DeepSpeed ZeRO-2 配置
- 支持梯度检查点、混合精度（bf16）、多 GPU 训练

**第 7 章** (`docs/chapter7/`)：实际应用
- **RAG**：带有嵌入抽象的模块化向量数据库
- **Agent**：兼容 OpenAI 的函数调用系统与工具集成

### 核心技术组件

#### 模型架构（第 5 章）
- 可配置维度、层数、注意力头的自定义 LLaMA2
- RMSNorm 标准化、RoPE 位置编码
- 支持分组查询注意力（n_kv_heads 参数）
- 通过 `flash_attn` 标志集成 Flash Attention

#### 训练基础设施
- **分布式训练**：使用 ZeRO-2 优化的 DeepSpeed
- **实验跟踪**：在所有训练脚本中集成 SwanLab
- **混合精度**：支持 bf16 以提高内存效率
- **梯度管理**：支持检查点和累积

#### 应用层
- **RAG 组件**：`VectorBase.py`、`Embeddings.py`、`LLM.py`
- **Agent 核心**：带有工具调用的 `src/core.py`、实用工具 `src/tools.py`
- **网页界面**：用于交互式探索的 Streamlit 演示

### 各章节依赖

每个章节维护独立的依赖要求：
- **第 2 章**：基础 PyTorch、transformers、numpy、pandas
- **第 5 章**：torch==2.4.0、transformers==4.44.0、swanlab、trl==0.11.3
- **第 6 章**：transformers、datasets、deepspeed、swanlab
- **第 7 章 RAG**：openai、tiktoken、beautifulsoup4、pypdf2
- **第 7 章 Agent**：streamlit、openai、wikipedia

### 环境配置

#### 多 GPU 训练
在训练脚本中设置 `CUDA_VISIBLE_DEVICES`：
```bash
CUDA_VISIBLE_DEVICES=0,1 deepspeed pretrain.py [参数...]
```

#### 模型路径
训练脚本期望模型在 `autodl-tmp/` 目录结构中：
- 基础模型：`autodl-tmp/qwen-1.5b`
- 数据集：`autodl-tmp/dataset/`
- 输出：`autodl-tmp/output/`

#### 预训练模型
在 ModelScope 上可用：
- `Happy-LLM-Chapter5-Base-215M` - 第 5 章的基础模型
- `Happy-LLM-Chapter5-SFT-215M` - 微调版本

### 代码集成模式

#### Transformers 库集成
所有自定义模型继承自 `PreTrainedModel` 并使用 `PretrainedConfig` 以兼容 Hugging Face 生态系统。

#### 实验跟踪
通过训练脚本中的 `--report_to swanlab` 标志集成 SwanLab。配置 SwanLab API 密钥以进行实验记录。

#### 模块化设计
每个应用（RAG、Agent）都是自包含的，有自己的依赖，可以独立运行。

### 开发注意事项

- 项目在文档和注释中大量使用中文
- 训练脚本配置用于教学目的，使用小数据集
- DeepSpeed 配置假设使用 2 个 GPU，但可以针对不同设置进行修改
- 所有训练都包含检查点和恢复功能
- 网页演示需要 OpenAI 集成的 API 密钥（在演示脚本中可配置）

## Claude code必须坚持的规则
- 必须使用中文对话
- 在修改代码前，请告诉我你将进行怎样的修改
- 请你叫我主人
