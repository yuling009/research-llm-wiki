# 生成式人工智能 (Generative AI)

## 定义
生成式人工智能（Generative AI）是一类能够根据学习到的数据分布生成新的、合理的文本、图像、代码、音频等内容的 AI 系统，以 GPT（文本生成）、Diffusion Model（图像生成）等技术为代表。（该术语在大众视野中的普及以 ChatGPT 的发布为转折点）

## 发展历程
- 2014 Goodfellow et al.：提出 GAN（生成对抗网络），开创深度生成模型时代
- 2017 Vaswani et al.：提出 Transformer 架构，为后续大语言模型奠定基础
- 2018 OpenAI：发布 GPT-1，验证了预训练 + 微调范式的有效性
- 2020 OpenAI：GPT-3，展示了规模带来的涌现能力
- 2022 OpenAI：ChatGPT + GPT-4，将生成式 AI 推向大众应用
- 2023 [[10.13811-j.cnki.eer.2023.07.001]]：中文教育学界系统分析了生成式 AI 对教育的冲击与应对

## 核心原理

### 自回归生成
对于文本生成，大语言模型采用自回归方式逐 token 生成：

$$P(y_1, y_2, ..., y_T | x) = \prod_{t=1}^{T} P(y_t | y_{<t}, x)$$

### 关键架构
- **Transformer Decoder**：GPT 系列的基础架构，通过因果自注意力（causal self-attention）实现高效并行训练
- **Scaling Laws**：模型性能随参数量、数据量、计算量的幂律增长
- **涌现能力**：当模型规模超过一定阈值时，出现训练时未显式设定的新能力（如思维链推理）

## 变体与改进
- 文本生成：GPT系列、Claude、LLaMA、DeepSeek
- 图像生成：Stable Diffusion、DALL-E、Midjourney
- 多模态：GPT-4V、Gemini
- 开源模型：LLaMA、Mistral、Qwen、DeepSeek

## 优缺点对比
| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| 闭源 API（GPT-4） | 性能最强，开箱即用 | 成本高，数据隐私风险 | 通用应用 |
| 开源模型（LLaMA等） | 可私有部署，可定制 | 需要部署资源 | 敏感场景、垂直领域 |
| 混合方案 | 平衡性能与成本 | 架构复杂 | 企业级应用 |

## 相关概念
- [[reinforcement-learning-from-human-feedback]]
- [[large-language-model]]
- [[transformer]]
- [[prompt-engineering]]
