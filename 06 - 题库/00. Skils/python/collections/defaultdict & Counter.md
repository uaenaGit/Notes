---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `defaultdict` 与 `Counter` 全方位方法详解**。

在 Python 刷力扣时，`collections` 模块中的 `defaultdict` 和 `Counter` 是两大**代码提速神器**——它们能把 C++ 里需要 5~10 行的分组、建图、频次统计和滑动窗口比较，压缩成 1~2 行极其优雅的代码。

---

# 📚 Python `defaultdict` & `Counter` 完全指南 (Python 3)

### 📌 前置准备
```python
from collections import defaultdict, Counter
```

---

## 1️⃣ `defaultdict`：带默认工厂的字典

`defaultdict` 继承自 `dict`。当访问一个**不存在的键**时，它会自动调用你传入的**无参工厂函数**生成默认值并存入字典，**彻底告别 `KeyError` 和繁琐的 `if k not in d:`**（行为与 C++ `unordered_map` 的 `[]` 非常相似）。

### 🔹 常用构造模板

| 写法 | 默认值 | 典型刷题场景 |
| :--- | :--- | :--- |
| **`defaultdict(int)`** | `0` | 计数、前缀和频次统计 |
| **`defaultdict(list)`** | `[]` | **图论邻接表**、字母异位词分组、记录元素所有下标 |
| **`defaultdict(set)`** | `set()` | 去重邻接表、关系映射 |
| **`defaultdict(lambda: float('inf'))`** | `inf` | 最短路 `dist` 表、DP 状态最小值 |
| **`defaultdict(lambda: -1)`** | `-1` | 自定义非零默认初始值 |

### 💻 代码示例：图论建图 & 按值分组
```python
from collections import defaultdict

# 1. 无向图邻接表（带权/无权）
edges = [[0, 1], [1, 2], [0, 2]]
g = defaultdict(list)
for u, v in edges:
    g[u].append(v)
    g[v].append(u)

# 2. 统计每个数字出现的所有下标
nums = [10, 20, 10, 30, 20]
pos = defaultdict(list)
for i, x in enumerate(nums):
    pos[x].append(i)  # {10: [0, 2], 20: [1, 4], 30: [3]}
```

### ⚠️ `defaultdict` 唯一大坑：查询不存在的键会自动插入！
```python
d = defaultdict(int)
if d['missing'] == 0:  # ⚠️ 这一步已经把 'missing': 0 插进 d 里了！
    pass
print(len(d))  # 1 ! （如果后面依赖 len(d) 或遍历 d，会出 Bug！）

# ✅ 正确判存在方式：用 in 或 .get()
if 'missing' in d:
    ...
```

---

## 2️⃣ `Counter`：专为计数而生的哈希表

`Counter` 也是 `dict` 的子类，专门用于统计可迭代对象中元素的出现次数。

> **核心特性速览**：
> 1. **访问不存在的键返回 `0`**，且**不会**向字典插入新键（比 `defaultdict(int)` 更安全！）。
> 2. **支持集合/算术运算**：`+`、`-`、`&`（取最小频次）、`|`（取最大频次）、`>=` / `<=`（包含判断，Python 3.10+）。
> 3. **内置 Top K**：`most_common(k)` 直接返回频次最高的 `k` 个 `(元素, 次数)`。

### 🔹 核心方法与运算

| 方法/操作 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :---: | :--- |
| **`Counter(iterable)`** | `Counter` | $O(N)$ | 一行统计字符串或列表的字符/元素频次。 |
| **`c.most_common(k)`** | `list[(val, cnt)]` | $O(N \log K)$ | 返回出现次数最多的前 `k` 个元素；不传 `k` 则按频次降序返回全部。 |
| **`c.total()`** | `int` | $O(U)$ | 返回所有计数之和（Python 3.10+）。 |
| **`c1 == c2`** | `bool` | $O(U)$ | 判断两个计数是否完全相同（⚠️ 注意值为 `0` 的键会影响 `==`！）。 |
| **`c1 >= c2`** | `bool` | $O(U)$ | 判断 `c1` 中每个元素的频次是否都 `>= c2`（Python 3.10+，滑动窗口覆盖子串神器！）。 |
| **`c1 + c2` / `c1 - c2`** | `Counter` | $O(U)$ | 频次相加 / 相减（**自动丢弃 `<= 0` 的键**）。 |
| **`c1 & c2` / `c1 | c2`** | `Counter` | $O(U)$ | 逐键取 `min`（交集）/ 逐键取 `max`（并集）。 |
| **`+c`** | `Counter` | $O(U)$ | 一元正号技巧：快速清除所有计数 `<= 0` 的键。 |

### 💻 代码示例：刷题经典场景

#### 场景 A：前 K 个高频元素（LeetCode 347）
```python
from collections import Counter

def topKFrequent(nums, k):
    return [x for x, _ in Counter(nums).most_common(k)]
```

#### 场景 B：最小覆盖子串 / 字母异位词（Python 3.10+ `>=` 技巧）
```python
from collections import Counter

def minWindow(s: str, t: str) -> str:
    need = Counter(t)
    win = Counter()
    left = 0
    ans_l, ans_r = -1, len(s)
    for right, ch in enumerate(s):
        win[ch] += 1
        # 注意：字符集固定（如 52 个字母）时，win >= need 为 O(52) = O(1)
        while win >= need:
            if right - left < ans_r - ans_l:
                ans_l, ans_r = left, right
            win[s[left]] -= 1
            left += 1
    return "" if ans_l < 0 else s[ans_l:ans_r + 1]
```

#### 场景 C：滑动窗口判相等（`del` 归零键陷阱）
```python
cnt = Counter("aab")
cnt['b'] -= 1
# ⚠️ 此时 cnt 是 Counter({'a': 2, 'b': 0})，'b' 还在里面！
# cnt == Counter("aa") 会返回 False！

# ✅ 正确：计数减到 0 时手动删除
if cnt['b'] == 0:
    del cnt['b']
print(cnt == Counter("aa"))  # True
```

---

### 💡 核心总结
1. **建图/分组**无脑选 `defaultdict(list)`；需要自定义默认值用 `defaultdict(lambda: ...)`。
2. **频次统计/Top K**无脑选 `Counter(nums)` + `.most_common(k)`。
3. **坑点牢记**：
   - `defaultdict` 查询不存在的键会**插入默认值**；
   - `Counter` 减到 `0` 后不会自动删键，做 `==` 或 `len(cnt)` 判断前记得 `if cnt[x] == 0: del cnt[x]`。

**一句话口诀**：
> “建图分组 defaultdict，频次统计 Counter 强；
> most_common 取前 K，大等于号滑窗爽；
> 减到零时别忘删，否则判等会翻船。”
