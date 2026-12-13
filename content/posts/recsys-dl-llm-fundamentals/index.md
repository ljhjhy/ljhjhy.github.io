---
title: "深度学习、推荐系统与大模型基础知识点整理"
date: 2026-12-13
author: "Donna Li"
description: "系统梳理深度学习（Dropout、BN/LN、CNN、SGD/Adam 优化器、Embedding）、逻辑回归梯度推导、推荐系统核心八股与大模型 Tokenizer 原理。"
math: true
tags:
  - Code
---

整理了深度学习、推荐系统与大模型方向的高频基础知识点，包含直觉理解、公式推导与面试速记版总结。

<!--more-->

## 一、Dropout 与正则化

### 1. 什么是 Dropout？

Dropout 是深度学习中经典的正则化（regularization）方法，用于防止过拟合。在训练阶段的每一次前向传播中，以概率 $p$ 随机“关闭”（置零）一部分神经元，让模型无法过度依赖某几个特定神经元。

> 正则化的本质：把原本容易过拟合的不稳定问题，转化为解更稳定、平滑、泛化能力更强的“正规问题”（例如 L1/L2 正则通过加入 $\lambda R(w)$ 限制权重不要过大）。

### 2. Dropout 为什么能防止过拟合？

- **打破神经元间的共适应（强依赖）**：每次训练网络结构都在变化，迫使神经元学习更鲁棒的通用特征；
- **隐式模型集成**：每次前向传播都在训练不同的子网络，最终推理相当于多个子模型的集成。

### 3. 训练与测试阶段的区别（Inverted Dropout）

以 PyTorch / TensorFlow 默认实现为例：

- **训练阶段（Training）**：启用 Dropout，以概率 $p$ 随机丢弃神经元，同时将**保留下来的神经元输出除以 $(1 - p)$**，保证输出期望值不变；
- **测试 / 推理阶段（Evaluation）**：关闭 Dropout，所有神经元参与计算，**不做任何缩放**（若训练时未缩放，则测试时需乘以保留概率 $1 - p$）。

---

## 二、Batch Normalization（BN）与 Layer Normalization（LN）

### 1. 核心公式与原理

BN 在每个 minibatch 内对同一特征通道计算均值 $\mu$ 与方差 $\sigma^2$，做标准化后再通过可学习参数 $\gamma$（缩放）和 $\beta$（偏移）恢复表达能力：

$$\text{BN}(x) = \gamma \cdot \frac{x - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta$$

- **推理时的均值与方差**：不是记录所有历史 batch，而是使用训练过程中维护的**滑动平均值**；
- **防止过拟合的原因**：每个 batch 的统计量带有随机性，使得同一样本在不同 batch 下输出略有扰动，起到轻微正则效果；
- **参数量**：在 CNN 中按通道 $C$ 进行归一化，每个通道有一对 $(\gamma, \beta)$，参数量为 $2C$。

### 2. BN vs LN 一句话区别

- **BN**：一批样本，**同一个特征**一起做标准化（适合大 batch、CNN 图像场景）；
- **LN**：**一个样本**，所有特征一起做归一化，不依赖 batch size（适合 RNN、Transformer 等 NLP 与序列模型）。

### 3. BN、ReLU 与 Dropout 的顺序

常见顺序：**卷积 / 全连接层 → BN → ReLU → Dropout**

- 数据在进入激活函数前先经 BN 标准化，可以缓解梯度消失与梯度爆炸，稳定分布；
- 若先经过 ReLU，分布会被截断变得不可控，再做 BN 效果会变差；
- Dropout 放在激活之后，用于抑制过拟合。

---

## 三、CNN 基础与通道数理解

CNN（卷积神经网络）的核心思想是**“先看局部，再看整体”**（局部感受野 + 权重共享），相比全连接层参数大幅减少且能利用图像空间结构：

- **通道数 $C$**：特征图有多少“层”——灰度图 $C=1$，RGB 彩图 $C=3$；经过卷积后变为特征通道（如 `224×224×3` → `112×112×64`，表示学到了 64 种不同模式特征）；
- **典型结构**：卷积层（Conv） → 归一化（BN） → 激活函数（ReLU） → 池化层（Pooling） → 全连接层（FC）。

---

## 四、优化算法对比：BGD、SGD、MBGD 与 Adam

### 1. SGD 与 MBGD

**SGD（随机梯度下降）**每次仅用单个样本（或极小批量）近似梯度并更新：

$$\theta_{t+1} = \theta_t - \eta \cdot \nabla L(\theta_t)$$

- **优点**：计算高效、适合大规模数据，随机性有助于跳出局部最优；
- **缺点**：更新路径震荡不稳定，且对学习率 $\eta$ 敏感、调参困难。

**MBGD（小批量梯度下降）**折中了 BGD 的稳定与 SGD 的高效，是深度学习实际训练中的默认方式。

### 2. Adam 优化器原理与公式

Adam 维护梯度的两个移动平均：一阶矩 $m_t$（平均方向 / 动量）与二阶矩 $v_t$（梯度平方均值 / 步幅尺度）：

1. 计算梯度：$g_t = \nabla L(\theta_t)$
2. 更新一阶矩：$m_t = \beta_1 m_{t-1} + (1 - \beta_1) g_t$
3. 更新二阶矩：$v_t = \beta_2 v_{t-1} + (1 - \beta_2) g_t^2$
4. 偏差修正：
   $$\hat{m}_t = \frac{m_t}{1 - \beta_1^t}, \quad \hat{v}_t = \frac{v_t}{1 - \beta_2^t}$$
5. 更新参数：
   $$\theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{\hat{v}_t} + \epsilon} \cdot \hat{m}_t$$

常用超参数：$\beta_1 = 0.9$，$\beta_2 = 0.999$，$\epsilon = 10^{-8}$。

### 3. 数值直觉对比：SGD vs Adam

假设单参数 $\theta$ 的梯度序列为 $g_1=2, g_2=4, g_3=6$，学习率 $\alpha = 0.1$：

- **SGD 更新量**（$\Delta\theta = \alpha g$）：`0.2 → 0.4 → 0.6`（随梯度线性暴涨，不管历史波动）；
- **Adam 更新量**（忽略偏差修正，粗算 $\alpha \cdot m / \sqrt{v}$）：
  - $t=1$：$m_1 = 0.2,\; v_1 = 0.004 \Rightarrow \Delta\theta \approx 0.317$
  - $t=2$：$m_2 = 0.58,\; v_2 \approx 0.020 \Rightarrow \Delta\theta \approx 0.411$
  - $t=3$：$m_3 = 1.122,\; v_3 \approx 0.056 \Rightarrow \Delta\theta \approx 0.473$

可以看到，梯度增大时二阶矩同步放大，把步长增长“压住了”，实现**自适应学习率**。

- **优点**：自适应学习率、收敛快、对默认学习率不敏感；
- **缺点**：在某些任务（如部分图像生成/分类）上泛化性或理论收敛性可能弱于带动量的 SGD。

---

## 五、Embedding 与 Word2Vec

- **维度设置**：需在任务复杂度、数据规模和算力之间权衡；通常从较小维度起步，过大易过拟合。
- **训练方式**：推荐系统中常见预训练或端到端联合训练；NLP 经典方法 Word2Vec 包含两种结构：
  - **CBOW**：根据上下文预测中心词（训练更快、更稳定，因为每步利用上下文均值）；
  - **Skip-gram**：根据中心词预测上下文。

---

## 六、逻辑回归（LR）与交叉熵梯度推导

逻辑回归（Logistic Regression）本质是用线性模型打分，再通过 Sigmoid 函数映射为正类概率 $P(y=1 \mid x)$：

$$z = wx + b, \quad \hat{y} = \sigma(z) = \frac{1}{1 + e^{-z}}$$

二元交叉熵损失函数：

$$L = -\big[y \log \hat{y} + (1 - y)\log(1 - \hat{y})\big]$$

按链式法则求导（$w \to z \to \hat{y} \to L$）：

- $\frac{\partial z}{\partial w} = x$
- $\frac{\partial \hat{y}}{\partial z} = \hat{y}(1 - \hat{y})$
- $\frac{\partial L}{\partial \hat{y}}$：当 $y=1$ 时为 $-\frac{1}{\hat{y}}$，当 $y=0$ 时为 $\frac{1}{1-\hat{y}}$

合并后无论 $y=0$ 还是 $y=1$，结果都非常简洁：

$$\frac{\partial L}{\partial z} = \hat{y} - y \implies \frac{\partial L}{\partial w} = (\hat{y} - y)x, \quad \frac{\partial L}{\partial b} = \hat{y} - y$$

> Softmax 是 Sigmoid 的多分类推广。

---

## 七、推荐系统项目高频面试题清单

- 推荐系统的整体流程与架构（召回 → 粗排 → 精排 → 重排）？
- 多路召回分别使用了哪些策略？
- ItemCF 具体如何实现？物品相似度如何计算？
- 是否考虑根据物品热度做消偏（如 SwingCF / 活跃用户惩罚）？
- 正负样本如何构建？评估指标如何计算？
- UserCF 与 ItemCF 的区别与适用场景？
- 特征工程用了哪些特征？如何评估特征重要性？
- 多任务学习模型 MMoE、PLE 的原理与改进点？

---

## 八、大模型全流程与 Tokenizer 入门

完整的大模型训练流程通常为：`Tokenizer → Pretrain → SFT → DPO / RLHF`。

### Tokenizer 的核心作用

大模型只能处理数字（token ID），Tokenizer 负责将自然语言文本转换为数字序列：

1. **分词 / 切分**（如将句子切分为子词 token）；
2. **映射为词表 ID**（如 `[101, 3456, 8721, ...]`）；
3. **添加特殊符号**（如 BOS / EOS / PAD 等）。

> 主流方法采用 Subword 技术（如 **BPE**、**WordPiece**），既能控制词表大小（如 6400 等合理规模，不宜过大或过小），又能良好处理未登录词（OOV）。使用 Hugging Face `tokenizers` 库即可指定 BPE 与词表大小训练自定义分词器。
