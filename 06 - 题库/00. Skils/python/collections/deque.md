---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `collections.deque` 全方位方法详解**（同时对应 C++ `std::deque` 与 `std::queue`）。

在 Python 刷力扣时，**普通队列（BFS）**和**双端队列（单调队列、0-1 BFS）**都统一使用 `collections.deque`。千万不要用 `list.pop(0)` 来当队列，因为那是 $O(N)$ 的！

这份指南面向 **LeetCode Python 3 环境**，**重点补充了两端操作、`maxlen` 定长窗口、BFS 模板以及滑动窗口最大值（单调队列）模板**。

---

# 📚 Python `collections.deque` 完全指南 (Python 3)

### 📌 前置准备
```python
from collections import deque
```

> **核心特性速览**：
> 1. **两端均摊 $O(1)$**：`append` / `appendleft` / `pop` / `popleft` 全是 $O(1)$。
> 2. **BFS 唯一推荐队列**：不要用 `list`（`pop(0)` 是 $O(N)$），也不要用 `queue.Queue`（带线程锁，刷题太慢）。
> 3. **中间访问慢**：`q[0]` 和 `q[-1]` 很快（$O(1)$），但访问中间元素 `q[i]` 是 $O(N)$。
> 4. **不支持切片**：`q[1:3]` 会报错 `TypeError`。
> 5. **支持 `maxlen`**：指定最大长度后，满队列插入会自动挤掉另一端元素。

---

## 1️⃣ 构造与核心方法 (Construction & Methods)

| 方法/构造 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`deque([iterable[, maxlen]])`** | 可迭代对象、可选最大长度 | `deque` | $O(N)$ | 构造双端队列。⚠️ **注意**：`deque([(0, 0)])` 放元组，别写成 `deque((0, 0))`！ |
| **`q.append(x)`** | `x`: 元素 | `None` | $O(1)$ | 右端（队尾）入队。 |
| **`q.appendleft(x)`** | `x`: 元素 | `None` | $O(1)$ | 左端（队头）入队。 |
| **`q.pop()`** | 无 | 右端元素 | $O(1)$ | 右端出队并返回；空队列报 `IndexError`。 |
| **`q.popleft()`** | 无 | 左端元素 | $O(1)$ | 左端出队并返回（BFS 标准出队操作）。 |
| **`q[0]` / `q[-1]`** | 索引 | 元素 | $O(1)$ | 查看队头 / 队尾元素（不删除）。 |
| **`q.extend(iter)` / `q.extendleft(iter)`** | 可迭代对象 | `None` | $O(K)$ | 批量右端/左端追加（⚠️ `extendleft` 会**逆序**逐个压入左端）。 |
| **`q.rotate(k)`** | `k`: 步数 | `None` | $O(|k|)$ | 循环右移 `k` 步（`k < 0` 则左移）。 |
| **`len(q)` / `not q`** | 无 | `int` / `bool` | $O(1)$ | 判空推荐直接写 `while q:`。 |

### ⚠️ 初始化单元素的常见坑
```python
# ❌ 错误：把字符串拆成了 'a', 'b', 'c'，或者把元组 (0, 0) 拆成了 0, 0
q1 = deque("abc")      # deque(['a', 'b', 'c'])
q2 = deque((0, 0))     # deque([0, 0]) 💥

# ✅ 正确：放单个起点对象时，外面套一层方括号 []
q1 = deque(["abc"])    # deque(['abc'])
q2 = deque([(0, 0)])   # deque([(0, 0)])
```

---

## 2️⃣ 刷题高频模板 (LeetCode Patterns)

### 场景 A：标准分层 BFS（二叉树层序遍历 / 最短路）
```python
from collections import deque

def levelOrder(root):
    if not root:
        return []
    q = deque([root])
    ans = []
    while q:
        level = []
        for _ in range(len(q)):  # 锁定当前层节点数
            node = q.popleft()
            level.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        ans.append(level)
    return ans
```

### 场景 B：单调队列（LeetCode 239 滑动窗口最大值）
队列里存**下标**，保持对应值严格单调递减，队头永远是当前窗口最大值：
```python
from collections import deque

def maxSlidingWindow(nums, k):
    q = deque()  # 存下标
    ans = []
    for i, x in enumerate(nums):
        # 1. 入队前：队尾比当前小的都没用了，全部弹出
        while q and nums[q[-1]] <= x:
            q.pop()
        q.append(i)
        # 2. 出队：队头滑出窗口左边界
        if q[0] <= i - k:
            q.popleft()
        # 3. 记录答案（窗口形成后）
        if i >= k - 1:
            ans.append(nums[q[0]])
    return ans
```

### 场景 C：0-1 BFS（边权只有 0 和 1 的最短路）
- 遇到边权为 `0` 的邻居：`q.appendleft(nxt)`（优先扩展）
- 遇到边权为 `1` 的邻居：`q.append(nxt)`（正常排队）

---

### 💡 核心总结
1. **队列唯一解**：刷题写 BFS 永远用 `from collections import deque`，绝不用 `list.pop(0)` 或 `queue.Queue`。
2. **初始传列表**：放入单个起点（节点、字符串、坐标元组）时务必写 `deque([start])`。
3. **单调队列**：左端 `popleft()` 淘汰过期元素，右端 `pop()` 维护单调性。

**一句话口诀**：
> “队列刷题 deque 强，左右出入 O(1) 爽；
> 单个起点套方框，分层 BFS 锁当前长；
> 单调队列存下标，0-1 最短左右装。”
