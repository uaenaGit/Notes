---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `itertools` 全方位刷题方法详解**（覆盖 C++ `std::accumulate`、`std::next_permutation`、`std::partial_sum` 等算法）。

`itertools` 是 Python 标准库中的**高效迭代器工具箱**，全部由 C 实现。在刷力扣时，用它可以一行搞定**前缀和、相邻元素对、全排列、组合、连续分组（游程编码）以及笛卡尔积**。

---

# 📚 Python `itertools` 完全指南 (Python 3.10+)

### 📌 前置准备
```python
from itertools import (
    accumulate,    # 前缀和 / 前缀积 / 前缀极值
    pairwise,      # 相邻元素对 (3.10+)
    groupby,       # 连续相同元素分组
    permutations,  # 全排列
    combinations,  # 组合
    product,       # 笛卡尔积（多重循环替代）
    chain,         # 扁平化拼接多个可迭代对象
)
```

> **核心特性速览**：
> 1. **惰性求值**：所有函数返回的都是**迭代器**（内存 $O(1)$），需要列表时外层套 `list(...)`。
> 2. **C 语言实现**：比手写 Python `for` 循环更快、代码更短。
> 3. **刷题五大天王**：`accumulate`（前缀和）、`pairwise`（相邻对）、`groupby`（连续段）、`permutations`/`combinations`（排列组合）、`product`（多维枚举）。

---

## 1️⃣ 核心函数速查表 (Core Functions)

| 函数 | 参数详解 | 功能说明 | 示例 |
| :--- | :--- | :--- | :--- |
| **`accumulate(iter, func=add, initial=None)`** | `func`: 默认加法，`initial`: 初始值 | **前缀和** / 前缀最大 / 前缀积 | `list(accumulate([1,2,3], initial=0))` $\rightarrow$ `[0,1,3,6]` |
| **`pairwise(iter)`** | 可迭代对象 (Python 3.10+) | 生成所有相邻二元组 `(a[i], a[i+1])` | `list(pairwise([1,2,3,4]))` $\rightarrow$ `[(1,2),(2,3),(3,4)]` |
| **`groupby(iter, key=None)`** | 可迭代对象，可选 `key` | 将**连续相同**的元素分组（不自动排序！） | `[(k, len(list(g))) for k, g in groupby("aaabbc")]` |
| **`permutations(iter, r=None)`** | `r`: 排列长度（默认全长） | 全排列 $A_n^r$ | `list(permutations([1,2,3]))` |
| **`combinations(iter, r)`** | `r`: 组合长度 | 无放回组合 $C_n^r$（另有 `combinations_with_replacement`） | `list(combinations([1,2,3], 2))` |
| **`product(*iters, repeat=1)`** | 多个可迭代对象 | 笛卡尔积，替代多层嵌套 `for` | `product(range(m), range(n))` |
| **`chain.from_iterable(mat)`** | 二维列表 | 一行拉平二维数组 | `list(chain.from_iterable([[1,2],[3]]))` $\rightarrow$ `[1,2,3]` |

---

## 2️⃣ 刷题高频模板 (LeetCode Patterns)

### 💻 场景 A：前缀和数组（一行生成，带前导 0！）
```python
from itertools import accumulate

nums = [3, 1, 4, 2]
# initial=0 自动在最前面补 0，区间 [l, r) 和就是 pre[r] - pre[l]
pre = list(accumulate(nums, initial=0))  # [0, 3, 4, 8, 10]

# 前缀最大值 / 前缀最小值（如接雨水预处理 left_max！）
pre_max = list(accumulate(nums, max))    # [3, 3, 4, 4]
```

### 💻 场景 B：`pairwise` 处理相邻元素（判断有序 / 差分 / 股票买卖）
```python
from itertools import pairwise

# 1. 判断数组是否严格递增
is_inc = all(a < b for a, b in pairwise(nums))

# 2. 买卖股票的最佳时机 II（LeetCode 122：只要上涨就赚差价）
def maxProfit(prices) -> int:
    return sum(max(0, b - a) for a, b in pairwise(prices))
```

### 💻 场景 C：`groupby` 连续段统计（字符串压缩 / 最长连续相同字符）
```python
from itertools import groupby

s = "aaabbcdddd"
# ⚠️ 注意：g 是一次性迭代器，必须先转 list(g) 或 sum(1 for _ in g)
groups = [(ch, len(list(g))) for ch, g in groupby(s)]
# [('a', 3), ('b', 2), ('c', 1), ('d', 4)]

# 最长连续相同字符长度
max_len = max(len(list(g)) for _, g in groupby(s))  # 4
```

### 💻 场景 D：`permutations` / `combinations` 小数据暴力枚举
当数据规模 $N \le 10$（全排列）或 $C_n^k$ 较小时，直接枚举比手写回溯快且不易出错：
```python
from itertools import permutations, combinations

# 1. 全排列（注意返回的是 tuple，需要 list 时转换）
ans = [list(p) for p in permutations([1, 2, 3])]

# 2. 去重全排列（有重复数字时套一层 set）
unique_perms = [list(p) for p in set(permutations([1, 1, 2]))]

# 3. 枚举所有大小为 k 的子集
for sub in combinations(range(1, 5), 2):
    print(sub)  # (1,2), (1,3), (1,4), (2,3), (2,4), (3,4)
```

---

### 💡 核心总结
1. **前缀和模板**：`pre = list(accumulate(nums, initial=0))`，记住 `initial=0`！
2. **相邻两项比较**：用 `for a, b in pairwise(nums):` 替代 `for i in range(len(nums) - 1):`。
3. **`groupby` 只合并相邻**：它不会全局分组（全局分组请用 `defaultdict(list)`），且每组 `g` 只能遍历一次。
4. **组合计数只要数量不要枚举**：只需要算 $C_n^k$ 时，用 `math.comb(n, k)`，别用 `len(list(combinations(...)))`！

**一句话口诀**：
> “前缀求和 accumulate，初值补零最省事；
> 相邻比较 pairwise，连续分段 groupby；
> 小数枚举排列组，惰性生成效率高。”
