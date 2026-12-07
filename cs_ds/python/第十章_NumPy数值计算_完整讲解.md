# Python 第十章：NumPy 数值计算

<small>依据《10-Numpy 数值计算》41 页 PPT，以及《多股票收益与投资组合分析》课堂综合练习讲解。</small>

从这一章开始，Python 课程逐渐从基础程序设计转向数据科学与科学计算。

前面学习的列表、字典、函数、面向对象，主要解决的是如何组织数据、编写程序。而 NumPy 解决的是另一个问题：**如何高效地对大量数值数据进行数学运算、统计分析和模型计算。**

你已经有线性代数、概率统计和机器学习基础，因此这一章不需要重新学习矩阵运算、线性回归等数学知识。重点是理解如何将数学公式转换成 NumPy 代码。

# 一、本章知识框架

![NumPy 本章知识框架](NumPy_assets/00_chapter_framework.png)

本章可以划分为四个层次：

1. **第一层：如何表示数据（P3–P10）**：ndarray 数组、数组创建、shape、索引与切片。
2. **第二层：如何计算数据（P11–P17）**：逐元素运算、广播机制 Broadcasting、统计函数与 axis、线性代数运算。
3. **第三层：如何筛选与批量处理数据（P18–P21）**：布尔索引、排序、搜索、计数、向量化。
4. **第四层：如何解决实际问题（P22–P40）**：GDP 线性回归、蒙特卡罗模拟、商品销售分析、多股票投资组合分析。

PPT 第 36 页的知识总结图也强调了一条学习主线：先表示数据，再选取数据，接着批量计算，最后解释结果。

其中，**数组形状（shape）、轴（axis）、广播（broadcasting）、布尔索引（boolean indexing）、向量化（vectorization）** 是整章最重要的五个概念。理解它们之后，其他函数基本都是具体应用。

---

# 第一部分：NumPy 基础

## 二、为什么需要 NumPy？（P3–P4）

### 1. Python 列表不适合直接进行数学运算

假设我们有两个向量：

\[
\boldsymbol a=(1,2,3),\qquad \boldsymbol b=(4,5,6)
\]

希望计算：

\[
\boldsymbol a+\boldsymbol b=(5,7,9)
\]

如果使用普通 Python 列表：

```python
a = [1, 2, 3]
b = [4, 5, 6]

print(a + b)
```

输出：

```python
[1, 2, 3, 4, 5, 6]
```

因为列表的 `+` 表示拼接，而不是数学中的加法。

如果希望实现向量加法，就需要使用循环：

```python
c = []

for i in range(len(a)):
    c.append(a[i] + b[i])
```

或者使用之前学习的列表推导式：

```python
c = [x + y for x, y in zip(a, b)]
```

而使用 NumPy：

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
```

输出：

```text
[5 7 9]
```

这才是我们在线性代数中熟悉的向量运算。

### 2. ndarray 与 list 有什么区别？

NumPy 的核心数据结构叫作 `ndarray`（N-dimensional Array），即 N 维数组。

| 比较 | Python list | NumPy ndarray |
|---|---|---|
| 主要用途 | 通用数据存储 | 数值计算 |
| 元素类型 | 可以混合不同类型 | 通常具有统一 dtype |
| `a + b` | 列表拼接 | 对应元素相加 |
| `a * 2` | 重复列表 | 每个元素乘以 2 |
| 多维操作 | 嵌套列表 | 原生支持多维数组 |
| 数值计算效率 | 相对较低 | 通常较高 |
| 底层存储 | 主要保存对象引用 | 数值数组通常采用紧凑的固定类型存储 |

回忆前面数据结构章节，Python 的 `list` 底层保存的是对象的引用。

NumPy 的普通数值数组则使用统一类型的内存缓冲区。

![Python list 与 NumPy ndarray 存储方式示意](NumPy_assets/01_list_vs_ndarray.png)

因此，NumPy 的速度优势主要来自统一数据类型、高效的底层实现以及批量运算。

### 3. 安装与导入

在终端安装：

```bash
pip install numpy
```

在 Python 中导入：

```python
import numpy as np

print(np.__version__)
```

`np` 是 NumPy 约定俗成的别名。前面模块与包章节已经学习过这种写法。

---

## 三、NumPy 数组的创建（P5–P6）

### 1. 从列表创建数组

一维数组：

```python
a = np.array([1, 2, 3, 4])
```

二维数组：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

在数学中，对应：

\[
A=
\begin{pmatrix}
1&2&3\\
4&5&6
\end{pmatrix}
\]

NumPy 不仅可以表示向量和矩阵，还可以表示三维及更高维度的数据。

### 2. 常用数组创建函数

| 函数 | 示例 | 含义 |
|---|---|---|
| `np.array()` | `np.array([1, 2])` | 从已有数据创建数组 |
| `np.zeros()` | `np.zeros((2, 3))` | 创建全零矩阵 |
| `np.ones()` | `np.ones((2, 3))` | 创建全一矩阵 |
| `np.eye()` | `np.eye(3)` | 创建单位矩阵 |
| `np.arange()` | `np.arange(0, 10, 2)` | 按指定步长创建数列 |
| `np.linspace()` | `np.linspace(0, 1, 5)` | 创建指定数量的等距点 |

例如：

```python
print(np.zeros((2, 3)))
```

\[
\begin{pmatrix}
0&0&0\\
0&0&0
\end{pmatrix}
\]

```python
print(np.eye(3))
```

\[
\begin{pmatrix}
1&0&0\\
0&1&0\\
0&0&1
\end{pmatrix}
\]

注意，对于二维数组，通常需要用一个元组指定形状：

```python
np.zeros((2, 3))
```

而不是：

```python
np.zeros(2, 3)
```

### 3. arange() 和 linspace() 的区别

这两个函数非常容易混淆。

```python
np.arange(start, stop, step)
```

第三个参数是步长。

例如：

```python
np.arange(0, 10, 2)
# [0 2 4 6 8]
```

默认不包含终点。

而：

```python
np.linspace(start, stop, num)
```

第三个参数是生成的元素数量。

例如：

```python
np.linspace(0, 1, 5)
# [0.   0.25 0.5  0.75 1.  ]
```

默认包含终点。

![arange 与 linspace 生成数列示意](NumPy_assets/02_arange_linspace.png)

实际应用中，`arange()` 常用于生成索引，`linspace()` 常用于生成绘制函数图像所需要的横坐标。

---

## 四、数组的属性与形状（P7–P8，重点）

### 1. 四个最常用的属性

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(A.shape)
print(A.ndim)
print(A.size)
print(A.dtype)
```

输出类似：

```text
(2, 3)
2
6
int64
```

| 属性 | 含义 |
|---|---|
| `shape` | 每个维度的长度 |
| `ndim` | 维度数量 |
| `size` | 元素总数 |
| `dtype` | 元素数据类型 |
| `itemsize` | 每个元素占用的字节数 |

尤其是 `shape`，以后做机器学习和深度学习时会频繁使用。

例如，一个包含 1000 条样本、每条样本具有 20 个特征的数据集，其形状通常为：

```python
X.shape
# (1000, 20)
```

### 2. 一维数组、行向量和列向量的区别

这是学习 NumPy 非常重要的一个细节。

![一维数组、二维行向量和二维列向量](NumPy_assets/02_array_shapes.png)

对应的创建方法：

```python
a = np.array([1, 2, 3])

b = np.array([[1, 2, 3]])

c = np.array([[1], [2], [3]])
```

这三个数组的元素数量都是 3，但它们的维度和形状不同。

特别注意：

```python
a.T
```

不会把一维数组变成列向量。

因为一维数组只有一个轴，没有行轴和列轴可以交换。

如果想将它变成真正的二维列向量，需要：

```python
a.reshape(-1, 1)
```

这对后面的广播和机器学习矩阵运算非常重要。

### 3. reshape()：改变数组形状

假设：

```python
a = np.arange(1, 7)

print(a)
# [1 2 3 4 5 6]
```

希望将它变成两行三列：

```python
A = a.reshape(2, 3)
```

得到：

\[
A=
\begin{pmatrix}
1&2&3\\
4&5&6
\end{pmatrix}
\]

还可以变成三行两列：

```python
B = a.reshape(3, 2)
```

得到：

\[
B=
\begin{pmatrix}
1&2\\
3&4\\
5&6
\end{pmatrix}
\]

注意，`reshape()` 不会增加或减少元素数量。

原数组有 6 个元素，所以不能变成一个 \(3\times3\) 的矩阵。

#### reshape(-1, 1) 是什么意思？

```python
a = np.arange(6)

A = a.reshape(-1, 1)
```

其中 `-1` 表示让 NumPy 自动推算该维度的长度。

因为总共有 6 个元素，而列数指定为 1，所以行数自动确定为 6。

结果形状为 `(6, 1)`。

类似地：

```python
a.reshape(2, -1)  # (2, 3)
a.reshape(-1, 2)  # (3, 2)
a.reshape(1, -1)  # (1, 6)
```

### 4. flatten()、transpose() 与 astype()

假设：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

**flatten()：展平成一维数组**

```python
A.flatten()
# [1 2 3 4 5 6]
```

**transpose()：转置**

```python
A.transpose()

# 或者
A.T
```

对应线性代数中的：

\[
A^\top=
\begin{pmatrix}
1&4\\
2&5\\
3&6
\end{pmatrix}
\]

**astype()：转换数据类型**

```python
A.astype(float)
```

输出：

```text
[[1. 2. 3.]
 [4. 5. 6.]]
```

这里补充几个容易混淆的地方：

| 方法 | 用途 | 与原数组的关系 |
|---|---|---|
| `reshape()` | 改变形状 | 可能返回视图，也可能复制 |
| `flatten()` | 展平成一维 | 返回副本 |
| `ravel()` | 展平成一维 | 尽可能返回视图 |
| `.T` | 转置 | 通常返回视图 |
| `astype()` | 转换类型 | 默认返回新数组 |

这些方法并不是简单地修改原数组本身，通常需要接收它们的返回值。

---

## 五、数组索引和切片（P9–P10，重点）

一维数组的索引和 Python 列表基本一致。

```python
a = np.array([10, 20, 30, 40, 50])

a[0]     # 10
a[-1]    # 50
a[1:4]   # [20 30 40]
a[::2]   # [10 30 50]
```

真正需要重点学习的是二维及多维数组的索引。

### 1. 二维数组索引

假设：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
```

二维数组的通用索引结构：

```python
A[行索引, 列索引]
```

例如：

```python
A[1, 2]    # 6
A[0, :]    # [1 2 3]，第一行
A[:, 1]    # [2 5 8]，第二列
A[-1, :]   # [7 8 9]，最后一行
A[:2, 1:]  # 前两行、后两列
```

![二维数组索引与切片示意](NumPy_assets/03_indexing_slicing.png)

这里的冒号 `:` 表示保留该轴上的全部元素。

所以：

```python
A[:, 1]
```

读作：所有行，第二列。

而：

```python
A[1, :]
```

读作：第二行，所有列。

### 2. 整数索引与切片会产生不同的维度

```python
A[:, 1].shape
# (3,)

A[:, 1:2].shape
# (3, 1)
```

虽然两者都选取了第二列的数据，但第一种写法使用整数索引，会消除被索引的那一维；第二种使用切片，会保留这一维。

以后如果出现矩阵形状不匹配的错误，要特别检查这里。

### 3. NumPy 切片和 Python 列表切片的区别

这是 PPT 最后理论习题明确考察的内容。

之前学过：

```python
a = [1, 2, 3]
b = a[:]

b[0] = 100

print(a)  # [1, 2, 3]
```

列表切片会创建新的列表。

但 NumPy 不一样：

```python
a = np.array([1, 2, 3, 4])

b = a[1:3]
b[0] = 100

print(a)
# [  1 100   3   4]
```

为什么修改 `b`，原数组也发生了变化？

因为 NumPy 的基本切片通常返回的是视图（View），而不是独立的副本（Copy）。

![NumPy 切片视图共享数据示意](NumPy_assets/03_indexing_slicing.png)

如果不希望影响原数组，需要显式复制：

```python
b = a[1:3].copy()
```

需要指出，PPT 第 9 页对切片返回值的文字存在表述错误。**NumPy 基本切片通常返回 ndarray 视图，而不是 Python 列表；布尔索引和整数数组高级索引在取值时通常返回副本。**

---

# 第二部分：数组运算与统计分析

## 六、逐元素运算与矩阵运算（P11–P12）

NumPy 中最基本的运算是逐元素运算（Element-wise Operation）。

假设：

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
```

那么：

```python
a + b    # [5 7 9]
a - b    # [-3 -3 -3]
a * b    # [4 10 18]
a / b    # [0.25 0.4 0.5]

a + 10   # [11 12 13]
a * 2    # [2 4 6]
a ** 2   # [1 4 9]
```

这些操作都不需要自己编写循环。

但是，作为数据科学专业的学生，你必须特别注意：**逐元素乘法与矩阵乘法完全不同。**

假设：

\[
A=\begin{pmatrix}1&2\\3&4\end{pmatrix},
\quad
B=\begin{pmatrix}5&6\\7&8\end{pmatrix}
\]

对应代码：

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
```

**逐元素乘法：**

```python
A * B
np.multiply(A, B)
```

\[
\begin{pmatrix}1\times5&2\times6\\3\times7&4\times8\end{pmatrix}
=
\begin{pmatrix}5&12\\21&32\end{pmatrix}
\]

**矩阵乘法：**

```python
A @ B
np.dot(A, B)
```

\[
\begin{pmatrix}
1\times5+2\times7&1\times6+2\times8\\
3\times5+4\times7&3\times6+4\times8
\end{pmatrix}
=
\begin{pmatrix}19&22\\43&50\end{pmatrix}
\]

因此：

```python
A * B             # 逐元素乘法
np.multiply(A, B) # 逐元素乘法

A @ B             # 矩阵乘法
np.dot(A, B)      # 对二维数组而言也是矩阵乘法
```

另外：

```python
A ** 2
```

表示每个元素平方，而不是矩阵的平方。

如果希望计算数学中的 \(A^2=AA\)，应该写：

```python
A @ A
```

这几个运算符一定要区分清楚。

---

## 七、广播机制（Broadcasting，P13、P21）

这是 NumPy 中最重要、也最容易产生形状错误的知识点之一。

### 1. 为什么需要广播？

假设一个班有三名学生，每名学生有三门课程的成绩：

```python
scores = np.array([
    [80, 90, 85],
    [75, 85, 90],
    [90, 95, 80]
])
```

现在老师决定，第一门课加 5 分，第二门课不变，第三门课加 10 分。

```python
bonus = np.array([5, 0, 10])
```

原数组形状为 `(3, 3)`，加分数组形状为 `(3,)`。

按照传统的编程思路，可能会写两个循环：

```python
for i in range(3):
    for j in range(3):
        scores[i, j] += bonus[j]
```

但 NumPy 只需要：

```python
new_scores = scores + bonus
```

![NumPy 广播机制示意](NumPy_assets/05_broadcasting.png)

这就是广播。

广播的本质是：**形状不同的数组，在满足兼容条件时，可以自动进行逐元素运算，而不必手动扩展较小的数组。**

### 2. 广播的判断规则

NumPy 从两个数组形状的最右侧开始比较。

对应维度满足以下任意一个条件，就可以继续广播：

- 两个维度的长度相等。
- 其中一个维度的长度为 1。
- 如果一个数组缺少某个前置维度，则将该维度视为 1。

例如：

| 数组 A 的 shape | 数组 B 的 shape | 能否广播 | 结果 shape |
|---|---|---|---|
| `(2, 3)` | `(3,)` | 可以 | `(2, 3)` |
| `(2, 3)` | `(1, 3)` | 可以 | `(2, 3)` |
| `(2, 3)` | `(2, 1)` | 可以 | `(2, 3)` |
| `(3, 1)` | `(1, 4)` | 可以 | `(3, 4)` |
| `(2, 3)` | `(2,)` | 不可以 | 报错 |
| `(5, 3)` | `(5, 4)` | 不可以 | 报错 |

注意，PPT 第 13 页中的 `np.array([10,20,30])` 实际形状为 `(3,)`，并不是 `(1,3)`。只是广播时可以在逻辑上将它理解为 `(1,3)`。

### 3. 如何给每一行加上不同的数？

刚才我们研究的是每一列加上不同的分数。

如果现在希望第一行加 10，第二行加 20，第三行加 30 呢？

这时候需要构造一个列向量。

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

b = np.array([10, 20, 30])
```

如果直接：

```python
A + b
```

实际上是对每一列加上对应的数。

如果希望对每一行加上不同的数，应该：

```python
A + b.reshape(-1, 1)
```

### 4. 广播在机器学习中的应用

补充一个你以后会经常遇到的例子：特征标准化（Standardization）。

假设数据矩阵：

\[
X\in\mathbb R^{n\times p}
\]

每行代表一个样本，每列代表一个特征。

对第 \(j\) 个特征进行标准化：

\[
z_{ij}=\frac{x_{ij}-\bar x_j}{s_j}
\]

对应代码：

```python
X_standardized = (
    X - X.mean(axis=0)
) / X.std(axis=0)
```

这里：

```python
X.mean(axis=0)
X.std(axis=0)
```

都会产生形状为 `(p,)` 的数组，然后通过广播自动应用于每一个样本。

实际使用时还需要处理标准差为 0 的特征；机器学习中也应当只用训练集计算标准化参数。

你会发现，有了 NumPy，数学公式可以直接转换成很简洁的代码。

---

## 八、统计函数与 axis（P14–P15，核心重点）

如果说广播是 NumPy 中最重要的运算机制，那么 `axis` 就是数据分析中最重要的参数之一。

### 1. 常见统计函数

```python
a = np.array([1, 2, 3, 4, 5])

np.sum(a)      # 15
np.mean(a)     # 3.0
np.median(a)   # 3.0
np.max(a)      # 5
np.min(a)      # 1
np.var(a)      # 2.0
np.std(a)      # 1.41421356
```

这些函数都是你已经学过的统计量。

它们通常也可以写成数组自身的方法：

```python
np.mean(a)
a.mean()
```

这两种写法在这里的效果相同。

### 2. axis 到底表示什么？

假设：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

它的形状为：

```text
(2, 3)
```

也就是：

- 第 0 轴长度为 2，对应行的索引。
- 第 1 轴长度为 3，对应列的索引。

**axis 指定的是要沿着哪个轴进行计算。对于 sum、mean 等聚合运算，通常意味着消除哪个维度。**

这是比死记“axis=0 按列、axis=1 按行”更本质的理解方法。

![axis=0 与 axis=1 聚合示意](NumPy_assets/04_axis.png)

具体来看：

**axis=0：跨行计算，保留列。**

```python
A.sum(axis=0)
# [5 7 9]
```

即：

\[
(1+4,\ 2+5,\ 3+6)=(5,7,9)
\]

**axis=1：跨列计算，保留行。**

```python
A.sum(axis=1)
# [6 15]
```

即：

\[
(1+2+3,\ 4+5+6)=(6,15)
\]

**不指定 axis：对所有元素计算。**

```python
A.sum()
# 21
```

### 3. 从统计学的角度理解 axis

假设：

\[
X=
\begin{pmatrix}
x_{11}&x_{12}&\cdots&x_{1p}\\
x_{21}&x_{22}&\cdots&x_{2p}\\
\vdots&\vdots&&\vdots\\
x_{n1}&x_{n2}&\cdots&x_{np}
\end{pmatrix}
\]

形状为 `(n,p)`。

如果希望计算每个特征的均值：

\[
\bar x_j=\frac1n\sum_{i=1}^n x_{ij}
\]

那么我们对样本索引 \(i\) 求和，消除样本维度，保留特征维度。

对应：

```python
X.mean(axis=0)
```

结果包含 \(p\) 个特征均值。

如果计算每个样本内部各特征的平均值：

\[
\bar x_i=\frac1p\sum_{j=1}^p x_{ij}
\]

则对特征索引 \(j\) 求和，保留样本维度。

对应：

```python
X.mean(axis=1)
```

结果包含 \(n\) 个值。

对于高维数组也是同样的道理。例如：

```python
X.shape
# (100, 20, 5)

X.mean(axis=1).shape
# (100, 5)
```

因为第 1 轴被聚合掉了。

### 4. keepdims 参数

这是对课件内容的一个实用补充。

```python
A.mean(axis=0).shape
# (3,)

A.mean(axis=0, keepdims=True).shape
# (1, 3)
```

`keepdims=True` 表示保留被聚合的维度，但长度变成 1。

它特别适合需要继续广播的场景。

例如对每一行进行中心化：

```python
A - A.mean(axis=1, keepdims=True)
```

如果没有 `keepdims=True`，行均值的形状为 `(2,)`，与原数组 `(2,3)` 不能直接广播。

### 5. NumPy 中的方差与标准差

你学过概率统计，所以这里有一个需要特别注意的细节。

NumPy 默认的方差计算：

```python
np.var(a)
```

对应：

\[
s_0^2=\frac1n\sum_{i=1}^n(x_i-\bar x)^2
\]

而统计学中总体方差的无偏估计通常为：

\[
s^2=\frac1{n-1}\sum_{i=1}^n(x_i-\bar x)^2
\]

需要写成：

```python
np.var(a, ddof=1)
```

标准差同理：

```python
np.std(a)          # 分母为 n
np.std(a, ddof=1)  # 分母为 n-1
```

一般公式为：

\[
\operatorname{Var}(x)
=\frac{\sum_{i=1}^n(x_i-\bar x)^2}
{n-\mathrm{ddof}}
\]

例如：

```python
a = np.array([1, 2, 3, 4, 5])

np.var(a)          # 2.0
np.var(a, ddof=1)  # 2.5
```

本章课堂股票练习采用的是 NumPy 默认的 `ddof=0`，所以写作业时应当按照这一口径，不要自行改成 `ddof=1`。

---

# 第三部分：数据筛选、排序与向量化

## 九、布尔索引与条件筛选（P10、P18）

这也是本章编程作业非常重要的知识点。

### 1. 布尔数组是什么？

假设：

```python
a = np.array([10, 20, 30, 40, 50])
```

执行：

```python
a > 30
```

并不是返回一个单独的 True 或 False，而是返回：

```python
[False False False True True]
```

也就是对每一个元素分别判断。

这就是布尔数组（Boolean Array）。

### 2. 使用布尔数组筛选数据

```python
mask = a > 30

result = a[mask]

print(result)
# [40 50]
```

可以简写为：

```python
a[a > 30]
```

![布尔索引筛选示意](NumPy_assets/06_boolean_index.png)

这一行 NumPy 代码就相当于之前学习的列表推导式：

```python
[x for x in a if x > 30]
```

### 3. 多条件筛选

例如，要求筛选 0 到 30 之间所有大于 10、小于 25 的偶数。

这是 PPT 第 39 页第 4 道编程题。

```python
a = np.arange(31)

mask = (a > 10) & (a < 25) & (a % 2 == 0)

result = a[mask]

print(result)
```

输出：

```text
[12 14 16 18 20 22 24]
```

这里使用的是 NumPy 的逐元素逻辑运算。

| 逻辑含义 | 普通 Python | NumPy 数组 |
|---|---|---|
| 与 | `and` | `&` |
| 或 | `or` | `\|` |
| 非 | `not` | `~` |

一定注意，数组条件不能直接使用普通的 `and`：

```python
(a > 10) and (a < 25)  # 错误
```

因为 `a > 10` 是一个包含多个布尔值的数组，而 Python 的 `and` 需要判断整个操作数的真假，无法自动决定应该按照哪个元素判断。

正确写法：

```python
(a > 10) & (a < 25)
```

或者：

```python
np.logical_and(a > 10, a < 25)
```

使用 `&`、`|` 时，每个比较表达式外面都建议加上括号，避免运算符优先级问题。

### 4. 条件赋值

布尔索引不仅可以筛选元素，还可以直接修改满足条件的元素。

```python
a = np.array([1, 2, 3, 4, 5, 6])

a[a % 2 == 0] = 0

print(a)
# [1 0 3 0 5 0]
```

例如，成绩加分之后超过 100 分的按 100 分计算：

```python
scores[scores > 100] = 100
```

再例如，将数组中所有最大值替换为 0：

```python
a[a == a.max()] = 0
```

这里不用查找最大值出现了多少次，所有满足条件的位置都会被修改。

这正是 PPT 编程作业第 1 题的核心操作。

### 5. 二维数组的布尔索引

假设：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

如果直接筛选：

```python
A[A > 3]
# [4 5 6]
```

返回的是由满足条件的元素组成的一维数组。

但我们也可以按整行筛选：

```python
A[A[:, 0] > 2]
```

输出：

```text
[[4 5 6]]
```

为什么？

因为：

```python
A[:, 0]
# [1 4]
```

得到第一列。

接着：

```python
A[:, 0] > 2
# [False True]
```

这个长度为 2 的布尔数组可以用来选择原矩阵的两行。

这种方法在数据分析中非常常见。例如，根据某个特征的条件筛选所有满足要求的样本。

---

## 十、where、排序、搜索与计数（P19、P35）

### 1. np.where() 的两种使用方式

**第一种：寻找满足条件的位置。**

```python
a = np.array([10, 20, 30, 40, 50])

print(np.where(a > 30))
```

结果是一个包含索引数组的元组：

```python
(array([3, 4]),)
```

如果只需要一维数组的索引：

```python
np.where(a > 30)[0]
# [3 4]
```

要区分：

```python
a[a > 30]         # [40 50]，返回具体值
np.where(a > 30)  # 返回索引
```

对于二维数组：

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

rows, cols = np.where(A > 3)

print(rows)  # [1 1 1]
print(cols)  # [0 1 2]
```

这里每个行索引和对应列索引组成一个满足条件的位置。

**第二种：根据条件生成新数组。**

```python
a = np.array([50, 65, 80, 45])

result = np.where(a >= 60, "及格", "不及格")

print(result)
```

输出：

```text
['不及格' '及格' '及格' '不及格']
```

相当于逐元素执行：

```python
"及格" if score >= 60 else "不及格"
```

### 2. sort()、argsort()、argmax()、argmin()

这四个函数容易混淆。

假设：

```python
scores = np.array([85, 95, 75, 90])
```

| 函数 | 返回结果 | 含义 |
|---|---|---|
| `np.sort(scores)` | `[75,85,90,95]` | 排序后的值 |
| `np.argsort(scores)` | `[2,0,3,1]` | 排序后的原始索引 |
| `np.max(scores)` | `95` | 最大值 |
| `np.argmax(scores)` | `1` | 最大值所在位置 |
| `np.min(scores)` | `75` | 最小值 |
| `np.argmin(scores)` | `2` | 最小值所在位置 |

`argsort()` 尤其重要。

例如：

```python
names = np.array(["Alice", "Bob", "Cindy", "David"])
scores = np.array([85, 95, 75, 90])

index = np.argsort(scores)[::-1]

print(names[index])
print(scores[index])
```

结果：

```text
['Bob' 'David' 'Alice' 'Cindy']
[95 90 85 75]
```

我们并没有直接对姓名排序，而是先找到成绩从高到低对应的索引，再利用这些索引同时排列姓名和成绩。

这在推荐系统的 Top-K 筛选、机器学习特征重要性排序中都非常常见。

另一个注意点：

```python
np.sort(a)
```

返回排序后的数组，而：

```python
a.sort()
```

会原地修改数组。

### 3. 整数数组高级索引

刚才的：

```python
names[index]
```

就是整数数组高级索引（Advanced Indexing）。

例如：

```python
a = np.array([10, 20, 30, 40])

a[[2, 0, 3]]
# [30 10 40]
```

这里 `[2,0,3]` 是要提取的多个位置。

这可以用来解决 PPT 第 38 页的交换第二行和第三行问题：

```python
A = np.arange(1, 17).reshape(4, 4)

A[[1, 2]] = A[[2, 1]]

print(A)
```

输出：

```text
[[ 1  2  3  4]
 [ 9 10 11 12]
 [ 5  6  7  8]
 [13 14 15 16]]
```

因为右侧的高级索引会先取出对应行的数据副本，然后再完成赋值，所以不会出现先覆盖第二行、导致第三行无法获得原值的问题。

### 4. unique()：去重与统计频率

```python
a = np.array([1, 2, 2, 3, 3, 3, 4])

np.unique(a)
# [1 2 3 4]
```

它还可以统计每个值出现的次数：

```python
values, counts = np.unique(a, return_counts=True)

print(values)
print(counts)
```

输出：

```text
[1 2 3 4]
[1 2 3 1]
```

回忆之前数据结构章节中，我们使用字典和循环统计元素频率。

现在 NumPy 可以直接通过 `np.unique()` 完成。

### 5. 布尔数组的计数

这是课堂综合练习反复出现的知识点。

```python
a = np.array([10, 20, 30, 40, 50])

mask = a > 30
```

统计满足条件的数量：

```python
mask.sum()
# 2
```

或者：

```python
np.count_nonzero(mask)
# 2
```

为什么布尔数组可以求和？

因为在这种数值计算中，True 被视为 1，False 被视为 0。

更重要的是，还可以计算满足条件的比例：

```python
mask.mean()
# 0.4
```

数学上相当于：

\[
\frac1n\sum_{i=1}^n I(x_i>30)
\]

其中 \(I(\cdot)\) 是指示函数（Indicator Function）。

所以，在蒙特卡罗模拟中，如果要估计某个事件的概率，直接计算布尔数组的平均值即可。

例如：

```python
np.mean(final_prices < 100)
```

就是模拟最终价格低于 100 的比例。

### 6. any() 与 all()

```python
a = np.array([1, 2, 3, 4])

np.any(a > 3)  # True
np.all(a > 3)  # False
```

`any()`：是否至少有一个元素满足条件？

`all()`：是否所有元素都满足条件？

在数据检查中经常使用：

```python
np.any(scores < 0)
np.all(scores <= 100)
```

---

## 十一、NumPy 的向量化（Vectorization，P20–P21）

前面讲的广播、逐元素计算、布尔索引，其实都是为了实现同一个目标：向量化。

### 1. 什么是向量化？

假设我们要计算：

\[
S=\sum_{i=1}^{n}x_i^2
\]

普通 Python 写法：

```python
a = [1, 2, 3, 4]

result = 0

for x in a:
    result += x ** 2
```

NumPy 写法：

```python
a = np.array([1, 2, 3, 4])

result = np.sum(a ** 2)
```

结果都是 30。

区别在于，后者将逐元素计算交给 NumPy 的底层实现，而不需要 Python 解释器逐次执行循环体。

### 2. 通用函数（Universal Function，ufunc）

NumPy 提供了大量可以作用于整个数组的数学函数。

例如：

```python
a = np.array([1, 4, 9])

np.sqrt(a)     # [1. 2. 3.]
np.exp(a)      # 对每个元素计算指数
np.log(a)      # 对每个元素计算自然对数
np.abs(a)      # 对每个元素取绝对值
np.sin(a)      # 对每个元素计算正弦
```

假设你需要计算 Logistic 回归的 sigmoid 函数：

\[
\sigma(z)=\frac1{1+e^{-z}}
\]

对应代码：

```python
z = np.array([-2, -1, 0, 1, 2])

probability = 1 / (1 + np.exp(-z))
```

![Sigmoid 函数曲线](NumPy_assets/08_sigmoid.png)

原本标量形式的数学函数，现在直接作用于一组数据。

### 3. 向量化是不是改变了算法复杂度？

不一定。

例如，对 \(n\) 个元素求平方：

```python
[x ** 2 for x in a]
```

和：

```python
a ** 2
```

通常都需要处理 \(n\) 个元素，因此时间复杂度仍然是 \(O(n)\)。

但 NumPy 可以显著降低 Python 循环和对象操作的开销，并在适当情况下利用底层硬件优化。

所以它的性能优势通常来自更小的常数开销、更有效的内存访问以及底层优化，而不是所有情况下都改变了时间复杂度。

**对于本章作业，凡是能够使用数组运算、统计函数、布尔索引完成的任务，尽量不要自己编写逐元素 for 循环。**

---

# 第四部分：线性代数与随机模拟

## 十二、NumPy 中的线性代数运算（P16–P17）

这一节的数学知识你已经学过，因此主要讲如何实现。

NumPy 将很多线性代数函数组织在 `np.linalg` 模块中，其中 linalg 是 Linear Algebra 的缩写。

### 1. 矩阵乘法

假设：

\[
A\in\mathbb R^{m\times n},\qquad
B\in\mathbb R^{n\times p}
\]

那么：

\[
AB\in\mathbb R^{m\times p}
\]

对应代码：

```python
A @ B
np.dot(A, B)
np.matmul(A, B)
```

对于两个二维数组，上面三种写法可以完成相同的矩阵乘法。

我建议优先使用 `@`，因为它和数学公式最接近。

### 2. 矩阵求逆

假设：

\[
A=
\begin{pmatrix}
1&2\\
3&4
\end{pmatrix}
\]

代码：

```python
A = np.array([[1, 2], [3, 4]])

A_inv = np.linalg.inv(A)

print(A_inv)
```

结果：

\[
A^{-1}=
\begin{pmatrix}
-2&1\\
1.5&-0.5
\end{pmatrix}
\]

可以验证：

```python
A @ A_inv
```

结果在浮点误差范围内等于单位矩阵。

求逆要求矩阵是方阵且可逆。如果矩阵奇异，会产生 `LinAlgError`，这就与上一章的异常处理联系起来了。

### 3. 特征值与特征向量

假设：

\[
A=
\begin{pmatrix}
1&2\\
2&1
\end{pmatrix}
\]

特征值与特征向量满足：

\[
A\boldsymbol v=\lambda\boldsymbol v
\]

对应 NumPy：

```python
A = np.array([[1, 2], [2, 1]])

eigenvalues, eigenvectors = np.linalg.eig(A)

print(eigenvalues)
print(eigenvectors)
```

课件给出的结果为：

```text
特征值：
[ 3. -1.]

特征向量：
[[ 0.70710678 -0.70710678]
 [ 0.70710678  0.70710678]]
```

**特别注意：特征向量是按照列存储的，而不是按照行。**

![特征向量按列存储示意](NumPy_assets/07_eigenvectors.png)

例如：

```python
eigenvalues[0]
eigenvectors[:, 0]
```

是一对特征值和特征向量。

另外，特征值的返回顺序不一定是从大到小，特征向量的符号也不唯一。

这点在你以后用 NumPy 实现主成分分析（PCA）时尤其重要。

对于实对称矩阵，例如协方差矩阵，还可以使用更有针对性的：

```python
eigenvalues, eigenvectors = np.linalg.eigh(A)
```

这是在课件基础上的实用补充。

### 4. 线性代数函数汇总

| 数学运算 | NumPy 代码 |
|---|---|
| 矩阵乘法 \(AB\) | `A @ B` |
| 转置 \(A^\top\) | `A.T` |
| 逆矩阵 \(A^{-1}\) | `np.linalg.inv(A)` |
| 行列式 \(\det(A)\) | `np.linalg.det(A)` |
| 特征值、特征向量 | `np.linalg.eig(A)` |
| 单位矩阵 \(I_n\) | `np.eye(n)` |
| 解线性方程组 \(Ax=b\) | `np.linalg.solve(A, b)` |

---

## 十三、课堂案例一：使用 NumPy 实现 GDP 线性回归（P22–P26）

这部分很适合你，因为你已经学过线性回归和最小二乘法。

我们不需要重新推导 OLS，重点理解数学公式如何对应 NumPy 代码。

### 1. 问题背景与数据

课件使用连续 10 年的模拟 GDP 数据，希望计算年度增长率，并使用线性回归预测未来两年的 GDP。

```python
import numpy as np

gdp_data = np.array([
    18.57, 18.71, 18.83, 18.96, 19.08,
    19.21, 19.33, 19.45, 19.57, 19.70
])
```

### 2. 计算年度增长率：np.diff()

增长率公式：

\[
r_t=\frac{GDP_t-GDP_{t-1}}{GDP_{t-1}}
\]

NumPy 提供了 `np.diff()` 计算相邻元素的差。

例如：

```python
a = np.array([100, 102, 101, 105])

np.diff(a)
# [2 -1 4]
```

其本质相当于：

```python
a[1:] - a[:-1]
```

因此：

```python
gdp_growth_rate = np.diff(gdp_data) / gdp_data[:-1]

print(gdp_growth_rate * 100)
```

为什么要用 `gdp_data[:-1]`？

因为相邻差值有 9 个，每个差值都需要除以前一个年份对应的 GDP。

| 数组 | 元素数量 | 含义 |
|---|---:|---|
| `gdp_data` | 10 | 原始 GDP |
| `np.diff(gdp_data)` | 9 | 相邻年份差值 |
| `gdp_data[:-1]` | 9 | 各增长率的基期 GDP |
| `gdp_growth_rate` | 9 | 年度增长率 |

这个思想在后面的股票收益率计算中还会再次使用。

### 3. 构建设计矩阵（Design Matrix）

假设模型为：

\[
y_i=\beta_0+\beta_1x_i+\varepsilon_i
\]

其中 \(x_i\) 表示年份编号，\(y_i\) 表示 GDP。

课件写法：

```python
X = np.arange(len(gdp_data)).reshape(-1, 1)

y = gdp_data

X_b = np.c_[np.ones((X.shape[0], 1)), X]
```

其中：

```python
X = np.arange(10).reshape(-1, 1)
```

得到：

\[
X=
\begin{pmatrix}
0\\1\\2\\\vdots\\9
\end{pmatrix}
\]

接着使用 `np.c_[]` 按列拼接，加入截距项对应的全 1 列。

\[
X_b=
\begin{pmatrix}
1&0\\
1&1\\
1&2\\
\vdots&\vdots\\
1&9
\end{pmatrix}
\]

它的形状为 `(10,2)`。

这里的 `np.c_[]` 是课件使用的数组拼接方式，也可以使用：

```python
X_b = np.hstack((np.ones((10, 1)), X))
```

得到相同的结果。

### 4. 计算最小二乘估计

你已经学过普通最小二乘法（Ordinary Least Squares，OLS）：

\[
\hat{\boldsymbol\beta}
=(X_b^\top X_b)^{-1}X_b^\top y
\]

课件 P25 使用 `.dot()` 实现这一公式。

换成 `@` 运算符，可以写得更接近数学表达式：

```python
theta_best = (
    np.linalg.inv(X_b.T @ X_b)
    @ X_b.T
    @ y
)
```

逐步分析矩阵形状：

| 表达式 | 形状 | 含义 |
|---|---|---|
| `X_b` | `(10, 2)` | 设计矩阵 |
| `X_b.T @ X_b` | `(2, 2)` | Gram 矩阵 |
| `np.linalg.inv(X_b.T @ X_b)` | `(2, 2)` | 逆矩阵 |
| `X_b.T @ y` | `(2,)` | 右侧向量 |
| `theta_best` | `(2,)` | 截距与斜率 |

最终得到：

```text
[18.58109091  0.12442424]
```

所以拟合的回归方程为：

\[
\hat y=18.58109+0.124424x
\]

### 5. 预测未来两年的 GDP

未来两个年份的编号分别为 10 和 11。

```python
X_new = np.array([[10], [11]])

X_new_b = np.c_[np.ones((2, 1)), X_new]

gdp_predict = X_new_b @ theta_best

print(gdp_predict)
```

得到：

```text
[19.82533333 19.94975758]
```

![GDP 线性回归与未来两年预测](NumPy_assets/09_gdp_regression.png)

根据课件中的模拟数据重新计算，第 10、11 年编号对应模型的外推预测，并非现实 GDP 预测。

### 6. 完整程序

```python
import numpy as np

# 准备数据
gdp_data = np.array([
    18.57, 18.71, 18.83, 18.96, 19.08,
    19.21, 19.33, 19.45, 19.57, 19.70
])

# 年度增长率
growth_rate = np.diff(gdp_data) / gdp_data[:-1]
print("年度增长率(%)：", growth_rate * 100)

# 构建设计矩阵
X = np.arange(len(gdp_data)).reshape(-1, 1)
y = gdp_data

X_b = np.c_[np.ones((len(X), 1)), X]

# 最小二乘估计
theta_best = np.linalg.inv(X_b.T @ X_b) @ X_b.T @ y

print("回归系数：", theta_best)

# 预测未来两年
X_new = np.array([[10], [11]])
X_new_b = np.c_[np.ones((2, 1)), X_new]

gdp_predict = X_new_b @ theta_best

print("未来GDP预测：", gdp_predict)
```

需要补充的是，课件直接使用逆矩阵公式，是为了练习 NumPy 的线性代数运算。

实际数据科学项目中，更推荐使用：

```python
theta_best = np.linalg.lstsq(X_b, y, rcond=None)[0]
```

直接求解最小二乘问题，避免显式求逆可能带来的数值稳定性问题。

课堂作业按照 PPT 的方法掌握即可。

---

## 十四、随机数生成

这是后面蒙特卡罗模拟的基础。

NumPy 的 `random` 模块可以生成各种概率分布的随机样本。

### 1. 常用随机数函数

| 函数 | 含义 |
|---|---|
| `np.random.rand(5)` | 生成 5 个服从 \(U[0,1)\) 的随机数 |
| `np.random.randint(1, 11, size=(5,5))` | 生成 5×5 的整数数组，取值 1–10 |
| `np.random.normal(0, 1, size=1000)` | 生成 1000 个标准正态随机数 |
| `np.random.choice(a, size=3)` | 从数组 a 中随机抽取 3 个元素 |
| `np.random.seed(42)` | 设置随机种子 |

特别注意：

```python
np.random.randint(1, 10)
```

生成的是 1 到 9 之间的整数，不包含 10。

如果题目要求随机生成 1～10 的整数，必须写：

```python
np.random.randint(1, 11, size=(5, 5))
```

### 2. 正态分布随机数

假设：

\[
X\sim N(\mu,\sigma^2)
\]

对应代码：

```python
x = np.random.normal(
    loc=mu,
    scale=sigma,
    size=1000
)
```

其中：

- `loc`：均值 \(\mu\)。
- `scale`：标准差 \(\sigma\)，不是方差。
- `size`：样本数量或数组形状。

例如：

```python
x = np.random.normal(5, 2, size=10000)
```

生成来自 \(N(5,4)\) 分布的随机样本。

### 3. 为什么设置随机种子？

```python
np.random.seed(42)
```

计算机生成的通常是伪随机数（Pseudo-random Numbers）。

指定相同的随机种子，并按照相同顺序进行随机操作，可以在相同实现和环境下复现实验结果。

这对于科研非常重要，因为模型的初始化、随机采样、数据集划分等都可能涉及随机性。

课件使用的是 `np.random.seed()` 这一传统接口。当前阶段先按照课件掌握即可。

---

## 十五、课堂案例二：蒙特卡罗模拟股票价格（P27–P32）

这一部分涉及概率论和随机过程，你有相关基础，因此核心并不是正态分布本身，而是理解 NumPy 如何同时模拟大量随机过程的样本路径。

### 1. 蒙特卡罗模拟的基本思想

蒙特卡罗模拟（Monte Carlo Simulation）是通过大量随机抽样和重复实验，估计某个随机变量的分布、期望、方差或事件发生概率。

例如，我们希望知道某只股票 252 个交易日后的价格分布。

无法事先知道未来每天的收益率，但可以在设定一个概率模型之后，通过随机抽样产生大量可能的价格路径。

课件假设：

\[
r_t\sim N(\mu,\sigma^2)
\]

股票价格满足：

\[
S_t=S_{t-1}(1+r_t)
\]

连续展开：

\[
S_t=S_0\prod_{k=1}^{t}(1+r_k)
\]

因此，每一次随机生成一组收益率，就能得到一条价格路径。

### 2. PPT 给定的模拟参数

```python
import numpy as np

np.random.seed(42)

S0 = 100
mu = 0.0005
sigma = 0.01

days = 252
simulations = 1000
```

即：

| 参数 | 数值 | 含义 |
|---|---:|---|
| `S0` | 100 | 初始股票价格 |
| `mu` | 0.05% | 日平均收益率 |
| `sigma` | 1% | 日收益率标准差 |
| `days` | 252 | 模拟交易日数量 |
| `simulations` | 1000 | 模拟路径数量 |

### 3. 如何设计数组结构？

课件采用：

```python
simulated_paths = np.zeros((simulations, days + 1))
```

数组形状为：

```text
(1000, 253)
```

为什么是 253 列而不是 252 列？

因为第 0 列存放初始价格，后面 252 列才是经过随机收益率更新后的股票价格。

每行是一条完整的随机路径，每列表示某个交易日的价格。

初始化所有路径的起始价格：

```python
simulated_paths[:, 0] = S0
```

这里通过广播，将第一列的 1000 个元素都设置为 100。

### 4. 模拟过程

按照 PPT 的写法：

```python
for t in range(1, days + 1):

    random_shocks = np.random.normal(
        loc=mu,
        scale=sigma,
        size=simulations
    )

    simulated_paths[:, t] = (
        simulated_paths[:, t - 1] * (1 + random_shocks)
    )
```

最值得理解的是最后一句：

```python
simulated_paths[:, t]
```

表示所有 1000 条路径在第 \(t\) 日的价格。

而：

```python
simulated_paths[:, t - 1]
```

表示所有路径在前一个交易日的价格。

它们的形状都是 `(1000,)`。

因此：

```python
simulated_paths[:, t - 1] * (1 + random_shocks)
```

可以同时计算 1000 条路径的下一日价格。

这正是向量化的作用：原本可能需要两个循环（路径循环和时间循环），现在只需要保留时间循环。

### 5. 模拟结果与可视化

课件 P31 的图展示了前 20 条模拟价格路径。每条路径都从 100 出发，但由于随机收益率不同，后续逐渐产生差异。

![蒙特卡罗模拟股票价格路径](NumPy_assets/10_monte_carlo_paths.png)

实际绘图代码：

```python
import matplotlib.pyplot as plt

for i in range(20):
    plt.plot(simulated_paths[i, :], alpha=0.6)

plt.xlabel("Trading Days")
plt.ylabel("Stock Price")
plt.show()
```

这里绘图循环只是为了画多条路径，不属于数值计算中的逐元素循环问题。

### 6. 计算风险指标

模拟结束后，需要获取每条路径的最终价格：

```python
final_prices = simulated_paths[:, -1]
```

其形状为 `(1000,)`。

计算均值与标准差：

```python
mean_price = final_prices.mean()
std_price = final_prices.std()
```

估计亏损概率：

```python
loss_prob = np.mean(final_prices < S0)
```

数学原理是：

\[
\hat P(S_T<S_0)
=\frac1N\sum_{i=1}^N
I(S_T^{(i)}<S_0)
\]

这里不需要求解析概率，直接利用大量随机样本进行估计。

最后使用分位数函数：

```python
p5 = np.percentile(final_prices, 5)
p95 = np.percentile(final_prices, 95)
```

根据 PPT 的参数和随机种子实际运行代码，得到：

| 指标 | 结果 |
|---|---:|
| 平均最终价格 | 113.48 |
| 最终价格标准差 | 18.29 |
| 模拟亏损概率 | 24.2% |
| 5%–95% 分位数区间 | 86.37–146.05 |

这些结果属于给定概率模型和模拟参数下的数值计算结果，不是对真实股票价格的预测。

### 7. 使用 cumprod 进一步实现完全向量化（补充）

根据：

\[
S_t=S_0\prod_{k=1}^{t}(1+r_k)
\]

实际上连时间循环也可以消除。

```python
returns = np.random.normal(
    mu, sigma, size=(1000, 252)
)

paths = S0 * np.cumprod(1 + returns, axis=1)

paths = np.c_[np.full(1000, S0), paths]
```

这里用到 `np.cumprod()`，即累积乘积。

例如：

```python
a = np.array([2, 3, 4])

np.cumprod(a)
# [2 6 24]
```

类似地，`np.cumsum()` 表示累积和：

```python
a = np.array([1, 2, 3, 4])

np.cumsum(a)
# [1 3 6 10]
```

与求和不同：

```python
a.sum()      # 10
a.cumsum()   # [1 3 6 10]
```

累积和保留了每一步的累计结果，普通求和只返回最终值。

这个完全向量化的模拟版本与课件循环版的概率模型一致，但随机数的分配顺序不同，因此即使种子相同，具体路径也不一定相同，而且它需要一次性保存整个收益率数组。

课件原版更适合用来理解逐日更新过程；`cumprod()` 版本更适合理解数学公式与向量化的联系。

---

# 第五部分：课堂综合练习

## 十六、多股票收益与投资组合分析

### 1. 题目背景

有 A、B、C 三只股票，连续 6 个交易日的模拟收盘价格如下：

| 交易日 | 股票 A | 股票 B | 股票 C |
|---|---:|---:|---:|
| 第1日 | 100 | 50 | 200 |
| 第2日 | 102 | 49 | 202 |
| 第3日 | 101 | 51 | 198 |
| 第4日 | 105 | 50 | 204 |
| 第5日 | 103 | 52 | 206 |
| 第6日 | 108 | 51 | 210 |

要求使用 NumPy 完成数据统计、收益率计算、条件筛选和投资组合分析，尽量不使用显式 `for` 循环。

初始代码：

```python
import numpy as np

stocks = np.array(["A", "B", "C"])

prices = np.array([
    [100, 50, 200],
    [102, 49, 202],
    [101, 51, 198],
    [105, 50, 204],
    [103, 52, 206],
    [108, 51, 210]
])
```

在开始做题之前，首先确认：

```python
prices.shape
# (6, 3)
```

**每行代表一个交易日，每列代表一只股票。**

因此，后面只要涉及每只股票的跨日统计，就使用 `axis=0`；涉及每天所有股票的汇总，就使用 `axis=1`。

### 任务一：数组基本操作与统计

题目要求输出数组形状、维数、元素总数，提取股票 B 的全部收盘价格、最后三个交易日的数据，并计算每只股票的均价、最高价、最低价。

代码：

```python
print("数组形状：", prices.shape)
print("数组维数：", prices.ndim)
print("元素总数：", prices.size)

print("股票B：", prices[:, 1])

print("最后三个交易日：")
print(prices[-3:, :])

print("平均价格：", prices.mean(axis=0))
print("最高价格：", prices.max(axis=0))
print("最低价格：", prices.min(axis=0))
```

结果：

```text
数组形状： (6, 3)
数组维数： 2
元素总数： 18

股票B： [50 49 51 50 52 51]

最后三个交易日：
[[105  50 204]
 [103  52 206]
 [108  51 210]]
```

统计结果：

| 指标 | 股票 A | 股票 B | 股票 C |
|---|---:|---:|---:|
| 平均价格 | 103.17 | 50.50 | 203.33 |
| 最高价格 | 108 | 52 | 210 |
| 最低价格 | 100 | 49 | 198 |

这里最关键的是：

```python
prices.mean(axis=0)
```

因为题目要求计算每只股票的平均价格，所以需要消除交易日这一维，保留股票这一维。

结果形状是 `(3,)`，而不是 `(6,)`。

### 任务二：计算股票收益率

这是本题最重要的部分。

日收益率定义为：

\[
r_{t,j}=\frac{P_{t,j}-P_{t-1,j}}{P_{t-1,j}}
\]

其中 \(j\) 表示股票，\(t\) 表示交易日。

如何使用 NumPy 同时计算所有股票的日收益率？

关键就是切片。

```python
prices[1:, :]
```

表示第 2～6 日的所有价格。

```python
prices[:-1, :]
```

表示第 1～5 日的所有价格。

![相邻交易日价格切片示意](NumPy_assets/16_price_slices.png)

因此，只需要一行：

```python
returns = (
    prices[1:, :] - prices[:-1, :]
) / prices[:-1, :]
```

就得到了全部 15 个日收益率。

还可以写成：

```python
returns = np.diff(prices, axis=0) / prices[:-1, :]
```

这两种方法等价。

注意这里的 `np.diff()` 必须指定 `axis=0`，否则默认沿最后一个轴求差，就会变成不同股票之间的价格差。

完整代码：

```python
returns = (prices[1:] - prices[:-1]) / prices[:-1]

print("日收益率(%)：")
print(np.round(returns * 100, 2))

print("数组形状：", returns.shape)

mean_returns = returns.mean(axis=0)
volatility = returns.std(axis=0)

cum_returns = prices[-1] / prices[0] - 1

print("日平均收益率(%)：", np.round(mean_returns * 100, 3))
print("日收益率标准差(%)：", np.round(volatility * 100, 3))
print("累计收益率(%)：", np.round(cum_returns * 100, 3))
```

每日收益率结果：

| 交易日 | A | B | C |
|---|---:|---:|---:|
| 第2日 | 2.00% | -2.00% | 1.00% |
| 第3日 | -0.98% | 4.08% | -1.98% |
| 第4日 | 3.96% | -1.96% | 3.03% |
| 第5日 | -1.90% | 4.00% | 0.98% |
| 第6日 | 4.85% | -1.92% | 1.94% |

![三只股票每日收益率](NumPy_assets/11_stock_daily_returns.png)

统计结果：

| 指标 | A | B | C |
|---|---:|---:|---:|
| 日平均收益率 | 1.586% | 0.440% | 0.994% |
| 日收益率标准差 | 2.656% | 2.941% | 1.667% |
| 累计收益率 | 8% | 2% | 5% |

#### 日平均收益率与累计收益率有什么区别？

日平均收益率是：

\[
\bar r_j=\frac1{T-1}\sum_{t=2}^T r_{t,j}
\]

对应：

```python
returns.mean(axis=0)
```

累计收益率则是：

\[
R_j=\frac{P_{T,j}}{P_{1,j}}-1
\]

也可以写为：

\[
R_j=\prod_{t=2}^T(1+r_{t,j})-1
\]

对应：

```python
prices[-1] / prices[0] - 1
```

或者：

```python
np.prod(1 + returns, axis=0) - 1
```

两种计算方式在本题条件下等价。

**累计收益率并不等于日平均收益率乘以交易间隔数**，因为累计收益涉及复利效应。

### 任务三：条件筛选与股票比较

题目要求统计上涨天数，找出 A 上涨且 B 下跌的交易日，以及累计收益率最高、日收益率标准差最小的股票。

代码：

```python
# 统计每只股票上涨的天数
up_days = (returns > 0).sum(axis=0)

print("上涨天数：", up_days)

# 交易日编号
days = np.arange(2, len(prices) + 1)

# 筛选A上涨、B下跌的交易日
mask = (returns[:, 0] > 0) & (returns[:, 1] < 0)

print("A涨B跌的交易日：", days[mask])

# 找出累计收益率最高的股票
print("累计收益率最高：", stocks[np.argmax(cum_returns)])

# 找出波动率最小的股票
print("波动率最小：", stocks[np.argmin(volatility)])
```

运行结果：

```text
上涨天数： [3 2 4]
A涨B跌的交易日： [2 4 6]
累计收益率最高： A
波动率最小： C
```

这里重点讲两处。

**第一处：布尔数组求和。**

```python
returns > 0
```

生成：

```text
[[ True False  True]
 [False  True False]
 [ True False  True]
 [False  True  True]
 [ True False  True]]
```

再使用：

```python
(returns > 0).sum(axis=0)
```

对每一列的 True 求和，就得到每只股票上涨的天数。

**第二处：收益率数组与日期编号之间的关系。**

收益率数组第一行并不代表第 1 个交易日，而是第 2 个交易日相对于第 1 个交易日的收益率。

所以：

```python
days = np.arange(2, len(prices) + 1)
```

得到：

```text
[2 3 4 5 6]
```

再使用布尔数组筛选日期。

如果直接输出 `np.where(mask)[0]`，得到的是数组位置 `[0,2,4]`，不是题目要求的交易日编号。

### 任务四：投资组合分析

假设第一天购买三只股票，持有数量固定：

| 股票 | A | B | C |
|---|---:|---:|---:|
| 持股数量 | 50 | 60 | 10 |

投资组合每天的总市值为：

\[
V_t=\sum_{j=1}^3P_{t,j}q_j
\]

其中 \(P_{t,j}\) 为股票价格，\(q_j\) 为持股数量。

这就是广播与 `axis` 最典型的综合应用。

```python
shares = np.array([50, 60, 10])

# 每只股票每日的持仓市值
holdings = prices * shares

# 每天投资组合的总市值
portfolio = holdings.sum(axis=1)

# 组合累计收益率
portfolio_return = portfolio[-1] / portfolio[0] - 1

print("每日持仓市值：")
print(holdings)

print("每日总市值：", portfolio)

print("初始投资：", portfolio[0])
print("最终市值：", portfolio[-1])
print("累计收益率(%)：", round(portfolio_return * 100, 3))
```

![股票价格与持股数量广播计算示意](NumPy_assets/15_portfolio_broadcast.png)

其中：

```python
prices.shape  # (6, 3)
shares.shape  # (3,)
```

通过广播，将每一天的股票价格与对应的持股数量相乘。

得到：

| 交易日 | A 市值 | B 市值 | C 市值 | 总市值 |
|---|---:|---:|---:|---:|
| 第1日 | 5000 | 3000 | 2000 | 10000 |
| 第2日 | 5100 | 2940 | 2020 | 10060 |
| 第3日 | 5050 | 3060 | 1980 | 10090 |
| 第4日 | 5250 | 3000 | 2040 | 10290 |
| 第5日 | 5150 | 3120 | 2060 | 10330 |
| 第6日 | 5400 | 3060 | 2100 | 10560 |

| 指标 | 结果 |
|---|---:|
| 初始投资 | ¥10,000 |
| 最终市值 | ¥10,560 |
| 累计收益率 | 5.60% |

![投资组合每日总市值](NumPy_assets/12_portfolio_value.png)

注意，虽然也可以直接计算：

```python
portfolio = prices @ shares
```

得到相同的投资组合总市值，但这道题要求先计算每只股票的持仓市值，因此使用广播再按行求和更加符合课堂要求。

### 任务五：投资组合风险分析（选做）

组合的日收益率可以使用与单只股票相同的方法计算：

\[
r_{p,t}=\frac{V_t-V_{t-1}}{V_{t-1}}
\]

代码：

```python
portfolio_daily = np.diff(portfolio) / portfolio[:-1]

portfolio_std = portfolio_daily.std()

print("组合日收益率(%)：", np.round(portfolio_daily * 100, 3))
print("组合收益率标准差(%)：", round(portfolio_std * 100, 3))
```

运行结果：

```text
组合日收益率(%)：
[0.600 0.298 1.982 0.389 2.227]

组合收益率标准差(%)：
0.830
```

将组合风险与三只股票比较：

![单只股票与投资组合波动率比较](NumPy_assets/13_volatility_comparison.png)

可以看到，本题中投资组合的收益率波动明显低于三只单独的股票。

为什么会出现这种现象？

从你学过的投资组合理论出发，对于固定权重组合：

\[
R_p=\sum_{j=1}^p w_jR_j
\]

其方差为：

\[
\operatorname{Var}(R_p)
=\boldsymbol w^\top\Sigma\boldsymbol w
\]

展开得到：

\[
\sigma_p^2
=\sum_{i=1}^p w_i^2\sigma_i^2
+2\sum_{i<j}w_iw_j\operatorname{Cov}(R_i,R_j)
\]

由于不同股票的收益率并不完全正相关，所以价格波动存在相互抵消的可能。

但本题采用的是固定持股数量，而不是每天固定投资权重，因此各股票在组合中的市值权重会随着价格变化。组合每日收益率实际上满足：

\[
r_{p,t}=\sum_j w_{j,t-1}r_{j,t}
\]

其中：

\[
w_{j,t-1}=\frac{q_jP_{t-1,j}}{V_{t-1}}
\]

因此，直接从每日组合总市值计算收益率，才是最符合本题设定的方式。

题目最后的回答可以写为：

> 在本题给定的数据中，投资组合日收益率标准差为 0.830%，低于三只单独股票的日收益率标准差，说明组合在该期间降低了收益率波动。这主要与不同股票的收益率变化不完全同步有关。但是，样本仅包含 5 个日收益率观测值，不能据此断言分散投资在任何情况下都能降低风险。

以上五项任务的数值结果已根据原始数据实际计算核对，与 Word 文档中的参考答案一致。

---

### 案例一：商品销售数据分析（P33）

这道题和刚才的投资组合分析具有几乎相同的数据结构。

假设四种商品的单价分别为 20、30、50、80 元，三家分店的销量如下：

| 分店 | 商品 A | 商品 B | 商品 C | 商品 D |
|---|---:|---:|---:|---:|
| 分店1 | 10 | 15 | 8 | 12 |
| 分店2 | 20 | 10 | 12 | 9 |
| 分店3 | 15 | 18 | 10 | 15 |

代码：

```python
import numpy as np

quantity = np.array([
    [10, 15, 8, 12],
    [20, 10, 12, 9],
    [15, 18, 10, 15]
])

price = np.array([20, 30, 50, 80])
products = np.array(["A", "B", "C", "D"])

# 每家分店各商品的销售额
sales = quantity * price
print("销售额：")
print(sales)

# 各分店总销售额
store_sales = sales.sum(axis=1)
print("分店总销售额：", store_sales)

# 各商品总销售额
product_sales = sales.sum(axis=0)
print("商品总销售额：", product_sales)

# 销售额最高的分店和商品
print("最佳分店：", np.argmax(store_sales) + 1)
print("最佳商品：", products[np.argmax(product_sales)])

# 销售额超过800元的组合
rows, cols = np.where(sales > 800)

print("分店编号：", rows + 1)
print("商品名称：", products[cols])
print("对应销售额：", sales[rows, cols])
print("组合数量：", (sales > 800).sum())
```

主要结果：

```text
分店总销售额： [2010 2020 2540]
商品总销售额： [ 900 1290 1500 2880]

最佳分店： 3
最佳商品： D

分店编号： [1 3]
商品名称： ['D' 'D']
对应销售额： [ 960 1200]
组合数量： 2
```

你可以发现，这道题和股票组合分析的数学结构完全一样：

| 商品销售 | 股票投资组合 |
|---|---|
| 商品销量 | 股票价格矩阵中的对应数据 |
| 商品单价 | 持股数量 |
| 销售额 | 持仓市值 |
| 分店总销售额 | 每日组合总市值 |
| 广播乘法 | 广播乘法 |
| `sum(axis=1)` | `sum(axis=1)` |

虽然问题背景不同，但 NumPy 的解题方法基本一致。这就是掌握通用方法比背诵某道题的代码更重要的原因。

### 案例二：随机投资收益模拟（P34）

假设投资 10000 元，日收益率服从正态分布：

\[
r\sim N(0.0005,0.015^2)
\]

分别模拟日波动率为 1.5% 和 3% 时，10000 种可能的单日投资结果。

结束资金为：

\[
V=10000(1+r)
\]

代码：

```python
import numpy as np

# 生成一组标准正态随机数
np.random.seed(42)
z = np.random.normal(0, 1, size=10000)

# 两种不同波动率
returns1 = 0.0005 + 0.015 * z
returns2 = 0.0005 + 0.03 * z

money1 = 10000 * (1 + returns1)
money2 = 10000 * (1 + returns2)

print("波动率为1.5%时：")
print("平均值：", money1.mean())
print("最大值：", money1.max())
print("最小值：", money1.min())
print("标准差：", money1.std())
print("亏损次数：", (money1 < 10000).sum())
print("亏损概率：", (money1 < 10000).mean())

print("\n波动率为3%时：")
print("平均值：", money2.mean())
print("最大值：", money2.max())
print("最小值：", money2.min())
print("标准差：", money2.std())
print("亏损次数：", (money2 < 10000).sum())
print("亏损概率：", (money2 < 10000).mean())
```

这里为了更清晰地比较波动率的影响，我选择使用同一组标准正态随机数，通过线性变换生成两个不同方差的正态样本。这是课件方法的一种等价实现。

实际计算结果：

| 指标 | 日波动率1.5% | 日波动率3% |
|---|---:|---:|
| 平均最终资金 | 10004.68 | 10004.36 |
| 平均收益 | 4.68 | 4.36 |
| 最大值 | 10593.94 | 11182.87 |
| 最小值 | 9416.64 | 8828.28 |
| 标准差 | 150.51 | 301.02 |
| 亏损概率 | 48.74% | 49.48% |

![不同日波动率下的单日最终资金分布](NumPy_assets/14_investment_distribution.png)

从概率论的角度：

\[
E[V]=10000(1+\mu)=10005
\]

\[
\operatorname{SD}(V)=10000\sigma
\]

因此，在均值参数不变的情况下，波动率提高不会改变理论期望收益，但会增加最终资金的标准差。

这道题的价值在于让你理解，NumPy 的随机模拟、统计函数和条件筛选实际上能够直接实现概率统计中的很多理论计算。

---

# 第六部分：补充知识与考前复习

## 十八、数组拼接与变形

PPT 第 35 页的汇总表还介绍了几个常用的数组拼接函数。

假设：

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
```

**垂直拼接**

```python
np.vstack((A, B))
```

结果 shape = `(4, 2)`，增加行数。

**水平拼接**

```python
np.hstack((A, B))
```

结果 shape = `(2, 4)`，增加列数。

这两种操作也可以通过 `np.concatenate()` 实现：

```python
np.concatenate((A, B), axis=0)  # 垂直拼接
np.concatenate((A, B), axis=1)  # 水平拼接
```

注意，这里的 axis 并不是消除维度，而是指定沿哪个维度拼接。

前面所说的“axis 消除哪个维度”，是针对 `sum()`、`mean()` 等聚合函数的理解方法，不能机械套用到所有 NumPy 函数上。

另外，课件汇总表中的 `np.flatten()` 写法不准确，应该使用：

```python
A.flatten()
```

或者：

```python
np.ravel(A)
```

---

## 十九、本章编程题的通用解题方法

以后遇到 NumPy 题目，不要急着找函数，而应该先分析数据的形状。

| 遇到的问题 | 解题方法 |
|---|---|
| 创建一个指定形状的数组 | `np.array()`、`zeros()`、`arange().reshape()` |
| 提取第 i 行 | `A[i, :]` |
| 提取第 j 列 | `A[:, j]` |
| 提取最后 k 行 | `A[-k:, :]` |
| 交换两行 | `A[[i, j]] = A[[j, i]]` |
| 对每列统计 | `axis=0` |
| 对每行统计 | `axis=1` |
| 每列加上不同数值 | 与一维数组广播 |
| 每行加上不同数值 | 与二维列向量广播 |
| 筛选满足条件的元素 | `A[mask]` |
| 修改满足条件的元素 | `A[mask] = value` |
| 获取满足条件的位置 | `np.where(mask)` |
| 统计满足条件的数量 | `mask.sum()` |
| 计算满足条件的比例 | `mask.mean()` |
| 找出最大值位置 | `np.argmax()` |
| 对数据排序并保留位置 | `np.argsort()` |
| 计算相邻元素差值 | `np.diff()` 或相邻切片 |
| 计算累计和 | `np.cumsum()` |
| 计算累计乘积 | `np.cumprod()` |
| 顺时针旋转二维数组90度 | `A.T[:, ::-1]` 或 `np.rot90(A, -1)` |

其中有些函数名称可能一时记不住，没有关系。你需要重点建立从问题到数组操作的对应关系。

---

## 二十、结合 PPT 作业确定学习重点

课件最后布置了六道必做编程题和两道选做题。

| 题号 | 题目 | 核心知识点 |
|---|---|---|
| 1 | 随机数组与最大值替换 | `randint()`、布尔赋值 |
| 2 | 二维数组行交换 | 高级索引、数组变形 |
| 3 | 数组统计分析 | `axis`、统计函数 |
| 4 | 条件筛选 | 布尔索引、多条件运算 |
| 5 | 学生成绩分析 | 广播、统计、`argmax()` |
| 6 | 股票收益与风险分析 | 切片、`diff()`、统计 |
| 7 | 数组累积和（选做） | `cumsum()`、循环与向量化 |
| 8 | 二维数组旋转（选做） | 转置、切片、`rot90()` |

从作业内容看，**数组基础操作、统计函数、条件筛选和广播是老师最强调的知识点**。线性回归和蒙特卡罗模拟则是综合应用案例。

根据课件和作业，我建议按照以下三个层次掌握：

### 第一优先级：必须能够独立编写代码

shape、reshape、索引切片、axis、广播、布尔索引、mean、sum、std、argmax、diff。

### 第二优先级：理解并能够应用

where、argsort、unique、数组拼接、随机数生成、矩阵乘法、累积和与累积积、视图与副本。

### 第三优先级：结合案例掌握

NumPy 实现线性回归、蒙特卡罗模拟、特征值与特征向量计算。

优先级依据课件结构和作业内容判断，并非老师公布的考试范围或分值。

---

## 二十一、最后通过几道题检查理解

### 1. 下面程序输出什么？

```python
A = np.arange(1, 7).reshape(2, 3)
print(A.sum(axis=0))
```

选项：

- A. `[6, 15]`
- B. `[5, 7, 9]`
- C. `21`
- D. `[1, 2, 3]`

正确答案：B。

解释：A 是 `[[1,2,3],[4,5,6]]`，axis=0 跨行求和，保留列。

### 2. 下面的运算结果形状是什么？

```python
A = np.zeros((5, 3))
b = np.ones((5, 1))
print((A + b).shape)
```

选项：

- A. `(5, 1)`
- B. `(5, 5)`
- C. `(5, 3)`
- D. 广播错误

正确答案：C。

解释：`(5,3)` 和 `(5,1)` 从右向左检查，最后一维 3 与 1 兼容，第一维都为 5，因此广播结果为 `(5,3)`。

### 3. 下面程序最终输出什么？

```python
a = np.array([1, 2, 3, 4])
b = a[:2]
b[0] = 100
print(a)
```

选项：

- A. `[1, 2, 3, 4]`
- B. `[100, 2, 3, 4]`
- C. `[100, 2]`
- D. 发生异常

正确答案：B。

解释：基本切片返回共享底层数据的视图，因此修改 b 也改变了 a。

### 4. 下面代码输出什么？

```python
a = np.array([10, 30, 20, 40])
print(np.argsort(a))
```

选项：

- A. `[10, 20, 30, 40]`
- B. `[0, 1, 2, 3]`
- C. `[0, 2, 1, 3]`
- D. `3`

正确答案：C。

解释：argsort 返回排序后的原始索引，而不是元素值。

### 5. 以下哪个是正确的日收益率计算公式？

```python
prices = np.array([100, 105, 102])
```

选项：

- A. `np.diff(prices) / prices[1:]`
- B. `np.diff(prices) / prices[:-1]`
- C. `prices[1:] / prices[:-1]`
- D. `prices.mean()`

正确答案：B。

解释：日收益率等于当期与前期的价格差除以前期价格。

### 6. 下面代码计算的是什么？

```python
a = np.array([1, -2, 3, -4, 5])
print((a > 0).mean())
```

选项：

- A. 正数平均值 3
- B. 正数数量 3
- C. 正数比例 0.6
- D. 数组均值 0.6

正确答案：C。

解释：布尔数组为 `[True,False,True,False,True]`，求均值得到满足条件的比例 3/5=0.6。

### 7. 下面的数组运算能否执行？

```python
A = np.zeros((4, 3))
b = np.ones(4)
result = A + b
```

选项：

- A. 可以，结果为 `(4,3)`
- B. 可以，结果为 `(4,4)`
- C. 不可以，需要将 b 变成 `(4,1)`
- D. 不可以，因为不同形状永远无法运算

正确答案：C。

解释：从右侧检查，3 与 4 不相等且均不为 1。将 `b.reshape(-1,1)` 后即可广播。

### 8. 下面代码返回的数组形状是什么？

```python
A = np.zeros((100, 20, 5))
B = A.mean(axis=1)
print(B.shape)
```

选项：

- A. `(20,5)`
- B. `(100,20)`
- C. `(100,1,5)`
- D. `(100,5)`

正确答案：D。

解释：axis=1 聚合长度为20的维度，默认不保留该轴，因此结果为 `(100,5)`。

---

# 二十二、从数据科学与机器学习角度理解本章

NumPy 是整个 Python 科学计算体系的基础。后续学习 Pandas、Scikit-learn、PyTorch，都会大量使用本章的思维方式。

例如，对于线性回归：

```python
y_pred = X @ w + b

loss = np.mean((y - y_pred) ** 2)
```

对于 Logistic 回归：

```python
z = X @ w + b
probability = 1 / (1 + np.exp(-z))

prediction = (probability >= 0.5).astype(int)
```

对于机器学习评价：

```python
accuracy = np.mean(y_true == y_pred)
```

对于推荐系统的 Top-K 候选排序：

```python
top_k = np.argsort(scores)[::-1][:k]
```

这些代码并没有超出本章的核心知识：矩阵乘法、广播、逐元素运算、布尔数组、统计函数和排序索引。

因此，即使以后借助 AI 编写代码，你也必须能够判断：

- 输入数组的形状是否正确？
- 哪个维度代表样本、特征或者候选对象？
- `axis` 有没有写反？
- 广播是否按照预期发生？
- 数学公式与代码是否一致？
- 运算后的结果是视图还是独立副本？

**NumPy 最重要的不是记住几十个函数，而是形成数组思维（Array Thinking）：先确定数据结构和数学运算，再通过向量化实现计算，并随时检查输入输出的 shape。**

如果能够真正理解这种思维方式，并且独立完成这份多股票综合练习，那么本章的核心内容就已经掌握得比较扎实了。
