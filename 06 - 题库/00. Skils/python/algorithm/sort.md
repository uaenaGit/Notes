---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python 排序 (`list.sort` / `sorted`) 全方位方法详解**（同时对应 C++ `std::sort` 与 `std::stable_sort`）。

Python 内置排序采用 **Timsort** 算法，**天生就是稳定排序（Stable Sort）**，时间复杂度最坏 $O(N \log N)$，且在部分有序数据上接近 $O(N)$。刷题时核心在于掌握 **`key=` 多关键字排序** 和 **`functools.cmp_to_key` 自定义比较器**。

---

# 📚 Python 排序 (`sort` & `sorted`) 完全指南 (Python 3)

### 📌 前置准备
```python
from functools import cmp_to_key  # 需要两两自定义比较时导入
```

> **核心特性速览**：
> 1. **天生稳定**：相等元素的相对顺序不会被破坏（无需像 C++ 那样区分 `sort` 和 `stable_sort`）。
> 2. **`list.sort()` vs `sorted()`**：前者原地修改 `list` 且返回 `None`；后者适用于任意可迭代对象（`str`/`set`/`dict`）并返回新 `list`。
> 3. **优先用 `key=`**：`key` 对每个元素只调用一次（$O(N)$ 次），比 `cmp_to_key`（$O(N \log N)$ 次）快得多。
> 4. **多关键字排序**：`key` 返回一个**元组**，降序的数字直接加负号 `-x`！

---

## 1️⃣ `list.sort()` vs `sorted()` 对比

| 特性 | `nums.sort(key=None, reverse=False)` | `sorted(iterable, key=None, reverse=False)` |
| :--- | :--- | :--- |
| **适用类型** | 仅 `list` | 任意可迭代对象（`list`, `str`, `tuple`, `set`, `dict`） |
| **是否原地修改** | ✅ **原地排序**（省内存） | ❌ 不修改原对象，返回**新列表** |
| **返回值** | `None`（⚠️ 别写成 `a = a.sort()`！） | 排好序的新 `list` |
| **稳定性** | ✅ 稳定（Timsort） | ✅ 稳定（Timsort） |

---

## 2️⃣ `key=` 高频排序模板 (The Golden Patterns)

### 💻 场景 A：区间排序（合并区间 / 无重叠区间）
```python
intervals = [[1, 4], [1, 2], [3, 5]]

# 按左端点升序；左端点相同时按右端点降序（覆盖区间问题经典模板！）
intervals.sort(key=lambda x: (x[0], -x[1]))
# [[1, 4], [1, 2], [3, 5]]

# 按右端点升序（贪心射气球 / 最多不重叠区间）
intervals.sort(key=lambda x: x[1])
```

### 💻 场景 B：字符串 / 字典按频次与字典序混合排序
```python
words = ["apple", "bat", "car", "ant"]

# 1. 按长度升序，长度相同按字典序升序
words.sort(key=lambda s: (len(s), s))
# ['ant', 'bat', 'car', 'apple']

# 2. 按频次降序，频次相同按字典序升序
from collections import Counter
cnt = Counter(["i", "love", "leetcode", "i", "love", "coding"])
top_words = sorted(cnt.keys(), key=lambda w: (-cnt[w], w))
# ['i', 'love', 'coding', 'leetcode']
```

### 💻 场景 C：同步排序多个数组（索引排序 / `zip` 排序）
```python
heights = [180, 165, 170]
names = ["Mary", "John", "Emma"]

# 方法 1：对下标排序（不破坏原数组，极常用！）
idx = sorted(range(len(heights)), key=lambda i: heights[i], reverse=True)
ans = [names[i] for i in idx]  # ['Mary', 'Emma', 'John']

# 方法 2：zip 打包排序
ans2 = [name for _, name in sorted(zip(heights, names), reverse=True)]
```

---

## 3️⃣ 两两自定义比较器：`functools.cmp_to_key`

当排序规则**无法拆成单个元素的 `key`**（例如需要比较两个元素拼接后的结果 `a + b` vs `b + a`）时，使用 `cmp_to_key`：

> **返回值规范（与 C++ 返回 `bool` 不同！）**：
> - 返回 **负数**（如 `-1`）：`a` 排在 `b` 前面
> - 返回 **`0`**：`a` 与 `b` 相等
> - 返回 **正数**（如 `1`）：`a` 排在 `b` 后面

### 💻 代码示例：最大数（LeetCode 179）
```python
from functools import cmp_to_key

def largestNumber(nums) -> str:
    strs = [str(x) for x in nums]
    def cmp(a, b):
        # 我们希望拼接更大的排在前面
        if a + b > b + a:
            return -1  # a 在前
        elif a + b < b + a:
            return 1   # b 在前
        return 0

    strs.sort(key=cmp_to_key(cmp))
    ans = "".join(strs)
    return "0" if ans[0] == "0" else ans
```

---

### 💡 核心总结
1. **永远记住**：`nums.sort()` 返回 `None`，原地排；`sorted(x)` 返回新列表。
2. **多关键字排序**：`key=lambda x: (主升序, -次降序)` 是最高频模板。
3. **索引排序**：`idx = sorted(range(n), key=lambda i: nums[i])` 是保留原始下标的神技。
4. **必须两两比较时**用 `cmp_to_key`，返回 `-1 / 0 / 1`（负的在前，正的在后）。

**一句话口诀**：
> “Timsort 天生稳，sort 原地返 None；
> 多维排序元组写，降序数字加负号；
> 两两拼接比大小，cmp_to_key 负在前。”
