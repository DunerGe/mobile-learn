# Python 基础学习文档

> 面向零基础初学者的 Python 入门指南。建议边看边敲代码，每学完一章就动手实践。

---

## 目录

1. [认识 Python 与运行环境](#1-认识-python-与运行环境)
2. [变量与基本数据类型](#2-变量与基本数据类型)
3. [运算符](#3-运算符)
4. [字符串](#4-字符串)
5. [列表、元组、字典、集合](#5-列表元组字典集合)
6. [流程控制](#6-流程控制)
7. [函数](#7-函数)
8. [模块与包](#8-模块与包)
9. [文件读写](#9-文件读写)
10. [异常处理](#10-异常处理)
11. [面向对象基础](#11-面向对象基础)
12. [常用标准库](#12-常用标准库)
13. [编程习惯与学习建议](#13-编程习惯与学习建议)
14. [练习题库](#14-练习题库)

---

## 1. 认识 Python 与运行环境

### 1.1 Python 是什么

Python 是一门**解释型、面向对象、动态类型**的高级编程语言，以语法简洁、可读性强著称，广泛用于数据分析、人工智能、Web 开发、自动化脚本等领域。

### 1.2 安装与验证

1. 到官网 <https://www.python.org> 下载安装包（推荐 3.10 以上版本）。
2. 安装时勾选 **Add Python to PATH**。
3. 打开终端（Windows 用 CMD/PowerShell，macOS/Linux 用 Terminal），输入：

```bash
python --version
# 或 macOS / Linux
python3 --version
```

看到类似 `Python 3.12.x` 即安装成功。

### 1.3 两种运行方式

**方式一：交互式（REPL）**——输入 `python` 回车，进入逐行执行模式，适合做小实验。

```text
>>> 1 + 2
3
>>> print("Hello, Python")
Hello, Python
```

**方式二：脚本文件**——新建 `hello.py`，写入代码后运行：

```python
# hello.py
print("Hello, Python!")
```

```bash
python hello.py
```

### 1.4 第一个程序与注释

```python
# 这是单行注释，Python 会忽略它
print("Hello, World!")   # 打印文本

"""
这是多行注释（本质是字符串），
常用于函数或模块的说明文档。
"""
```

**缩进**是 Python 的语法核心：用 4 个空格表示代码块，**混用 Tab 和空格会报错**。

---

## 2. 变量与基本数据类型

### 2.1 变量

变量不需要声明类型，直接赋值即可创建，名字遵循「字母/数字/下划线，不能以数字开头，区分大小写」。

```python
name = "小明"          # 字符串
age = 18               # 整数
height = 1.75          # 浮点数
is_student = True      # 布尔值

print(name, age, height, is_student)
```

### 2.2 四种基础类型

| 类型 | 关键字 | 示例 | 说明 |
|------|--------|------|------|
| 整数 | `int` | `10`, `-3`, `0` | 任意精度 |
| 浮点数 | `float` | `3.14`, `1e-5` | 小数，注意精度问题 |
| 字符串 | `str` | `"abc"`, `'xyz'` | 单双引号均可 |
| 布尔值 | `bool` | `True`, `False` | 首字母大写 |

```python
print(type(10))        # <class 'int'>
print(type(3.14))      # <class 'float'>
print(type("hello"))   # <class 'str'>
print(type(True))      # <class 'bool'>
```

### 2.3 类型转换

```python
print(int("42"))       # 字符串 -> 整数：42
print(float("3.14"))   # 字符串 -> 浮点数：3.14
print(str(100))        # 整数 -> 字符串："100"
print(bool(0))         # 0 -> False
print(bool(""))        # 空字符串 -> False
print(bool("abc"))     # 非空字符串 -> True
```

> 注意：`int("abc")` 会报错，因为内容不是数字。转换前要确保数据合法。

### 2.4 输入与输出

```python
username = input("请输入你的名字：")   # input 返回的都是字符串
print(f"你好，{username}！")           # f-string 格式化输出
```

---

## 3. 运算符

### 3.1 算术运算符

```python
print(7 + 3)    # 10
print(7 - 3)    # 4
print(7 * 3)    # 21
print(7 / 3)    # 2.3333...  除法结果总是浮点数
print(7 // 3)   # 2          整除（向下取整）
print(7 % 3)    # 1          取余
print(2 ** 10)  # 1024       幂运算
```

### 3.2 比较与逻辑运算符

```python
print(5 > 3)          # True
print(5 == 5)         # True（相等用 ==，赋值用 =）
print(5 != 3)         # True

# 逻辑运算符：and / or / not
print(True and False) # False
print(True or False)  # True
print(not True)       # False
```

### 3.3 赋值运算符

```python
x = 10
x += 5    # 等价于 x = x + 5
x -= 3    # x = x - 3
x *= 2    # x = x * 2
x /= 4    # x = x / 4
print(x)
```

### 3.4 成员与身份运算

```python
print("a" in "abc")       # True   成员判断
print(1 not in [2, 3])    # True
print(x is None)          # False  身份判断
```

---

## 4. 字符串

### 4.1 定义与拼接

```python
s1 = "Hello"
s2 = 'World'
print(s1 + " " + s2)     # 拼接
print("Ha" * 3)          # 重复：HaHaHa
```

### 4.2 索引与切片

字符串索引从 `0` 开始，负数表示倒数。

```python
s = "Python"
print(s[0])      # P
print(s[-1])     # n
print(s[1:4])    # yth    左闭右开 [1, 4)
print(s[:3])     # Pyt    从头到索引 3（不含）
print(s[3:])     # hon    从索引 3 到结尾
print(s[::-1])   # nohtyP 反转字符串
```

### 4.3 常用方法

```python
text = "  Hello, Python  "
print(text.strip())            # 去除首尾空白
print(text.upper())            # 转大写
print(text.lower())            # 转小写
print("hello".replace("l", "L"))  # heLLo
print("a,b,c".split(","))      # ['a', 'b', 'c']
print("-".join(["a", "b", "c"]))  # a-b-c
print("abc".startswith("a"))   # True
print("abc".find("b"))         # 1（找不到返回 -1）
print("abc".isdigit())         # False
```

### 4.4 格式化：f-string（推荐）

```python
name = "小明"
score = 95.5
print(f"{name} 的分数是 {score:.1f}")   # 小明 的分数是 95.5
```

---

## 5. 列表、元组、字典、集合

### 5.1 列表 list（有序、可变）

```python
fruits = ["苹果", "香蕉", "橙子"]

print(fruits[0])          # 苹果
fruits.append("葡萄")     # 末尾添加
fruits.insert(1, "梨")    # 指定位置插入
fruits.remove("香蕉")     # 删除指定元素
last = fruits.pop()       # 弹出末尾元素
print(len(fruits))        # 长度
print(fruits)             # 查看结果
print("苹果" in fruits)   # 成员判断
```

**遍历列表：**

```python
for i, fruit in enumerate(fruits):
    print(i, fruit)
```

**列表推导式（重点）：**

```python
squares = [n * n for n in range(1, 6)]
print(squares)            # [1, 4, 9, 16, 25]

evens = [n for n in range(10) if n % 2 == 0]
print(evens)              # [0, 2, 4, 6, 8]
```

### 5.2 元组 tuple（有序、不可变）

```python
point = (3, 5)
x, y = point              # 解包
print(x, y)               # 3 5
# point[0] = 10           # 报错：元组不可修改
```

### 5.3 字典 dict（键值对）

```python
student = {"name": "小明", "age": 18, "score": 95}

print(student["name"])          # 小明
student["age"] = 19             # 修改
student["city"] = "北京"        # 新增
print(student.get("gender", "未知"))  # 安全取值，键不存在返回默认值

for key, value in student.items():
    print(key, "=", value)

print(student.keys())           # 所有键
print(student.values())         # 所有值
```

### 5.4 集合 set（无序、去重）

```python
nums = {1, 2, 2, 3, 3}
print(nums)                     # {1, 2, 3}  自动去重

a = {1, 2, 3}
b = {2, 3, 4}
print(a & b)                    # 交集 {2, 3}
print(a | b)                    # 并集 {1, 2, 3, 4}
print(a - b)                    # 差集 {1}
```

### 5.5 四大容器对比

| 容器 | 有序 | 可变 | 元素可重复 | 典型用途 |
|------|------|------|-----------|---------|
| list | ✅ | ✅ | ✅ | 存储序列数据 |
| tuple | ✅ | ❌ | ✅ | 固定结构的数据 |
| dict | ✅(3.7+) | ✅ | 键不可重复 | 键值映射 |
| set | ❌ | ✅ | ❌ | 去重、集合运算 |

---

## 6. 流程控制

### 6.1 条件判断 if

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

### 6.2 for 循环

```python
# 遍历 range
for i in range(5):        # 0,1,2,3,4
    print(i)

# 遍历字符串
for ch in "hi":
    print(ch)

# 遍历列表并累加
total = 0
for n in [1, 2, 3, 4]:
    total += n
print(total)              # 10
```

**break 与 continue：**

```python
for i in range(10):
    if i == 3:
        continue   # 跳过本次循环
    if i == 6:
        break      # 结束整个循环
    print(i)       # 输出 0 1 2 4 5
```

### 6.3 while 循环

```python
count = 0
while count < 3:
    print("count =", count)
    count += 1
```

### 6.4 其他控制语句

```python
# 三元表达式
age = 20
status = "成年" if age >= 18 else "未成年"
print(status)

# for-else：循环正常结束（未被 break）时执行 else
for n in [2, 4, 6]:
    if n % 2 != 0:
        break
else:
    print("全是偶数")
```

---

## 7. 函数

### 7.1 定义与调用

```python
def greet(name):
    """向指定的人问好"""
    return f"你好，{name}！"

msg = greet("小明")
print(msg)          # 你好，小明！
```

### 7.2 默认参数与关键字参数

```python
def add(a, b=10):
    return a + b

print(add(5))            # 15   使用默认 b=10
print(add(5, 20))        # 25
print(add(b=1, a=2))     # 3    关键字参数
```

### 7.3 可变参数

```python
def sum_all(*args):
    """接收任意多个数字求和"""
    return sum(args)

print(sum_all(1, 2, 3))      # 6

def show(**kwargs):
    """接收任意多个关键字参数"""
    for k, v in kwargs.items():
        print(k, "=", v)

show(name="小明", age=18)
```

### 7.4 变量作用域

```python
x = 10                 # 全局变量

def func():
    global x           # 声明使用全局变量
    x = 20

func()
print(x)               # 20
```

> 一般建议**少用 global**，优先通过参数传入、返回值传出。

### 7.5 lambda 匿名函数

```python
square = lambda x: x * x
print(square(5))                       # 25

nums = [3, 1, 2]
nums.sort(key=lambda n: n)            # 常用于排序的 key
print(nums)                            # [1, 2, 3]
```

---

## 8. 模块与包

### 8.1 导入模块

```python
import math
print(math.sqrt(16))          # 4.0

from math import pi
print(pi)                     # 3.14159...

import math as m
print(m.floor(3.7))           # 3
```

### 8.2 自定义模块

新建 `myutils.py`：

```python
def double(n):
    return n * 2
```

在另一个文件中：

```python
from myutils import double
print(double(8))              # 16
```

### 8.3 包（分包管理）

```
myproject/
├── main.py
└── utils/
    ├── __init__.py
    └── tools.py
```

`__init__.py` 可以是空文件，用于标识目录为包。

### 8.4 `if __name__ == "__main__"`

```python
def run():
    print("执行主逻辑")

if __name__ == "__main__":
    run()
```

含义：只有**直接运行该文件**时才执行 `run()`；被别的文件 `import` 时不执行。

---

## 9. 文件读写

### 9.1 读取文件

```python
# with 会自动关闭文件，推荐
with open("data.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

### 9.2 写入文件

```python
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")
```

### 9.3 模式说明

| 模式 | 含义 |
|------|------|
| `"r"` | 只读（默认），文件不存在会报错 |
| `"w"` | 写入，会清空原内容 |
| `"a"` | 追加，不清空原内容 |
| `"rb"` / `"wb"` | 二进制读写（图片、视频等） |

---

## 10. 异常处理

### 10.1 基本结构

```python
try:
    num = int(input("请输入整数："))
    print(10 / num)
except ValueError:
    print("输入的不是有效整数！")
except ZeroDivisionError:
    print("不能除以 0！")
else:
    print("没有异常时执行")
finally:
    print("无论是否异常都会执行")
```

### 10.2 捕获通用异常

```python
try:
    risky()
except Exception as e:
    print("出错了：", e)
```

### 10.3 抛出异常

```python
def set_age(age):
    if age < 0:
        raise ValueError("年龄不能为负数")
    print("年龄设为", age)

try:
    set_age(-1)
except ValueError as e:
    print(e)
```

---

## 11. 面向对象基础

### 11.1 类与对象

```python
class Person:
    species = "人类"              # 类属性，所有实例共享

    def __init__(self, name, age):  # 构造函数
        self.name = name            # 实例属性
        self.age = age

    def greet(self):                # 方法
        return f"我是 {self.name}，今年 {self.age} 岁"

    def __str__(self):              # print 时展示的内容
        return f"Person({self.name}, {self.age})"

p = Person("小明", 18)              # 创建对象
print(p.greet())                    # 我是 小明，今年 18 岁
print(p.species)                    # 人类
print(p)                            # Person(小明, 18)
```

### 11.2 继承

```python
class Student(Person):
    def __init__(self, name, age, school):
        super().__init__(name, age)  # 调用父类构造方法
        self.school = school

    def greet(self):                 # 重写方法
        return super().greet() + f"，就读于 {self.school}"

s = Student("小红", 17, "第一中学")
print(s.greet())                     # 我是 小红，今年 17 岁，就读于 第一中学
```

### 11.3 私有属性

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance     # 双下划线开头：约定为私有属性

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def get_balance(self):
        return self.__balance

acct = Account(100)
acct.deposit(50)
print(acct.get_balance())            # 150
# print(acct.__balance)              # 报错：无法直接访问
```

---

## 12. 常用标准库

```python
# math：数学函数
import math
print(math.pi)              # 3.1415...
print(math.ceil(2.1))       # 3

# random：随机数
import random
print(random.randint(1, 10))    # 1~10 随机整数
print(random.choice(["a", "b", "c"]))

# datetime：日期时间
from datetime import datetime, timedelta
now = datetime.now()
print(now)
print(now + timedelta(days=7))  # 7 天后

# os / pathlib：路径操作
from pathlib import Path
p = Path("data.txt")
print(p.exists())              # 是否存在
print(p.suffix)                # .txt

# json：数据序列化
import json
data = {"name": "小明", "age": 18}
text = json.dumps(data, ensure_ascii=False)   # 字典 -> JSON 字符串
obj = json.loads(text)                        # JSON 字符串 -> 字典
print(text, obj)
```

---

## 13. 编程习惯与学习建议

### 13.1 命名与风格

- 变量/函数：`snake_case`（如 `user_name`、`get_total`）
- 类名：`PascalCase`（如 `UserManager`）
- 常量：`UPPER_CASE`（如 `MAX_SIZE`）
- 常量函数、变量保持语义清晰，避免 `a`、`b`、`x1` 这类无意义命名。

### 13.2 推荐工具

- 编辑器：**VS Code**（安装 Python 扩展）或 **PyCharm**。
- 格式化与检查：`black`（格式化）、`ruff`（静态检查）。
- 调试：在 VS Code 中打断点、单步执行，比满屏 `print` 更高效。

### 13.3 学习路线

1. **基础语法**：变量、运算、条件、循环、函数（本文件第 1~7 章）。
2. **容器与文件**：列表 / 字典 / 文件读写 / 异常。
3. **面向对象**：类、继承、封装。
4. **标准库与第三方库**：`json`、`datetime`、`requests`、`pandas` 等。
5. **项目实践**：命令行小工具 → 爬虫/数据统计 → Web 应用。

### 13.4 三条避坑提醒

1. **缩进错误**是最常见的新手错误，统一使用 4 个空格。
2. **整数除法 `/` 返回浮点数**，要整除用 `//`。
3. **可变对象默认参数陷阱**：

```python
# 错误写法：默认列表会被所有调用共享
def bad(item, box=[]):
    box.append(item)
    return box

# 正确写法
def good(item, box=None):
    if box is None:
        box = []
    box.append(item)
    return box
```

---

## 14. 练习题库

建议独立完成后再看参考答案。

### 练习 1：温度转换

输入摄氏温度，输出华氏温度。公式：`F = C * 9 / 5 + 32`。

```python
c = float(input("请输入摄氏温度："))
print(f"华氏温度为：{c * 9 / 5 + 32:.1f}")
```

### 练习 2：判断奇偶

判断一个整数是奇数还是偶数。

```python
n = int(input("请输入整数："))
print("偶数" if n % 2 == 0 else "奇数")
```

### 练习 3：求 1 到 100 的和

```python
print(sum(range(1, 101)))    # 5050
```

### 练习 4：统计单词出现次数

给定一句话，统计每个单词出现的次数。

```python
sentence = "the cat and the dog and the bird"
counts = {}
for word in sentence.split():
    counts[word] = counts.get(word, 0) + 1
print(counts)   # {'the': 3, 'cat': 1, 'and': 2, 'dog': 1, 'bird': 1}
```

### 练习 5：筛选闰年

输出 2000 到 2025 年之间的所有闰年（能被 4 整除且不能被 100 整除，或能被 400 整除）。

```python
leaps = [
    y for y in range(2000, 2026)
    if (y % 4 == 0 and y % 100 != 0) or y % 400 == 0
]
print(leaps)
```

### 练习 6：用类实现银行账户

实现存款、取款（余额不足时报错），并打印余额。

```python
class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("余额不足")
        self.balance -= amount

    def __str__(self):
        return f"当前余额：{self.balance}"

acct = BankAccount(100)
acct.deposit(50)
acct.withdraw(30)
print(acct)        # 当前余额：120
```

---

## 附录：速查表

| 场景 | 代码 |
|------|------|
| 打印 | `print("hi")` |
| 输入 | `s = input("提示：")` |
| 类型转换 | `int(s)` / `float(s)` / `str(n)` |
| 条件 | `if x > 0: ... elif ...: ... else: ...` |
| 循环 | `for i in range(n):` / `while cond:` |
| 函数 | `def f(a, b=1): return a + b` |
| 列表推导 | `[x*x for x in nums if x > 0]` |
| 字典取值 | `d.get("key", 默认值)` |
| 字符串格式化 | `f"{name} {score:.1f}"` |
| 文件读写 | `with open("a.txt", "w", encoding="utf-8") as f:` |
| 异常捕获 | `try: ... except Exception as e: ...` |
| 类定义 | `class A: def __init__(self, x): self.x = x` |
| 导入模块 | `import math` / `from math import sqrt` |
| 启动主逻辑 | `if __name__ == "__main__":` |

---

祝你学习顺利！遇到问题善用 `help(函数名)` 和官方文档 <https://docs.python.org/zh-cn/3/>。
