---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python 高频内置函数、`math` 数学库与位运算技巧详解**。

在用 Python 刷力扣时，善用内置函数（`sum`/`zip`/`all`/`any`/`divmod`）、`math` 模块以及整数自带的位运算方法，能极大减少代码量和边界 Bug。更重要的是，Python 的 `int` **天生支持任意精度大整数（永不溢出）**！

---

# 📚 Python 内置函数、`math` 与位运算指南 (Python 3.10+)

### 📌 前置准备
```python
import math
from math import inf, gcd, lcm, comb, perm, isqrt, ceil, floor
```

---

## 1️⃣ 刷题高频内置函数 (Built-in Functions)

| 函数 | 功能说明 | 刷题经典用法 |
| :--- | :--- | :--- |
| **`enumerate(a, start=0)`** | 同时产出 `(下标, 值)` | `for i, x in enumerate(nums):` |
| **`zip(a, b, ...)`** | 并行遍历多个序列；**矩阵转置神器**！ | 转置矩阵：`list(zip(*matrix))` |
| **`sum(iter, start=0)`** | 求和（支持生成器表达式） | 统计满足条件个数：`sum(x > 0 for x in nums)` |
| **`all(iter)` / `any(iter)`** | 全为真 / 任一为真（**带短路求值**） | `all(x % 2 == 0 for x in nums)` |
| **`min` / `max(..., default=..., key=...)`** | 求极值，空序列可指定 `default` 防报错 | `max(nums, default=0)`、`max(words, key=len)` |
| **`divmod(a, b)`** | 一次返回 `(a // b, a % b)` | 进制转换、大数加法进位：`carry, digit = divmod(total, 10)` |
| **`pow(base, exp, mod)`** | **内置快速幂取模** $O(\log \text{exp})$！ | `pow(2, n, 10**9 + 7)`；求逆元：`pow(a, MOD - 2, MOD)` |
| **`abs(x)`** | 绝对值 | 曼哈顿距离 `abs(x1 - x2) + abs(y1 - y2)` |

### 💻 代码示例：矩阵旋转 90°（一行 `zip` 魔法）
```python
# 顺时针旋转 90° = 先上下翻转，再转置
matrix[:] = [list(row) for row in zip(*matrix[::-1])]
```

---

## 2️⃣ `math` 模块高频函数 (LeetCode 常用)

| 函数/常量 | 复杂度 | 功能说明 |
| :--- | :---: | :--- |
| **`math.inf` / `-math.inf`** | $O(1)$ | 正/负无穷大（比 `float('inf')` 更快，DP 初始化神器） |
| **`math.gcd(*args)`** | $O(\log M)$ | 最大公约数（Python 3.9+ 支持传多个参数 `gcd(a, b, c)` 或 `gcd(*nums)`！） |
| **`math.lcm(*args)`** | $O(\log M)$ | 最小公倍数（Python 3.9+ 支持多参数） |
| **`math.isqrt(n)`** | $O(\log N)$ | **精确整数平方根** $\lfloor \sqrt{n} \rfloor$（无浮点精度误差！替代 `int(math.sqrt(n))`） |
| **`math.comb(n, k)`** | - | 精确组合数 $C_n^k$（无溢出！） |
| **`math.perm(n, k)`** | - | 精确排列数 $A_n^k$ |
| **`math.prod(iter)`** | $O(N)$ | 连乘积（类似 `sum` 的乘法版） |

### ⚠️ 负数除法与取模陷阱（与 C++ 不同！）
- **整除 `//`**：Python 的 `//` 是**向下取整**（向 $-\infty$），而 C++ 的 `/` 是**向零取整**！
  - Python：`-3 // 2 == -2`
  - C++：`-3 / 2 == -1`
  - 若需要向零取整（如逆波兰表达式求值 LeetCode 150）：写 **`int(a / b)`**！
- **向上取整（正整数）**：`(a + b - 1) // b` 或 `-(-a // b)`（避免浮点精度误差，优于 `math.ceil(a / b)`）。
- **负数取模 `%`**：Python 中 `-1 % 5 == 4`（结果永远与除数同号），**不需要**像 C++ 那样写 `((x % mod) + mod) % mod`！

---

## 3️⃣ 位运算高频方法与技巧 (Bit Manipulation)

Python 3.10+ 为 `int` 提供了极其方便的位操作方法：

| 写法 | 功能说明 | 示例 (`x = 13 = 0b1101`) |
| :--- | :--- | :--- |
| **`x.bit_count()`** | 统计二进制中 `1` 的个数（对应 C++ `__builtin_popcount`，Python 3.10+） | `(13).bit_count() == 3` |
| **`x.bit_length()`** | 二进制有效位数（`0.bit_length() == 0`） | `(13).bit_length() == 4` |
| **`x & -x`** | 提取最低位的 `1`（`lowbit`，树状数组核心） | `12 & -12 == 4` (`0b100`) |
| **`x & (x - 1)`** | 消去最低位的 `1`（判断 2 的幂：`x > 0 and (x & (x - 1)) == 0`） | `13 & 12 == 12` |
| **`(x >> k) & 1`** | 获取第 `k` 位（从 0 开始）的值 | `(13 >> 2) & 1 == 1` |
| **`x | (1 << k)`** | 将第 `k` 位置为 `1` | 状压 DP 常用 |
| **`x ^ (1 << k)`** | 将第 `k` 位取反 | 状压 DP 常用 |

### ⚠️ 位运算符号陷阱：Python 没有 32 位无符号整数！
因为 Python 整数无限长，`~x` 等于 `-(x + 1)`（带符号补码无穷高位 1）。在做**32 位整数位运算题**（如两整数之和、颠倒二进制位）时，需要手动与 **`MASK = 0xFFFFFFFF`** 做按位与来截断！

---

### 💡 核心总结
1. **快速幂 & 逆元**直接用内置 `pow(a, b, mod)`，不用手写。
2. **精确开根号**永远用 `math.isqrt(n)`，告别浮点精度丢失。
3. **向零取整**写 `int(a / b)`，别被 `-3 // 2 == -2` 坑到。
4. **统计二进制 1 的个数**直接 `x.bit_count()`。

**一句话口诀**：
> “转置矩阵 zip 星，快速幂模内置 pow；
> 整除向下负号坑，向零取整 int 除求；
> 精准开方 isqrt，数一直接 bit_count。”
