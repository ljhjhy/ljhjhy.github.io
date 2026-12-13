---
title: "动态规划、二叉树与经典面试算法题精解"
date: 2026-12-13
author: "Donna Li"
description: "涵盖乘积最大子数组、打家劫舍、水壶问题（DFS 与贝祖定理）、翻转二叉树、删除并获得点数、合并区间、多数元素、旋转排序数组二分、二叉树最大路径和、分割回文串、最小路径和、合并有序链表、零钱兑换、爬楼梯及 P/NP 计算复杂性基础。"
math: true
tags:
  - 数据结构与算法
---

整理了刷题与面试准备过程中涉及的动态规划、二叉树递归、二分查找、回溯、链表合并等高频经典题解，并附带了刷题过程中梳理的底层内存与 P/NP 复杂性概念。

<!--more-->

## 一、动态规划专题

> **什么是 DP（Dynamic Programming）？**
> `dp[i]` 通常表示“到达第 `i` 个状态时能得到的最优解”。相比暴力递归的重复计算，动态规划用状态表逐步累积，由过去的最优解推导出当前的最优解。

### 1. 152. 乘积最大子数组

由于存在负数，当前位置若为负数，需要乘以前一个位置结尾的**最小（最负）乘积**才能负负得正；因此同时维护以当前位置结尾的最大乘积 `cur_max` 和最小乘积 `cur_min`，并在遍历中实时更新全局答案：

```cpp
class Solution {
public:
    int maxProduct(vector<int>& nums) {
        int max_res = nums[0];
        int cur_max = nums[0], cur_min = nums[0];
        for (int i = 1; i < nums.size(); ++i) {
            int temp_max = cur_max;
            cur_max = max(max(temp_max * nums[i], cur_min * nums[i]), nums[i]);
            cur_min = min(min(temp_max * nums[i], cur_min * nums[i]), nums[i]);
            max_res = max(max_res, cur_max);
        }
        return max_res;
    }
};
```

> **补充：32 位整数与内存寻址**
> 题目保证答案在 32 位有符号整数（`int32`）范围内，即占 32 bit（4 字节）。而 32 位 CPU 指寄存器与地址总线宽度为 32 bit，最大可寻址 $2^{32} = 4\text{ GB}$ 内存空间。

### 2. 198. 打家劫舍

相邻房屋不能同时偷窃，定义 `dp[i]` 为考虑前 `i` 间房屋能偷到的最大金额：
- 不偷当前房屋：`dp[i - 1]`
- 偷当前房屋：`dp[i - 2] + nums[i]`
- 状态转移：`dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])`，边界条件 `dp[0] = 0, dp[1] = nums[0]`。

### 3. 740. 删除并获得点数（百度一面手撕题）

每次选数值 $x$ 会同时删掉所有 $x-1$ 和 $x+1$，把每个数值的总收益聚合到 `sum[x] += x` 后，问题就完全转化为在数轴上不能取相邻点的**打家劫舍**问题：

```cpp
class Solution {
public:
    int deleteAndEarn(vector<int>& nums) {
        if (nums.empty()) return 0;
        int mx = *max_element(nums.begin(), nums.end());
        vector<long long> sum(mx + 1, 0);
        for (int x : nums) sum[x] += x;
        long long prev2 = 0, prev1 = sum[0];
        for (int i = 1; i <= mx; i++) {
            long long cur = max(prev1, prev2 + sum[i]);
            prev2 = prev1;
            prev1 = cur;
        }
        return (int)prev1;
    }
};
```

- 时间复杂度：$O(n + \max(\text{nums}))$，空间复杂度：$O(\max(\text{nums}))$。若值域极大，可改用有序 `map` 压缩后对相邻键做打家劫舍。

### 4. 64. 最小路径和

每次只能向右或向下走，直接在网格 `grid` 上原地 DP：
- 第一行只能从左侧走来；
- 第一列只能从上方走来；
- 其余格子更新为 `min(上方最小路径和, 左侧最小路径和) + grid[i][j]`，最终返回右下角值。

### 5. 322. 零钱兑换（完全背包）

定义 `dp[i]` 为凑成金额 `i` 所需的最少硬币数，初始化长度为 `amount + 1`、初值为 `amount + 1`（相当于无穷大），`dp[0] = 0`，自底向上枚举金额与硬币：

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount + 1, amount + 1);
        dp[0] = 0;
        for (int i = 1; i <= amount; ++i) {
            for (int j = 0; j < coins.size(); ++j) {
                if (i - coins[j] >= 0) {
                    dp[i] = min(dp[i], dp[i - coins[j]] + 1);
                }
            }
        }
        return dp[amount] == amount + 1 ? -1 : dp[amount];
    }
};
```

### 6. 70. 爬楼梯（暴力递归 → 记忆化 → DP）

- 简单递归 `help(n - 1) + help(n - 2)` 会重复计算子问题导致超时；
- 加上备忘录数组 `mem` 缓存子问题结果，或直接自底向上递推 `dp[i] = dp[i - 1] + dp[i - 2]`（`dp[0] = dp[1] = 1`）：

```cpp
class Solution {
public:
    int climbStairs(int n) {
        vector<int> mem(n + 1, 0);
        return help(n, mem);
    }
    int help(int n, vector<int>& mem) {
        if (mem[n]) return mem[n];
        if (n == 0 || n == 1) return mem[n] = 1;
        if (!mem[n - 1]) mem[n - 1] = help(n - 1, mem);
        if (!mem[n - 2]) mem[n - 2] = help(n - 2, mem);
        return mem[n] = mem[n - 1] + mem[n - 2];
    }
};
```

---

## 二、搜索、回溯与二叉树

### 1. 365. 水壶问题（DFS 与贝祖定理）

- **DFS 状态搜索**：用栈 `stack` 保存状态 `(remain_x, remain_y)`，用集合 `seen` 去重（Python 的 `tuple` 原生可哈希可直接进 `set`，`list` 可变故不可哈希；C++ 中 `pair<int,int>` 放进 `unordered_set` 需自定义哈希函数）。
- **数学解法（贝祖定理）**：线性不定方程 $ax + by = d$ 有整数解当且仅当 $d$ 是 $\gcd(a, b)$ 的倍数。每次操作只会让水总量增减 $x$ 或 $y$，因此当且仅当 $z \le x + y$ 且 $z$ 能被 $\gcd(x, y)$ 整除时可达。

### 2. 226. 翻转二叉树

递归翻转左右子树后再交换左右指针：

```cpp
class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {
        if (!root) return root;
        root->left = invertTree(root->left);
        root->right = invertTree(root->right);
        TreeNode* temp = root->left;
        root->left = root->right;
        root->right = temp;
        return root;
    }
};
```

### 3. 124. 二叉树中的最大路径和

`dfs(node)` 返回当前节点**单边**能贡献给父节点的最大路径和（若子树贡献为负可舍弃），同时在递归过程中用 `left + node.val + right`（双边路径）更新全局最大值 `self.res`（注意初始化为 `root.val` 而非 `0`，防止全负数树出错）。

### 4. 131. 分割回文串（回溯）

> **回溯 = 暴力搜索 + 剪枝**：做出选择 → 递归深入 → 撤销选择（`pop_back`）。

```cpp
void dfs(string& s, int index, vector<vector<string>>& res, vector<string>& tmp) {
    if (index == s.length()) {
        res.push_back(tmp);
        return;
    }
    for (int i = index; i < s.length(); ++i) {
        if (isHW(s, index, i)) {
            tmp.push_back(s.substr(index, i - index + 1));
            dfs(s, i + 1, res, tmp);
            tmp.pop_back();
        }
    }
}

bool isHW(string& s, int left, int right) {
    while (left < right) {
        if (s[left] == s[right]) { ++left; --right; }
        else return false;
    }
    return true;
}
```

---

## 三、排序、二分与链表

### 1. 56. 合并区间

按左端点升序排序后依次扫描：若结果列表为空或当前左端点大于上一个区间的右端点则直接加入，否则取右端点最大值合并：

```python
class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        intervals.sort(key=lambda x: x[0])
        merged = []
        for interval in intervals:
            if not merged or interval[0] > merged[-1][1]:
                merged.append(interval)
            else:
                merged[-1][1] = max(interval[1], merged[-1][1])
        return merged
```

### 2. 169. 多数元素

排序后下标 `n // 2` 处必为出现次数超过 $\lfloor n/2 \rfloor$ 的多数元素（注意 Python 中 `/` 是浮点真除法，整除需用 `//`）：

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        return nums[nums.size() / 2];
    }
};
```

### 3. 33. 搜索旋转排序数组

核心性质：**`mid` 的左侧或右侧至少有一半是严格有序的**。先判断哪半边有序，再看 `target` 是否落在该有序区间内来收缩边界：

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        if not nums:
            return -1
        l, r = 0, len(nums) - 1
        while l <= r:
            mid = (l + r) // 2
            if nums[mid] == target:
                return mid
            if nums[0] <= nums[mid]:  # 左半边有序
                if nums[0] <= target < nums[mid]:
                    r = mid - 1
                else:
                    l = mid + 1
            else:                     # 右半边有序
                if nums[mid] < target <= nums[len(nums) - 1]:
                    l = mid + 1
                else:
                    r = mid - 1
        return -1
```

### 4. 21 & 23. 合并两个 / K 个升序链表

链表操作的核心是“谁的 `next` 指向谁”。实现 `mergeTwoLists` 后，通过两两分治合并（每轮链表数减半）即可高效合并 $K$ 个有序链表：

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode()
        tail = dummy
        while list1 and list2:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            tail = tail.next
        tail.next = list1 if list1 else list2
        return dummy.next

    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        if not lists:
            return None
        while len(lists) != 1:
            tempLists = []
            for i in range(0, len(lists), 2):
                l1 = lists[i]
                l2 = lists[i + 1] if i + 1 < len(lists) else None
                tempLists.append(self.mergeTwoLists(l1, l2))
            lists = tempLists
        return lists[0]
```

> **常见易错点**：Python 中没有 `nullptr`，空对象用 `None`；在类方法内调用同类的另一个方法必须写 `self.method(...)`。

---

## 四、底层内存布局与计算复杂性补充

### 1. C++ 程序内存分区

```text
高地址
┌───────────────────┐
│       栈 (stack)  │  ← 局部变量，向下生长，自动回收
├───────────────────┤
│      空闲区       │
├───────────────────┤
│       堆 (heap)   │  ← new / malloc，向上生长，需手动或 RAII 管理
├───────────────────┤
│  全局 / 静态区    │
├───────────────────┤
│  代码区 (text)    │
└───────────────────┘
低地址
```

### 2. P、NP、NP-Complete 与 NP-Hard

- **P 类问题**：能在多项式时间内直接**求解**的问题（如排序、最短路径）。
- **NP（Nondeterministic Polynomial time）**：给定一个候选解，能在多项式时间内**快速验证**其正确性的问题。目前 $P = NP$ 仍是未解难题。
- **NP-Hard（NP 难）**：至少和所有 NP 问题一样难（任意 NP 问题可多项式归约到它），但它本身不一定属于 NP（甚至可能难以快速验证）。
- **NP-Complete（NP 完全）**：同时满足 **属于 NP** 且 **属于 NP-Hard**（$\text{NPC} = \text{NP} \cap \text{NP-Hard}$），是 NP 中最难的一类核心问题。
