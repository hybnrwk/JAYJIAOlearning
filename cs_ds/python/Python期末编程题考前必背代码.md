# Python 期末编程题考前必背代码

结合老师划的重点、模拟卷的五道编程题、课件例题和我们刚才出的 20 道练习题，我建议你最后按照**题型**复习。

你已经有 C++ 和数据结构基础，现在最需要巩固的是 Python 特有的语法、常用函数以及各种数据处理方法，确保考试时知道思路就能直接写出代码。

按照模拟卷的结构，可以把编程题归纳成以下五大类。

| 题型 | 核心内容 | 对应练习题 | 重要程度 |
|---|---|---|---|
| 第一类 | 分支、循环、函数、递归 | 1、6、11、16、19 | ★★★★★ |
| 第二类 | 字符串、四种数据结构、推导式 | 2、7、12、13、17 | ★★★★★ |
| 第三类 | 文件读写、CSV、异常处理 | 3、8、13、18 | ★★★★★ |
| 第四类 | 类、对象、继承、多态 | 4、9、14 | ★★★★★ |
| 第五类 | NumPy、Pandas、Matplotlib | 5、10、15、20 | ★★★★★ |

下面用 **🔥 表示建议能够直接默写的代码**，⭐ 表示至少要熟悉用法的代码。

---

# 一、基础语法与常用函数

## 1. 🔥 输入与类型转换

```python
a = int(input())           # 输入整数
b = float(input())         # 输入浮点数
s = input()                # 输入字符串
```

注意，`input()` 默认返回字符串。

### 一行输入多个数字

假设输入：

```text
10 20 30
```

```python
a, b, c = map(int, input().split())
```

如果不知道有多少个数字，需要转换为列表：

```python
nums = list(map(int, input().split()))
```

也可以用列表推导式：

```python
nums = [int(x) for x in input().split()]
```

如果输入以逗号分隔：

```python
nums = list(map(int, input().split(',')))
```

### 类型转换速查

| 代码 | 作用 |
|---|---|
| `int(x)` | 转换为整数 |
| `float(x)` | 转换为浮点数 |
| `str(x)` | 转换为字符串 |
| `list(x)` | 转换为列表 |
| `tuple(x)` | 转换为元组 |
| `set(x)` | 转换为集合，同时去重 |
| `dict(x)` | 将键值对序列等转换为字典 |

特别注意：

```python
int(3.9)          # 3
int(-3.9)         # -3
int('3.9')        # 报错
int(float('3.9')) # 3
```

---

## 2. 🔥 格式化输出

老师课件中的 `format()` 和我们练习时常用的 f-string 都要会看，自己写代码推荐用 f-string。

```python
name = '张三'
score = 85.678
```

### 保留两位小数

```python
print(f'{name}的成绩为{score:.2f}')
```

或者：

```python
print('{}的成绩为{:.2f}'.format(name, score))
```

输出：

```text
张三的成绩为85.68
```

### 常用格式

| 代码 | 效果 |
|---|---|
| `f'{x:.2f}'` | 保留两位小数 |
| `f'{x:.1f}'` | 保留一位小数 |
| `f'{x:.2%}'` | 转换为百分数并保留两位小数 |
| `f'{x:>5}'` | 右对齐，宽度为 5 |
| `f'{x:<5}'` | 左对齐，宽度为 5 |
| `f'{x:^5}'` | 居中，宽度为 5 |
| `f'{x:03d}'` | 整数不足三位时前面补零 |

### print 的两个重要参数

```python
print(1, 2, 3, sep=',')
```

输出：

```text
1,2,3
```

```python
for i in range(5):
    print(i, end=' ')
```

输出：

```text
0 1 2 3 4
```

- `sep` 控制同一次打印的多个对象之间的分隔符。
- `end` 控制这次打印结束后输出什么，默认是换行符 `\n`。

**易错点：`round()` 和格式化输出的区别。**

```python
round(3.1, 2)       # 数值 3.1
f'{3.1:.2f}'        # 字符串 '3.10'
```

题目要求输出保留两位小数时，优先使用格式化输出。

---

## 3. 🔥 常用内置函数与运算符

老师专门提到常用函数需要自己记住。

```python
a = [3, 5, 2, 8, 4]

len(a)          # 5
max(a)          # 8
min(a)          # 2
sum(a)          # 22
sum(a) / len(a) # 平均值

abs(-5)         # 5
round(3.14159, 2)  # 3.14
pow(2, 3)       # 8
```

### 数学运算

```python
17 / 5      # 3.4
17 // 5     # 3
17 % 5      # 2
2 ** 3      # 8
16 ** 0.5   # 4.0
```

### 提取数字各位

这是枚举题非常常见的操作。

```python
n = 153

a = n // 100       # 百位
b = n // 10 % 10   # 十位
c = n % 10         # 个位
```

应用到水仙花数：

```python
for n in range(100, 1000):
    a = n // 100
    b = n // 10 % 10
    c = n % 10

    if a ** 3 + b ** 3 + c ** 3 == n:
        print(n)
```

---

# 二、第一类大题：循环、分支与函数

对应模拟卷第一题。这类题通常难度不大，但容易在循环范围、缩进和边界条件上丢分。

## 1. 🔥 range 的各种用法

```python
range(5)          # 0,1,2,3,4
range(1, 6)       # 1,2,3,4,5
range(1, 10, 2)   # 1,3,5,7,9
range(5, 0, -1)   # 5,4,3,2,1
```

记住**左闭右开**。

```python
for i in range(1, n + 1):
    print(i)
```

遍历列表有三种常用方式。

```python
a = [10, 20, 30]

# 直接遍历元素
for x in a:
    print(x)

# 遍历下标
for i in range(len(a)):
    print(i, a[i])

# 同时获得下标和元素
for i, x in enumerate(a):
    print(i, x)
```

需要从第 1 名开始编号：

```python
for i, x in enumerate(a, start=1):
    print(i, x)
```

---

## 2. 🔥 条件判断与分段函数

成绩分档、计费、计算税费、打折等题目，本质上都属于分段函数。

```python
def grade(score):
    if score >= 85:
        return '优秀'
    elif score >= 75:
        return '良好'
    elif score >= 60:
        return '及格'
    else:
        return '不及格'

print(grade(80))
```

如果题目是分段计算费用，也可以按照相同结构写：

```python
def cost(x):
    if x <= 10:
        return x * 2
    elif x <= 20:
        return 20 + (x - 10) * 3
    else:
        return 50 + (x - 20) * 4
```

注意区分题目要求的是全部数量按同一档计费，还是不同区间分别计费。

---

## 3. 🔥 双重循环与图形打印

### 模拟卷原题：九九乘法表

这段建议直接默写。

```python
def multiplication_table():
    for i in range(1, 10):
        for j in range(1, i + 1):
            print(f'{j}x{i}={j * i}', end='  ')
        print()

multiplication_table()
```

其中：

- 外层循环控制行数。
- 内层循环控制每行打印几个元素。
- `end='  '` 让同一行的内容连续打印。
- 内层循环结束后，用单独的 `print()` 换行。

### 改编：打印星号

```python
n = 5

for i in range(1, n + 1):
    print('*' * i)
```

```text
*
**
***
****
*****
```

等腰三角形：

```python
n = 5

for i in range(1, n + 1):
    print(' ' * (n - i) + '*' * (2 * i - 1))
```

也可以使用课件中的字符串居中方法：

```python
for i in range(1, n + 1):
    print(('*' * (2 * i - 1)).center(2 * n - 1))
```

---

## 4. 🔥 while、break、continue

典型题型是不断输入数字，直到遇到指定数字结束，非法数据跳过。

```python
scores = []

while True:
    x = int(input('请输入成绩：'))

    if x == -1:
        break

    if x < 0 or x > 100:
        continue

    scores.append(x)

if scores:
    print('最高分', max(scores))
    print('最低分', min(scores))
    print(f'平均分{sum(scores) / len(scores):.2f}')
else:
    print('没有有效成绩')
```

| 语句 | 作用 |
|---|---|
| `break` | 结束当前层循环 |
| `continue` | 跳过本轮剩余代码，进入下一轮 |
| `pass` | 什么都不做，常用于占位 |
| `return` | 结束整个函数，返回结果 |

这里有两个容易丢分的地方。

第一，先判断 `x == -1`，再判断非法成绩，否则 `-1` 会被 `continue` 跳过。

第二，求平均值前判断列表是否为空，防止除以零。

---

## 5. 🔥 素数判断与枚举

### 素数判断

```python
def is_prime(n):
    if n < 2:
        return False

    for i in range(2, n):
        if n % i == 0:
            return False

    return True
```

寻找 100 以内的所有素数：

```python
primes = []

for i in range(2, 101):
    if is_prime(i):
        primes.append(i)

print(primes)
```

或者：

```python
primes = [i for i in range(2, 101) if is_prime(i)]
```

**最容易写错的是 `return True` 的位置。** 只有所有可能的因数都检查完，才可以确定它是素数。

### 鸡兔同笼

```python
heads = 35
legs = 94

for chicken in range(heads + 1):
    rabbit = heads - chicken

    if 2 * chicken + 4 * rabbit == legs:
        print(chicken, rabbit)
        break
else:
    print('无解')
```

记住 `for...else` 的使用场景：

- 找到符合条件的结果，执行 `break`。
- 循环正常结束且没有执行 `break`，执行 `else`。

---

## 6. 🔥 函数的各种参数

老师专门强调了函数参数。

### 普通参数、默认参数、关键字参数

```python
def calculate(price, rate=0.9):
    return price * rate

print(calculate(100))             # 90.0
print(calculate(100, 0.8))        # 80.0
print(calculate(rate=0.7, price=100))  # 70.0
```

### 可变位置参数 `*args`

```python
def add(*nums):
    total = 0

    for x in nums:
        total += x

    return total

print(add(1, 2, 3))
print(add(1, 2, 3, 4, 5))
```

`nums` 在函数内部是一个元组。

### 可变关键字参数 `**kwargs`

```python
def show(**info):
    for key, value in info.items():
        print(key, value)

show(name='张三', age=20)
```

`info` 在函数内部是一个字典。

### 返回多个结果

```python
def statistics(a):
    return max(a), min(a), sum(a) / len(a)

x, y, z = statistics([1, 2, 3, 4, 5])
```

需要计算多个指标时非常实用。

---

## 7. 🔥 最简单的递归

老师明确提到要掌握最简单的递归，建议至少能够默写阶乘。

```python
def factorial(n):
    if n == 0:
        return 1

    return n * factorial(n - 1)

print(factorial(5))
```

适用于非负整数。

递归必须有两个部分：

1. 终止条件，防止无限递归。
2. 递归调用，使问题逐渐接近终止条件。

### 改编一：求阶乘之和

```python
def sum_factorials(*nums):
    total = 0

    for n in nums:
        total += factorial(n)

    return total

print(sum_factorials(1, 2, 3, 4))
```

### 改编二：斐波那契数列

```python
def fib(n):
    if n == 0 or n == 1:
        return n

    return fib(n - 1) + fib(n - 2)
```

掌握这种基础递归结构基本就够了。

---

# 三、第二类大题：字符串与四种数据结构

这一部分是 Python 特有的语法集中区，也是我认为你考前最应该多看几遍的地方。

## 1. 🔥 字符串常用方法

假设：

```python
s = '  Hello Python  '
```

| 代码 | 作用 |
|---|---|
| `s.strip()` | 去除首尾空白 |
| `s.lower()` | 转小写 |
| `s.upper()` | 转大写 |
| `s.split()` | 按空白分割为列表 |
| `s.split(',')` | 按逗号分割 |
| `s.replace('a', 'b')` | 替换字符 |
| `s.replace(' ', '')` | 删除普通空格 |
| `s.count('o')` | 统计出现次数 |
| `s.find('Python')` | 返回首次出现位置，找不到返回 -1 |
| `s.startswith('Hello')` | 判断是否以指定字符串开头 |
| `s.endswith('.txt')` | 判断是否以指定字符串结尾 |
| `s.isdigit()` | 是否全部为数字字符 |
| `s.isalpha()` | 是否全部为字母字符 |
| `s[::-1]` | 字符串反转 |

字符串不可变，因此修改后一般需要重新赋值。

```python
s = s.strip()
s = s.lower()
s = s.replace(',', '')
```

### split 与 join 必须掌握

```python
s = 'apple banana orange'

a = s.split()
print(a)
```

```python
['apple', 'banana', 'orange']
```

再拼接：

```python
s = ','.join(a)
print(s)
```

```text
apple,banana,orange
```

删除所有空白字符：

```python
s = ''.join(s.split())
```

### 经典题型：判断回文

```python
def is_palindrome(s):
    s = s.lower()
    s = s.replace(',', '').replace('.', '')
    s = ''.join(s.split())

    return s == s[::-1]

print(is_palindrome('Madam'))
```

---

## 2. 🔥 列表的增删改查

```python
a = [10, 20, 30, 40]
```

| 操作 | 代码 | 作用 |
|---|---|---|
| 增 | `a.append(50)` | 末尾增加一个元素 |
| 增 | `a.extend([50, 60])` | 末尾增加多个元素 |
| 增 | `a.insert(1, 100)` | 在指定位置插入 |
| 删 | `a.remove(20)` | 删除第一个值为 20 的元素 |
| 删 | `a.pop()` | 删除并返回最后一个元素 |
| 删 | `a.pop(1)` | 删除并返回指定下标的元素 |
| 删 | `del a[1]` | 删除指定位置 |
| 改 | `a[0] = 100` | 修改元素 |
| 查 | `20 in a` | 是否存在 |
| 查 | `a.index(20)` | 首次出现的下标 |
| 查 | `a.count(20)` | 出现次数 |

### append 和 extend

```python
a = [1, 2]
a.append([3, 4])

print(a)
# [1, 2, [3, 4]]
```

```python
a = [1, 2]
a.extend([3, 4])

print(a)
# [1, 2, 3, 4]
```

### 删除前判断是否存在

```python
if x in a:
    a.remove(x)
```

防止删除不存在的元素时报错。

---

## 3. 🔥 切片、复制与排序

```python
a = [10, 20, 30, 40, 50]
```

| 代码 | 结果 |
|---|---|
| `a[:3]` | `[10, 20, 30]` |
| `a[1:4]` | `[20, 30, 40]` |
| `a[-2:]` | `[40, 50]` |
| `a[:-1]` | `[10, 20, 30, 40]` |
| `a[::2]` | `[10, 30, 50]` |
| `a[::-1]` | `[50, 40, 30, 20, 10]` |
| `a[:]` | 浅复制整个列表 |

### 列表复制

```python
b = a          # 指向同一个列表
b = a[:]       # 浅复制
b = a.copy()   # 浅复制
```

### 列表排序

```python
a = [3, 1, 5, 2]

a.sort()                  # 原地升序
a.sort(reverse=True)      # 原地降序

b = sorted(a)             # 返回新的升序列表
b = sorted(a, reverse=True)
```

千万不要写：

```python
a = a.sort()
```

因为 `sort()` 返回 `None`。

### 取成绩最高的前三名

```python
scores = [85, 90, 72, 99, 88]

top3 = sorted(scores, reverse=True)[:3]

for rank, score in enumerate(top3, start=1):
    print(rank, score)
```

---

## 4. 🔥 列表推导式与字典推导式

**模拟卷第二题直接考了这个，务必能够默写。**

### 列表推导式

基本结构：

```python
[表达式 for 变量 in 序列 if 条件]
```

生成 1～10 的平方：

```python
a = [x ** 2 for x in range(1, 11)]
```

找出 1～100 中能被 3 整除的数字：

```python
a = [x for x in range(1, 101) if x % 3 == 0]
```

保留偶数的平方：

```python
a = [x ** 2 for x in range(10) if x % 2 == 0]
```

### 字典推导式

基本结构：

```python
{键: 值 for 变量 in 序列 if 条件}
```

模拟卷第二题第一问：

```python
pairs = [('x', 10), ('y', 20), ('z', 30)]

d = {k: v for k, v in pairs}

print(d)
```

模拟卷第二题第二问：

```python
d = {i: i ** 2 for i in range(6) if i ** 2 > 10}

print(d)
```

结果：

```python
{4: 16, 5: 25}
```

### 推导式中两种 if 的区别

只保留符合条件的元素：

```python
a = [x for x in range(10) if x % 2 == 0]
```

每个元素都保留，但根据条件决定结果：

```python
a = ['偶数' if x % 2 == 0 else '奇数'
     for x in range(10)]
```

记忆方法：

- 筛选元素，`if` 放在 `for` 后面。
- 二选一赋值，`if...else` 放在 `for` 前面。

---

## 5. 🔥 字典的基本操作

```python
d = {'张三': 85, '李四': 90}

d['王五'] = 95       # 增加
d['张三'] = 88       # 修改

print(d['张三'])     # 查询
print(d.get('赵六', 0))

del d['李四']        # 删除
```

### 字典遍历

```python
for key in d:
    print(key)
```

```python
for value in d.values():
    print(value)
```

最常用的是同时遍历键和值：

```python
for key, value in d.items():
    print(key, value)
```

### 根据两个列表构造字典

```python
names = ['张三', '李四', '王五']
scores = [85, 90, 95]

d = dict(zip(names, scores))
```

结果：

```python
{'张三': 85, '李四': 90, '王五': 95}
```

### 字典键值交换

```python
d2 = {v: k for k, v in d.items()}
```

注意，原字典中如果存在相同的值，交换之后可能发生键的覆盖。

---

## 6. 🔥🔥 字典统计频率与排序

这是我认为整门课程中最值得背下来的几行代码之一。

题目可能是统计单词、字符、数字、城市、商品出现次数，写法完全相同。

```python
a = ['apple', 'banana', 'apple', 'pear', 'apple']

d = {}

for x in a:
    d[x] = d.get(x, 0) + 1

print(d)
```

结果：

```python
{'apple': 3, 'banana': 1, 'pear': 1}
```

核心代码：

```python
d[x] = d.get(x, 0) + 1
```

它等价于：

```python
if x in d:
    d[x] += 1
else:
    d[x] = 1
```

### 按照出现次数从高到低排序

```python
result = sorted(d.items(),
                key=lambda x: x[1],
                reverse=True)
```

结果：

```python
[('apple', 3), ('banana', 1), ('pear', 1)]
```

为什么是 `x[1]`？

因为 `d.items()` 中每个元素都是一个键值对：

```python
('apple', 3)
```

- `x[0]` 是单词。
- `x[1]` 是出现次数。

因此：

```python
# 按键升序
sorted(d.items(), key=lambda x: x[0])

# 按值升序
sorted(d.items(), key=lambda x: x[1])

# 按值降序
sorted(d.items(), key=lambda x: x[1], reverse=True)
```

取出现次数最多的三个：

```python
top3 = sorted(d.items(),
              key=lambda x: x[1],
              reverse=True)[:3]

for word, count in top3:
    print(word, count)
```

### 改编：按类别累计金额

```python
data = [('水果', 10), ('饮料', 20), ('水果', 15)]

d = {}

for category, money in data:
    d[category] = d.get(category, 0) + money

print(d)
```

统计次数就加 `1`，统计金额就加 `money`，统计成绩就加 `score`。

---

## 7. ⭐ 元组与集合

### 元组

```python
a = (1, 2, 3)
b = (1,)          # 单元素元组

x, y, z = a       # 解包
x, y = y, x       # 交换变量
```

### 集合运算

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

A & B       # 交集
A | B       # 并集
A - B       # 差集
A ^ B       # 对称差集
```

### 去重与不同元素计数

```python
a = [1, 2, 2, 3, 3]

b = list(set(a))
count = len(set(a))
```

集合不保证保留原有顺序。

### 签到类题目

```python
students = {1, 2, 3, 4, 5, 6}
A = {1, 2, 3}
B = {2, 3, 4}

print(A & B)                 # 两次都到
print(A | B)                 # 至少到一次
print(A - B)                 # 只到第一次
print(A ^ B)                 # 只到一次
print(students - (A | B))    # 两次都没到
```

**考试时看到不同要求，应该立刻判断使用什么结构。**

| 题目要求 | 首先想到 |
|---|---|
| 保存一系列数据 | 列表 |
| 统计不同元素个数 | 集合 |
| 判断共同出现的元素 | 集合交集 |
| 统计每个元素出现次数 | 字典 |
| 根据姓名查询成绩 | 字典 |
| 按照成绩排序 | `sorted` 配合 `lambda` |
| 对所有元素进行相同转换 | 推导式 |

---

# 四、第三类大题：文件读写与异常处理

老师明确说过，**JSON 不考，重点是普通文本文件和 CSV 文件，异常处理往往和文件结合。**

## 1. 🔥 文件的基本读写

建议考试统一使用 `with open()`，这样可以自动关闭文件。

### 读取文件

```python
with open('data.txt', 'r', encoding='utf-8') as f:
    content = f.read()

print(content)
```

### 逐行读取

```python
with open('data.txt', 'r', encoding='utf-8') as f:
    for line in f:
        line = line.strip()
        print(line)
```

### 写入文件

```python
with open('result.txt', 'w', encoding='utf-8') as f:
    f.write('Hello\n')
    f.write('Python\n')
```

### 追加文件

```python
with open('result.txt', 'a', encoding='utf-8') as f:
    f.write('新增内容\n')
```

### 必须记住的区别

| 方法 | 作用 |
|---|---|
| `'r'` | 读取文件 |
| `'w'` | 清空原内容后写入，文件不存在则创建 |
| `'a'` | 在原内容后追加，文件不存在则创建 |
| `f.read()` | 读取剩余全部内容，返回字符串 |
| `f.readline()` | 读取一行，返回字符串 |
| `f.readlines()` | 读取剩余各行，返回列表 |
| `f.write(s)` | 写入字符串 |
| `f.writelines(lst)` | 写入一系列字符串，不自动添加换行 |

Windows 文件路径可以写成：

```python
with open(r'D:\data.txt', 'r', encoding='utf-8') as f:
    print(f.read())
```

---

## 2. 🔥 异常处理完整模板

```python
try:
    with open('data.txt', 'r', encoding='utf-8') as f:
        n = int(f.readline().strip())

except FileNotFoundError:
    print('文件不存在')

except ValueError:
    print('数据格式错误')

else:
    print('读取成功', n)

finally:
    print('程序结束')
```

| 结构 | 执行时机 |
|---|---|
| `try` | 执行可能出现异常的代码 |
| `except` | 捕获对应类型的异常 |
| `else` | `try` 正常执行完毕时执行 |
| `finally` | 无论是否发生异常，通常都会执行 |

常用异常类型：

| 异常 | 原因 |
|---|---|
| `ValueError` | `int('abc')` 等数值转换错误 |
| `FileNotFoundError` | 文件不存在 |
| `ZeroDivisionError` | 除数为零 |
| `IndexError` | 下标越界 |
| `KeyError` | 查询不存在的字典键 |
| `TypeError` | 类型不匹配 |

使用了 `with open()`，即使中途发生异常，离开代码块时文件也会自动关闭，不需要再专门调用 `close()`。

---

## 3. 🔥🔥 综合模板一：读取文本、统计词频、排序、写入

这道题能够串联字符串、循环、字典、排序和文件操作，非常值得完整默写。

```python
counts = {}

with open('article.txt', 'r', encoding='utf-8') as f:
    for line in f:
        line = line.lower()
        line = line.replace(',', ' ').replace('.', ' ')

        for word in line.split():
            counts[word] = counts.get(word, 0) + 1

result = sorted(counts.items(),
                key=lambda x: x[1],
                reverse=True)

with open('result.txt', 'w', encoding='utf-8') as f:
    for word, count in result:
        f.write(f'{word} {count}\n')
        print(word, count)
```

考试时如果改成统计字符，只需要把：

```python
for word in line.split():
```

换成：

```python
for ch in line:
```

再根据要求过滤空格、换行符和标点。

---

## 4. 🔥 CSV 文件读取与写入

```python
import csv
```

### 读取 CSV

```python
with open('data.csv', 'r',
          encoding='utf-8', newline='') as f:

    reader = csv.reader(f)

    header = next(reader)

    for row in reader:
        print(row)
```

假设 CSV 文件内容为：

```text
name,score,age
张三,85,20
李四,90,21
```

那么：

```python
header = ['name', 'score', 'age']
row = ['张三', '85', '20']
```

**CSV 读取到的字段默认都是字符串。**

```python
name = row[0]
score = int(row[1])
age = int(row[2])
```

如果题目给的 CSV 没有表头，则不要使用 `next(reader)` 跳过第一行。

### 写入 CSV

```python
data = [
    ['张三', 85],
    ['李四', 90]
]

with open('result.csv', 'w',
          encoding='utf-8', newline='') as f:

    writer = csv.writer(f)

    writer.writerow(['姓名', '成绩'])
    writer.writerows(data)
```

- `writerow()` 写一行。
- `writerows()` 写多行。

---

## 5. 🔥🔥 综合模板二：读取 CSV、筛选、修改、异常处理、写入

这就是模拟卷第三题改成 CSV 后的核心写法。

假设文件有三列，分别为书名、价格、库存。

```python
import csv

def apply_discount(src, dst):
    books = []

    with open(src, 'r',
              encoding='utf-8', newline='') as f:

        reader = csv.reader(f)
        header = next(reader)

        for title, price, stock in reader:
            try:
                price = float(price)
            except ValueError:
                print('价格错误', title)
                continue

            if price < 50:
                price = price * 0.9

                books.append([
                    title, f'{price:.2f}', stock
                ])

    with open(dst, 'w',
              encoding='utf-8', newline='') as f:

        writer = csv.writer(f)
        writer.writerow(header)
        writer.writerows(books)

    print('写入数量', len(books))


apply_discount('books.csv', 'result.csv')
```

这段代码最重要的地方有三个。

- 先把字符串转换成浮点数，再进行比较。
- 判断原价是否小于 50，然后打折。
- 单条记录的异常处理放在循环内部，某行出错后仍然可以处理后面的记录。

如果题目要求合并多个 CSV 文件，只需要在读取文件外面再加一层循环。

```python
rows = []

for filename in ['file1.csv', 'file2.csv']:
    with open(filename, 'r',
              encoding='utf-8', newline='') as f:

        reader = csv.reader(f)
        header = next(reader)

        for row in reader:
            if row[1].startswith('chen'):
                rows.append(row)
```

特别留意：

```python
'chen' in name           # 包含 chen
name.startswith('chen')  # 以 chen 开头
name.endswith('chen')    # 以 chen 结尾
```

---

# 五、第四类大题：面向对象编程

老师强调的是最基本的类、对象、继承和多态。掌握下面几个模板就可以处理模拟卷这一难度的题目。

## 1. 🔥 定义类、初始化、实例方法

```python
class Student:

    school = '上海财经大学'

    def __init__(self, name, score):
        self.name = name
        self.score = score

    def show(self):
        print(self.name, self.score)

    def add_score(self, x):
        self.score += x


s1 = Student('张三', 85)
s2 = Student('李四', 90)

s1.add_score(5)

s1.show()
s2.show()
```

记住各个位置的含义。

| 代码 | 含义 |
|---|---|
| `class Student:` | 定义类 |
| `school` | 类属性 |
| `__init__` | 初始化方法 |
| `self` | 当前实例 |
| `self.name` | 实例属性 |
| `s1 = Student(...)` | 创建对象 |
| `s1.show()` | 调用实例方法 |
| `s1.score` | 访问实例属性 |

如果题目要求统计一共创建了多少个对象：

```python
class Student:
    count = 0

    def __init__(self, name):
        self.name = name
        Student.count += 1
```

---

## 2. 🔥 继承、super()、方法重写

```python
class Product:

    def __init__(self, name, price):
        self.name = name
        self.price = price

    def pay(self):
        return self.price
```

定义打折商品：

```python
class DiscountProduct(Product):

    def __init__(self, name, price, rate):
        super().__init__(name, price)
        self.rate = rate

    def pay(self):
        return self.price * self.rate
```

定义优惠券商品：

```python
class CouponProduct(Product):

    def __init__(self, name, price, cut):
        super().__init__(name, price)
        self.cut = cut

    def pay(self):
        return max(0, self.price - self.cut)
```

核心是：

```python
class 子类名(父类名):
```

以及：

```python
super().__init__(name, price)
```

它用于调用父类的初始化方法，完成共有属性的初始化。子类新增的属性再单独赋值。

---

## 3. 🔥 多态与对象列表

```python
goods = [
    Product('笔记本', 12),
    DiscountProduct('书包', 80, 0.8),
    CouponProduct('水杯', 20, 25)
]

total = 0

for obj in goods:
    money = obj.pay()
    print(obj.name, money)
    total += money

print('合计', total)
```

多态的核心就在这一句：

```python
obj.pay()
```

虽然调用的是同一个名称的方法，但不同对象会执行各自重写后的方法。

---

## 4. 🔥 模拟卷原题：交通工具

这道题特别适合用来检查你是否真正掌握了继承和多态。

```python
class Transport:

    def cost(self, distance):
        return 0

    def time(self, distance):
        return 0


class Train(Transport):

    def cost(self, distance):
        return distance * 0.5

    def time(self, distance):
        return distance / 200


class Plane(Transport):

    def cost(self, distance):
        return distance * 1.5

    def time(self, distance):
        return distance / 800


class Bus(Transport):

    def cost(self, distance):
        return distance * 0.2

    def time(self, distance):
        return distance / 100
```

创建对象并调用：

```python
distance = 500

ways = [
    ('火车', Train()),
    ('飞机', Plane()),
    ('汽车', Bus())
]

for name, obj in ways:
    fee = obj.cost(distance)
    hours = obj.time(distance)

    print(f'{name}出行，费用{fee}元，用时{hours}小时')
```

注意，这道题不需要保存每个对象独有的属性，因此可以直接定义方法，不必强行添加 `__init__()`。

**面向对象题目基本按照这五步写。**

1. 定义父类。
2. 初始化共有属性，定义共有方法。
3. 定义子类，必要时使用 `super()`。
4. 重写不同子类的方法。
5. 创建对象，调用方法，输出结果。

---

# 六、第五类大题：NumPy 数值计算

老师说最后三章合计大约会涉及 1～2 道编程题。重点是索引、切片、广播、统计和条件筛选。

## 1. 🔥 创建数组

```python
import numpy as np

a = np.array([
    [80, 90, 85],
    [75, 85, 90],
    [90, 95, 80],
    [85, 80, 95]
])
```

假设每行代表一名学生，每列代表一门课程。

```python
a.shape     # (4, 3)
a.ndim      # 2
a.size      # 12
a.dtype     # 数据类型
```

其他常见创建方式：

```python
np.zeros((3, 4))
np.ones((2, 3))
np.arange(1, 11)
np.arange(12).reshape(3, 4)
np.linspace(0, 1, 5)
```

其中：

```python
np.arange(1, 11)      # 不包含 11
np.linspace(0, 1, 5)  # 默认包含 0 和 1
```

---

## 2. 🔥 数组索引与切片

数组切片的基本结构：

```python
a[行, 列]
```

| 代码 | 含义 |
|---|---|
| `a[0, 1]` | 第一行第二列 |
| `a[0, :]` | 第一行 |
| `a[:, 0]` | 第一列 |
| `a[:2, :]` | 前两行 |
| `a[:, 1:]` | 从第二列开始 |
| `a[:2, 1:]` | 前两行的后两列 |
| `a[-1, :]` | 最后一行 |
| `a[[0, 2], :]` | 第一行和第三行 |
| `a[:, [0, 2]]` | 第一列和第三列 |
| `a.T` | 转置 |

交换两行：

```python
a[[0, 1]] = a[[1, 0]]
```

交换两列：

```python
a[:, [0, 1]] = a[:, [1, 0]]
```

---

## 3. 🔥🔥 axis 与统计函数

这是 NumPy 最重要的部分。

```python
a = np.array([
    [80, 90, 85],
    [75, 85, 90],
    [90, 95, 80],
    [85, 80, 95]
])
```

### 整体统计

```python
np.sum(a)
np.mean(a)
np.max(a)
np.min(a)
np.std(a)
np.var(a)
np.median(a)
```

### 按行、按列统计

```python
np.mean(a, axis=0)
```

结果：

```python
[82.5, 87.5, 87.5]
```

每门课程的平均成绩。

```python
np.mean(a, axis=1)
```

结果约为：

```python
[85.00, 83.33, 88.33, 86.67]
```

每名学生的平均成绩。

**记忆方法：看计算后还剩下什么。**

| 参数 | 消去的维度 | 剩下的结果 |
|---|---|---|
| `axis=0` | 消去行 | 每列一个结果 |
| `axis=1` | 消去列 | 每行一个结果 |
| 不写 axis | 所有维度一起计算 | 一个整体结果 |

因此：

```python
# 每名学生总分
total = np.sum(a, axis=1)

# 每门课最高分
highest = np.max(a, axis=0)

# 每名学生最低分
lowest = np.min(a, axis=1)
```

### 查找最高分对应的学生

```python
names = ['A', 'B', 'C', 'D']

avg = np.mean(a, axis=1)

i = np.argmax(avg)

print(names[i], avg[i])
```

区分：

```python
np.max(avg)       # 最大值
np.argmax(avg)    # 最大值所在的下标

np.min(avg)       # 最小值
np.argmin(avg)    # 最小值所在的下标
```

---

## 4. 🔥 布尔索引与条件筛选

```python
a[a >= 90]
```

返回所有大于等于 90 的元素，形成一维数组。

统计大于等于 90 的元素个数：

```python
count = np.sum(a >= 90)
```

因为布尔值参与求和时，`True` 相当于 1，`False` 相当于 0。

### 筛选平均分超过 85 的学生

```python
avg = np.mean(a, axis=1)

result = a[avg > 85]
```

### 多条件筛选

```python
a[(a >= 80) & (a < 90)]
```

- `&` 表示并且。
- `|` 表示或者。
- `~` 表示取反。

**NumPy 和 Pandas 对数组进行多条件筛选时，每个条件加括号，使用 `&` 和 `|`。**

### 修改满足条件的元素

```python
a[a < 60] = 60
a[a > 100] = 100
```

或者：

```python
b = np.where(a >= 60, 1, 0)
```

---

## 5. 🔥 广播机制

### 所有人成绩加 5 分

```python
b = a + 5
```

### 第一门课加 5 分，第二门不变，第三门加 10 分

```python
bonus = np.array([5, 0, 10])

b = a + bonus

b[b > 100] = 100
```

`a` 的形状为 `(4, 3)`，`bonus` 的形状为 `(3,)`。

NumPy 会将这三个加分值应用到每一行。

### 课件经典题型：销售额统计

```python
qty = np.array([
    [10, 20, 30],
    [15, 25, 35],
    [20, 30, 40]
])

price = np.array([5, 8, 10])

sales = qty * price
```

```python
# 每家商店的销售额
print(sales.sum(axis=1))

# 每种商品的销售额
print(sales.sum(axis=0))

# 总销售额
print(sales.sum())

# 销售额超过 200 的单元格数量
print((sales > 200).sum())
```

这道题基本就覆盖了老师强调的 NumPy 核心代码。

---

# 七、第五类大题：Pandas 数据分析

**最后三章里面，我建议你在 Pandas 上投入最多的复习时间。**

尤其是老师点名强调的 `groupby` 和 `merge`。

## 1. 🔥 创建、读取和保存 DataFrame

```python
import pandas as pd

data = {
    '姓名': ['张三', '李四', '王五', '赵六'],
    '班级': ['A', 'A', 'B', 'B'],
    '数学': [85, 90, 78, 95],
    '英语': [90, 80, 85, 88]
}

df = pd.DataFrame(data)
```

结果：

| | 姓名 | 班级 | 数学 | 英语 |
|---|---|---|---:|---:|
| 0 | 张三 | A | 85 | 90 |
| 1 | 李四 | A | 90 | 80 |
| 2 | 王五 | B | 78 | 85 |
| 3 | 赵六 | B | 95 | 88 |

读取文件：

```python
df = pd.read_csv('data.csv')
df = pd.read_excel('data.xlsx')
```

保存文件：

```python
df.to_csv('result.csv', index=False)
df.to_excel('result.xlsx', index=False)
```

`index=False` 表示不额外写入行索引。

查看数据：

```python
df.head()
df.tail()
df.info()
df.describe()

df.shape
df.columns
df.index
```

---

## 2. 🔥 选取数据、loc 和 iloc

### 取一列

```python
df['数学']
```

返回一个 Series。

### 取多列

```python
df[['姓名', '数学']]
```

返回一个 DataFrame。

注意两个中括号。

### loc 按标签选取

```python
df.loc[0, '姓名']

df.loc[0:2, ['姓名', '数学']]

df.loc[:, ['数学', '英语']]
```

### iloc 按位置选取

```python
df.iloc[0, 1]

df.iloc[:3, :2]

df.iloc[:, 2:]

df.iloc[-1, :]
```

| 区别 | `loc` | `iloc` |
|---|---|---|
| 依据 | 行列标签 | 整数位置 |
| 切片结束位置 | 标签切片通常包含右端点 | 不包含右端点 |
| 示例 | `df.loc[0:2]` | `df.iloc[0:2]` |

在默认整数索引下，前者取第 0、1、2 行，后者只取第 0、1 行。

---

## 3. 🔥 条件筛选与数据修改

数学成绩大于等于 85：

```python
df[df['数学'] >= 85]
```

A 班学生：

```python
df[df['班级'] == 'A']
```

A 班且数学大于等于 85：

```python
df[(df['班级'] == 'A') & (df['数学'] >= 85)]
```

### 最实用的综合写法

筛选数学大于等于 85 的学生，并且只显示姓名和数学成绩：

```python
result = df.loc[
    df['数学'] >= 85,
    ['姓名', '数学']
]
```

可以记成：

```python
df.loc[筛选条件, 需要的列]
```

### 新增列

```python
df['总分'] = df['数学'] + df['英语']

df['平均分'] = df[['数学', '英语']].mean(axis=1)
```

### 条件修改

```python
df.loc[df['数学'] < 60, '数学'] = 60
```

### 删除列

```python
df = df.drop(columns=['英语'])
```

---

## 4. 🔥 统计、排序、最大值

```python
df['数学'].mean()
df['数学'].sum()
df['数学'].max()
df['数学'].min()
df['数学'].std()
df['数学'].median()
df['数学'].count()
```

### 按照数学成绩降序排列

```python
df = df.sort_values(by='数学', ascending=False)
```

### 成绩最高的前三名

```python
top3 = df.sort_values(
    by='数学', ascending=False
).head(3)
```

### 找到数学最高分对应的学生

```python
i = df['数学'].idxmax()

print(df.loc[i, '姓名'])
print(df.loc[i, '数学'])
```

或者保留并列最高分：

```python
df[df['数学'] == df['数学'].max()]
```

### 统计类别出现次数

```python
df['班级'].value_counts()
```

统计有多少个不同班级：

```python
df['班级'].nunique()
```

---

## 5. 🔥🔥 groupby 分组统计

这是最后三章中**优先级最高的代码之一**。

基本结构：

```python
df.groupby('按照什么分组')['统计哪一列'].统计函数()
```

### 求每个班级的数学平均分

```python
result = df.groupby('班级')['数学'].mean()

print(result)
```

结果：

```text
班级
A    87.5
B    86.5
```

### 求每个班级的数学总分

```python
df.groupby('班级')['数学'].sum()
```

### 求每个班级的数学最高分

```python
df.groupby('班级')['数学'].max()
```

### 统计每个班级的人数

```python
df.groupby('班级').size()
```

### 同时计算多列平均值

```python
df.groupby('班级')[['数学', '英语']].mean()
```

### 同时统计多个指标

```python
df.groupby('班级')['数学'].agg(
    ['mean', 'max', 'min', 'sum']
)
```

不同列按照不同方式统计：

```python
df.groupby('班级').agg({
    '数学': 'mean',
    '英语': 'sum'
})
```

### 分组后排序

```python
result = df.groupby('班级')['数学'].mean()

result = result.sort_values(ascending=False)

print(result)
```

### 获取平均分最高的班级

```python
print(result.index[0])
print(result.iloc[0])
```

这里要理解，分组后得到的是一个以班级名称为索引的 Series。

- `result.index[0]` 是排序后第一名的班级名称。
- `result.iloc[0]` 是这个班级的平均成绩。

如果希望分组后的班级仍然是普通列：

```python
result = df.groupby('班级')['数学'].mean().reset_index()
```

---

## 6. 🔥🔥 merge 合并表格

典型题型是有两张表，一张表保存人员信息，另一张表保存成绩、销售额、订单等信息，要求根据共同字段进行合并。

```python
df1 = pd.DataFrame({
    '学号': [1, 2, 3],
    '姓名': ['张三', '李四', '王五']
})

df2 = pd.DataFrame({
    '学号': [1, 2, 4],
    '成绩': [85, 90, 95]
})
```

### 内连接

```python
df = pd.merge(df1, df2, on='学号', how='inner')
```

结果：

| 学号 | 姓名 | 成绩 |
|---:|---|---:|
| 1 | 张三 | 85 |
| 2 | 李四 | 90 |

### 左连接

```python
df = pd.merge(df1, df2, on='学号', how='left')
```

结果：

| 学号 | 姓名 | 成绩 |
|---:|---|---:|
| 1 | 张三 | 85 |
| 2 | 李四 | 90 |
| 3 | 王五 | NaN |

四种连接方式：

| 参数 | 保留的数据 |
|---|---|
| `inner` | 两张表共同存在的键 |
| `left` | 左表全部键 |
| `right` | 右表全部键 |
| `outer` | 两张表全部键 |

如果题目给的是学生班级表和跑步记录表，要求统计每个班级的总跑步距离：

```python
df = pd.merge(df1, df2, on='学号', how='inner')

result = df.groupby('班级')['公里数'].sum()

result = result.sort_values(ascending=False)

print(result)
```

**合并、分组、统计、排序，特别适合出综合编程题。**

---

## 7. 🔥 数据清洗

### 检查缺失值

```python
df.isnull()
df.isnull().sum()
```

### 删除缺失值

```python
df = df.dropna()
```

只删除指定列为空的记录：

```python
df = df.dropna(subset=['姓名'])
```

### 填补缺失值

```python
df['成绩'] = df['成绩'].fillna(0)
```

用平均值填补：

```python
df['成绩'] = df['成绩'].fillna(df['成绩'].mean())
```

### 删除重复记录

```python
df = df.drop_duplicates()
```

按照学号去重：

```python
df = df.drop_duplicates(subset=['学号'])
```

### 数据类型转换

```python
df['成绩'] = df['成绩'].astype(float)

df['日期'] = pd.to_datetime(df['日期'])
```

### 综合清洗模板

```python
df = df.drop_duplicates()

df = df.dropna(subset=['姓名'])

df['成绩'] = df['成绩'].fillna(df['成绩'].mean())

df = df[(df['成绩'] >= 0) & (df['成绩'] <= 100)]
```

注意按照题目要求决定清洗顺序。如果某列要求填补缺失值，就不要提前用 `df.dropna()` 把这些记录全部删除。

---

# 八、第五类大题：Matplotlib 可视化

老师重点提到折线图、柱状图，饼图也可以顺手掌握。

## 1. 🔥 基本绘图框架

```python
import matplotlib.pyplot as plt
```

中文显示设置，模拟卷已经提供过：

```python
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False
```

需要电脑已安装相应的中文字体。

常用绘图结构：

```python
plt.figure(figsize=(8, 5))

# 在这里绘图

plt.xlabel('横坐标')
plt.ylabel('纵坐标')
plt.title('标题')

plt.legend()
plt.xticks(rotation=45)
plt.tight_layout()

plt.show()
```

其中 `legend()` 主要配合绘图时的 `label` 使用。

---

## 2. 🔥 折线图

```python
x = [1, 2, 3, 4, 5]
y = [10, 15, 12, 18, 20]

plt.plot(x, y, marker='o', label='销量')

plt.xlabel('日期')
plt.ylabel('销量')
plt.title('销量变化趋势')
plt.legend()
plt.show()
```

### 双折线图

```python
plt.plot(x, y1, marker='o', label='北京')
plt.plot(x, y2, marker='s', label='上海')

plt.xlabel('日期')
plt.ylabel('最高温度')
plt.title('两城市温度变化')
plt.legend()
plt.show()
```

---

## 3. 🔥 柱状图

```python
names = ['A', 'B', 'C']
scores = [85, 90, 78]

plt.bar(names, scores, color='skyblue')

plt.xlabel('学生')
plt.ylabel('成绩')
plt.title('学生成绩比较')
plt.show()
```

与 Pandas 结合时可以更简单：

```python
result = df.groupby('班级')['数学'].mean()

result.plot(kind='bar', color='skyblue', rot=0)

plt.xlabel('班级')
plt.ylabel('平均分')
plt.title('各班数学平均分')
plt.show()
```

---

## 4. ⭐ 饼图

```python
labels = ['A', 'B', 'C']
values = [30, 50, 20]

plt.pie(values, labels=labels, autopct='%1.1f%%')

plt.title('各类别占比')
plt.show()
```

与 Pandas 结合：

```python
result = df.groupby('类别')['销售额'].sum()

result.plot(kind='pie', autopct='%1.1f%%')

plt.ylabel('')
plt.title('各类别销售额占比')
plt.show()
```

### 绘图函数速记

| 题目要求 | 函数 |
|---|---|
| 随时间变化的趋势 | `plt.plot(x, y)` |
| 不同类别之间比较 | `plt.bar(x, y)` |
| 各部分所占比例 | `plt.pie(y, labels=x)` |
| 两个变量之间的关系 | `plt.scatter(x, y)` |
| 数据频数分布 | `plt.hist(x)` |

前三个优先掌握。

---

# 九、🔥 模拟卷第五题的完整解题模板

最后三章最值得你整体默写的一道题。

假设题目已经像模拟卷一样给出了天气数据字典 `data`，其中包含日期、城市、最高温度、降水量四列。

## 第一步：导入库并建立表格

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame(data)

df['日期'] = pd.to_datetime(df['日期'])
```

## 第二步：整体统计与 NumPy 计算

```python
avg = df['最高温度'].mean()

a = df['最高温度'].to_numpy()

std = np.std(a)

print('平均最高温度', avg)
print('标准差', std)
```

这里尤其注意：

```python
np.std(a)              # 默认总体标准差，除以 n
df['最高温度'].std()   # 默认样本标准差，除以 n-1
```

模拟卷明确要求使用 NumPy，因此使用 `np.std(a)`。

## 第三步：分组统计

按照老师本次强调的 `groupby` 写法：

```python
temp = df.groupby('城市')['最高温度'].mean()

rain = df.groupby('城市')['降水量'].sum()

print(temp)
print(rain)
```

也可以合并成一句：

```python
result = df.groupby('城市').agg({
    '最高温度': 'mean',
    '降水量': 'sum'
})

print(result)
```

模拟卷原题要求的是 `pivot_table`。虽然老师本次将透视表划为可以跳过的内容，但为了防止遇到原题，你可以顺便记住下面这一种写法。

```python
result = df.pivot_table(
    index='城市',
    aggfunc={
        '最高温度': 'mean',
        '降水量': 'sum'
    }
)

print(result)
```

## 第四步：按城市筛选并画双折线图

```python
bj = df[df['城市'] == '北京']
sh = df[df['城市'] == '上海']

plt.figure(figsize=(8, 5))

plt.plot(bj['日期'], bj['最高温度'],
         marker='o', label='北京')

plt.plot(sh['日期'], sh['最高温度'],
         marker='s', label='上海')

plt.xlabel('日期')
plt.ylabel('最高温度')
plt.title('北京与上海最高温度变化趋势')

plt.legend()
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

模拟卷中北京和上海的数据是交替出现的，各有 5 条记录。因此要先按城市筛选，再分别使用对应的日期和温度绘图。

我核对过模拟卷原始数据，正确的统计结果如下。

| 统计指标 | 结果 |
|---|---:|
| 总体平均最高温度 | 18.00 |
| NumPy 总体标准差 | 2.44949 |
| 北京平均最高温度 | 16.00 |
| 上海平均最高温度 | 20.00 |
| 北京总降水量 | 12 |
| 上海总降水量 | 34 |

以后如果遇到销售额、学生成绩、图书借阅、商品订单之类的综合题，只需要替换列名、统计函数以及绘图类型。

---

# 十、考前最后十分钟速记

如果你在进考场前只剩下十分钟，就直接看下面这些代码。

## 1. 基础语法

```python
nums = list(map(int, input().split()))

print(f'{x:.2f}')

for i in range(1, n + 1):
    pass

for i, x in enumerate(a):
    pass

a, b = b, a
```

## 2. 字符串与数据结构

```python
s = s.strip().lower()
s = s.replace(',', '')
a = s.split()
s = ' '.join(a)

s[::-1]

a.append(x)
a.extend(b)
a.remove(x)
a.pop(i)

b = a[:]
b = sorted(a, reverse=True)
```

## 3. 推导式与字典统计

```python
a = [x ** 2 for x in range(10) if x % 2 == 0]

d = {k: v for k, v in pairs}

d = {x: x ** 2 for x in range(6) if x ** 2 > 10}

d = dict(zip(names, scores))

d[x] = d.get(x, 0) + 1

result = sorted(d.items(),
                key=lambda x: x[1],
                reverse=True)
```

## 4. 集合

```python
A = set(a)

A & B
A | B
A - B
A ^ B
```

## 5. 文件与异常

```python
with open('a.txt', 'r', encoding='utf-8') as f:
    for line in f:
        print(line.strip())

with open('b.txt', 'w', encoding='utf-8') as f:
    f.write('hello\n')
```

```python
reader = csv.reader(f)
header = next(reader)

writer = csv.writer(f)
writer.writerow(header)
writer.writerows(rows)
```

```python
try:
    pass
except ValueError:
    pass
except FileNotFoundError:
    pass
else:
    pass
finally:
    pass
```

## 6. 面向对象

```python
class A:
    def __init__(self, x):
        self.x = x

    def show(self):
        return self.x


class B(A):
    def __init__(self, x, y):
        super().__init__(x)
        self.y = y

    def show(self):
        return self.x + self.y


for obj in [A(1), B(2, 3)]:
    print(obj.show())
```

## 7. NumPy

```python
a = np.array(data)

a[:, 0]
a[0, :]
a[:2, 1:]

a[a > 100] = 100

np.mean(a, axis=0)
np.sum(a, axis=1)
np.std(a)

np.argmax(a)
np.sum(a > 80)
```

## 8. Pandas

```python
df = pd.DataFrame(data)

df['成绩']
df[['姓名', '成绩']]

df.loc[df['成绩'] >= 60, ['姓名', '成绩']]
df.iloc[:3, :2]

df.groupby('班级')['成绩'].mean()

pd.merge(df1, df2, on='学号', how='inner')

df.sort_values('成绩', ascending=False)

df = df.drop_duplicates()
df = df.dropna(subset=['姓名'])

df['成绩'] = df['成绩'].fillna(df['成绩'].mean())
```

## 9. Matplotlib

```python
plt.plot(x, y, marker='o', label='A')
plt.bar(x, y)
plt.pie(y, labels=x, autopct='%1.1f%%')

plt.xlabel('横轴')
plt.ylabel('纵轴')
plt.title('标题')
plt.legend()
plt.show()
```

上面前三行根据题目选择一种图形即可。

---

# 十一、最后的复习优先级

结合你已经学过 C++ 和数据结构的情况，我认为普通的循环、分支、数学计算对你来说问题不大。你最需要防止的是明明知道怎么做，却突然想不起 Python 的函数名或者参数写法。

建议最后重点闭卷默写下面这 10 个模板。

| 优先级 | 必须独立写出的模板 |
|---|---|
| 1 | 字典推导式、列表推导式 |
| 2 | `get()` 频率统计与 `lambda` 排序 |
| 3 | CSV 读取、筛选、修改和写入 |
| 4 | 文件读写与异常处理 |
| 5 | 类的初始化、继承、重写、多态 |
| 6 | NumPy 切片、广播、axis 统计 |
| 7 | Pandas 条件筛选与 `loc`、`iloc` |
| 8 | `groupby`、`merge` 和排序 |
| 9 | 数据清洗与缺失值处理 |
| 10 | 分组统计后画柱状图、双折线图 |

老师明确划掉或者本次不要求重点掌握的 JSON、自定义异常、运算符重载、装饰器、元类、抽象类、线性回归案例、复杂数据重塑等内容，就不用再花时间专门练编程了。

**最后提醒一下老师说的上机交卷要求：每道题既要贴代码，也要贴运行结果，画图题记得截图。** 做题过程中经常保存 Excel 和代码文件，尤其注意函数定义完是否实际调用、文件是否正常关闭、输出是否符合题目要求。

把以上基础模板练到能够脱离答案独立写出来，就已经非常符合这次考试的复习目标了。
