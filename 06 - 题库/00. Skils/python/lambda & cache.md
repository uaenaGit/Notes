---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `lambda`、闭包 (`nonlocal`) 与 `@cache` 记忆化搜索完全指南**（对应 C++ `lambda.md`，并重点补充 Python 刷力扣最具统治力的 **记忆化搜索神器 `@cache`**）。

在 Python 刷力扣时，遇到树形 DFS、回溯、动态规划（区间 DP、数位 DP、状压 DP）时，利用**嵌套函数 `def dfs(...)` + `nonlocal` + `@cache`** 可以让你无需手动开辟多维 `memo` 数组，几行代码秒杀高难 DP！

---

# 📚 Python `lambda`、闭包与 `@cache` 完全指南 (Python 3.9+)

### 📌 前置准备
```python
from functools import cache, lru_cache
import sys

# 遇到深度超过 1000 的链状树/图 DFS 时，提高递归深度上限（默认 1000）
sys.setrecursionlimit(10**6)
```

> **核心特性速览**：
> 1. **`lambda` 仅支持单行表达式**：适合做 `sort`/`min`/`max`/`bisect` 的 `key=`；复杂逻辑直接写嵌套 `def`。
> 2. **嵌套函数闭包 + `nonlocal`**：无需像 C++ 那样在参数里传一堆引用，外层 `list`/`dict` 直接读写，外层 `int`/`bool` 需加 `nonlocal` 才能重新赋值。
> 3. **`@cache` 记忆化神器**：一行装饰器自动把普通递归变成动态规划（自顶向下记忆化搜索），等价于 `@lru_cache(maxsize=None)`。
> 4. **防爆内存（MLE）**：多组测试用例时，在函数返回前调用 **`dfs.cache_clear()`** 及时释放缓存！

---

## 1️⃣ `lambda` 表达式速览

### 🔹 语法：`lambda 参数1, 参数2: 单个返回值表达式`

| 使用场景 | 代码示例 |
| :--- | :--- |
| **排序 `key`** | `intervals.sort(key=lambda x: (x[0], -x[1]))` |
| **极值 `min`/`max`** | `longest = max(words, key=lambda s: len(s))` |
| **带条件表达式** | `f = lambda x: x if x >= 0 else -x` |
| **`defaultdict` 自定义默认值** | `dist = defaultdict(lambda: float('inf'))` |
| **`bisect` 自定义键 (3.10+)** | `bisect_left(arr, target, key=lambda x: x[0])` |

### ⚠️ 常见误区
- `lambda` **不能**包含 `if/for` 语句块或赋值语句（如 `a = 1`），需要多行逻辑时请直接写嵌套函数 `def`。

---

## 2️⃣ 嵌套函数与 `nonlocal`（替代 C++ `[&]` 引用捕获）

在 LeetCode 的 `class Solution:` 方法内部直接定义 `def dfs(...):` 是 Python 刷题的标准写法：

```python
class Solution:
    def diameterOfBinaryTree(self, root) -> int:
        ans = 0  # 外层不可变变量 (int)

        def dfs(node) -> int:
            nonlocal ans  # ⚠️ 要修改外层 int/str/bool，必须声明 nonlocal！
            if not node:
                return 0
            left = dfs(node.left)
            right = dfs(node.right)
            ans = max(ans, left + right)
            return max(left, right) + 1

        dfs(root)
        return ans
```

> **何时需要 `nonlocal`，何时不需要？**
> - **不需要**：修改外层**可变容器内部内容**（如 `res.append(x)`、`visited.add(u)`、`cnt[k] += 1`）——因为没有重新绑定变量名。
> - **必须加 `nonlocal`**：对外层变量执行**重新赋值**（如 `ans = max(...)`、`ans += 1`、`found = True`），否则会报 `UnboundLocalError`！

---

## 3️⃣ `@cache` 记忆化搜索（Python 刷 DP 降维打击！）

`@cache` 会以**函数参数元组**作为哈希表的 Key，自动缓存返回值。

### ⚠️ 使用 `@cache` 的 3 条铁律
1. **所有参数必须可哈希**：只能传 `int`、`str`、`bool`、`tuple`，**绝对不能传 `list`、`set`、`dict`**（否则报 `TypeError: unhashable type`）。
2. **外部数组不用传参**：直接通过闭包读取外层的 `nums` / `grid` / `s`，递归函数只传**状态下标**（如 `i, j, mask`）。
3. **防止爆内存（MLE）**：LeetCode 会在同一个进程里跑完所有测试用例，如果缓存了大量状态，**务必在 `return` 前调用 `dfs.cache_clear()`** 释放内存！

### 💻 代码示例 A：最长公共子序列 LCS（LeetCode 1143）
```python
from functools import cache

class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        @cache
        def dfs(i: int, j: int) -> int:
            if i < 0 or j < 0:
                return 0
            if text1[i] == text2[j]:
                return dfs(i - 1, j - 1) + 1
            return max(dfs(i - 1, j), dfs(i, j - 1))

        ans = dfs(len(text1) - 1, len(text2) - 1)
        dfs.cache_clear()  # 释放缓存，防止多测例 MLE
        return ans
```

### 💻 代码示例 B：数位 DP 通用模板（`@cache` 主场）
```python
from functools import cache

def countNumbers(n: int) -> int:
    s = str(n)

    @cache
    def dfs(i: int, is_limit: bool, is_num: bool) -> int:
        if i == len(s):
            return int(is_num)
        res = 0
        if not is_num:
            res += dfs(i + 1, False, False)
        low = 0 if is_num else 1
        up = int(s[i]) if is_limit else 9
        for d in range(low, up + 1):
            res += dfs(i + 1, is_limit and d == up, True)
        return res

    ans = dfs(0, True, False)
    dfs.cache_clear()
    return ans
```

---

## 4️⃣ 递归深度限制与爆栈防护 (`sys.setrecursionlimit`)

Python 默认最大递归深度仅为 **1000**！遇到链状树、深度图 DFS 或长度 $N = 10^5$ 的递归 DP 时，很容易触发 `RecursionError: maximum recursion depth exceeded`。

```python
import sys
sys.setrecursionlimit(10**6)  # 放在 Solution 外面或函数开头
```
> ⚠️ **注意**：如果深度达到 $10^5$ 级，即使调大递归限制，Python 函数调用栈本身也有较高常数开销，此时优先考虑**改写为迭代（栈 / 自底向上递推 DP）**。

---

### 💡 核心总结
1. **单行键用 `lambda`，复杂逻辑写嵌套 `def`**。
2. **修改外层计数/极值变量**，第一行记得写 `nonlocal ans`。
3. **自顶向下 DP 首选 `@cache`**：参数只传不可变状态，结束记得 `dfs.cache_clear()`。
4. **深递归防爆栈**：记得 `sys.setrecursionlimit(10**6)`，超大规模改递推。

**一句话口诀**：
> “单行排序 lambda 写，嵌套函数闭包接；
> 改外层值 nonlocal，记忆搜索 @cache 绝；
> 参数一定可哈希，用完 clear 防爆裂。”
