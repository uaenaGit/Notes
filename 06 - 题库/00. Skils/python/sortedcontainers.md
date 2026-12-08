---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `sortedcontainers` 全方位方法详解**（对应 C++ `std::set`、`std::multiset`、`std::map`）。

Python 标准库**没有**红黑树（有序集合/有序映射），但 **LeetCode 官方 Python 3 环境默认预装了第三方库 `sortedcontainers`**！它提供了 `SortedList`、`SortedSet`、`SortedDict`，而且**支持 $O(\log N)$ 按下标随机访问和求排名（比 C++ `std::set` 还强！）**。

---

# 📚 Python `sortedcontainers` 完全指南 (LeetCode 利器)

### 📌 前置准备
```python
from sortedcontainers import SortedList, SortedSet, SortedDict
```

> **核心特性速览**：
> 1. **LeetCode 内置**：直接 `from sortedcontainers import ...` 即可使用（本地运行需 `pip install sortedcontainers`）。
> 2. **`SortedList` $\leftrightarrow$ C++ `std::multiset`**：允许重复元素、自动升序维护、支持 $O(\log N)$ 插入/删除/二分。
> 3. **比 C++ `set` 更强的功能**：原生支持**按排名下标访问 `sl[k]`**（求第 k 小、求中位数只需 $O(\log N)$！）和**区间元素计数**（`bisect_right(r) - bisect_left(l)`）。
> 4. **`SortedDict` $\leftrightarrow$ C++ `std::map`**：按键自动排序的字典，支持 `bisect_left`/`peekitem`。
> 5. **`SortedSet` $\leftrightarrow$ C++ `std::set`**：去重有序集合。

---

## 1️⃣ `SortedList` 核心方法详解（最常用！）

| 方法 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`SortedList(iterable=None, key=None)`** | 可选初始数据与排序键 | `SortedList` | $O(N \log N)$ | 构造有序列表（支持重复）。 |
| **`sl.add(val)`** | `val`: 值 | `None` | $O(\log N)$ | 插入元素并保持有序。 |
| **`sl.remove(val)`** | `val`: 值 | `None` | $O(\log N)$ | 删除**一个**等于 `val` 的元素；不存在报 `ValueError`。 |
| **`sl.discard(val)`** | `val`: 值 | `None` | $O(\log N)$ | **安全删除一个**等于 `val` 的元素；不存在不报错。 |
| **`sl.pop(index=-1)`** | `index`: 下标（默认 `-1`） | 被删元素 | $O(\log N)$ | 弹出最小值 `sl.pop(0)`，弹出最大值 `sl.pop()`。 |
| **`sl[i]`** | 下标（支持负索引） | 元素 | $O(\log N)$ | 最小值 `sl[0]`、最大值 `sl[-1]`、中位数 `sl[len(sl)//2]`！ |
| **`sl.bisect_left(val)`** | `val`: 目标值 | `int` 下标 | $O(\log N)$ | 第一个 **`>= val`** 的下标（即严格小于 `val` 的元素个数）。 |
| **`sl.bisect_right(val)`** | `val`: 目标值 | `int` 下标 | $O(\log N)$ | 第一个 **`> val`** 的下标（即 `<= val` 的元素个数）。 |
| **`val in sl`** | `val`: 值 | `bool` | $O(\log N)$ | 判断是否存在。 |
| **`sl.count(val)`** | `val`: 值 | `int` | $O(\log N)$ | 统计 `val` 出现次数。 |

### 💡 找前驱（最大 `< x`）与后继（最小 `> x`）模板
```python
from sortedcontainers import SortedList

sl = SortedList([10, 20, 30, 30, 50])
x = 30

# 1. 严格小于 x 的最大元素（前驱）
idx = sl.bisect_left(x) - 1
prev_val = sl[idx] if idx >= 0 else None          # 20

# 2. 小于等于 x 的最大元素
idx = sl.bisect_right(x) - 1
le_val = sl[idx] if idx >= 0 else None            # 30

# 3. 大于等于 x 的最小元素（lower_bound）
idx = sl.bisect_left(x)
ge_val = sl[idx] if idx < len(sl) else None       # 30

# 4. 严格大于 x 的最小元素（后继 / upper_bound）
idx = sl.bisect_right(x)
next_val = sl[idx] if idx < len(sl) else None     # 50

# 5. 统计闭区间 [L, R] 内有多少个元素（比 C++ set 爽太多！）
L, R = 15, 35
cnt_in_range = sl.bisect_right(R) - sl.bisect_left(L)  # 3 (20, 30, 30)
```

---

## 2️⃣ `SortedDict` 核心方法（对应 C++ `std::map`）

| 方法 | 功能说明 |
| :--- | :--- |
| **`sd[k] = v`** | 插入/更新键值对，按键自动升序排列，$O(\log N)$。 |
| **`sd.peekitem(index=-1)`** | 返回第 `index` 个 `(key, val)`，如最小键 `sd.peekitem(0)`，最大键 `sd.peekitem(-1)`。 |
| **`sd.popitem(index=-1)`** | 弹出并返回第 `index` 个 `(key, val)`。 |
| **`sd.bisect_left(k)` / `sd.bisect_right(k)`** | 按键二分查找下标。 |
| **`sd.keys()[idx]`** | 通过二分得到的下标取出对应的键！ |

### 💻 代码示例：日程安排 / 区间合并（LeetCode 729 MyCalendar）
```python
from sortedcontainers import SortedDict

class MyCalendar:
    def __init__(self):
        self.sd = SortedDict()  # start -> end

    def book(self, start: int, end: int) -> bool:
        idx = self.sd.bisect_right(start)
        # 检查后一个区间是否重叠
        if idx < len(self.sd) and self.sd.keys()[idx] < end:
            return False
        # 检查前一个区间是否重叠
        if idx > 0 and self.sd.values()[idx - 1] > start:
            return False
        self.sd[start] = end
        return True
```

---

## 3️⃣ 刷题降维打击场景：滑动窗口中位数（LeetCode 480）

C++ 往往要写双堆 + 懒删除（50+ 行），Python 用 `SortedList` 只需 **10 行**：
```python
from sortedcontainers import SortedList

def medianSlidingWindow(nums, k):
    sl = SortedList()
    ans = []
    for i, x in enumerate(nums):
        sl.add(x)
        if i >= k:
            sl.remove(nums[i - k])
        if i >= k - 1:
            mid = (sl[k // 2] + sl[(k - 1) // 2]) / 2
            ans.append(mid)
    return ans
```

---

## 4️⃣ C++ 有序容器 vs Python `sortedcontainers` 对照表

| C++ STL | Python 对应 | 额外优势 |
| :--- | :--- | :--- |
| `std::multiset<T>` | `SortedList` | 支持 `sl[k]` 按排名索引、区间计数 $O(\log N)$ |
| `std::set<T>` | `SortedSet` | 支持 `ss[k]` 按排名索引 |
| `std::map<K, V>` | `SortedDict` | 支持 `peekitem(i)`、`keys()[i]` |

---

### 💡 核心总结
1. **刷题首选 `SortedList`**：遇到滑动窗口极值/中位数、动态第 K 小、区间计数、前驱后继查询时直接祭出。
2. **求区间 `[L, R]` 元素个数**：`sl.bisect_right(R) - sl.bisect_left(L)`，一行搞定。
3. **注意面试场景**：部分线下/非力扣平台可能没装第三方库，面试时可以先提一句“Python 可用 `SortedList` 或双堆懒删除实现”。

**一句话口诀**：
> “有序容器找 sorted，力扣内置不用装；
> 重复元素 SortedList，下标排名都能查；
> 前驱减一后继右，滑窗中位十行拿。”
