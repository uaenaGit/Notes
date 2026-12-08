---
created: 2026-12-08T16:45
updated: 2026-12-08T16:45
---
这是一份为您精心整理的 **Python `str` 全方位方法详解**（对应 C++ `std::string`）。

与 C++ 中可原地修改的 `std::string` 不同，Python 的 `str` 是**不可变对象（Immutable）**。理解这一点是避免刷题超时（TLE）的关键。

这份指南面向 **LeetCode Python 3 环境**，**重点补充了不可变性带来的拼接陷阱、常用查找/判断/切分方法、ASCII 转换以及高频字符串刷题模板**。

---

# 📚 Python `str` 完全指南 (Python 3)

### 📌 前置准备
```python
# str 是内置类型，无需导入
# 常用辅助：
import string  # string.ascii_lowercase ('a'..'z'), string.digits ('0'..'9')
```

> **核心特性速览**：
> 1. **不可变性**：不能执行 `s[0] = 'a'`；任何修改都会创建新字符串。
> 2. **高效拼接**：循环里不要用 `s += ch`（可能退化为 $O(N^2)$），应先放入 `list` 再 `"".join(res)`（严格 $O(N)$）。
> 3. **天然可哈希**：可以直接作为 `dict` 的键或存入 `set`（无需转换）。
> 4. **切片极强**：`s[::-1]` 一行反转，`s[l:r]` 提取子串。
> 5. **字符即长度为 1 的字符串**：Python 没有单独的 `char` 类型，ASCII 转换靠 `ord()` 和 `chr()`。

---

## 1️⃣ 拼接、修改与转换 (Joining & Conversion)

| 方法/操作 | 参数详解 | 返回值 | 复杂度 | 功能说明 |
| :--- | :--- | :--- | :---: | :--- |
| **`sep.join(iterable)`** | `iterable`: 字符串序列 | `str` | $O(N)$ | **最推荐的拼接方式**，用 `sep` 连接所有元素。 |
| **`list(s)`** | `s`: 字符串 | `list[str]` | $O(N)$ | 转成字符列表，方便按索引原地修改，最后再 `"".join()`。 |
| **`s.replace(old, new[, count])`** | 替换子串，可选次数 | `str` | $O(N)$ | 返回替换后的新字符串（不修改原串）。 |
| **`s.split(sep=None, maxsplit=-1)`** | `sep`: 分隔符 | `list[str]` | $O(N)$ | 不传 `sep` 时按**任意连续空白**切分，且自动去掉首尾空格！ |
| **`s.strip([chars])`** | 去除字符集 | `str` | $O(N)$ | 去除首尾空白或指定字符；另有 `lstrip()` / `rstrip()`。 |
| **`s.lower()` / `s.upper()`** | 无 | `str` | $O(N)$ | 全转小写 / 全转大写。 |
| **`ord(c)` / `chr(code)`** | 单个字符 / ASCII 码 | `int` / `str` | $O(1)$ | 字符与 ASCII 互转，如 `ord('a') == 97`，`ord(c) - ord('a')` 映射到 `0~25`。 |

### 💻 代码示例：反转单词（对比 `split()` 与 `split(' ')`）
```python
s = "  hello   world  "

# ✅ 不传参：自动忽略首尾空格和连续多个空格
words = s.split()            # ['hello', 'world']
ans = " ".join(words[::-1])  # "world hello"

# ⚠️ 传 ' '：会保留空字符串！
print(s.split(' '))          # ['', '', 'hello', '', '', 'world', '', '']
```

---

## 2️⃣ 查找、统计与前缀/后缀判断 (Search & Match)

| 方法 | 参数详解 | 返回值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **`sub in s`** | `sub`: 子串 | `bool` | 判断是否包含子串（底层高度优化，极快）。 |
| **`s.find(sub[, l[, r]])`** | 子串及查找范围 | `int` | 返回首次出现下标，**找不到返回 `-1`**（推荐，不抛异常）。 |
| **`s.rfind(sub[, l[, r]])`** | 子串及范围 | `int` | 从右往左找最后一次出现的位置，找不到返回 `-1`。 |
| **`s.count(sub[, l[, r]])`** | 子串及范围 | `int` | 统计不重叠出现次数。 |
| **`s.startswith(prefix[, l[, r]])`** | 前缀（可传元组） | `bool` | 判断是否以某前缀开头，如 `s.startswith(("http", "https"))`。 |
| **`s.endswith(suffix[, l[, r]])`** | 后缀（可传元组） | `bool` | 判断是否以某后缀结尾。 |

---

## 3️⃣ 字符类型判断 (Character Checks)

刷题处理回文串、解析表达式、字符串模拟时极其常用：

| 方法 | 说明 | 示例 |
| :--- | :--- | :--- |
| **`s.isdigit()`** | 是否全为数字字符 | `"123".isdigit() == True` |
| **`s.isalpha()`** | 是否全为字母 | `"abc".isalpha() == True` |
| **`s.isalnum()`** | 是否全为字母或数字 | 验证回文串过滤标点神器 |
| **`s.islower()` / `s.isupper()`** | 是否全小写 / 全大写 | `"a".islower() == True` |
| **`s.isspace()`** | 是否全为空白字符 | `" \t\n".isspace() == True` |

### 💻 代码示例：验证回文串（一行写法 vs 双指针）
```python
def isPalindrome(s: str) -> bool:
    t = [ch.lower() for ch in s if ch.isalnum()]
    return t == t[::-1]
```

---

## 4️⃣ 进制转换与数字互转 (Base Conversion)

| 写法 | 功能 | 示例 |
| :--- | :--- | :--- |
| **`int(s, base)`** | 任意进制字符串转十进制整数 | `int("1010", 2) == 10`，`int("ff", 16) == 255` |
| **`bin(x)[2:]`** | 十进制转二进制字符串（去掉 `0b`） | `bin(10)[2:] == "1010"` |
| **`oct(x)[2:]` / `hex(x)[2:]`** | 转八进制 / 十六进制 | `hex(255)[2:] == "ff"` |
| **`f"{x:08b}"`** | 固定宽度补零二进制 | `f"{5:08b}" == "00000101"` |
| **`s.zfill(width)`** | 左侧补 `'0'` 到指定宽度 | `"42".zfill(5) == "00042"` |

---

## 5️⃣ 刷题高频技巧 (LeetCode Patterns)

### 技巧 A：需要频繁修改字符时，先转 `list`
```python
def reverseString(s: str) -> str:
    arr = list(s)
    l, r = 0, len(arr) - 1
    while l < r:
        arr[l], arr[r] = arr[r], arr[l]
        l += 1
        r -= 1
    return "".join(arr)
```

### 技巧 B：字母异位词分组（排序作 Key 或 26 维元组作 Key）
```python
from collections import defaultdict

def groupAnagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        # sorted(s) 返回 list，不能直接作 dict key，需转 tuple 或 "".join
        key = "".join(sorted(s))
        groups[key].append(s)
    return list(groups.values())
```

### 技巧 C：ASCII 映射替代哈希表（常数更小）
```python
cnt = [0] * 26
for ch in "leetcode":
    cnt[ord(ch) - ord('a')] += 1
```

---

### 💡 核心总结
1. **不可变是第一准则**：修改字符用 `list(s)` + `"".join(arr)`，构建结果用 `res.append()` + `"".join(res)`。
2. **空白切分**优先用 `s.split()`（不带参数），自动处理多余空格。
3. **字符算术**别忘了 `ord(c) - ord('a')` 和 `chr(ord('a') + i)`。
4. **排序字符串**：`"".join(sorted(s))`（`str` 没有 `.sort()` 方法）。

**一句话口诀**：
> “字符串它不可变，循环拼接列表建；
> 最后 join 一次连，切分去空 split 简；
> 字符数字互转换，ord 和 chr 记心间。”
