---
title: "天池新闻推荐项目：数据划分与 Pickle 预处理笔记"
date: 2026-04-23
author: "Donna Li"
description: "梳理天池新闻推荐项目中 data.py 的离线验证（valid）与在线推理（online）数据划分逻辑、click.pkl / query.pkl 格式以及 Python pickle 序列化特点。"
tags:
  - Code
math: true
---

记录天池新闻推荐项目（`tianchi-news-recommendation`）中 `data.py` 对 10 万+ 训练集和 5 万+ 测试集数据的预处理流程，以及 `.pkl` 序列化文件的核心特性。

<!--more-->

## 一、什么是 `.pkl` 文件？

`.pkl` 是 Python 标准库 `pickle` 生成的二进制序列化文件，相当于内存对象的“快照”，可以将列表、字典、DataFrame 乃至训练好的模型完整保存到磁盘并按原样恢复。

- **Python 原生支持**：与 Python 深度集成，可直接序列化几乎所有对象（自定义类、NumPy 数组、Pandas DataFrame 等）；
- **二进制存储**：不能用普通文本编辑器直接阅读，但加载速度通常显著快于重复解析大体积 CSV；
- **不跨语言**：专为 Python 设计，不适用于跨语言数据交换。

---

## 二、`data.py` 的两种数据处理模式

脚本主要面向**离线验证（`mode='valid'`）**和**在线推理（`mode='online'`）**两种场景处理点击日志：

### 1. 离线验证模式（`mode='valid'`）

1. **划分验证集**：从 10 万+ 训练用户中随机采样 **5 万个用户**作为验证用户；
2. **拆分验证用户点击序列**：
   - 每个验证用户保留**最后一条点击记录**作为验证集 `query`（含真实点击标签）；
   - 该用户的**前 $n-1$ 条点击记录**保留在训练点击历史中；
3. **处理测试集**：为每个测试用户创建一条 `query`，将 `click_article_id` 设为 `-1` 作为占位符；
4. **合并与排序**：将训练点击与测试点击合并，按 `user_id` 和 `click_timestamp` 排序；
5. **输出文件**：
   - `click.pkl`：合并后的点击历史数据（包含训练集与测试集点击，但**不包含验证用户最后一次点击**）；
   - `query.pkl`：验证集 `query`（带真实标签）与测试集 `query`（标签为 `-1`）。

### 2. 在线推理模式（`mode='online'`）

不划分验证集，直接将全部训练集与测试集的点击记录合并排序，用于最终线上/提交阶段的推荐预测。

---

## 三、`click.pkl` 数据格式

`click.pkl` 完整保留了原始点击日志的 9 个字段，并已按 `user_id` 与 `click_timestamp` 排好序：

```csv
user_id,click_article_id,click_timestamp,click_environment,click_deviceGroup,click_os,click_country,click_region,click_referrer_type
199999,160417,1507029570190,4,1,17,1,13,1
199999,5408,1507029571478,4,1,17,1,13,1
199998,157770,1507029532200,4,1,17,1,25,5
```

> 关键注意：在离线验证模式下，`click.pkl` 里已剔除验证用户的最后一条点击记录，避免验证阶段发生数据穿越（Data Leakage）。
