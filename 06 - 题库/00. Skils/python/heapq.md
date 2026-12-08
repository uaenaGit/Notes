---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `heapq` 全方位方法详解**（对应 C++ `std::priority_queue`）。

⚠️ **与 C++ 最大的区别**：C++ 的 `priority_queue` 默认是**大顶堆**，而 Python 的 `heapq` **只提供小顶堆**（最小值在堆顶 `h[0]`），并且它不是一个独立的容器类，而是直接操作普通 `list` 的一组函数。

这份指南面向 **LeetCode Python 3 环境**，**重点补充了大顶堆实现技巧、元组排序与平局报错陷阱、懒删除（Lazy Deletion）以及 Top K / Dijkstra 模板**。

---

# 📚 Python `heapq` 完全指南 (Python 3)

### 📌 前置准备
```python
import heapq
# 或按需导入常用函数：
from heapq import heappush, heappop, heapify, heapreplace, heappushpop, nlargest, nsmallest
```

> **核心特性速览**：
> 1. **默认小顶堆**：堆顶 `h[0]` 永远是最小元素。
> 2. **大顶堆技巧**：数值直接**取负号**存进去（`heappush(h, -x)`），取出时再取负（`-heappop(h)`）。
> 3. **原地建堆 $O(N)$**：对已有列表调用 `heapify(nums)` 只需 $O(N)$，优于逐个 `heappush` 的 $O(N \log N)$。
> 4. **复杂度**：`heappush` / `heappop` 为 $O(\log N)$，看堆顶 `h[0]` 为 $O(1)$。
> 5. **不支持直接修改/删除任意元素**：刷题遇到“删除堆中指定元素”时，使用**懒删除（Lazy Deletion）**。

---

## 1️⃣ 核心方法详解 (Core Functions)

| 函数 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`heapify(h)`** | `h`: 普通 `list` | `None` | **$O(N)$** | **原地**将列表转为合法小顶堆。 |
| **`heappush(h, x)`** | `h`: 堆列表，`x`: 元素 | `None` | $O(\log N)$ | 插入元素并维护堆性质。 |
| **`heappop(h)`** | `h`: 堆列表 | 最小元素 | $O(\log N)$ | 弹出并**返回**堆顶最小元素（空堆报 `IndexError`）。 |
| **`h[0]`** | 索引 `0` | 最小元素 | $O(1)$ | 查看堆顶元素（不删除）。 |
| **`heappushpop(h, x)`** | `h`, `x` | 弹出的元素 | $O(\log N)$ | 先压入 `x` 再弹出最小值（比分开调用更快，常用于维护大小为 K 的堆）。 |
| **`heapreplace(h, x)`** | `h`, `x` | 弹出的元素 | $O(\log N)$ | 先弹出最小值再压入 `x`（要求堆非空）。 |
| **`nlargest(k, iter, key=None)`** | `k`, 可迭代对象 | `list` | $O(N \log K)$ | 返回最大的 `k` 个元素（支持 `key`）。 |
| **`nsmallest(k, iter, key=None)`** | `k`, 可迭代对象 | `list` | $O(N \log K)$ | 返回最小的 `k` 个元素（支持 `key`）。 |

---

## 2️⃣ 大顶堆与自定义排序 (Max-Heap & Custom Order)

### 🔹 技巧 1：大顶堆（取负法）
```python
import heapq

max_h = []
for x in [10, 30, 20]:
    heapq.heappush(max_h, -x)

print(-max_h[0])           # 查看最大值：30
top = -heapq.heappop(max_h) # 弹出最大值：30

# 若已有列表，先批量取负再 heapify（O(N)）
nums = [5, 1, 9, 3]
max_h = [-x for x in nums]
heapq.heapify(max_h)
```

### 🔹 技巧 2：多关键字排序（元组入堆）
堆比较元组时会按元素从左到右逐个比较：`(主关键字, 次关键字, 数据)`。

### ⚠️ 元组平局报错陷阱（合并 K 个链表必踩坑！）
当元组前一项相等时，Python 会继续比较下一项；如果下一项是不可比较的对象（如 `ListNode`），会直接报错 **`TypeError: '<' not supported between instances of 'ListNode' and 'ListNode'`**！

```python
import heapq

# ❌ 错误：两个节点 val 相同时，Python 会比较 node1 < node2 -> TypeError!
# heapq.heappush(h, (node.val, node))

# ✅ 正确写法：中间塞一个唯一递增序号 idx（或列表下标 i）打破平局！
h = []
for i, node in enumerate(lists):
    if node:
        heapq.heappush(h, (node.val, i, node))

while h:
    val, i, node = heapq.heappop(h)
    if node.next:
        heapq.heappush(h, (node.next.val, i, node.next))
```

---

## 3️⃣ 刷题高频模板 (LeetCode Patterns)

### 场景 A：Top K 问题（求第 K 大元素，LeetCode 215）
维护大小为 `k` 的**小顶堆**：
```python
import heapq

def findKthLargest(nums, k):
    h = nums[:k]
    heapq.heapify(h)  # O(K)
    for x in nums[k:]:
        if x > h[0]:
            heapq.heapreplace(h, x)  # 弹出最小并压入 x
    return h[0]
```

### 场景 B：Dijkstra 最短路算法
```python
import heapq
from math import inf

def dijkstra(n, graph, start):
    dist = [inf] * n
    dist[start] = 0
    h = [(0, start)]  # (距离, 节点)
    while h:
        d, u = heapq.heappop(h)
        if d > dist[u]:  # 懒删除：跳过过期的旧状态
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(h, (nd, v))
    return dist
```

### 场景 C：懒删除堆（Lazy Deletion，如滑动窗口中位数 / 动态删元素）
用哈希表 `delayed` 记录“待删除元素的欠账次数”，只有当被标记删除的元素浮到**堆顶 `h[0]`** 时才真正弹出：
```python
from collections import defaultdict
import heapq

class LazyHeap:
    def __init__(self):
        self.h = []
        self.delayed = defaultdict(int)
        self.size = 0  # 逻辑有效元素个数

    def push(self, x):
        heapq.heappush(self.h, x)
        self.size += 1

    def remove(self, x):
        self.delayed[x] += 1
        self.size -= 1

    def _prune(self):
        while self.h and self.delayed[self.h[0]] > 0:
            x = heapq.heappop(self.h)
            self.delayed[x] -= 1

    def top(self):
        self._prune()
        return self.h[0]

    def pop(self):
        self._prune()
        self.size -= 1
        return heapq.heappop(self.h)
```

---

### 💡 核心总结
1. **小顶堆默认**：`h[0]` 是最小值；要大顶堆就**存 `-x`，取 `-heappop(h)`**。
2. **原地建堆**：有现成数组优先用 `heapify(h)`，复杂度 $O(N)$。
3. **节点入堆防平局**：存 `(priority, unique_id, obj)`。
4. **需要删除任意元素**：用**懒删除**，或直接使用 `sortedcontainers.SortedList`。

**一句话口诀**：
> “heapq 默认小顶堆，大顶取负最省心；
> 原地建堆 heapify，O(N) 线性效率精；
> 节点入堆防平局，中间插个索引停；
> 任意删除用懒删，堆顶清理再拿轻。”
