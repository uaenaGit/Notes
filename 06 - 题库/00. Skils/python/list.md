---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `list` 全方位方法详解**（对应 C++ `std::vector`）。

`list` 是 Python 中最常用、最灵活的**动态数组**容器。它底层基于指针数组实现，支持 $O(1)$ 随机访问和尾部增删，既可以当作普通数组使用，也可以直接当作**栈（Stack）**使用。

这份指南面向 **LeetCode Python 3 环境**，**重点补充了二维数组初始化陷阱、切片技巧、常见方法复杂度以及高频刷题模式**。

---

# 📚 Python `list` 完全指南 (Python 3)

### 📌 前置准备
```python
# list 是内置类型，无需导入
# 常用配合：
from typing import List
import copy  # deepcopy 深拷贝时使用
```

> **核心特性速览**：
> 1. **动态数组**：底层连续存储对象引用，支持异构元素，自动扩容。
> 2. **随机访问**：支持正负索引 `nums[i]` / `nums[-1]`，时间复杂度 $O(1)$。
> 3. **尾部高效**：`append()` / `pop()` 均摊 $O(1)$，天然适合当**栈**用。
> 4. **头部/中间低效**：`insert(0, x)` / `pop(0)` 需要整体移动元素，复杂度 $O(N)$（队列场景请改用 `collections.deque`）。
> 5. **切片灵活**：支持 `nums[l:r:step]`，但注意切片会**创建新列表**，耗时和空间均为 $O(K)$。

---

## 1️⃣ 构造与初始化 (Construction & Initialization)

| 写法 | 说明 | 复杂度 |
| :--- | :--- | :--- |
| **`[]` 或 `list()`** | 创建空列表 | $O(1)$ |
| **`[0] * n`** | 创建长度为 `n`、初始值为 `0` 的一维列表（仅适用于**不可变元素**如 `int`/`str`/`bool`） | $O(N)$ |
| **`[expr for i in range(n)]`** | 列表推导式，最推荐的初始化方式 | $O(N)$ |
| **`list(iterable)`** | 从字符串、集合、元组、生成器等转换，如 `list("abc")` | $O(N)$ |
| **`nums[:]` 或 `nums.copy()`** | 浅拷贝列表 | $O(N)$ |

### ⚠️ 二维 `list` 初始化（力扣 90% 新手必踩大坑！）

```python
rows, cols = 3, 4

# ❌ 致命错误：浅拷贝陷阱！
# 每一行都指向同一个内层 list 对象，改一行全变！
bad_matrix = [[0] * cols] * rows
bad_matrix[0][0] = 1
print(bad_matrix)  # [[1, 0, 0, 0], [1, 0, 0, 0], [1, 0, 0, 0]] 💥

# ✅ 正确写法 1：列表推导式（DP 表格、网格地图最常用）
dp = [[0] * cols for _ in range(rows)]
dp[0][0] = 1
print(dp)  # [[1, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]

# ✅ 正确写法 2：创建邻接表（图论建图常用）
n = 5
graph = [[] for _ in range(n)]  # 注意不能写 [[]] * n !
graph[0].append(1)

# ✅ 正确写法 3：三维 DP 数组
dp3 = [[[0] * 3 for _ in range(cols)] for _ in range(rows)]
```

---

## 2️⃣ 元素访问与切片 (Access & Slicing)

| 操作 | 含义 | 复杂度 |
| :--- | :--- | :--- |
| **`a[i]`** | 访问第 `i` 个元素（`0` 开始） | $O(1)$ |
| **`a[-1]` / `a[-k]`** | 访问倒数第 1 / 倒数第 `k` 个元素（栈顶就是 `a[-1]`） | $O(1)$ |
| **`a[l:r]`** | 左闭右开切片 `[l, r)`，生成新列表 | $O(r - l)$ |
| **`a[::-1]`** | 反转生成**新列表**（不修改原列表） | $O(N)$ |
| **`a[l:r] = [...]`** | 切片替换，可原地修改一段区间 | $O(N)$ |

### 💡 切片刷题技巧
```python
nums = [1, 2, 3, 4, 5]

# 1. 切片越界不会报错（非常安全）
print(nums[2:100])   # [3, 4, 5]
print(nums[100:200]) # []

# 2. 原地修改整个数组内容（LeetCode 要求原地修改函数参数时很有用）
# 注意：nums = new_nums 只是改局部变量引用，外部看不到！
nums[:] = [x * 2 for x in nums]  # ✅ 真正修改原列表内容

# 3. 轮转数组（右移 k 位）
k = 2
k %= len(nums)
nums[:] = nums[-k:] + nums[:-k]
```

---

## 3️⃣ 增删改查核心方法 (Modifiers & Lookup)

| 方法 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`append(x)`** | `x`: 单个元素 | `None` | $O(1)$ | 尾部追加元素（类似 `push_back`）。 |
| **`extend(iter)`** | `iter`: 可迭代对象 | `None` | $O(K)$ | 尾部批量追加元素（等价于 `+=`）。 |
| **`pop([i])`** | `i`: 索引（默认 `-1`） | 被删元素 | 尾 $O(1)$ / 其余 $O(N)$ | 删除并**返回**指定位置元素。 |
| **`insert(i, x)`** | `i`: 索引，`x`: 值 | `None` | $O(N)$ | 在索引 `i` 前插入 `x`。 |
| **`remove(x)`** | `x`: 值 | `None` | $O(N)$ | 删除**第一个**等于 `x` 的元素；不存在会报 `ValueError`。 |
| **`clear()`** | 无 | `None` | $O(N)$ | 清空列表。 |
| **`reverse()`** | 无 | `None` | $O(N)$ | **原地反转**列表（无返回值！）。 |
| **`sort(key=..., reverse=...)`** | 排序规则 | `None` | $O(N \log N)$ | **原地排序**（稳定排序 Timsort）。 |
| **`index(x[, l[, r]])`** | 查找值与范围 | `int` | $O(N)$ | 返回首次出现的下标；不存在报 `ValueError`。 |
| **`count(x)`** | 查找值 | `int` | $O(N)$ | 统计 `x` 出现的次数。 |
| **`x in a`** | 成员判断 | `bool` | $O(N)$ | 线性查找；高频查询请先转 `set`！ |

### 💻 代码示例：当作栈使用（单调栈 / 括号匹配）
```python
def isValid(s: str) -> bool:
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for ch in s:
        if ch in pairs:
            if not stack or stack[-1] != pairs[ch]:
                return False
            stack.pop()
        else:
            stack.append(ch)
    return not stack
```

---

## 4️⃣ 遍历与解包技巧 (Iteration & Unpacking)

```python
nums = [10, 20, 30]

# 1. 同时拿下标和值（强烈推荐，替代 range(len(nums))）
for i, x in enumerate(nums):
    print(i, x)

# 2. 反向遍历（不拷贝，O(1) 额外空间）
for x in reversed(nums):
    print(x)

# 3. 带下标的反向遍历
for i in range(len(nums) - 1, -1, -1):
    print(i, nums[i])

# 4. 星号解包
first, *mid, last = [1, 2, 3, 4, 5]  # first=1, mid=[2,3,4], last=5
```

---

## 5️⃣ 常见刷题陷阱 (Common Pitfalls)

1. **`list.reverse()` 和 `list.sort()` 返回 `None`**：
   - ❌ `res = nums.sort()` → `res` 是 `None`！
   - ✅ `nums.sort()` 或 `res = sorted(nums)`
2. **回溯算法（DFS）记录路径必须拷贝**：
   - ❌ `ans.append(path)` → 后续 `path.pop()` 会把 `ans` 里的也清空！
   - ✅ `ans.append(path[:])` 或 `ans.append(path.copy())`
3. **不要在 `for` 循环遍历列表时直接 `remove`/`pop`**：
   - 会导致跳过元素或索引越界；应改用**列表推导式过滤** `[x for x in nums if cond]`，或**倒序删除**。
4. **不要在循环里反复对列表做切片递归**：
   - 如 `dfs(nums[1:])` 会把 $O(N)$ 退化成 $O(N^2)$，应传下标 `dfs(i + 1)`。

---

## 6️⃣ `list` vs `deque` vs `set` 终极对比

| 特性 | `list` | `collections.deque` | `set` |
| :--- | :--- | :--- | :--- |
| **底层结构** | 动态数组 | 双向块链表 | 哈希表 |
| **随机访问 `a[i]`** | **$O(1)$** | $O(N)$（两端 $O(1)$） | ❌ 不支持 |
| **尾部增删** | **$O(1)$** | **$O(1)$** | - |
| **头部增删** | $O(N)$ | **$O(1)$** | - |
| **成员查找 `x in`** | $O(N)$ | $O(N)$ | **$O(1)$** |
| **适用场景** | 数组、DP、栈、排序 | BFS 队列、滑动窗口 | 去重、快速查重 |

---

### 💡 核心总结
1. **一维初始化**可以用 `[0] * n`，**二维/多维初始化**必须用 `[[0] * m for _ in range(n)]`。
2. **栈操作**直接用 `list`：`append()` 入栈、`pop()` 出栈、`stack[-1]` 看栈顶。
3. **回溯存答案**永远记得 `ans.append(path[:])`。
4. **原地修改参数**用 `nums[:] = ...`。

**一句话口诀**：
> “一维乘号二维推，栈用 list 尾最美；
> 回溯记录要切片，原地修改冒号全；
> 头部弹出别用它，队列交给 deque 吧。”
