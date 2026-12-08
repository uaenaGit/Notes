---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `dict` 全方位方法详解**（对应 C++ `std::unordered_map`）。

`dict` 是 Python 中最核心的**哈希表（Hash Map）**容器，提供平均 **$O(1)$** 的插入、删除和查找。从 Python 3.7 起，`dict` 在语言规范层面保证**按插入顺序有序**（这使得实现 LRU 缓存等题目极其简洁）。

这份指南面向 **LeetCode Python 3 环境**，**重点补充了安全取值、`get`/`setdefault`/`pop` 用法、键的可哈希要求以及高频刷题模式**。

---

# 📚 Python `dict` 完全指南 (Python 3.7+)

### 📌 前置准备
```python
# dict 是内置类型，无需导入
# 进阶统计与默认工厂见 collections/defaultdict & Counter.md
```

> **核心特性速览**：
> 1. **平均 $O(1)$ 读写**：底层开放寻址哈希表，查找/插入/删除均摊 $O(1)$。
> 2. **保持插入顺序**：Python 3.7+ 保证遍历顺序与键的插入顺序一致。
> 3. **Key 必须可哈希（不可变）**：`int`、`str`、`tuple`、`frozenset` 可以作键；`list`、`set`、`dict` **不能**作键！
> 4. **与 C++ `unordered_map` 最大区别**：直接访问不存在的键 `d[k]` 会报 `KeyError`，**不会**像 C++ 那样自动插入默认值 `0`！

---

## 1️⃣ 构造与初始化 (Construction & Initialization)

| 写法 | 功能说明 |
| :--- | :--- |
| **`{}` 或 `dict()`** | 创建空字典 |
| **`{'a': 1, 'b': 2}`** | 字面量初始化 |
| **`{x: i for i, x in enumerate(nums)}`** | 字典推导式（最常用，如记录值到下标的映射） |
| **`dict.fromkeys(keys, 0)`** | 批量初始化（⚠️ **注意**：默认值若为 `[]` 等可变对象，所有键会共享同一个引用！） |
| **`dict(zip(keys, vals))`** | 将两个列表配对构造成字典 |

---

## 2️⃣ 增删改查核心方法 (CRUD Operations)

| 方法 | 参数详解 | 返回值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **`d[k] = v`** | 键与值 | `None` | 插入或覆盖更新。 |
| **`d[k]`** | 键 | 对应值 | 键不存在时抛出 **`KeyError`**！ |
| **`d.get(k, default=None)`** | `k`: 键，`default`: 默认值 | 值或 `default` | **安全查询**，不存在时返回 `default` 且**不修改字典**。 |
| **`d.setdefault(k, default)`** | `k`: 键，`default`: 默认值 | 值 | 若 `k` 存在返回值；若不存在则插入 `d[k] = default` 并返回它。 |
| **`d.pop(k, default)`** | `k`: 键，`default`: 可选 | 被删的值 | 删除 `k` 并返回值；不传 `default` 且键不存在时抛 `KeyError`。 |
| **`del d[k]`** | 键 | `None` | 删除指定键（键不存在会抛 `KeyError`）。 |
| **`d.popitem()`** | 无 | `(k, v)` | 弹出**最后插入**的键值对（LIFO），$O(1)$。 |
| **`k in d`** | 键 | `bool` | 判断键是否存在，$O(1)$（⚠️ 不要写 `k in d.keys()`，多余）。 |
| **`d.update(other)`** | 另一个字典或键值对 | `None` | 批量合并/覆盖（Python 3.9+ 支持 `d1 | d2` 合并生成新字典）。 |

### 💻 代码示例：安全计数 vs 报错对比
```python
cnt = {}
nums = [1, 2, 1, 3]

for x in nums:
    # ❌ 错误：首次遇到 x 时报 KeyError
    # cnt[x] += 1

    # ✅ 写法 1：d.get()（最通用，不依赖外部模块）
    cnt[x] = cnt.get(x, 0) + 1

# ✅ 写法 2：滑动窗口删元素时，计数归零及时删键（常用于判断 len(cnt) == k）
cnt[1] -= 1
if cnt[1] == 0:
    del cnt[1]
```

---

## 3️⃣ 遍历与排序 (Iteration & Sorting)

```python
d = {'b': 2, 'a': 3, 'c': 1}

# 1. 遍历键（默认）
for k in d:
    print(k)

# 2. 遍历值
for v in d.values():
    print(v)

# 3. 同时遍历键值对（最常用）
for k, v in d.items():
    print(k, v)

# 4. 按值降序、按键升序排序
sorted_items = sorted(d.items(), key=lambda kv: (-kv[1], kv[0]))
# [('a', 3), ('b', 2), ('c', 1)]

# 5. 直接找出值最大的键
max_key = max(d, key=d.get)  # 'a'
```

---

## 4️⃣ 刷题高频场景 (LeetCode Patterns)

### 场景 A：两数之和（一次遍历哈希表）
```python
def twoSum(nums, target):
    pos = {}  # value -> index
    for i, x in enumerate(nums):
        if target - x in pos:
            return [pos[target - x], i]
        pos[x] = i
```

### 场景 B：前缀和 + 哈希表（和为 K 的子数组）
```python
def subarraySum(nums, k):
    cnt = {0: 1}  # 关键初始化：前缀和为 0 出现 1 次
    prefix = ans = 0
    for x in nums:
        prefix += x
        ans += cnt.get(prefix - k, 0)
        cnt[prefix] = cnt.get(prefix, 0) + 1
    return ans
```

### 场景 C：利用 Python 3.7+ 字典有序特性实现 LRU 缓存
`dict` 保持插入顺序，删掉旧键再重新插入即可移到末尾，首元素可用 `next(iter(cache))` 以 $O(1)$ 取出！
```python
class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        val = self.cache.pop(key)
        self.cache[key] = val  # 移到最新（末尾）
        return val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.pop(key)
        elif len(self.cache) == self.cap:
            oldest = next(iter(self.cache))  # O(1) 获取最久未使用的键
            del self.cache[oldest]
        self.cache[key] = value
```

---

## 5️⃣ `dict` vs `defaultdict` vs `Counter` 对比

| 容器 | 缺省访问行为 | 最适用场景 |
| :--- | :--- | :--- |
| **`dict`** | 抛 `KeyError`（需用 `.get()`） | 通用映射、两数之和、缓存、不希望访问时意外插入键 |
| **`defaultdict`** | 自动创建默认值并插入 | 邻接表 `defaultdict(list)`、分组、计数 `defaultdict(int)` |
| **`Counter`** | 返回 `0` 且**不插入键** | 频次统计、滑动窗口比较、Top K 频次 (`most_common`) |

---

### 💡 核心总结
1. **防 `KeyError`**：读取用 `d.get(k, 0)`，删除用 `d.pop(k, None)`。
2. **复合键用 `tuple`**：坐标 `(r, c)`、状态 `(i, mask)` 直接用元组当键，绝不用 `list`。
3. **遍历时不要增删键**：需要删除时先遍历 `list(d.keys())`，或用字典推导式过滤。
4. **有序红利**：`next(iter(d))` 可以 $O(1)$ 拿到最早插入的键。

**一句话口诀**：
> “字典查找 O(1) 快，缺键取值用 get 带；
> 元组可哈希列表栽，插入有序 LRU 爱；
> 频次分组嫌麻烦，Counter 和 defaultdict 来。”
