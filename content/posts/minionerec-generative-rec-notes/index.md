---
title: "MiniOneRec 生成式推荐源码笔记：SFT、GRPO 强化学习与 SID 编码"
date: 2026-04-30
author: "Donna Li"
description: "深度拆解 MiniOneRec 生成式推荐项目的三阶段管线：PLM 商品文本编码与 SID 词表扩展、SFT 与 LoRA 微调、基于 Trainer 重写的推荐版 GRPO（ReReTrainer）、SASRec 协同过滤奖励以及 Reference Model 与 KL 散度约束。"
math: true
tags:
  - Code
---

系统梳理 **MiniOneRec** 生成式推荐项目的核心架构与源码细节，覆盖从商品文本编码、Semantic ID（SID）词表扩展、SFT 微调到 GRPO 强化学习的完整链路。

<!--more-->

## 一、三阶段完整训练管线

MiniOneRec 的完整链路分为三个阶段：

1. **第一阶段：SFT（`sft.py` / `sft_gpr.py`）**
   - **目标**：让 LLM 学会“根据用户历史输出目标商品的 SID 序列”这一格式；
   - **损失**：HuggingFace `Trainer` 默认的因果语言模型交叉熵损失（Next Token Prediction）；
   - **输出**：包含新增 SID 词表的标准 HuggingFace checkpoint。
2. **第二阶段：RL（`minionerec_trainer.py` ← `rl.py` / `rl_gpr.py`）**
   - **目标**：在已学会格式的基础上，通过强化学习让 LLM 学会“什么商品更值得推荐”；
   - **方法**：GRPO 强化学习（生成 $G$ 个候选 → 奖励打分 → 组内归一化优势 → 策略梯度 + KL 约束）；
   - **数据量建议**：RL 阶段无需丢入几百万全量数据，筛选 2 万~5 万条精华样本即可兼顾效果与算力成本。
3. **第三阶段：评估（`evaluate.py`）**
   - 加载 checkpoint，采用 **Constrained Beam Search**（约束解码，保证生成合法商品 ID）输出推荐列表，评估 `HR@k` 与 `NDCG@k`。

> **为什么 SFT 的学习率比 RL 大两个数量级？**
> SFT 是从头模仿格式，需要较大步长快速学会输出范式；RL 是在既有策略上微调推荐偏好，步子过大会冲垮已学知识，因此学习率极小。

---

## 二、PPO、DPO 与 GRPO 强化学习对比

一句话总结：**PPO 学“评分”，DPO 学“对比”，GRPO 学“排序”。**

### 1. PPO（Proximal Policy Optimization）

- 流程：`prompt → 模型生成 → Reward Model 打分 → PPO 更新`
- 目标函数（简化）：
  $$\max \; \mathbb{E}\left[r \cdot \frac{\pi_\theta(a \mid s)}{\pi_{\theta_{\text{old}}}(a \mid s)}\right] - \beta \cdot \text{KL}(\pi_\theta \,\|\, \pi_{\text{ref}})$$
- 特点：稳定但重，需要额外训练 Reward Model 与价值网络。

### 2. DPO（Direct Preference Optimization）

- 基于成对偏好数据 `(prompt, chosen, rejected)`，直接拉大好回答与坏回答的概率差：
  $$\log \sigma\Big(\beta \big(\log \pi_\theta(y^+ \mid x) - \log \pi_\theta(y^- \mid x)\big)\Big)$$
- 特点：无需 Reward Model、实现简单，但仅利用 pairwise 对比，信息利用率相对有限。

### 3. GRPO（Group Relative Policy Optimization）

- 流程：`prompt → 生成 G 个候选 → 奖励函数打分 → 组内归一化 → 策略更新`
- 组内相对优势（Advantage）：
  $$\hat{r}_i = \frac{r_i - \mu_G}{\sigma_G}, \qquad \max \; \mathbb{E}\big[\hat{r}_i \cdot \log \pi_\theta(y_i \mid x)\big]$$
- 特点：**不需要昂贵的 Reward Model 和价值网络**，关注同一 prompt 下“这一组候选里谁更好”，与推荐系统的**候选集合排序**天然契合。

---

## 三、`ReReTrainer` 与推荐奖励机制

### 1. `ReReTrainer` 架构定位

在 `minionerec_trainer.py` 中，`ReReTrainer` 直接继承自 `transformers.Trainer`（而非 `trl.GRPOTrainer`），仅复用了 `GRPOConfig`，原因在于推荐场景需要深度定制**约束解码**、**推荐奖励函数**与 **`NDCG/HR` 指标监控**。其中自定义采样器 `RepeatRandomSampler` 确保每个 prompt 重复采样 `num_generations` 次以构造候选组。

### 2. 规则奖励 vs 协同过滤奖励（SASRec）

- **`rule_reward`**：精确字符串匹配——LLM 生成的 SID 与目标商品完全一致得 `1.0`，否则 `0.0`。
- **`cf_reward`（基于 SASRec）**：
  - **SASRec**（Self-Attentive Sequential Recommendation, AAAI 2018）是经典的**判别式**序列推荐模型（利用 Self-Attention 建模用户历史并给所有商品输出 logit 分数）；同文件 `sasrec.py` 中也实现了 `GRU` 与 `Caser` 用于对比实验。
  - 先在同份 Amazon 行为数据上预训练 SASRec 并保存 `.pth` 权重，RL 阶段加载并设为 `eval()`，给 LLM 生成的每个候选商品打分——相当于**用传统协同过滤沉淀的用户行为知识指导 LLM 强化学习**，让模型学会真正的偏好而非死记硬背。

---

## 四、商品文本编码、SID 词表扩展与 LoRA

### 1. PLM 商品文本编码（`rq/text2emb/amazon_text2emb.py`）

1. 从 Amazon 元数据构造 `item.json`，拼接每个商品的 `title + description`；
2. 加载冻结的预训练语言模型（PLM，如 Qwen / BERT），开启 `plm_model.eval()` 与 `with torch.no_grad():`（关闭 Dropout/BN 随机性、不追踪梯度以省显存）；
3. 取最后一层 `last_hidden_state`（形状 `[batch, seq_len, hidden_dim]`），结合 `attention_mask` 做 **Mean Pooling**（对所有有效 token 向量取平均，排除 padding），保存为 `.npy` 嵌入文件；
4. 面对大规模商品库时，使用 `accelerate launch --num_processes 8` 启动多卡并行编码。

### 2. SID 词表扩展与基座选择（`sft.py`）

```python
model = AutoModelForCausalLM.from_pretrained(base_model)
token_extender = TokenExtender(sid_index_path)
new_tokens = token_extender.get_new_tokens()  # ["<a_0>", ..., "<c_255>"]

tokenizer.add_tokens(new_tokens)
model.resize_token_embeddings(len(tokenizer))
```

- 训练样本把用户历史与目标商品表示为 SID 序列（如 `<a_24><b_255><c_63>`）；
- **基座模型注意**：优先使用 `Qwen/Qwen2.5-0.5B`（Base 版）而非 Instruct 版，可避免约束解码出现非法商品（CC 指标非零）的兼容问题；国内下载可加 `HF_ENDPOINT=https://hf-mirror.com` 加速。

### 3. LoRA 低秩微调原理

全量微调需更新整个权重矩阵 $W$（如 $4096 \times 4096 \approx 16\text{M}$ 参数），LoRA 将增量分解为两个低秩矩阵相乘：

$$W_{\text{new}} = W_{\text{original}} + A \times B$$

取秩 $r=8$ 时，$A \in \mathbb{R}^{4096 \times 8}$、$B \in \mathbb{R}^{8 \times 4096}$，可训练参数量降至 $65\text{K}$，节省约 250 倍参数量。

---

## 五、Reference Model 与 KL 散度约束

在 RL 训练启动时，通过 `create_reference_model(model)` 深拷贝并冻结初始模型作为 `ref_model`。每步前向传播中，当前策略 `model` 与快照 `ref_model` 分别计算逐 token 的对数概率 `cur_logps` 与 `ref_logps`：

```python
per_token_kl = torch.exp(ref_logps - cur_logps) - (ref_logps - cur_logps) - 1
per_token_loss = -(advantage - beta * per_token_kl)
```

- `advantage` 项拉升高质量候选的生成概率；
- `-beta * per_token_kl`（如 `--beta 1e-3`）限制当前策略不要偏离初始参考模型太远，防止模型过拟合到单一热门商品而丢失多样性。
