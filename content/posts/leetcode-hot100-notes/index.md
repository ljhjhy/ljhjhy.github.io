---
title: "LeetCode Hot 100 刷题笔记：数组、链表、二叉树与 BFS"
date: 2026-03-21
author: "Donna Li"
description: "系统整理 LeetCode Hot 100 高频题的 C++/Python 双语代码与思路总结，覆盖动态规划、回溯、哈希与前缀和、滑动窗口、矩阵模拟、链表双指针、LRU 缓存、二叉树与网格 BFS。"
math: true
tags:
  - 数据结构与算法
---

整理了 LeetCode Hot 100 阶段刷题记录，涵盖数组、哈希、滑动窗口、矩阵、链表、LRU 缓存、二叉树与图 BFS 等专题，并汇总了 C++ 与 Python 刷题时的易错语法差异。

<!--more-->

## 一、动态规划与回溯

### 1. 70. 爬楼梯（迭代空间优化）

由递推公式 `dp[i] = dp[i - 1] + dp[i - 2]` 可用滚动变量将空间压至 $O(1)$：

```cpp
class Solution {
public:
    int climbStairs(int n) {
        int pre1 = 1, pre2 = 1, cur = 1;
        for (int i = 2; i <= n; i++) {
            cur = pre1 + pre2;
            pre1 = pre2;
            pre2 = cur;
        }
        return cur;
    }
};
```

### 2. 39. 组合总和

同一数字可无限次重复选取，用 `start` 控制递归起点避免产生重复组合：

```cpp
class Solution {
public:
    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        vector<vector<int>> res;
        vector<int> temp;
        help(candidates, target, 0, res, temp);
        return res;
    }
    void help(vector<int>& candidates, int target, int start,
              vector<vector<int>>& res, vector<int>& temp) {
        if (target == 0) { res.push_back(temp); return; }
        if (target < 0) return;
        for (int i = start; i < candidates.size(); ++i) {
            if (target - candidates[i] >= 0) {
                temp.push_back(candidates[i]);
                help(candidates, target - candidates[i], i, res, temp);
                temp.pop_back();
            }
        }
    }
};
```

---

## 二、哈希表、前缀和与滑动窗口

### 1. 242. 有效的字母异位词 & 349. 两个数组的交集

- **242**：用定长数组 `vector<int> record(26, 0)`（或 `int record[26] = {0};`）统计字母频次差；Python 可用 `collections.defaultdict(int)` 或 `sorted(s) == sorted(t)`。
- **349**：将 `nums1` 放入 `unordered_set`，遍历 `nums2` 做平均 $O(1)$ 查找，总时间复杂度 $O(n + m)$。

```cpp
class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        unordered_set<int> res_set;
        unordered_set<int> nums1_set(nums1.begin(), nums1.end());
        for (int num2 : nums2) {
            if (nums1_set.find(num2) != nums1_set.end()) {
                res_set.insert(num2);
            }
        }
        return vector<int>(res_set.begin(), res_set.end());
    }
};
```

### 2. 560. 和为 K 的子数组

暴力三层枚举 $O(n^3)$ 与两层累加 $O(n^2)$ 均会超时（注意数组可能含负数，不能在 `sum > k` 时提前 `break`）；利用**前缀和 + 哈希表**（`in` 在 Python 字典中查询键平均 $O(1)$）可将时间降至 $O(n)$。

### 3. 76. 最小覆盖子串（滑动窗口）

右端点不断扩张纳入字符，当窗口计数 `cnt_s >= cnt_t` 时循环收缩左端点更新最短子串：

```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        cnt_s = Counter()
        cnt_t = Counter(t)
        ans_left, ans_right = -1, len(s)
        left = 0
        for right, c in enumerate(s):
            cnt_s[c] += 1
            while cnt_s >= cnt_t:
                if right - left < ans_right - ans_left:
                    ans_left, ans_right = left, right
                cnt_s[s[left]] -= 1
                left += 1
        return "" if ans_left < 0 else s[ans_left: ans_right + 1]
```

---

## 三、数组与矩阵模拟

### 1. 53. 最大子数组和（DP & 贪心）

`dp[i]` 表示以 `nums[i]` 结尾的最大子数组和：`dp[i] = max(dp[i - 1] + nums[i], nums[i])`；贪心思路则在当前前缀和 `< 0` 时直接抛弃并重新开始累计：

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int ans = INT32_MIN, sum = INT32_MIN;
        for (int i = 0; i < nums.size(); i++) {
            sum = (sum < 0) ? nums[i] : sum + nums[i];
            ans = max(ans, sum);
        }
        return ans;
    }
};
```

### 2. 189. 轮转数组 & 238. 除了自身以外数组的乘积

- **189**：`res[(i + k) % n] = nums[i]`（先对 `k %= n` 取模）。
- **238**：不让用除法时，分别维护前缀乘积 `preproduct` 与后缀乘积 `postproduct`，最终 `ans[i] = preproduct[i] * postproduct[i]`，时间复杂度 $O(n)$。

### 3. 41. 缺失的第一个正数（原地哈希）

将每个处于 `[1, n]` 范围内的数 `nums[i]` 通过 `swap` 放到正确下标 `nums[i] - 1` 处（注意判断 `nums[i] != nums[nums[i] - 1]` 避免相等元素死循环），再顺序扫描找到第一个 `nums[i] != i + 1` 的位置：

```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        for (int i = 0; i < nums.size(); i++) {
            while (nums[i] > 0 && nums[i] <= nums.size() && nums[i] != nums[nums[i] - 1]) {
                swap(nums[i], nums[nums[i] - 1]);
            }
        }
        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] != i + 1) return i + 1;
        }
        return nums.size() + 1;
    }
};
```

### 4. 54. 螺旋矩阵、48. 旋转图像 & 240. 搜索二维矩阵 II

- **54 螺旋矩阵**：维护 `left / right / top / bottom` 四个边界，按“上 → 右 → 下 → 左”顺序收缩并在每条边后及时判停。
- **48 旋转图像**：由外向内逐层对四个对称角做原地四元置换。
- **240 搜索二维矩阵 II**：从**右上角**出发，当前元素 `< target` 则排除当前行（`row++`），`> target` 则排除当前列（`column--`），时间复杂度 $O(m + n)$。

---

## 四、链表与 LRU 缓存

### 1. 160. 相交链表 & 206. 反转链表 & 234. 回文链表

- **160 相交链表**：双指针分别走完 `A + B` 与 `B + A`，必在交点或 `nullptr` 相遇，时间 $O(m+n)$、空间 $O(1)$。
- **206 反转链表**：迭代维护 `pre / cur / tmp`，翻转指针指向。
- **234 回文链表**：快慢指针找中点 → 原地反转后半段链表 → 双指针对比，达到 $O(n)$ 时间与 $O(1)$ 空间。

### 2. 141 & 142. 环形链表 I / II（数学推导）

设头节点到环入口距离为 $a$，入口到快慢指针相遇点距离为 $b$，相遇点再回到入口距离为 $c$（环长 $b+c$）。相遇时慢指针走 $a+b$，快指针走 $a + n(b+c) + b = 2(a+b)$，化简得：

$$a = (n - 1)(b + c) + c$$

因此相遇后让两个指针分别从 `head` 和相遇点同速前进，必在**环入口**汇合：

```cpp
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        ListNode *slow = head, *fast = head;
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
            if (slow == fast) {
                ListNode *first = slow, *second = head;
                while (first != second) {
                    first = first->next;
                    second = second->next;
                }
                return first;
            }
        }
        return nullptr;
    }
};
```

### 3. 2. 两数相加、19. 删除倒数第 N 个结点 & 25. K 个一组翻转链表

- **2 两数相加**：引入 `dummy` 节点与进位 `carry`，循环条件 `while (l1 || l2 || carry)` 一趟搞定。
- **19 删除倒数第 N 个结点**：快指针先走 $n$ 步，慢指针从 `dummy` 出发同步前进，到达末尾时慢指针恰好停在待删节点的前驱。
- **25 K 个一组翻转链表**：每组先探测剩余是否满 $k$ 个节点，满则局部翻转并接回 `groupPre` 与 `groupNxt`。

### 4. 146. LRU 缓存（双向链表 + 哈希表）

`unordered_map<int, node*>` 实现 $O(1)$ 查找，带虚拟头尾哨兵的双向链表实现 $O(1)$ 删除与头插；将内部数据结构与辅助函数放入 `private`，仅对外暴露 `get` 和 `put` 体现面向对象封装思想：

```cpp
class node {
public:
    node *next, *pre;
    int key, val;
    node(int k, int v) : next(nullptr), pre(nullptr), key(k), val(v) {}
};

class LRUCache {
public:
    LRUCache(int capacity) : cap(capacity) {
        head = new node(0, 0);
        tail = new node(0, 0);
        head->next = tail;
        tail->pre = head;
    }

    int get(int key) {
        if (u_map.count(key)) {
            remove(u_map[key]);
            headinsert(u_map[key]);
            return u_map[key]->val;
        }
        return -1;
    }

    void put(int key, int value) {
        if (u_map.count(key)) {
            remove(u_map[key]);
            delete u_map[key];
        }
        node* tmp = new node(key, value);
        headinsert(tmp);
        u_map[key] = tmp;
        if (u_map.size() > cap) {
            node* todel = tail->pre;
            remove(todel);
            u_map.erase(todel->key);
            delete todel;
        }
    }

private:
    int cap;
    node *head, *tail;
    unordered_map<int, node*> u_map;

    void remove(node* tmp) {
        tmp->pre->next = tmp->next;
        tmp->next->pre = tmp->pre;
    }

    void headinsert(node* tmp) {
        node* nxt = head->next;
        head->next = tmp;
        tmp->pre = head;
        tmp->next = nxt;
        nxt->pre = tmp;
    }
};
```

---

## 五、二叉树与网格 BFS

### 1. 二叉树高频题速览

- **94. 二叉树的中序遍历**：递归 `左 → 根 → 右`，或用显式栈模拟一路向左入栈再回溯转向右子树。
- **104. 二叉树的最大深度**：递归 `max(maxDepth(left), maxDepth(right)) + 1`，或用栈（DFS）/ 队列（BFS）携带层级迭代。
- **101. 对称二叉树**：队列成对压入 `{left->left, right->right}` 与 `{left->right, right->left}` 逐对校验。
- **543. 二叉树的直径**：后序 DFS 返回节点高度，同时用 `leftHeight + rightHeight` 更新全局直径。
- **108. 将有序数组转换为二叉搜索树**：每次取区间中点 `mid` 做根，左右递归分治建树。
- **98. 验证二叉搜索树**：中序遍历应严格递增，用 `long long pre_val = LONG_MIN` 引用传递校验每个节点。
- **230. 二叉搜索树中第 K 小的元素**：栈模拟中序遍历，弹出第 `k` 个节点直接返回。
- **199. 二叉树的右视图**：BFS 按层遍历，每层记录最后一个非空节点。
- **114. 二叉树展开为链表**：先序收集节点依次串起，或后序递归将展开后的左子树插到根与右子树之间。
- **105. 从前序与中序遍历序列构造二叉树**：前序首元素确定根，在中序中定位根下标切分左右子树递归构造。
- **437. 路径总和 III**：外层遍历每个节点作为起点，内层 DFS 向下累加（用 `long long` 防溢出）统计等于 `targetSum` 的路径数。
- **236. 二叉树的最近公共祖先**：DFS 记录根到 `p` 和 `q` 的两条路径，从头比对最后一个公共节点。

### 2. 200. 岛屿数量（BFS）& 994. 腐烂的橘子

```python
from collections import deque

class Solution:
    def numIslands(self, grid):
        if not grid:
            return 0
        rows, cols = len(grid), len(grid[0])
        visit = [[False] * cols for _ in range(rows)]
        nums = 0
        for row in range(rows):
            for col in range(cols):
                if grid[row][col] == '1' and not visit[row][col]:
                    self.bfs(grid, row, col, visit)
                    nums += 1
        return nums

    def bfs(self, grid, row, col, visit):
        rows, cols = len(grid), len(grid[0])
        q = deque([(row, col)])
        visit[row][col] = True
        for_dirs = [(1, 0), (-1, 0), (0, 1), (0, -1)]
        while q:
            r, c = q.popleft()
            for dr, dc in for_dirs:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1' and not visit[nr][nc]:
                    q.append((nr, nc))
                    visit[nr][nc] = True
```

---

## 六、C++ 与 Python 刷题细节备忘

- **传参机制**：C++ 默认值传递（会拷贝，所以 `vector` 常加 `&`）；Python 默认传对象引用（但切片 `nums[:mid]` 会产生拷贝）。
- **`struct` vs `class`**：C++ 中唯一本质区别是默认访问权限与默认继承方式（`struct` 默认 `public`，`class` 默认 `private`）。
- **单双引号与字符类型**：Python 中没有 `char`，`'a'` 和 `"a"` 完全等价都是 `str`；C++ 中 `'a'` 是 `char`（1 字节），`"a"` 是带 `\0` 结尾的字符串字面量（2 字节）。
- **容器判空**：Python 所有容器支持布尔语义（`while q:`）；C++ `std::queue` 没有 `operator bool()`，必须写 `while (!q.empty())`。
- **字典默认值**：Python 可用 `defaultdict(list)` 或 `d.setdefault('a', []).append(1)` 避免 `KeyError`。
