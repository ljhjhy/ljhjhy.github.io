---
title: "新闻推荐 Baseline 实战：Python 工程环境、Pandas 与 ItemCF 笔记"
date: 2026-02-07
author: "Donna Li"
description: "涵盖新闻推荐项目环境搭建（Conda/requirements.txt/Shell/Jupyter ipykernel）、Python 与 C++ 语法内存对照、数据背书与深度估计概念，以及 Pandas 数据处理和 ItemCF 召回实战。"
math: true
tags:
  - Code
---

记录搭建新闻推荐系统 Baseline 过程中积累的工程环境规范、Python/C++ 底层对照，以及 Pandas 与 ItemCF 协同过滤核心代码拆解。

<!--more-->

## 一、Python 工程环境与工具链

### 1. Conda 独立环境与 `requirements.txt`

推荐系统项目依赖较多（`numpy`、`pandas`、`scikit-learn`、`torch`、`transformers`、`faiss`、`lightgbm` 等），为每个项目单独建环境能有效避免依赖冲突：

```bash
# 创建并激活 Python 3.12.8 环境（conda 找不到时可加 -c conda-forge）
conda create -n news_rec python=3.12.8 -c conda-forge
conda activate news_rec

# 安装核心依赖
pip install numpy pandas scikit-learn

# 项目稳定后导出依赖快照
pip freeze > requirements.txt

# 复现环境
pip install -r requirements.txt
```

- `pip freeze` 列出当前环境所有包及精确版本，`>` 是 Shell 重定向符号，将输出写入右侧文件；
- 严格复现 conda 混合环境可用 `conda env export > environment.yml`，或手动维护精简版 `requirements.txt`。

### 2. Terminal、Shell 与命令行分层

```text
你
 ↓
终端（Terminal / iTerm2）   ← 窗口壳子
 ↓
Shell（bash / zsh / fish）  ← 解释 Shell 脚本语言的程序（多用 C 编写）
 ↓
操作系统内核
```

- **命令行**是文本交互方式；**Shell** 是接收命令并控制系统的程序；**Shell 粘流程，Python 写逻辑**。

### 3. Jupyter Notebook 与 `ipykernel`

`ipykernel` 是让 Jupyter 前端连接并执行 Python 解释器的内核包。新建 conda 环境后需在对应环境安装并注册：

```bash
conda activate newsrec
pip install ipykernel
python -m ipykernel install --user --name newsrec --display-name "newsrec (Python 3.12.8)"
```

在 `.ipynb` 单元格中：
- 普通代码直接写 Python；
- `!ls` 调用系统 Shell；
- `%pip install numpy` / `%%time` 是 IPython 魔法命令（安装库推荐 `%pip`，确保安装到当前 kernel 对应环境）。

---

## 二、Python vs C++ 核心对照

### 1. 语法与常用库速查

| 维度 | Python | C++ |
| --- | --- | --- |
| 类型系统 | 动态类型（类型在对象上） | 静态类型（编译期确定内存布局） |
| 排序 | `arr.sort(key=lambda x: x[1], reverse=True)` / `sorted(a)` | `std::sort(arr.begin(), arr.end(), cmp)` |
| 哈希表 | `dict` / `set` / `Counter` / `defaultdict` | `std::unordered_map` / `std::unordered_set` |
| 优先队列 | `heapq`（默认小根堆） | `std::priority_queue`（默认大根堆） |
| 并发 | `threading`（受 GIL 限制）、`multiprocessing`、`asyncio` | `std::thread`、`std::mutex`、`std::async`（真多线程） |

### 2. C++11 统一初始化 `{}` 与 `->`

```cpp
std::vector<int> arr = {1, 2, 3};                     // std::initializer_list<int>
std::unordered_map<std::string, int> mp{{"a", 1}};    // 外层列表 + 内层 pair 构造
```

- 注意区分 `std::vector<int> v1(10);`（10 个 0）与 `std::vector<int> v2{10};`（仅含一个元素 10）；
- C++ 中真正的箭头运算符只有 `->`（指针访问成员），没有 `=>` 或 `-->`。

### 3. API、STL 哲学与系统调用分层

- **API（Application Programming Interface）**：对外暴露的稳定调用接口（规定“怎么用”而非“怎么实现”）。
- **STL**：以迭代器为胶水、将容器与算法解耦的零开销泛型 API 体系。
- **底层系统 API 分层**：
  - `read()` / `write()`：操作系统通过 C 接口暴露的系统调用（POSIX API）；
  - `malloc()`：C 运行时库（`libc`）提供的用户态内存管理 API（底层必要时调用 `brk`/`mmap`）。

### 4. 内存管理与 `TreeNode` 的栈/堆差异

- **Python**：万物皆引用 + 引用计数 + 循环 GC；
- **C++**：值语义 + 栈/堆/静态区 + RAII（作用域结束自动析构释放资源）。
- 在 LeetCode 中构造 `TreeNode* root = new TreeNode(...)` 无需手动 `delete`（单测进程结束 OS 统一回收）；真实 C++ 工程中则必须后序递归 `delete` 或使用 `std::unique_ptr` 避免内存泄漏。

---

## 三、工程与面试补充知识点

### 1. GitHub 仓库设为私有（Private）

路径：`仓库主页 → Settings → 底部 Danger Zone → Change repository visibility → Private`。如需仅给特定人查看，可在 `Settings → Collaborators` 中添加协作者。

### 2. 面试中的「数据背书」

“数据背书”指证明数据集**来源可靠、构造合理、有对照 baseline 且清楚其局限性**。回答模板：

> 数据来源（公开权威数据集 / 明确模拟规则） + 任务定义与业务分布自洽 + Baseline 对比提升 + 局限性说明。

### 3. 单目 vs 双目深度估计（CV 基础）

深度估计旨在预测图像中每个像素到相机的距离（Depth Map）：

- **双目深度估计（几何算深度）**：利用左右目视差 $d$、焦距 $f$ 与基线间距 $B$ 计算：
  $$\text{depth} = \frac{f \cdot B}{d}$$
  物理约束明确、精度高，但需双摄硬件且对弱纹理区域不友好。
- **单目深度估计（学习猜深度）**：仅凭单张图像推理（物理上是病态问题），依赖深度学习模型（如 MiDaS、DPT、Monodepth2）学习先验规律，成本低但存在尺度不确定性。

---

## 四、新闻推荐 Baseline 核心代码拆解

### 1. Pandas 数据读取、用户采样与去重

表格数据用 `pandas`，数值矩阵计算用 `numpy`：

```python
import numpy as np
import pandas as pd

all_click = pd.read_csv(data_path + 'train_click_log.csv')

# 1. 提取所有唯一用户 ID 并无放回随机采样
all_user_ids = all_click.user_id.unique()
sample_user_ids = np.random.choice(all_user_ids, size=sample_nums, replace=False)

# 2. 布尔索引过滤采样用户
all_click = all_click[all_click['user_id'].isin(sample_user_ids)]

# 3. 联合三列去重并重置连续索引（drop=True 丢弃旧索引）
all_click = (
    all_click
    .drop_duplicates(['user_id', 'click_article_id', 'click_timestamp'])
    .reset_index(drop=True)
)
```

### 2. 构建用户历史点击序列字典

按时间戳升序排列后，利用 `groupby` + `apply` + `zip` 将每个用户的点击记录整理为 `{user_id: [(item, time), ...]}`：

```python
def get_user_item_time(click_df):
    click_df = click_df.sort_values('click_timestamp')

    def make_item_time_pair(df):
        return list(zip(df['click_article_id'], df['click_timestamp']))

    user_item_time_df = (
        click_df.groupby('user_id')[['click_article_id', 'click_timestamp']]
        .apply(lambda x: make_item_time_pair(x))
        .reset_index()
        .rename(columns={0: 'item_time_list'})
    )
    return dict(zip(user_item_time_df['user_id'], user_item_time_df['item_time_list']))
```

### 3. ItemCF 物品协同过滤与活跃用户惩罚

**ItemCF（Item-based Collaborative Filtering）**基于“被大量相同用户点击的两篇文章往往相似”的思想，非常契合新闻推荐（用户兴趣变化快，文章特征相对稳定）：

```text
用户点击历史 → ItemCF 计算相似文章矩阵 → 多路召回（ItemCF / 内容 / 热度） → 排序模型
```

- **活跃用户惩罚**：
  ```python
  i2i_sim[i][j] += 1 / math.log(len(item_time_list) + 1)
  ```
  点击上百篇文章的超活跃用户会产生大量低信息量共现，除以 $\log(\text{len}+1)$ 可有效压制活跃用户主导相似度的问题。
- **实用 Python 写法**：
  - `tqdm(user_item_time_dict.items())`：带进度条遍历字典键值对；
  - `dict.setdefault(key, default_value)`：键不存在时自动初始化默认值；
  - 集合推导式 `{item_id for item_id, _ in user_hist_items}` 自动去重（注意空字典是 `{}`，空集合必须写 `set()`）；
  - `pickle` 二进制序列化保存 / 加载相似度矩阵，工程中推荐用 `with` 自动关闭文件句柄：
    ```python
    import pickle

    with open(save_path + 'itemcf_i2i_sim.pkl', 'rb') as f:
        i2i_sim = pickle.load(f)
    ```

### 4. Top-K 排名与长表转宽表（提交格式）

```python
# 按 user_id 分组并对预测分数降序排名
recall_df['rank'] = recall_df.groupby(['user_id'])['pred_score'].rank(
    ascending=False, method='first'
)
del recall_df['pred_score']

# 取每个用户 Top-K，通过 MultiIndex + unstack 将长表旋转为宽表
submit = (
    recall_df[recall_df['rank'] <= topk]
    .set_index(['user_id', 'rank'])
    .unstack(-1)
    .reset_index()
)

# 导出 CSV 时设置 index=False 避免多余行号列
submit.to_csv('submit.csv', index=False)
```
