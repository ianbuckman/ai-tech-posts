# AI 技术博客翻译规范

## 一、不翻译术语（保留英文原文）

### 品牌与产品名

OpenAI, Anthropic, Google DeepMind, Meta AI, Microsoft, NVIDIA, Hugging Face,
Mistral, Cohere, Stability AI, Midjourney, xAI

GPT-4, GPT-4o, GPT-5, ChatGPT, Claude, Gemini, Llama, Mixtral, DALL-E,
Sora, Copilot, GitHub Copilot, Stable Diffusion, Whisper, Codex

### 通用英文术语（业界已约定俗成使用英文）

Transformer, token, embedding, prompt, fine-tuning, benchmark, checkpoint,
dropout, softmax, attention, self-attention, cross-attention, multi-head attention,
feedforward, batch size, epoch, learning rate, loss, gradient, backpropagation,
overfitting, underfitting, regularization, normalization, layer norm, batch norm,
Adam, SGD, optimizer, hyperparameter, latent space, logits, perplexity,
BLEU, ROUGE, F1 score, top-k, top-p, temperature, greedy decoding, beam search,
API, SDK, GPU, TPU, CPU, VRAM, FLOPS, CUDA, Docker, Kubernetes,
JSON, YAML, REST, GraphQL, WebSocket, OAuth, JWT,
Hugging Face Hub, LangChain, LlamaIndex, vLLM, TensorRT,
LoRA, QLoRA, PEFT, GGUF, GGML, GPTQ, AWQ, INT4, INT8, FP16, BF16, FP32

## 二、括注翻译术语（首次出现时标注英文）

格式：`中文术语（English Term）`，同一篇文章中只在首次出现时括注。

| 中文 | English |
|------|---------|
| 大语言模型 | Large Language Model, LLM |
| 小语言模型 | Small Language Model, SLM |
| 多模态模型 | Multimodal Model |
| 基础模型 | Foundation Model |
| 预训练 | Pre-training |
| 后训练 | Post-training |
| 监督微调 | Supervised Fine-Tuning, SFT |
| 人类反馈强化学习 | Reinforcement Learning from Human Feedback, RLHF |
| 直接偏好优化 | Direct Preference Optimization, DPO |
| 思维链 | Chain-of-Thought, CoT |
| 上下文学习 | In-Context Learning, ICL |
| 少样本学习 | Few-shot Learning |
| 零样本学习 | Zero-shot Learning |
| 检索增强生成 | Retrieval-Augmented Generation, RAG |
| 知识蒸馏 | Knowledge Distillation |
| 模型对齐 | Alignment |
| 幻觉 | Hallucination |
| 涌现能力 | Emergent Ability |
| 缩放定律 | Scaling Law |
| 上下文窗口 | Context Window |
| 系统提示 | System Prompt |
| 智能体 | Agent |
| 工具使用 | Tool Use |
| 函数调用 | Function Calling |
| 推理 | Reasoning |
| 推理时计算 | Inference-time Compute |
| 测试时计算 | Test-time Compute |
| 合成数据 | Synthetic Data |
| 数据飞轮 | Data Flywheel |
| 蒸馏 | Distillation |
| 量化 | Quantization |
| 剪枝 | Pruning |
| 混合专家模型 | Mixture of Experts, MoE |
| 注意力机制 | Attention Mechanism |
| 位置编码 | Positional Encoding |
| 旋转位置编码 | Rotary Position Embedding, RoPE |
| 键值缓存 | Key-Value Cache, KV Cache |
| 投机解码 | Speculative Decoding |
| 提示工程 | Prompt Engineering |
| 提示注入 | Prompt Injection |
| 越狱 | Jailbreak |
| 红队测试 | Red Teaming |
| 安全护栏 | Guardrails |
| 长上下文 | Long Context |
| 状态空间模型 | State Space Model, SSM |
| 世界模型 | World Model |
| 奖励模型 | Reward Model |
| 计算机使用 | Computer Use |
| 代码生成 | Code Generation |
| 自然语言处理 | Natural Language Processing, NLP |
| 计算机视觉 | Computer Vision, CV |
| 语义搜索 | Semantic Search |
| 向量数据库 | Vector Database |

## 三、标点符号规则

### 使用全角中文标点

| 标点 | 用法 |
|------|------|
| ， | 逗号 |
| 。 | 句号 |
| ；| 分号 |
| ：| 冒号 |
| ？ | 问号 |
| ！ | 感叹号 |
| "" | 双引号（弯引号）|
| '' | 单引号（弯引号）|
| （）| 圆括号 |
| —— | 破折号（两个 em dash）|
| …… | 省略号（两个省略号字符）|
| 、 | 顿号（中文枚举分隔）|

### 例外：使用半角标点的场景

- 代码块、命令行内容中保持半角
- 括注英文术语时的括号和逗号：微调（Fine-tuning）、大语言模型（Large Language Model, LLM）
- URL、文件路径中保持半角
- 数学公式中保持半角

## 四、中英文混排空格规则

中文与英文、数字之间加一个半角空格：

- ✅ 使用 GPT-4 进行推理
- ❌ 使用GPT-4进行推理
- ✅ 模型包含 175B 参数
- ❌ 模型包含175B参数
- ✅ 详见第 3 章
- ❌ 详见第3章

例外：
- 中文标点与英文之间不加空格：使用了 GPT-4，效果很好
- 全角括号内外不加空格：大语言模型（LLM）的发展

## 五、数字与单位

- 阿拉伯数字与中文之间加空格：共 100 万个 token
- 保留英文单位不翻译：175B parameters → 175B 参数
- 百分比使用半角 %：提升了 15%
- 日期格式保持原文格式，不做转换

## 六、语气指南

### 目标语气
- **专业清晰**：准确传达技术含义，用词精确
- **自然流畅**：读起来像中文母语者撰写的技术文章
- **避免翻译腔**：不要逐字翻译，调整语序使其符合中文表达习惯

### 常见翻译腔及修正

| ❌ 翻译腔 | ✅ 自然表达 |
|-----------|-------------|
| 这是很重要的 | 这很重要 |
| 被用来做… | 用于… |
| 通过使用…的方式 | 通过… / 使用… |
| 在…上进行了改进 | 改进了… |
| 它的性能是好的 | 性能表现良好 |
| 基于以下的原因 | 原因如下 |
| 对于…来说 | 对…而言 / 就…来说 |

### 其他要点
- 被动句尽量转为主动句
- 避免过多的"的"字嵌套
- 长句适当拆分为短句
- 保持段落结构，不要合并或拆分原文段落
