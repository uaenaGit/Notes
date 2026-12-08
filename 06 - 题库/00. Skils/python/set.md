---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `set` 全方位方法详解**（对应 C++ `std::unordered_set`，**不是** C++ 的有序 `std::set`！）。

`set` 是 Python 内置的**无序哈希集合**，元素唯一，提供平均 **$O(1)$** 的插入、删除与成员判断，并原生支持数学集合运算（交、并、差、对称差）。

这份指南面向 **LeetCode Python 3 环境**，**重点补充了空集合初始化陷阱、集合运算符、`discard` vs `remove` 以及去重/BFS 判重模板**。

---

# 📚 Python `set` 完全指南 (Python 3)

### 📌 前置准备
```python
# set / frozenset 是内置类型，无需导入
# ⚠️ 如果你需要 C++ std::set 那种【有序集合】（支持二分查找前驱后继），
#    请查看 sortedcontainers.md 中的 SortedSet / SortedList！
```

> **核心特性速览**：
> 1. **无序唯一**：自动去重，不保证元素顺序（不能用下标 `s[0]` 访问）。
> 2. **平均 $O(1)$ 查询**：`x in s` 为 $O(1)$，比 `list` 的 $O(N)$ 快几个数量级。
> 3. **元素必须可哈希**：只能存 `int`、`str`、`tuple`、`frozenset` 等不可变对象。
> 4. **集合运算符极优雅**：原生支持 `&`（交集）、`|`（并集）、`-`（差集）、`^`（对称差）、`<=`（子集）。
> 5. **对应关系**：Python `set` $\leftrightarrow$ C++ `unordered_set`；有序集合请用 `SortedSet`。

---

## 1️⃣ 构造与初始化 (Construction & Initialization)

| 写法 | 功能说明 | 注意事项 |
| :--- | :--- | :--- |
| **`set()`** | 创建空集合 | ⚠️ **绝不能写 `{}`**，`{}` 是空字典 `dict`！ |
| **`{1, 2, 3}`** | 字面量初始化 | 非空时用花括号 |
| **`set(nums)`** | 从列表/字符串等去重构造 | $O(N)$，刷题快速去重神器 |
| **`{x * 2 for x in nums}`** | 集合推导式 | 简洁高效 |
| **`frozenset(nums)`** | 创建**不可变集合** | **可哈希**，可以作为 `dict` 的键或嵌套进另一个 `set`！ |

---

## 2️⃣ 增删改查核心方法 (Modifiers & Lookup)

| 方法 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`s.add(x)`** | `x`: 单个元素 | `None` | $O(1)$ | 添加元素（已存在则忽略）。 |
| **`s.update(iter)`** | 可迭代对象 | `None` | $O(K)$ | 批量添加元素（等价于 `s |= other`）。 |
| **`s.remove(x)`** | `x`: 元素 | `None` | $O(1)$ | 删除 `x`；**若不存在会报 `KeyError`**！ |
| **`s.discard(x)`** | `x`: 元素 | `None` | $O(1)$ | **安全删除** `x`；不存在时静默忽略，不报错（刷题推荐）。 |
| **`s.pop()`** | 无 | 任意元素 | $O(1)$ | 随机弹出并返回一个元素；空集合调用会报 `KeyError`。 |
| **`s.clear()`** | 无 | `None` | $O(N)$ | 清空集合。 |
| **`x in s`** | 元素 | `bool` | $O(1)$ | 判断是否存在。 |

---

## 3️⃣ 数学集合运算 (Set Operations)

Python 的集合运算在刷题中非常简洁：

| 运算符 | 等价方法 | 含义 | 示例 (`a={1,2,3}, b={2,3,4}`) |
| :--- | :--- | :--- | :--- |
| **`a & b`** | `a.intersection(b)` | **交集** | `{2, 3}` |
| **`a | b`** | `a.union(b)` | **并集** | `{1, 2, 3, 4}` |
| **`a - b`** | `a.difference(b)` | **差集**（在 a 不在 b） | `{1}` |
| **`a ^ b`** | `a.symmetric_difference(b)` | **对称差**（只在一边出现） | `{1, 4}` |
| **`a <= b`** | `a.issubset(b)` | 是否为子集 | `False` |
| **`a >= b`** | `a.issuperset(b)` | 是否为超集 | `False` |
| **`a.isdisjoint(b)`** | 无运算符 | 是否**完全无交集** | `False`（$O(\min(|a|, |b|))$） |

> 💡 **原地版本**：`&=`、`|=`、`-=`、`^=` 会原地修改集合，避免创建新对象。

---

## 4️⃣ 刷题高频场景 (LeetCode Patterns)

### 场景 A：最长连续序列（LeetCode 128，$O(N)$ 经典题）
```python
def longestConsecutive(nums):
    st = set(nums)  # O(N) 去重并支持 O(1) 查询
    ans = 0
    for x in st:    # 注意遍历去重后的 st，而非原 nums！
        if x - 1 not in st:  # 只从序列起点开始数
            y = x + 1
            while y in st:
                y += 1
            ans = max(ans, y - x)
    return ans
```

### 场景 B：BFS / 图论 `visited` 判重
```python
# 二维网格 BFS 用元组 (r, c) 判重
visited = {(0, 0)}  # 注意：不是 set((0, 0))！set((0, 0)) 会变成 {0}！

# 遍历邻居
for nr, nc in [(r+1, c), (r-1, c), (r, c+1), (r, c-1)]:
    if (nr, nc) not in visited:
        visited.add((nr, nc))
```
> ⚠️ **高频小坑**：初始化只含一个元组的集合，必须写 **`{(0, 0)}`** 或 `set([(0, 0)])`，**不要写 `set((0, 0))`**（会把元组拆开成 `{0}`）！

### 场景 C：保持顺序去重（`dict.fromkeys` 技巧）
`set(nums)` 会打乱顺序；如果需要**去重且保留原顺序**：
```python
unique_ordered = list(dict.fromkeys(nums))  # O(N) 且保序
```

---

### 💡 核心总结
1. **空集合**永远写 `set()`，不是 `{}`。
2. **安全删除**优先用 `s.discard(x)` 替代 `s.remove(x)`。
3. **只含单个元组的集合**写 `{(r, c)}`，不要写 `set((r, c))`。
4. **注意区分**：Python `set` 是无序哈希表（C++ `unordered_set`），需要有序集合请用 `sortedcontainers.SortedSet`。

**一句话口诀**：
> “空集 set() 别花括，查找 O(1) 速度绝；
> 删用 discard 不报错，交并差集符号接；
> 若要有序带二分，SortedSet 来帮你解。”
