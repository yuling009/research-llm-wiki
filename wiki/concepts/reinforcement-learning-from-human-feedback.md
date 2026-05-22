# 基于人类反馈的强化学习 (RLHF)

## 定义
RLHF（Reinforcement Learning from Human Feedback）是一种将人类偏好信号整合进强化学习过程的训练范式，用于使大语言模型的行为对齐（align）人类意图和价值观。首次在高层次上由 Christiano et al. (2017) 提出，后由 OpenAI 在 InstructGPT/ChatGPT 中大规模验证了其有效性。

## 发展历程
- 2017 [[christiano-2017-deep-rl-from-human-preferences]]：首次提出基于人类偏好的深度 RL 训练框架
- 2020 [[stienon-2020-learning-to-summarize]]：在文本摘要任务中系统应用 RLHF
- 2022 [[ouyang-2022-training-language-models-to-follow-instructions]]：InstructGPT，将 RLHF 应用于大规模语言模型指令跟随
- 2023 [[10.13811-j.cnki.eer.2023.07.001]]：ChatGPT 发布后，中文教育领域学者系统梳理了 RLHF 在 ChatGPT 中的作用机制

## 核心原理
RLHF 包含三个核心阶段：

1. **监督微调（SFT）**：使用人类标注的高质量 (prompt, response) 对预训练语言模型进行微调
2. **奖励模型训练（RM）**：收集人类对同一 prompt 下多个模型输出的排序偏好，训练一个奖励模型来预测人类偏好分数
3. **PPO 强化学习**：使用近端策略优化（PPO）算法，以奖励模型的输出作为 reward signal，优化语言模型的生成策略

核心公式：$$\max_{\pi} \mathbb{E}_{x \sim \mathcal{D}, y \sim \pi(\cdot|x)}[r_{\phi}(x,y) - \beta D_{KL}(\pi(\cdot|x) \| \pi_{\text{SFT}}(\cdot|x))]$$

其中 $r_{\phi}$ 是奖励模型，KL 散度项防止策略偏离 SFT 模型过远。

## 变体与改进
- DPO（Direct Preference Optimization）：[[rafailov-2023-direct-preference-optimization]]，绕过奖励模型直接优化策略
- RLAIF（RL from AI Feedback）：[[bai-2022-constitutional-ai]]，用 AI 反馈替代人类反馈
- RRHF（Rank Response to align Human Feedback）：简化版本，使用排序损失替代 PPO

## 优缺点对比
| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| RLHF (PPO) | 对齐效果好，ChatGPT 验证 | 训练复杂，需要4个模型，不稳定 | 追求最佳对齐效果 |
| DPO | 简单稳定，无需奖励模型 | 偏好数据质量要求高 | 资源有限时首选 |
| RLAIF | 可扩展，成本低 | AI 反馈可能存在偏差 | 大规模对齐 |
| SFT-only | 最简单 | 对齐效果有限 | 快速原型 |

## 相关概念
- [[generative-ai]]
- [[large-language-model]]
- [[instruction-tuning]]
