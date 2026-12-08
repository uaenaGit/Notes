---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `bisect` 模块全方位方法详解**（对应 C++ `std::lower_bound` 与 `std::upper_bound`）。

`bisect` 是 Python 标准库提供的**二分查找**模块，底层由 C 实现，速度极快。刷题时用它可以直接免去手写边界细节的痛苦，且 **Python 3.10+ 支持 `key=` 参数**，甚至可以用来做**二分答案**！

---

# 📚 Python `bisect` 完全指南 (Python 3.10+)

### 📌 前置准备
```python
from bisect import bisect_left, bisect_right, bisect, insort_left, insort_right
```

> **核心特性速览**：
> 1. **前提条件**：序列必须**升序有序**。
> 2. **时间复杂度**：查找为 **$O(\log N)$**（`insort` 插入列表因需移动元素是 $O(N)$，慎用！）。
> 3. **返回值**：返回的是**整数下标 `int`**（范围 `[0, len(a)]`），比 C++ 迭代器更直观。
> 4. **对应关系**：`bisect_left` $\equiv$ C++ `lower_bound`；`bisect_right`（别称 `bisect`）$\equiv$ C++ `upper_bound`。
> 5. **Python 3.10+ `key` 参数**：可直接对结构体/元组/自定义 `check` 函数做二分！

---

## 1️⃣ 核心概念对照表 (C++ vs Python)

| 查找目标 | Python 写法 | 对应 C++ STL | 数学含义 |
| :--- | :--- | :--- | :--- |
| **第一个 `>= x`** | `bisect_left(a, x)` | `lower_bound` | 严格小于 `x` 的元素个数 |
| **第一个 `> x`** | `bisect_right(a, x)` | `upper_bound` | 小于等于 `x` 的元素个数 |
| **最后一个 `< x`** | `bisect_left(a, x) - 1` | `lower_bound - 1` | 小于 `x` 的最大值下标（可能为 `-1`） |
| **最后一个 `<= x`** | `bisect_right(a, x) - 1` | `upper_bound - 1` | 小于等于 `x` 的最大值下标（可能为 `-1`） |
| **闭区间 `[L, R]` 元素个数** | `bisect_right(a, R) - bisect_left(a, L)` | `upper - lower` | 统计区间内元素数量 |
| **判断 `x` 是否存在** | `i = bisect_left(a, x); i < len(a) and a[i] == x` | `it != end && *it == x` | 二分查存在性 |

---

## 2️⃣ 函数签名与参数详解 (Function Signatures)

```python
bisect_left(a, x, lo=0, hi=len(a), *, key=None)
bisect_right(a, x, lo=0, hi=len(a), *, key=None)
```

| 参数 | 说明 |
| :--- | :--- |
| `a` | 有序序列（支持随机访问，如 `list`、`tuple`、`range`） |
| `x` | 目标值（若传入 `key`，则与 `key(a[i])` 比较） |
| `lo`, `hi` | 可选查找范围 `[lo, hi)`（左闭右开），避免切片带来的 $O(N)$ 拷贝！ |
| `key` | *(Python 3.10+)* 提取比较键的函数，注意必须是**关键字参数** `key=...` |

---

## 3️⃣ 代码示例与刷题神技 (LeetCode Patterns)

### 💻 场景 A：在排序数组中查找元素的第一个和最后一个位置（LeetCode 34）
```python
from bisect import bisect_left, bisect_right

def searchRange(nums, target):
    l = bisect_left(nums, target)
    if l == len(nums) or nums[l] != target:
        return [-1, -1]
    r = bisect_right(nums, target) - 1
    return [l, r]
```

### 💻 场景 B：最长递增子序列 LIS（$O(N \log N)$ 贪心 + 二分，LeetCode 300）
```python
from bisect import bisect_left

def lengthOfLIS(nums) -> int:
    g = []  # g[i] 表示长度为 i+1 的严格递增子序列的最小末尾值
    for x in nums:
        idx = bisect_left(g, x)  # 若允许相等（非递减），改为 bisect_right！
        if idx == len(g):
            g.append(x)
        else:
            g[idx] = x
    return len(g)
```

### 💻 场景 C：Python 3.10+ 一行二分答案（结合 `range` + `key`！）
在 `[lo, hi)` 范围内找**最小的满足 `check(mid) == True` 的整数**（单调性为 `False, False, ..., True, True`）：
```python
from bisect import bisect_left

# 示例：爱吃香蕉的珂珂（LeetCode 875）
def minEatingSpeed(piles, h: int) -> int:
    def check(k):
        # 返回 True/False（Python 中 False == 0, True == 1，天然升序！）
        return sum((p + k - 1) // k for p in piles) <= h

    # 在 [1, max(piles)] 中找第一个使 check(k) >= True 的 k
    return bisect_left(range(1, max(piles) + 1), True, key=check) + 1
```
> 💡 **原理**：`range(...)` 是惰性的，占用 $O(1)$ 空间！`bisect_left` 会在 `[0, hi - lo)` 上做标准二分，只对访问到的 $O(\log U)$ 个中点调用 `check`，**彻底告别死循环和 `+1/-1` 边界错误**！

### 💻 场景 D：对二维数组/区间按某字段二分
```python
from bisect import bisect_right

# 按区间起点排序的区间列表
intervals = [(1, 3), (4, 6), (8, 10)]
# 找第一个起点 > 5 的区间下标
idx = bisect_right(intervals, 5, key=lambda it: it[0])  # 2 -> (8, 10)
```

---

### 💡 核心总结
1. **四句口诀转化**：`>=` 用 `left`，`>` 用 `right`，`<` 用 `left - 1`，`<=` 用 `right - 1`。
2. **永远先判越界**：拿到 `idx` 后，访问 `a[idx]` 前必须检查 `0 <= idx < len(a)`。
3. **指定范围用 `lo, hi`**：不要写 `bisect_left(a[l:r], x)`（切片是 $O(N)$！），要写 `bisect_left(a, x, l, r)`。
4. **不要用 `insort` 维护动态有序数组**：`list` 插入是 $O(N)$，需要动态有序请改用 `sortedcontainers.SortedList`。

**一句话口诀**：
> “大等 left 大用 right，小和小于减一来；
> 切片二分会超时，lo 和 hi 传进最乖；
> 三点十后带 key 参，range 二分答案快。”
