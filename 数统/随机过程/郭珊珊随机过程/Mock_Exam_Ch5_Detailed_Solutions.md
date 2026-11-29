# Stochastic Processes — Mock Examination II — 详细解析

**范围：** Chapter 5-1、5-2、5-3  
**对应试卷：** `Mock_Exam_Ch5_Bilingual.md`（原试卷题目、顺序、分值均不变）  
**主卷满分：** 100 分（判断 20 分＋填空 20 分＋大题 60 分）

本解析按照“考点 → 核心公式及适用条件 → 解题思路 → 完整推导 → 易错点与评分点”组织。小题逐题解释原英文的关键含义，大题及五道附加原题重点说明为什么要这样建模、为什么可以使用相应公式。评分点是模拟评分建议，不代表老师的正式评分标准。以下指数分布和 Gamma 分布均使用速率参数（rate parameter）。

## Part I. True or False（20 分）

每小题 1 分。先核对答案，再针对错误题目查看对应的公式和解释。

| Question | (a) | (b) | (c) | (d) | (e) |
| --- | --- | --- | --- | --- | --- |
| 1 | False | True | True | True | False |
| 2 | False | True | False | True | True |
| 3 | True | True | False | False | True |
| 4 | True | False | True | False | False |

### Question 1. Properties of the Exponential Distribution（指数分布）

对应 5-1：指数分布、无记忆性、失效率及指数竞争（Proposition 5.2）。题设 $X_1,X_2$ 相互独立，速率分别为 $\lambda_1,\lambda_2>0$。

#### (a) False

*The expected value of $X_1$ is $\lambda_1$.*

**考点：** 指数分布的速率（rate）与期望（mean）的区别。

**核心公式：** 若 $X\sim\operatorname{Exp}(\lambda)$，则

$$
f_X(x)=\lambda e^{-\lambda x},\quad P(X>x)=e^{-\lambda x},\quad E[X]=\frac1\lambda,\quad \operatorname{Var}(X)=\frac1{\lambda^2},\qquad x\geq0.
$$

**解析：** 可利用非负随机变量的尾积分公式：

$$
E[X_1]=\int_0^\infty P(X_1>x)\,dx
=\int_0^\infty e^{-\lambda_1 x}\,dx
=\frac1{\lambda_1}.
$$

速率越大，平均等待时间越短。题目将速率与均值混淆，故错误。

#### (b) True

*For $s,t\geq0$, $P(X_1>s+t\mid X_1>t)=P(X_1>s)$.*

**考点：** 无记忆性（memoryless property）。

**核心公式与推导：** 因为 $s\geq0$，事件 $X_1>s+t$ 包含于事件 $X_1>t$，所以

$$
\begin{aligned}
P(X_1>s+t\mid X_1>t)
&=\frac{P(X_1>s+t)}{P(X_1>t)}\\
&=\frac{e^{-\lambda_1(s+t)}}{e^{-\lambda_1t}}\\
&=e^{-\lambda_1s}=P(X_1>s).
\end{aligned}
$$

**理解：** 给定已等待 $t$ 且事件尚未发生，剩余时间 $X_1-t$ 的条件分布与全新的指数等待时间相同。不是说总时间 $X_1$ 的条件分布不变。

#### (c) True

*The failure rate function of $X_1$ is constant and equal to $\lambda_1$.*

**考点：** 失效率函数（failure rate function / hazard rate）。

**核心公式：** 对连续寿命变量，在生存概率为正的地方，

$$
r(x)=\frac{f_X(x)}{1-F_X(x)}.
$$

**解析：** 指数分布有 $f_X(x)=\lambda_1e^{-\lambda_1x}$，且 $1-F_X(x)=e^{-\lambda_1x}$。因此

$$
r(x)=\frac{\lambda_1e^{-\lambda_1x}}{e^{-\lambda_1x}}=\lambda_1.
$$

失效率与年龄无关，且是速率而非概率；短时间 $h$ 内的条件故障概率近似为 $r(x)h$。

#### (d) True

*The random variable $T$ is exponentially distributed with rate $\lambda_1+\lambda_2$.*

**考点：** 独立指数变量的最小值（minimum of independent exponentials）。

**核心公式：** 若 $X_i\sim\operatorname{Exp}(\lambda_i)$ 相互独立，则

$$
\min_i X_i\sim\operatorname{Exp}\left(\sum_i\lambda_i\right).
$$

**解析：** $T>x$ 代表两个事件均未发生，因此

$$
\begin{aligned}
P(T>x)&=P(X_1>x,X_2>x)\\
&=e^{-\lambda_1x}e^{-\lambda_2x}\\
&=e^{-(\lambda_1+\lambda_2)x}.
\end{aligned}
$$

该尾概率正是速率为两者之和的指数分布。这里是同时竞争取最小值；若依次完成则应相加，独立同速率指数变量之和服从 Gamma 分布。

#### (e) False

*The probability that $X_1<X_2$ is $\lambda_2/(\lambda_1+\lambda_2)$.*

**考点：** 指数竞争（exponential race）。

**核心公式：**

$$
P(X_i=\min_j X_j)=\frac{\lambda_i}{\sum_j\lambda_j}.
$$

**解析：** 条件于 $X_1=x$：

$$
\begin{aligned}
P(X_1<X_2)&=\int_0^\infty P(X_2>x)f_{X_1}(x)\,dx\\
&=\int_0^\infty\lambda_1e^{-(\lambda_1+\lambda_2)x}\,dx\\
&=\frac{\lambda_1}{\lambda_1+\lambda_2}.
\end{aligned}
$$

分子应是先发生事件自身的速率。只有两速率恰好相等时，原题给出的两个比值才相同；题干没有这一限制，作为一般命题为 False。

### Question 2. Counting Processes and Poisson Processes（计数过程与泊松过程）

对应 5-1：Counting Process、Independent Increments、Definition 5.2、Interarrival Times。

#### (a) False

*Every counting process must have independent increments.*

**考点：** 计数过程的定义与泊松过程的额外假设。

**核心概念：** 计数过程 $N(t)$ 非负、取整数值、单调不减，且 $N(t)-N(s)$ 表示 $(s,t]$ 内事件数。

**解析：** 计数过程只规定了累计计数的基本形式，并未规定不相交区间的计数是否独立。例如取 $B\sim\operatorname{Bernoulli}(1/2)$，令 $N(t)=B\lfloor t\rfloor$，则 $N(1)=B$、$N(2)-N(1)=B$。这是计数过程，但两个增量完全相同，并不独立。独立增量是泊松过程的额外要求。

#### (b) True

*The random variables $N(s)$ and $N(t)-N(s)$ are independent for $0<s<t$.*

**考点：** 独立增量（independent increments）。

**核心公式：** 对齐次泊松过程，

$$
N(t)-N(s)\sim\operatorname{Poisson}(\lambda(t-s)),\qquad N(s)\perp [N(t)-N(s)].
$$

**解析：** 两个变量对应不相交的区间 $(0,s]$ 和 $(s,t]$，故独立。注意 $N(s)$ 与 $N(t)$ 本身通常不独立，因为 $N(t)$ 包含 $N(s)$：

$$
\operatorname{Cov}(N(s),N(t))=\operatorname{Var}(N(s))=\lambda s>0.
$$

#### (c) False

*The random variable $S_n$ is exponentially distributed with rate $\lambda$ for every positive integer $n$.*

**考点：** 第 $n$ 次到达时刻（arrival time）与相邻到达间隔（interarrival time）的区别。

**核心公式：**

$$
S_n=\sum_{i=1}^nT_i\sim\operatorname{Gamma}(n,\lambda),\quad E[S_n]=\frac n\lambda,\quad \operatorname{Var}(S_n)=\frac n{\lambda^2}.
$$

**解析：** 等待第 $n$ 次到达要依次经历 $n$ 个独立指数等待时间，故为 Gamma 分布。只有 $n=1$ 时退化为指数分布；而每一个单独的间隔 $T_n$ 都服从指数分布。

#### (d) True

*$T_1,T_2,\ldots$ are independent and identically distributed exponential random variables with rate $\lambda$.*

**考点：** 齐次泊松过程的等价刻画。

**核心公式：**

$$
T_1,T_2,\ldots\overset{\mathrm{i.i.d.}}{\sim}\operatorname{Exp}(\lambda),\qquad P(T_i>x)=e^{-\lambda x}.
$$

**解析：** 从时刻 0 到首次到达的等待满足 $P(T_1>x)=P(N(x)=0)=e^{-\lambda x}$。每次到达以后，泊松过程具有重新开始的性质，未来到达间隔与此前间隔独立且分布不变。题目使用的是 interarrival times，不是各次累计到达时刻 $S_n$。

#### (e) True

*For a small positive $h$, $P(N(t+h)-N(t)\geq2)=o(h)$.*

**考点：** 泊松过程的小区间定义（Definition 5.2）。

**核心公式：** 令 $\Delta N=N(t+h)-N(t)$，则当 $h\downarrow0$ 时

$$
\begin{aligned}
P(\Delta N=0)&=1-\lambda h+o(h),\\
P(\Delta N=1)&=\lambda h+o(h),\\
P(\Delta N\geq2)&=o(h).
\end{aligned}
$$

**解析：** 由于 $\Delta N\sim\operatorname{Poisson}(\lambda h)$，

$$
P(\Delta N\geq2)=1-e^{-\lambda h}(1+\lambda h)=\frac{\lambda^2h^2}{2}+o(h^2)=o(h).
$$

这里 $o(h)/h\to0$，表示多次到达概率是相对于 $h$ 的高阶无穷小，不表示任意正长度的小区间都绝对不可能发生多次到达。

### Question 3. Splitting and Conditional Arrival Times（泊松拆分与条件到达时间）

对应 5-2 Proposition 5.5、Theorem 5.2、Proposition 5.6。

#### (a) True

*The two processes $\{N_1(t)\}$ and $\{N_2(t)\}$ are independent Poisson processes.*

**考点：** 泊松拆分（splitting / thinning）及其独立性。

**核心公式：** 每个事件独立地按照固定概率 $p,1-p$ 分类，且分类与到达过程独立时，

$$
N_1(t)\sim\operatorname{Poisson}(\lambda pt),\quad N_2(t)\sim\operatorname{Poisson}(\lambda(1-p)t).
$$

**解析：** 对任意非负整数 $a,b$，条件于总数 $N(t)=a+b$ 后，第一类计数服从二项分布，因此

$$
\begin{aligned}
P(N_1(t)=a,N_2(t)=b)
&=e^{-\lambda t}\frac{(\lambda t)^{a+b}}{(a+b)!}\binom{a+b}{a}p^a(1-p)^b\\
&=\left[e^{-\lambda pt}\frac{(\lambda pt)^a}{a!}\right]
\left[e^{-\lambda(1-p)t}\frac{[\lambda(1-p)t]^b}{b!}\right].
\end{aligned}
$$

联合分布可以分解为边缘分布的乘积。同一论证适用于每个不相交区间，再利用独立增量和独立分类，即可得到两个计数过程相互独立的结论。

#### (b) True

*The rate of the type I process is $\lambda p$.*

**考点：** 筛选后速率的计算。

**核心公式：** $\lambda_1=\lambda p$，因此 $E[N_1(t)]=\lambda pt$。

**解析：** 原过程单位时间平均发生 $\lambda$ 次，每次以概率 $p$ 属于第一类。根据 Proposition 5.5，第一类的到达速率为 $\lambda p$，不是 $p$ 或 $\lambda/p$。

#### (c) False

*Given $N(t)=n$ with $n\geq1$, the counts $N_1(t)$ and $N_2(t)$ are independent.*

**考点：** 条件独立性和无条件独立性的区别。

**核心公式：**

$$
N_1(t)\mid N(t)=n\sim\operatorname{Binomial}(n,p),\qquad N_2(t)=n-N_1(t).
$$

**解析：** 已知总数时，两类事件的数量之和固定；第一类数量一旦确定，第二类数量就完全确定。进一步计算条件协方差：

$$
\begin{aligned}
\operatorname{Cov}(N_1(t),N_2(t)\mid N(t)=n)
&=-\operatorname{Var}(N_1(t)\mid N(t)=n)\\
&=-np(1-p)<0.
\end{aligned}
$$

因为题设 $n\geq1,0<p<1$，不存在退化的例外，所以二者条件不独立。第 (a) 问无条件独立，与本问并不矛盾。

#### (d) False

*Given that $N(t)=n$ with $n\geq2$, the ordered arrival times $S_1,\ldots,S_n$ are independent uniform random variables on $(0,t)$.*

**考点：** 条件到达时间的次序统计量（order statistics）性质。

**核心公式：** 若 $U_1,\ldots,U_n$ 独立同分布为 $U(0,t)$，则

$$
(S_1,\ldots,S_n)\mid N(t)=n\overset d=(U_{(1)},\ldots,U_{(n)}).
$$

$$
f(s_1,\ldots,s_n\mid N(t)=n)=\frac{n!}{t^n},\qquad 0<s_1<\cdots<s_n<t.
$$

**解析：** 独立均匀的是无序到达点（unordered arrival points）。真实的 $S_i$ 按到达先后排列，满足 $S_1<\cdots<S_n$，具有次序约束。因此它们并非相互独立，也并非各自均匀（例如 $S_1$ 是 $n$ 个均匀点的最小值）。

#### (e) True

*If an event at time $u$ is independently retained with probability $p(u)$, the number of retained events by time $t$ has a Poisson distribution with mean $\lambda\int_0^t p(u)\,du$.*

**考点：** 时间相关泊松筛选（time-dependent thinning，Proposition 5.6）。

**核心公式：**

$$
N_{\mathrm{retained}}(t)\sim\operatorname{Poisson}\left(\lambda\int_0^t p(u)\,du\right).
$$

**解析：** 在很短的区间 $du$ 内，原过程平均到达 $\lambda\,du$ 次，保留其中的比例 $p(u)$，故平均保留次数为 $\lambda p(u)\,du$。将所有时段的有效速率累加即得到参数。独立筛选保证保留数仍服从泊松分布，而不仅仅是期望等于该积分。

**证明思路：** 给定 $N(t)=n$，使用无序均匀到达点，平均保留概率为 $\bar p=t^{-1}\int_0^t p(u)du$，保留数条件于总数服从 $\operatorname{Binomial}(n,\bar p)$；再解除泊松总数条件即得上述结论。

### Question 4. Nonhomogeneous, Compound and Mixed Poisson Processes（扩展泊松过程）

对应 5-3 Definition 5.3、Theorem 5.3、复合泊松过程的矩及混合泊松过程的增量性质。

#### (a) True

*A nonhomogeneous Poisson process has independent increments.*

**考点：** 非齐次泊松过程（NHPP）的定义。

**核心公式：**

$$
N(b)-N(a)\sim\operatorname{Poisson}\left(\int_a^b\lambda(u)\,du\right),\qquad 0\leq a<b.
$$

**解析：** 非齐次仅表示强度 $\lambda(u)$ 可以随时间改变，不表示不同区间会相互影响。独立增量依然是定义要求，因此不相交时间区间的计数相互独立。

#### (b) False

*Every nonhomogeneous Poisson process has stationary increments.*

**考点：** 平稳增量（stationary increments）与独立增量的区别。

**核心公式：**

$$
N(s+t)-N(s)\sim\operatorname{Poisson}(m(s+t)-m(s)).
$$

**解析：** 平稳增量要求增量的分布只由区间长度决定，与起始时刻无关。但非齐次泊松过程的参数通常还依赖 $s$。例如 $\lambda(u)=1+u$，则

$$
\int_0^1(1+u)\,du=\frac32,\qquad \int_1^2(1+u)\,du=\frac52.
$$

两个长度均为 1 的区间对应不同的泊松分布，所以原命题错误。常数强度是特殊情形。

#### (c) True

*Its mean value function satisfies $m(t)=\int_0^t\lambda(u)\,du$.*

**考点：** 均值函数（mean value function）和瞬时强度（intensity function）。

**核心公式：**

$$
m(t)=\int_0^t\lambda(u)\,du,\qquad N(t)\sim\operatorname{Poisson}(m(t)),\qquad E[N(t)]=\operatorname{Var}(N(t))=m(t).
$$

**解析：** $\lambda(u)$ 表示某时刻的瞬时速率，而 $m(t)$ 表示从时刻 0 到 $t$ 累计发生的期望次数。强度曲线下的面积就是泊松分布的参数，不能将 $\lambda(t)t$ 当作一般公式。

#### (d) False

*The variance of the compound Poisson random variable $X(t)=\sum_{i=1}^{N(t)}Y_i$ is always $\lambda t\operatorname{Var}(Y_1)$.*

**考点：** 复合泊松过程（CPP）及全方差公式。

**核心公式：**

$$
E[X(t)]=\lambda tE[Y_1],\qquad \operatorname{Var}(X(t))=\lambda tE[Y_1^2].
$$

**解析：** 设 $E[Y_1]=\mu_Y,\operatorname{Var}(Y_1)=\sigma_Y^2$。给定 $N(t)=n$，总量是固定 $n$ 项之和，条件期望为 $n\mu_Y$，条件方差为 $n\sigma_Y^2$。由全方差公式：

$$
\begin{aligned}
\operatorname{Var}(X(t))
&=E[N(t)\sigma_Y^2]+\operatorname{Var}(N(t)\mu_Y)\\
&=\lambda t\sigma_Y^2+\lambda t\mu_Y^2\\
&=\lambda tE[Y_1^2].
\end{aligned}
$$

原命题遗漏了事件次数的随机性贡献 $\lambda t\mu_Y^2$。例如每次事件金额恒为 1，单次金额的方差是 0，但总次数的方差为 $\lambda t$，不为 0。

#### (e) False

*A mixed Poisson process with a single nondegenerate random rate shared by the entire sample path generally has independent increments without conditioning on that rate.*

**考点：** 混合泊松过程（mixed Poisson process）的条件独立性。

**核心公式：** 条件于共同随机速率 $L$，长度为 $a,b$ 的两个不相交区间的计数 $A,B$ 满足

$$
A\mid L\sim\operatorname{Poisson}(La),\qquad B\mid L\sim\operatorname{Poisson}(Lb),\qquad A\perp B\mid L.
$$

**解析：** 解除条件后，两个区间都共享同一个随机速率。若 $L$ 具有有限方差，使用全协方差公式：

$$
\begin{aligned}
\operatorname{Cov}(A,B)
&=E[\operatorname{Cov}(A,B\mid L)]+\operatorname{Cov}(E[A\mid L],E[B\mid L])\\
&=0+\operatorname{Cov}(aL,bL)\\
&=ab\operatorname{Var}(L)>0.
\end{aligned}
$$

所以在非退化随机速率下，增量一般不独立。但增量的边缘分布仍仅由区间长度决定，故混合泊松过程具有平稳增量。考试只需要理解这一概念区别。

---

## Part II. Fill in the Blanks（20 分）

每空 2 分，允许精确分数、指数表达式或等价结果。

| Question | (a) | (b) |
| --- | --- | --- |
| 1 | $e^{-0.4}$ | $16$ hours |
| 2 | $1/5$ | $4/25$ |
| 3 | $4/9$ | $1/36$ |
| 4 | $8$ | $e^{-8}$ |
| 5 | $144$ yuan | $4200$ yuan squared |

### Question 1. Lifetime of a Machine

**题意：** 机器总寿命服从均值 10 小时的指数分布，已正常运行 6 小时。求再运行超过 4 小时的概率，以及包含已运行时间的总寿命条件期望。

**考点：** 指数分布参数转换、无记忆性、剩余时间和总时间的区别。

**核心公式：**

$$
\lambda=\frac1{E[X]},\qquad P(X>s+t\mid X>t)=e^{-\lambda s},\qquad E[X\mid X>t]=t+\frac1\lambda.
$$

由于均值为 10，故 $\lambda=1/10$（每小时）。

#### (a) 概率

“another 4 hours”表示额外 4 小时，已经度过的 6 小时是条件。因此

$$
\begin{aligned}
P(X>10\mid X>6)&=\frac{P(X>10)}{P(X>6)}\\
&=\frac{e^{-1}}{e^{-0.6}}\\
&=\boxed{e^{-0.4}}.
\end{aligned}
$$

#### (b) 总寿命条件期望

无记忆性给出 $(X-6\mid X>6)\sim\operatorname{Exp}(0.1)$。剩余寿命的条件期望仍为 10 小时，但题目问的是 expected **total** lifetime：

$$
E[X\mid X>6]=6+E[X-6\mid X>6]=\boxed{16\ \text{hours}}.
$$

**易错点：** 不能将已运行 6 小时从均值 10 中减去，得到剩余寿命 4 小时；无记忆性说明剩余期望仍为 10 小时。

### Question 2. Two Independent Poisson Processes

**题意：** 两个独立泊松过程的速率分别为 2、3。求合并后的首次到达的期望时间，以及过程 1 的第二次到达早于过程 2 的第一次到达的概率。

**考点：** 泊松过程合并（superposition）、指数竞争、事件类型序列。

**核心公式：**

$$
\min(S_1^1,S_1^2)\sim\operatorname{Exp}(\lambda_1+\lambda_2),\qquad p_i=\frac{\lambda_i}{\lambda_1+\lambda_2}.
$$

#### (a) 首次事件时间期望

两个过程的首次到达时间分别是独立的 $\operatorname{Exp}(2)$、$\operatorname{Exp}(3)$。任何一个先到达都算目标完成，因此取最小值：

$$
T=\min(S_1^1,S_1^2)\sim\operatorname{Exp}(5),\qquad E[T]=\boxed{\frac15}.
$$

#### (b) 先完成两次的概率

合并后的每个事件来自过程 1 的概率为 $p=2/5$，来自过程 2 的概率为 $3/5$。要在过程 2 第一次到达前完成过程 1 的两次到达，合并后的前两次事件都必须属于过程 1。事件类型相互独立，故

$$
P(S_2^1<S_1^2)=p^2=\left(\frac25\right)^2=\boxed{\frac4{25}}.
$$

**易错点：** $2/5$ 只是过程 1 赢得一次竞争的概率，不是连续赢得两次。也不必直接比较两个 Gamma 或指数变量并进行复杂积分。

### Question 3. Conditional Distribution of Arrival Times

**题意：** 已知齐次泊松过程前 6 个时间单位共发生 3 次到达，求前 2 个时间单位恰好到达一次的概率和三个有序到达时刻的条件联合密度。

**考点：** 条件二项分布（HW7 5.37）与条件到达时间定理（Theorem 5.2）。

**核心公式：** 对 $0<s<t$，

$$
N(s)\mid N(t)=n\sim\operatorname{Binomial}(n,s/t).
$$

$$
f(s_1,\ldots,s_n\mid N(t)=n)=\frac{n!}{t^n},\quad 0<s_1<\cdots<s_n<t.
$$

#### (a) 条件概率

已知总数为 3，而不是只知道平均到达率，故使用二项分布。每个无序到达点落在前两个时间单位的概率为 $2/6=1/3$。于是

$$
\begin{aligned}
P(N(2)=1\mid N(6)=3)&=\binom31\left(\frac13\right)\left(1-\frac13\right)^2\\
&=\boxed{\frac49}.
\end{aligned}
$$

也可利用贝叶斯公式与独立泊松增量推导：

$$
\frac{P(N(2)=1)P(N(6)-N(2)=2)}{P(N(6)=3)}=\binom31\frac26\left(\frac46\right)^2.
$$

#### (b) 条件联合密度

三个无序均匀点的联合密度为 $1/6^3$，但实际的三个到达时刻有序。每个有序结果对应 $3!$ 种无序排列，因此

$$
f(s_1,s_2,s_3\mid N(6)=3)=\frac{3!}{6^3}=\frac6{216}=\boxed{\frac1{36}}.
$$

仅在 $0<s_1<s_2<s_3<6$ 上取上述密度，其他位置为 0。

**易错点：** 不要写成 $1/216$（漏乘 $3!$）；不要认为各有序到达时刻独立均匀。给定总数后结果中原速率 $\lambda$ 会被消去。

### Question 4. Nonhomogeneous Poisson Process

**题意：** 到达强度为 $\lambda(t)=2+t$，求 $(1,3]$ 内的期望事件数和无事件概率。

**考点：** 非齐次泊松过程的区间计数、均值函数与零事件概率。

**核心公式：**

$$
m(t)=\int_0^t\lambda(u)\,du,\quad N(b)-N(a)\sim\operatorname{Poisson}(m(b)-m(a)),\quad P(\operatorname{Poisson}(m)=0)=e^{-m}.
$$

#### (a) 先求积分参数

$$
\begin{aligned}
m(3)-m(1)&=\int_1^3(2+u)\,du\\
&=\left[2u+\frac{u^2}{2}\right]_1^3\\
&=(6+4.5)-(2+0.5)=\boxed{8}.
\end{aligned}
$$

也可以按梯形面积计算：两端速率为 3、5，区间长度为 2，故 $(3+5)\times2/2=8$。

#### (b) 使用泊松分布计算零事件概率

$$
N(3)-N(1)\sim\operatorname{Poisson}(8).
$$

所以

$$
P(N(3)-N(1)=0)=e^{-8}\frac{8^0}{0!}=\boxed{e^{-8}}.
$$

**易错点：** 积分区间是 $(1,3]$，不是从 0 到 3；不能用终点瞬时速率 5 乘以区间长度 2。

### Question 5. Total Sales Revenue

**题意：** 订单以每小时 3 单的速率到达，单笔金额为 10、20、40 元，概率分别为 0.2、0.5、0.3。求前两小时营业收入的期望与方差。

**考点：** 复合泊松过程的随机求和、二阶原点矩。

**核心公式：** 设 $X(t)=\sum_{i=1}^{N(t)}Y_i$，其中 $Y_i$ 独立同分布且与计数过程独立，则

$$
E[X(t)]=\lambda tE[Y],\qquad \operatorname{Var}(X(t))=\lambda tE[Y^2].
$$

**第一步：** 两小时订单数 $N(2)\sim\operatorname{Poisson}(3\times2)=\operatorname{Poisson}(6)$。

**第二步：** 计算单笔订单金额的两个矩。

$$
\begin{aligned}
E[Y]&=10(0.2)+20(0.5)+40(0.3)\\
&=2+10+12=24,\\
E[Y^2]&=10^2(0.2)+20^2(0.5)+40^2(0.3)\\
&=20+200+480=700.
\end{aligned}
$$

#### (a) 期望

$$
E[X(2)]=6\times24=\boxed{144\ \text{yuan}}.
$$

#### (b) 方差

$$
\operatorname{Var}(X(2))=6\times700=\boxed{4200\ \text{yuan}^2}.
$$

**进一步理解：** 单笔订单金额的方差为 $700-24^2=124$。总收入的方差来自两个部分：固定订单数时金额的波动 $6\times124$，以及随机订单数造成的波动 $6\times24^2$。两者相加恰为 4200。

**易错点：** 不能只算 $6\operatorname{Var}(Y)=744$；这会遗漏订单数量的随机性。

---

## Part III. Problems（60分）

### Problem 1. 指数竞争与剩余寿命（10分）

来源：Homework 6, Exercise 5.30（保留原题所求量，增加两道基础小问）；5-1 Proposition 5.2。

**题目在研究什么：** 两个寿命从同一起点开始计时。第 (a) 问关注第一个死亡事件的时刻；第 (b) 问关注谁先死亡；第 (c) 问关注第一只死亡之后另一只的剩余时间。这三个随机量不同。

**考点：** 独立指数变量最小值（minimum）、指数竞争（exponential race）、无记忆性（memorylessness）、连续型全概率与全期望公式（law of total expectation）。

**必用公式：**

$$
\begin{gathered}
P(X>x)=e^{-\lambda x},\quad E[X]=1/\lambda,\\
\min(X_1,X_2)\sim\operatorname{Exp}(\lambda_1+\lambda_2),\\
P(X_1<X_2)=\frac{\lambda_1}{\lambda_1+\lambda_2},\\
(X-t\mid X>t)\sim\operatorname{Exp}(\lambda),\\
E[L]=P(D<C)E[L\mid D<C]+P(C<D)E[L\mid C<D].
\end{gathered}
$$

**解题路线：** 先求最小值的分布，再求先后顺序的概率，最后根据谁先死亡分类求另一只的剩余寿命期望。第 (b) 问明确要求 conditioning on $D$，不能只写出竞争公式而省略推导。

#### (a)（3分）

设 $M=\min\{D,C\}$。由于 $D,C$ 独立，对于 $x\geq0$，

$$
\begin{aligned}
P(M>x)&=P(D>x,C>x)\\
&=P(D>x)P(C>x)\\
&=e^{-(\lambda_d+\lambda_c)x}.
\end{aligned}
$$

因此

$$
\boxed{M\sim\operatorname{Exp}(\lambda_d+\lambda_c),\qquad E[M]=\frac1{\lambda_d+\lambda_c}.}
$$

评分点：正确建立最小值事件并使用独立性（1分）；分布（1分）；期望（1分）。

#### (b)（3分）

条件于 $D=x$，由于独立性，$P(C>x\mid D=x)=e^{-\lambda_c x}$。所以

$$
\begin{aligned}
P(D<C)&=\int_0^\infty P(C>x\mid D=x)f_D(x)\,dx\\
&=\int_0^\infty e^{-\lambda_c x}\lambda_d e^{-\lambda_d x}\,dx\\
&=\boxed{\frac{\lambda_d}{\lambda_d+\lambda_c}}.
\end{aligned}
$$

同理，$P(C<D)=\lambda_c/(\lambda_d+\lambda_c)$。由于寿命连续，同时死亡的概率为0。

评分点：正确条件化（1分）；积分（1分）；结果（1分）。

#### (c)（4分）

令 $L$ 表示第一只宠物死亡后另一只的额外寿命。根据无记忆性，

$$
E[L\mid D<C]=\frac1{\lambda_c},\qquad
E[L\mid C<D]=\frac1{\lambda_d}.
$$

注意：狗先死亡，剩余的是猫，反之亦然。

为什么条件于 $D<C$ 后猫的剩余寿命仍服从原来的指数分布？先固定死亡时刻 $D=x$，此时条件 $D<C$ 等价于 $C>x$。由无记忆性，对 $z\geq0$，

$$
P(C-x>z\mid C>x,D=x)=e^{-\lambda_c z}.
$$

这个结果不依赖 $x$。再对狗死亡的时刻解除条件，剩余寿命的分布仍为 $\operatorname{Exp}(\lambda_c)$。同理可处理猫先死亡的情况。这里的剩余寿命不是两只宠物寿命的最大值本身，而是最大值减最小值。

由全期望公式，

$$
\begin{aligned}
E[L]&=\frac{\lambda_d}{\lambda_d+\lambda_c}\frac1{\lambda_c}
+\frac{\lambda_c}{\lambda_d+\lambda_c}\frac1{\lambda_d}\\
&=\boxed{\frac{\lambda_d^2+\lambda_c^2}{\lambda_d\lambda_c(\lambda_d+\lambda_c)}}.
\end{aligned}
$$

另一种等价方法：$L=|D-C|=D+C-2\min(D,C)$，于是 $E[L]=1/\lambda_d+1/\lambda_c-2/(\lambda_d+\lambda_c)$，化简得到相同结果。

评分点：正确识别两种剩余寿命（2分）；全期望列式及计算（2分）。等价恒等式解法可得满分。

---

### Problem 2. 随机服务时间内的泊松到达（10分）

来源：Homework 7, Exercise 5.55（原题加两个基础小问）。

**题目在研究什么：** 指定顾客离开后，还留在系统中的人究竟是谁？由于单窗口且先到先服务（FCFS），指定顾客之后到达的人不能提前接受服务。所求剩余人数就等于指定顾客在系统内的总停留时间内的新到达人数。

**考点：** 指数无记忆性、独立同速率指数变量之和（Gamma distribution）、随机时间内的泊松计数（mixed Poisson random variable）、连续型全概率公式、负二项分布（negative binomial distribution）、全期望公式。

**必用公式：**

$$
\begin{gathered}
T=\sum_{i=1}^{n}V_i,\quad V_i\overset{\mathrm{i.i.d.}}{\sim}\operatorname{Exp}(\mu),\\
f_T(u)=\frac{\mu^n u^{n-1}e^{-\mu u}}{(n-1)!},\quad E[T]=\frac n\mu,\\
X\mid T=u\sim\operatorname{Poisson}(\lambda u),\\
P(X=k)=\int_0^\infty P(X=k\mid T=u)f_T(u)\,du,\\
\int_0^\infty u^{a-1}e^{-bu}\,du=\frac{\Gamma(a)}{b^a},\quad a,b>0.
\end{gathered}
$$

当 $a$ 为正整数时，$\Gamma(a)=(a-1)!$。

**解题路线：** 识别服务段数 $n$ → 求总停留时间 $T$ 的 Gamma 分布 → 条件于 $T$ 将新到达数化为普通泊松变量 → 积分得到无条件分布。注意 $n-1$ 是已有的其他顾客数，还要算上指定顾客自己的服务时间。

#### (a)（3分）

指定顾客到达时前面有 $n-1$ 人。在他离开之前，一共需要完成 $n$ 次服务。若已有顾客正在服务，利用无记忆性，其剩余服务时间仍服从 $\operatorname{Exp}(\mu)$。

因此 $T$ 是 $n$ 个独立同分布指数服务时间之和：

$$
\boxed{T\sim\operatorname{Gamma}(n,\mu)}.
$$

速率参数为 $\mu$，密度为

$$
f_T(u)=\frac{\mu^n u^{n-1}e^{-\mu u}}{(n-1)!},\qquad u>0.
$$

评分点：识别共 $n$ 段服务时间及无记忆性（2分）；Gamma 分布（1分）。

#### (b)（5分）

先到先服务意味着指定顾客离开时，原有顾客均已离开，而在他之后到达的顾客均未完成服务，仍在系统中。因此 $X$ 等于其停留期间的新到达数。

$T$ 独立于未来到达过程。条件于 $T=u$：

$$
X\mid T=u\sim\operatorname{Poisson}(\lambda u).
$$

利用全概率公式，对于 $k=0,1,2,\ldots$，

$$
\begin{aligned}
P(X=k)&=\int_0^\infty e^{-\lambda u}\frac{(\lambda u)^k}{k!}
\frac{\mu^n u^{n-1}e^{-\mu u}}{(n-1)!}\,du\\
&=\frac{\lambda^k\mu^n}{k!(n-1)!}\int_0^\infty u^{n+k-1}e^{-(\lambda+\mu)u}\,du\\
&=\frac{\lambda^k\mu^n}{k!(n-1)!}\frac{(n+k-1)!}{(\lambda+\mu)^{n+k}}.
\end{aligned}
$$

最终

$$
\boxed{P(X=k)=\binom{n+k-1}{k}
\left(\frac{\mu}{\lambda+\mu}\right)^n
\left(\frac{\lambda}{\lambda+\mu}\right)^k,\quad k\geq0.}
$$

这是统计第 $n$ 次成功前失败次数的负二项分布（negative binomial distribution）。

**积分为什么能这么化简？** 此处 $a=n+k$、$b=\lambda+\mu$，因此 Gamma 积分给出 $(n+k-1)!/(\lambda+\mu)^{n+k}$。将阶乘组合成二项式系数：

$$
\frac{(n+k-1)!}{k!(n-1)!}=\binom{n+k-1}{k},
$$

再把 $\lambda^k\mu^n$ 与分母 $ (\lambda+\mu)^{n+k}$ 分成两个幂次，就得到负二项分布的标准形式。

**易错点：** 虽然 $E[X]=\lambda E[T]$，但不能把 $T$ 替换为 $E[T]$ 就认定 $X\sim\operatorname{Poisson}(\lambda E[T])$。随机服务时间造成额外的波动。例如本题利用全方差公式可得到 $\operatorname{Var}(X)=n\lambda/\mu+n\lambda^2/\mu^2$，一般不等于均值。这是对原题的检验和补充，不另计分。

**等价解法：** 在指定顾客离开前服务器始终忙碌，每次事件为服务完成的概率为 $p=\mu/(\lambda+\mu)$，为新到达的概率为 $q=\lambda/(\lambda+\mu)$。由指数无记忆性，事件类型可以按独立伯努利序列处理。第 $n$ 次服务完成前恰有 $k$ 次新到达的概率为 $\binom{n+k-1}{k}p^nq^k$。最后一个事件必须是服务完成。

评分点：识别 $X$ 统计的对象（1分）；条件泊松分布（1分）；积分与化简（2分）；正确概率质量函数与范围（1分）。合理使用竞争事件的负二项分布推导也可得满分。

#### (c)（2分）

$$
\begin{aligned}
E[X]&=E[E[X\mid T]]\\
&=\lambda E[T]\\
&=\boxed{\frac{n\lambda}{\mu}}.
\end{aligned}
$$

也可使用负二项分布的均值。正确列式1分，答案1分。

---

### Problem 3. 条件到达时间与随机衰减（10分）

来源：Homework 7, Exercise 5.68；5-2 Example 5.21 和 Theorem 5.2。试卷直接定义了第二问的 $D(t)$，无需再翻阅课件。

**题目在研究什么：** 每次冲击的初始大小和发生时间都随机。早到的冲击衰减更久，因此不能简单使用事件次数乘以平均初始振幅。本题第 (a) 问求时间加权随机和的期望，第 (b) 问要求证明同分布而不是仅证明均值相等。

**考点：** 条件到达时间定理（order statistics of i.i.d. uniform random variables）、期望线性性、全期望公式、均匀分布的时间反射对称性（time reflection）。

**必用公式：**

$$
\begin{gathered}
N(t)\sim\operatorname{Poisson}(\lambda t),\quad E[N(t)]=\lambda t,\\
(S_1,\ldots,S_n)\mid N(t)=n\overset d=(U_{(1)},\ldots,U_{(n)}),\\
U_i\overset{\mathrm{i.i.d.}}{\sim}U(0,t),\qquad E[g(U)]=\frac1t\int_0^tg(u)\,du,\\
\sum_{i=1}^ng(U_{(i)})=\sum_{i=1}^ng(U_i),\qquad U\overset d=t-U.
\end{gathered}
$$

**解题路线：** 先固定冲击次数 $n$，利用振幅与到达时间的独立性提取均值 $\mu$，再利用求和不受排序影响，将时间权重转换为均匀变量上的积分，最后解除条件。第二问利用反射对称性直接说明分布不变。

#### (a)（6分）

给定 $N(t)=n$，有

$$
E[A(t)\mid N(t)=n]
=E\left[\sum_{i=1}^n A_i e^{-\alpha(t-S_i)}\mid N(t)=n\right].
$$

因为各振幅独立于到达过程，且 $E[A_i]=\mu$，

$$
E[A(t)\mid N(t)=n]
=\mu E\left[\sum_{i=1}^n e^{-\alpha(t-S_i)}\mid N(t)=n\right].
$$

根据条件到达时间定理，给定 $N(t)=n$，有序到达时刻等同于 $n$ 个独立 $U(0,t)$ 随机变量的次序统计量。由于求和不受排序影响，设 $U\sim U(0,t)$：

$$
\begin{aligned}
E[A(t)\mid N(t)=n]
&=n\mu E[e^{-\alpha(t-U)}]\\
&=\frac{n\mu}{t}\int_0^t e^{-\alpha(t-u)}\,du\\
&=\frac{n\mu}{\alpha t}(1-e^{-\alpha t}).
\end{aligned}
$$

最后对 $N(t)$ 取期望：

$$
\begin{aligned}
E[A(t)]&=\frac{\mu}{\alpha t}(1-e^{-\alpha t})E[N(t)]\\
&=\boxed{\frac{\lambda\mu}{\alpha}(1-e^{-\alpha t})}.
\end{aligned}
$$

当 $n=0$ 时，条件期望为0，与公式一致。

**关键步骤再解释：** 给定 $N(t)=n$ 时，不能直接断言每个有序到达时间 $S_i$ 均为独立均匀变量。我们能够替换为 $U_i$，是因为先利用 $E[A_i]=\mu$ 消除了各个独立随机振幅，然后对所有时间权重求和；排序不会改变这一个和。积分可令 $v=t-u$，于是

$$
\int_0^t e^{-\alpha(t-u)}du=\int_0^t e^{-\alpha v}dv=\frac{1-e^{-\alpha t}}{\alpha}.
$$

**结果检查：** 当 $\alpha\downarrow0$ 时，$\frac{1-e^{-\alpha t}}{\alpha}\to t$，因此结果退化为无衰减时的期望总振幅 $\lambda t\mu$，符合直觉。

评分点：条件于 $N(t)$ 并利用振幅独立性（2分）；正确使用均匀次序统计量及排序不影响求和（2分）；积分（1分）；全期望与答案（1分）。原题指定条件于 $N(t)$，应体现这一过程。

#### (b)（4分）

对于固定的 $t>0$，给定 $N(t)=n$，无序到达点具有 $n$ 个独立 $U(0,t)$ 随机变量的分布。

若 $U\sim U(0,t)$，则 $t-U\overset{d}{=}U$。因此对所有到达点作时间反射 $u\mapsto t-u$，不会改变无序到达点的联合分布。

令各振幅随对应的到达点一同反射。由于振幅独立同分布且独立于到达过程，反射后的带标记到达点仍与原来的联合分布相同。折现项 $e^{-\alpha S_i}$ 在反射后变为 $e^{-\alpha(t-S_i)}$。

所以在给定 $N(t)$ 的条件下，两种加权总和同分布；解除条件后仍有

$$
\boxed{A(t)\overset{d}{=}D(t)}.
$$

这是固定 $t$ 的边缘分布相同，不是两个过程在所有时刻的联合分布都相同。

英文证明可写：

*Conditional on $N(t)=n$, the unordered arrival times are distributed as $n$ independent uniform random variables on $(0,t)$. Reflecting each arrival time about $t/2$ preserves their joint distribution. The i.i.d. amplitudes, independent of the arrival times, may be carried along with the reflected points. Hence the two sums have the same conditional distribution and therefore the same unconditional distribution.*

评分点：条件均匀分布（1分）；时间反射保持分布（1分）；振幅独立性及随点反射（1分）；同分布结论（1分）。仅证明期望相等不足以证明同分布。

---

### Problem 4. 无限服务窗口（10分）

来源：Homework 7 / Homework 8, Exercise 5.63（完整原题，保留作业提示）。

**题目在研究什么：** 系统有无限窗口，顾客可以同时接受服务，因此未来人数不是“旧人数＋所有新到达数”，而是“仍在服务的旧顾客＋仍在服务的新顾客”。本题的三个小问必须先明确被计数对象。

**考点：** 指数无记忆性、二项分布、时间相关的独立泊松筛选（Proposition 5.6）、条件期望和条件方差、随机观察时刻下的全概率积分。

**必用公式：**

$$
\begin{gathered}
P(V>x)=e^{-\mu x},\quad V\sim\operatorname{Exp}(\mu),\\
Y\sim\operatorname{Binomial}(n,p)\ \Longrightarrow\ E[Y]=np,\ \operatorname{Var}(Y)=np(1-p),\\
Z\sim\operatorname{Poisson}(m)\ \Longrightarrow\ E[Z]=\operatorname{Var}(Z)=m,\ P(Z=0)=e^{-m},\\
m=\lambda\int_a^b p(u)\,du,\\
P(A)=\int_0^\infty P(A\mid T=u)f_T(u)\,du.
\end{gathered}
$$

筛选公式中的 $p(u)$ 必须是“在时刻 $u$ 到达的这个顾客满足最终统计条件的概率”，积分区间只包括被考虑的原始到达时段。

**解题路线：** (a)(b) 先写 $X(s+t)=Y_t+Z_t$，再分别确定旧顾客的二项分布和新顾客的泊松分布；(c) 先将原顾客的离开时刻固定下来，再筛选那个时刻仍在系统内的新顾客，最后对随机离开时刻积分。

#### (a)（3分）

给定 $X(s)=n$，令 $Y_t$ 为原有 $n$ 名顾客中在 $s+t$ 仍存在的人数；$Z_t$ 为 $(s,s+t]$ 内新到达、并且在 $s+t$ 仍存在的人数。则

$$
X(s+t)=Y_t+Z_t.
$$

由指数分布的无记忆性，每位旧顾客仍然存在的概率为 $e^{-\mu t}$，故条件于 $X(s)=n$，

$$
Y_t\sim\operatorname{Binomial}(n,e^{-\mu t}).
$$

在 $s+u$ 时刻到达的新顾客（$0<u\leq t$），仍在系统中的概率为 $e^{-\mu(t-u)}$。根据时间相关的独立泊松筛选，

$$
\begin{aligned}
Z_t&\sim\operatorname{Poisson}(m(t)),\\
m(t)&=\lambda\int_0^t e^{-\mu(t-u)}\,du=\frac\lambda\mu(1-e^{-\mu t}).
\end{aligned}
$$

旧顾客的数量固定为 $n$，所以筛选剩余顾客用二项分布；新顾客的总到达数本身服从泊松分布，所以筛选之后仍是泊松分布。两组独立，是因为旧顾客的剩余服务时间与未来到达及新顾客的服务时间独立。新顾客的积分中令 $v=t-u$，可得到 $\lambda\int_0^t e^{-\mu v}dv$，这也解释了为什么保留概率不是对所有新顾客统一取 $e^{-\mu t}$：他们的到达时刻不同。

由期望可加性，

$$
\boxed{E[X(s+t)\mid X(s)=n]=ne^{-\mu t}+\frac\lambda\mu(1-e^{-\mu t}).}
$$

评分点：旧顾客二项分布（1分）；新顾客泊松分布及正确均值（1分）；期望（1分）。

#### (b)（3分）

根据条件独立性，方差等于两个方差之和：

$$
\begin{aligned}
\operatorname{Var}(X(s+t)\mid X(s)=n)
&=\operatorname{Var}(Y_t\mid X(s)=n)+\operatorname{Var}(Z_t\mid X(s)=n)\\
&=ne^{-\mu t}(1-e^{-\mu t})+\frac\lambda\mu(1-e^{-\mu t}).
\end{aligned}
$$

因此

$$
\boxed{\operatorname{Var}(X(s+t)\mid X(s)=n)=ne^{-\mu t}(1-e^{-\mu t})+\frac\lambda\mu(1-e^{-\mu t}).}
$$

评分点：条件独立（1分）；二项与泊松方差（1分）；答案（1分）。

#### (c)（4分）

将当前时刻作为0。设原有顾客的剩余服务时间为 $T$，则 $T\sim\operatorname{Exp}(\mu)$，且独立于未来到达及新顾客服务时间。

给定 $T=u$，原顾客离开时仍存在的新顾客数服从

$$
Z_T\mid T=u\sim\operatorname{Poisson}\left(\frac\lambda\mu(1-e^{-\mu u})\right).
$$

所求事件为 $Z_T=0$。注意不是在 $(0,T]$ 内没有任何到达。

利用全概率公式：

$$
\begin{aligned}
p&=\int_0^\infty P(Z_T=0\mid T=u)f_T(u)\,du\\
&=\int_0^\infty\exp\left[-\frac\lambda\mu(1-e^{-\mu u})\right]\mu e^{-\mu u}\,du.
\end{aligned}
$$

令 $v=1-e^{-\mu u}$，则 $dv=\mu e^{-\mu u}\,du$，积分上下限由 $0,\infty$ 变为 $0,1$。

$$
\begin{aligned}
p&=\int_0^1e^{-\lambda v/\mu}\,dv\\
&=\boxed{\frac\mu\lambda(1-e^{-\lambda/\mu})}.
\end{aligned}
$$

评分点：原顾客的剩余时间分布及独立性（1分）；随机时刻的条件筛选及零计数事件（1分）；积分列式（1分）；换元计算及答案（1分）。

常见错误：$\mu/(\lambda+\mu)$ 只表示在原顾客离开之前没有新顾客到达的概率，遗漏了新顾客到达并提前离开的情形。

**特别容易混淆的地方：** 假如新顾客在原顾客离开之前到达，并且服务时间很短，在原顾客离开时他已经离开。那么这条样本路径应该计入题目所求事件。只有在原顾客离开时仍存在的新顾客，才会阻止系统变空。

例如取 $\lambda=\mu=1$，正确概率为 $1-e^{-1}\approx0.6321$，而“期间无新到达”的概率仅为 $1/2$。后者是前者的子事件。

**额外检查：** (a) 的结果可写为 $\lambda/\mu+(n-\lambda/\mu)e^{-\mu t}$。当 $t=0$ 时等于 $n$；(b) 在 $t=0$ 时为 0；当 $t\to\infty$ 时两者均趋于 $\lambda/\mu$，与无限服务窗口系统的长期人数分布相符。

---

### Problem 5. 非齐次泊松过程（10分）

来源：Homework 9, Exercise 5.78（保留原题速率和原问，增加两道简单概率应用）；5-3 Definition 5.3 和 Theorem 5.3。

**考点：** 非齐次泊松过程（NHPP）、分段强度函数（piecewise intensity function）、均值函数、独立增量、泊松分布的零事件概率和补事件。

**必用公式：** 对区间 $(a,b]$，

$$
\begin{gathered}
m(t)=\int_0^t\lambda(u)\,du,\\
N(b)-N(a)\sim\operatorname{Poisson}(m(b)-m(a)),\\
P(N(b)-N(a)=0)=e^{-[m(b)-m(a)]},\\
P(N(b)-N(a)\geq1)=1-e^{-[m(b)-m(a)]}.
\end{gathered}
$$

线性强度在区间上的积分等于梯形面积，即两端速率的平均值乘以区间长度。非齐次泊松过程仍有独立增量，但通常没有平稳增量。

**解题路线：** 统一以 8:00 为时间原点，先将四段强度明确写成函数，分别积分得到各段参数；全天参数是四段参数之和。第 (c) 问只约束两个不相交时间段，因此利用独立增量将相应概率相乘。

#### (a)（6分）

从8 A.M.开始计时，以小时为单位。由题意强度函数为

$$
\lambda(u)=\begin{cases}
4,&0\leq u<2,\\
8,&2\leq u<4,\\
8+(u-4),&4\leq u<6,\\
10-2(u-6),&6\leq u\leq9.
\end{cases}
$$

中午 12 点到 14 点的强度斜率为 $(10-8)/2=1$，下午 14 点到 17 点的强度斜率为 $(4-10)/3=-2$，这就是分段函数中 $8+(u-4)$ 和 $10-2(u-6)$ 的来源。各段贡献如下：

| 实际时段 | 长度（小时） | 强度（人/小时） | 积分参数 |
| --- | ---: | --- | ---: |
| 8–10 | 2 | 4 | 8 |
| 10–12 | 2 | 8 | 16 |
| 12–14 | 2 | 8 到 10 | 18 |
| 14–17 | 3 | 10 到 4 | 21 |

全天累计强度即均值函数：

$$
\begin{aligned}
m(9)&=\int_0^9\lambda(u)\,du\\
&=4(2)+8(2)+\frac{8+10}{2}(2)+\frac{10+4}{2}(3)\\
&=8+16+18+21=63.
\end{aligned}
$$

因此

$$
\boxed{K\sim\operatorname{Poisson}(63),\qquad
P(K=k)=e^{-63}\frac{63^k}{k!},\quad k=0,1,2,\ldots.}
$$

评分点：正确识别四个区间的速率（2分，可用图形或分段公式）；正确积分/梯形面积（2分）；得到63（1分）；正确分布（1分）。

#### (b)（2分）

12 P.M.至2 P.M.的计数为 $\operatorname{Poisson}(18)$。所以

$$
\boxed{P(N(6)-N(4)=0)=e^{-18}}.
$$

参数1分，零次概率1分。

#### (c)（2分）

8–10 A.M.的到达人数服从 $\operatorname{Poisson}(8)$，2–5 P.M.的到达人数服从 $\operatorname{Poisson}(21)$。两个区间不相交，计数独立。因此

$$
\boxed{P(N(2)=0,\ N(9)-N(6)\geq1)=e^{-8}(1-e^{-21}).}
$$

使用独立增量1分，正确答案1分。非齐次泊松过程虽不一定具有平稳增量，但具有独立增量。

---

### Problem 6. 复合泊松过程的条件期望和方差（10分）

来源：Homework 9, Exercise 5.85（完整原题的两问）；5-3 第15页（期望与方差的推导）。

**题目在研究什么：** 这是随机数量的随机变量之和。题目故意给了两种不同的历史信息：已知实际累计金额 $X(s)$，或者只知道过去发生的次数 $N(s)$。未来增量独立，但过去部分的条件期望不同。

**考点：** 复合泊松过程（compound Poisson process）、独立且平稳的增量、随机求和、全期望公式、全方差公式（law of total variance）。

**必用公式：**

$$
\begin{gathered}
X(t)-X(s)=\sum_{i=N(s)+1}^{N(t)}X_i,\\
N(t)-N(s)\sim\operatorname{Poisson}(\lambda(t-s)),\\
E[X(t)-X(s)]=\lambda(t-s)\mu_Y,\\
E[X(t)\mid N(t)=n]=n\mu_Y,\\
\operatorname{Var}(X(t)\mid N(t)=n)=n\sigma_Y^2,\\
\operatorname{Var}(W)=E[\operatorname{Var}(W\mid Z)]+\operatorname{Var}(E[W\mid Z]).
\end{gathered}
$$

**解题路线：** 先拆分过去与未来，再判断条件中哪部分已经固定。第 (c) 问明确要求 conditioning on $N(t)$，所以需要写出条件期望和条件方差，不能只写最终的复合泊松过程公式。

#### (a)（3分）

将 $X(t)$ 分成过去的累计总量与未来增量：

$$
X(t)=X(s)+[X(t)-X(s)].
$$

根据复合泊松过程的独立增量性质，未来增量与 $X(s)$ 独立，其期望为

$$
E[X(t)-X(s)]=\lambda(t-s)\mu_Y.
$$

因此

$$
\boxed{E[X(t)\mid X(s)]=X(s)+\lambda(t-s)\mu_Y.}
$$

评分点：分解（1分）；未来独立增量的期望（1分）；结果（1分）。

#### (b)（3分）

现在只知道时刻 $s$ 的事件次数 $N(s)$，所以过去的累计总量还具有随机性。由各次事件大小与计数过程独立，

$$
E[X(s)\mid N(s)]=\mu_Y N(s).
$$

未来增量也独立于 $N(s)$，其期望为 $\lambda(t-s)\mu_Y$。

所以

$$
\begin{aligned}
E[X(t)\mid N(s)]&=E[X(s)\mid N(s)]+E[X(t)-X(s)\mid N(s)]\\
&=\boxed{\mu_Y[N(s)+\lambda(t-s)]}.
\end{aligned}
$$

评分点：过去累计量的条件期望（1分）；未来增量独立性（1分）；结果（1分）。

#### (c)（4分）

给定 $N(t)=n$，$X(t)$ 为 $n$ 个独立同分布随机变量的和。因此

$$
E[X(t)\mid N(t)]=N(t)\mu_Y,\qquad
\operatorname{Var}(X(t)\mid N(t))=N(t)\sigma_Y^2.
$$

利用全期望公式，

$$
E[X(t)]=\mu_Y E[N(t)]=\boxed{\lambda t\mu_Y}.
$$

利用全方差公式，

$$
\begin{aligned}
\operatorname{Var}(X(t))
&=E[\operatorname{Var}(X(t)\mid N(t))]+\operatorname{Var}(E[X(t)\mid N(t)])\\
&=\sigma_Y^2 E[N(t)]+\mu_Y^2\operatorname{Var}(N(t))\\
&=\boxed{\lambda t(\sigma_Y^2+\mu_Y^2)}\\
&=\lambda t E[X_1^2].
\end{aligned}
$$

评分点：条件期望与条件方差（1分）；全期望计算（1分）；全方差列式（1分）；正确化简（1分）。

**为什么增量独立？** 泊松计数过程在不相交区间的事件次数独立，事件大小又独立同分布且独立于整个计数过程。给定各区间的计数后，各区间使用互不相同的一组事件大小；其条件分布只依赖各自的事件数。因此解除计数条件后，各区间累计量仍独立，未来增量也独立于过去的计数。

**两种条件信息的比较：** 如果每笔订单的平均金额为 20 元，未来期望增加 60 元，那么已知过去实际金额为 90 元时，未来总金额的条件期望为 150 元；若只知道过去有 4 单，则过去金额的条件期望为 $4\times20=80$ 元，未来总金额的条件期望为 140 元。这里的数值只是帮助理解，不是原题数据。

**易错点：** 第 (b) 问不能直接写 $X(s)$ 加上未来增量期望，因为只知道 $N(s)$，不知道 $X(s)$ 的实际值。第 (c) 问不能把随机的 $N(t)$ 当成常数，否则会遗漏 $\lambda t\mu_Y^2$ 这一方差项。

---

## Part IV. Supplementary Homework Problems — Solutions（不计分）

### A1. Superposition of Poisson Processes（HW6 5.40）

**考点：** 齐次泊松过程的定义（5-1 Definition 5.2）、独立增量、小区间概率、无穷小量的运算。

**核心公式：** 若 $N_i$ 的速率为 $\lambda_i$，令 $\Delta N_i=N_i(t+h)-N_i(t)$，则

$$
\begin{gathered}
N_i(0)=0,\quad P(\Delta N_i=0)=1-\lambda_i h+o(h),\\
P(\Delta N_i=1)=\lambda_i h+o(h),\quad P(\Delta N_i\geq2)=o(h).
\end{gathered}
$$

**证明思路：** 按定义依次验证合并过程的初始值、计数过程性质、独立增量、恰好一次事件概率及至少两次事件概率。题目明确要求使用小区间定义，不能只根据独立泊松变量之和的分布直接得出结论。

需证明合并后的整个过程符合 Definition 5.2，而不是只证明固定时刻的边缘分布为泊松分布。

设 $N(t)=N_1(t)+N_2(t)$，则 $N(t)$ 是计数过程，且 $N(0)=0$。由于两个过程相互独立且分别具有独立增量，合并后的过程也具有独立增量。

令

$$
\Delta N_i=N_i(t+h)-N_i(t),\qquad i=1,2.
$$

由泊松过程的小时间区间性质，

$$
P(\Delta N_i=1)=\lambda_i h+o(h),\quad
P(\Delta N_i=0)=1-\lambda_i h+o(h).
$$

由于两过程独立，

$$
\begin{aligned}
P(\Delta N=1)
&=P(\Delta N_1=1)P(\Delta N_2=0)+P(\Delta N_1=0)P(\Delta N_2=1)\\
&=[\lambda_1 h+o(h)][1-\lambda_2 h+o(h)]\\
&\quad+[1-\lambda_1 h+o(h)][\lambda_2 h+o(h)]\\
&=(\lambda_1+\lambda_2)h+o(h).
\end{aligned}
$$

同理，

$$
\begin{aligned}
P(\Delta N=0)
&=[1-\lambda_1h+o(h)][1-\lambda_2h+o(h)]\\
&=1-(\lambda_1+\lambda_2)h+o(h).
\end{aligned}
$$

因此

$$
P(\Delta N\geq2)=1-P(\Delta N=0)-P(\Delta N=1)=o(h).
$$

综上，$N(t)$ 满足泊松过程的定义，速率为 $\boxed{\lambda_1+\lambda_2}$。

**独立增量的进一步说明：** 对任意互不相交的区间 $I_1,\ldots,I_m$，两个原过程中各自的区间增量独立，并且两过程相互独立。因此由这两个过程构成的所有区间增量向量也相互独立，对每个向量取分量之和后，仍保持不同区间的独立性。

**无穷小的运算：** 展开 $[\lambda_1h+o(h)][1-\lambda_2h+o(h)]$ 时，首项为 $\lambda_1h$，其余如 $-\lambda_1\lambda_2h^2$ 都是 $o(h)$。不需要逐个求出高阶项的具体值。

**考试答题要求：** 证明的是过程，而非单一时刻的随机变量。结尾需要明确指出全部定义条件已验证。

---

### A2. A Batch-Service System（HW6 5.42）

**考点：** 随机服务时间内的到达计数、连续型全概率公式、离散时间马尔可夫链（DTMC）的状态定义与转移概率。

**核心公式：** 给定服务时长 $T=u$，$A\mid T=u\sim\operatorname{Poisson}(\lambda u)$；再利用条件密度计算混合分布：

$$
P(A=k\mid X_n=i)=\int_0^\infty P(A=k\mid T=u,X_n=i)g_i(u)\,du.
$$

马尔可夫性要验证给定当前状态后下一状态的条件分布不再依赖更早的历史。

**解题思路：** 一批服务结束时，期间新到达的顾客全部进入下一批。但是若期间到达数为零，服务器会等待下一名顾客到来。因此下一批大小不是简单等于到达数，而是二者的最大值 $\max\{1,A\}$。

状态空间是 $\{1,2,3,\ldots\}$，因为这里只记录实际开始的服务批次，空闲期间不构成大小为0的服务批次。

给定 $X_n=i$，令 $T$ 为本批服务时间，其条件密度为 $g_i(u)$；令 $A$ 为本批服务期间到达的顾客数量。

条件于 $T=u$，有

$$
A\mid(T=u,X_n=i)\sim\operatorname{Poisson}(\lambda u).
$$

于是对随机服务时间积分：

$$
q_{ik}:=P(A=k\mid X_n=i)=\int_0^\infty e^{-\lambda u}\frac{(\lambda u)^k}{k!}g_i(u)\,du.
$$

如果 $A\geq1$，所有这些新顾客组成下一批；如果 $A=0$，服务器等待下一位顾客到达，并开始人数为1的新批次。所以 $X_{n+1}=\max\{1,A\}$。

在题设的独立性条件下，下一批人数的条件分布只取决于当前批次人数。因此这是时齐次马尔可夫链，且

$$
\boxed{P_{ij}=\begin{cases}
\displaystyle\int_0^\infty e^{-\lambda u}(1+\lambda u)g_i(u)\,du,&j=1,\\[8pt]
\displaystyle\int_0^\infty e^{-\lambda u}\frac{(\lambda u)^j}{j!}g_i(u)\,du,&j\geq2.
\end{cases}}
$$

这里 $P_{i1}=q_{i0}+q_{i1}$，两种情形都对应下一批恰好1人。不能直接将平均服务时间代入泊松分布求完整概率质量函数。

**公式检查：** 当 $j\geq2$ 时，只有 $A=j$ 一种情况；当 $j=1$ 时，$A=0$ 与 $A=1$ 都会导致下一批为 1 人。由于 $q_{ik}$ 是一个合法的概率质量函数，故

$$
\sum_{j=1}^\infty P_{ij}=q_{i0}+q_{i1}+\sum_{j=2}^\infty q_{ij}=1.
$$

这说明写出的转移矩阵每行之和为 1。虽然顾客在连续时间到达，但下标 $n$ 是服务批次编号，因此题目要求的是离散时间马尔可夫链，不是 CTMC。

---

### A3. Four Types of Cars（HW7 5.59）

**考点：** 多类独立泊松拆分、独立事件概率乘法、已知两类总数后的条件二项分布。

**核心公式：**

$$
N_i(t)\sim\operatorname{Poisson}(\lambda p_it),\quad P(N_i(t)=0)=e^{-\lambda p_it},\quad P(N_i(t)\geq1)=1-e^{-\lambda p_it}.
$$

若 $U,V$ 为独立泊松变量，均值分别为 $m_1,m_2$，且 $m_1+m_2>0$，则

$$
U\mid U+V=n\sim\operatorname{Binomial}\left(n,\frac{m_1}{m_1+m_2}\right).
$$

**解题思路：** 第 (a) 问没有固定总数，因此四个分类计数独立；第 (b) 问固定了第一、二类的总数，必须使用条件二项分布，而不能继续认为这两类条件独立。

由独立泊松拆分，$N_i(t)\sim\operatorname{Poisson}(\lambda p_i t)$，四个计数相互独立。

(a) 所求事件为前三类计数均至少为1，第四类计数为0：

$$
\begin{aligned}
&P(N_1(t)\geq1,N_2(t)\geq1,N_3(t)\geq1,N_4(t)=0)\\
&=P(N_4(t)=0)\prod_{i=1}^3 P(N_i(t)\geq1)\\
&=\boxed{e^{-\lambda p_4 t}\prod_{i=1}^3(1-e^{-\lambda p_i t})}.
\end{aligned}
$$

(b) 给定第一、第二类合计6辆，只在这两种类型之间考虑分类概率：

$$
N_1(t)\mid [N_1(t)+N_2(t)=6]\sim\operatorname{Binomial}\left(6,\frac{p_1}{p_1+p_2}\right).
$$

因此

$$
\boxed{P(N_1(t)=4\mid N_1(t)+N_2(t)=6)=\binom64\left(\frac{p_1}{p_1+p_2}\right)^4\left(\frac{p_2}{p_1+p_2}\right)^2=\frac{15p_1^4p_2^2}{(p_1+p_2)^6}}.
$$

**第 (b) 问的公式来源：** 不妨令 $m_1=\lambda p_1t,m_2=\lambda p_2t$。利用独立性与条件概率，

$$
\begin{aligned}
P(N_1(t)=4\mid N_1(t)+N_2(t)=6)
&=\frac{P(N_1(t)=4)P(N_2(t)=2)}{P(N_1(t)+N_2(t)=6)}\\
&=\frac{e^{-m_1}m_1^4/4!\; e^{-m_2}m_2^2/2!}{e^{-(m_1+m_2)}(m_1+m_2)^6/6!}\\
&=\binom64\left(\frac{m_1}{m_1+m_2}\right)^4\left(\frac{m_2}{m_1+m_2}\right)^2.
\end{aligned}
$$

代入后 $\lambda t$ 被约去。题目只给定第一、第二类合计 6 辆，所以归一化分母是 $p_1+p_2$，不是所有四类概率之和。第三、第四类数量不受限制。

---

### A4. Satellite Lifetimes（HW8 5.67）

**考点：** 时间相关泊松筛选（Proposition 5.6）、寿命分布尾概率、积分区间的确定、泊松零事件概率。

**核心公式：** 若事件在时刻 $u$ 被保留的概率为 $p(u)$，且原始到达区间为 $(a,b]$，则

$$
Z\sim\operatorname{Poisson}\left(\lambda\int_a^b p(u)du\right),\qquad P(Z=0)=\exp\left[-\lambda\int_a^b p(u)du\right].
$$

服务或寿命时间 $V$ 的 CDF 为 $G$ 时，$P(V>x)=1-G(x)$。

**解题思路：** 本题的禁止对象同时满足两个条件：发射早于 $s$，且在观察时刻 $t$ 仍然存在。前一个条件决定积分区间，后一个条件决定筛选概率。只要这个类别的计数为 0，就满足题意。

设 $Z$ 为时刻 $s$ 之前发射，并且时刻 $t$ 仍然在空中的卫星数。对于在时刻 $u\in[0,s)$ 发射的卫星，若寿命为 $V$，则

$$
P(u+V>t)=P(V>t-u)=1-G(t-u).
$$

由时间相关的独立泊松筛选，

$$
Z\sim\operatorname{Poisson}\left(\lambda\int_0^s[1-G(t-u)]\,du\right).
$$

所求事件为 $Z=0$。所以

$$
\begin{aligned}
P(Z=0)&=\exp\left[-\lambda\int_0^s[1-G(t-u)]\,du\right]\\
&=\boxed{\exp\left[-\lambda\int_{t-s}^t[1-G(v)]\,dv\right]}.
\end{aligned}
$$

第二种形式通过 $v=t-u$ 换元得到。关键是积分只涵盖时刻 $s$ 之前发射的卫星；题目不限制后来发射的卫星。

**换元不要跳步：** $v=t-u$，$du=-dv$；当 $u=0$ 时 $v=t$，当 $u=s$ 时 $v=t-s$。因此

$$
\int_0^s[1-G(t-u)]du=\int_t^{t-s}[1-G(v)](-dv)=\int_{t-s}^t[1-G(v)]dv.
$$

**易错点：** 若积分是从 0 到 $t$，则统计的是所有在时刻 $t$ 仍在空中的卫星，所求将变成“时刻 $t$ 没有任何卫星”。原题只要求没有较早发射的卫星仍在空中，两件事不同。如果 $s=0$，积分为零、概率为 1，也符合“没有任何时刻 0 前发射的卫星”的初始条件。

**常见变式（不计分）：** 若 $G(v)=1-e^{-\mu v}$，则泊松参数为 $\frac\lambda\mu[e^{-\mu(t-s)}-e^{-\mu t}]$，所求概率就是该参数取负数后的指数。

---

### A5. Record Values（HW9 5.84）

这道题是原作业中的证明题，难度相对较高，但不超过本章作业范围。建议先掌握第(a)问的思路与第(b)问的无记忆性应用。

**考点：** 记录值（record value）、超过阈值的条件分布、失效率函数、非齐次泊松过程的定义、指数无记忆性。

**核心公式：**

$$
\begin{gathered}
P(X>x\mid X>r)=\frac{1-F(x)}{1-F(r)},\quad x>r,\ F(r)<1,\\
r(t)=\frac{f(t)}{1-F(t)},\qquad H(t)=-\log[1-F(t)],\\
N(b)-N(a)\sim\operatorname{Poisson}(H(b)-H(a)).
\end{gathered}
$$

**题意辨析：** 假设观测序列前几项为 $2,1,4,3,7,5,9$，记录值依次为 $2,4,7,9$。这里 $N(t)$ 是不超过数值阈值 $t$ 的记录数量，例如 $N(6)=2$，而不是前 6 次观测中打破记录的次数。因为记录值严格增加，所以后面一旦出现超过阈值的记录，就不会再产生低于该阈值的新纪录。

**解题路线：** 先求超过当前纪录的下一个纪录的分布，识别失效率形式，再证明独立增量和小区间概率。以下保留与课件定义一致的证明，并补充更紧凑的累计风险变换方法，便于理解独立增量为何成立。

#### (a) 一般连续密度

令 $R_k$ 表示第 $k$ 个记录值。当前记录为 $r$ 时，下一记录是未来独立观测中第一个超过 $r$ 的值。因此其分布与 $X_1\mid X_1>r$ 相同。具体地，对于 $x>r$，

$$
P(R_{k+1}>x\mid R_k=r,\text{ earlier records})=\frac{1-F(x)}{1-F(r)}.
$$

这个条件分布也可以从几何级数直接得到：如果下一次创造记录之前有 $j$ 次观测不超过 $r$，之后的那一次观测超过 $x$，其概率为 $F(r)^j[1-F(x)]$。对所有 $j\geq0$ 求和：

$$
\sum_{j=0}^{\infty}F(r)^j[1-F(x)]=\frac{1-F(x)}{1-F(r)}.
$$

这个结果也说明，下一记录的分布只依赖当前记录值，而不依赖此前如何达到这个记录。

**方法一：按课件的非齐次泊松过程定义分析。**

对于 $F(t)<1$，第一个超过 $t$ 的观测必然是一个记录值。记这一观测为 $Y$，则 $Y$ 具有 $X_1\mid X_1>t$ 的分布。区间 $(t,t+h]$ 内至少有一个记录，等价于 $t<Y\leq t+h$，因此

$$
P(N(t+h)-N(t)\geq1)=\frac{F(t+h)-F(t)}{1-F(t)}=\frac{f(t)}{1-F(t)}h+o(h).
$$

当 $f$ 连续且 $1-F(t)>0$ 时，第一次记录落在该区间后，又产生另一项仍落在同一小区间内的记录的条件概率为 $O(h)$，因此区间内出现两个或更多记录的概率为 $O(h^2)=o(h)$。

于是强度为

$$
\boxed{\lambda_R(t)=\frac{f(t)}{1-F(t)}}.
$$

初始 $N(0)=0$ 几乎必然。还需证明独立增量；下面的确定性时间变换给出严格说明，也可直接作为完整解法。

**方法二：利用累计风险函数与指数无记忆性（补充的等价证明）。**

定义

$$
H(x)=-\log[1-F(x)].
$$

由于 $F$ 连续，根据概率积分变换，$F(X_i)\sim U(0,1)$，因此 $H(X_i)\sim\operatorname{Exp}(1)$，各变换后的观测相互独立。变换在观测值之间几乎必然保序，故记录值也按相同方式变换。

设 $W_k=H(R_k)$。$W_1\sim\operatorname{Exp}(1)$；给定当前记录值 $W_k=w$，下一记录为第一个超过 $w$ 的指数观测。由独立观测和指数无记忆性，$W_{k+1}-W_k$ 服从 $\operatorname{Exp}(1)$，并独立于过去记录。因此以 $W_0=0$ 开始的所有记录间隔独立同分布为 $\operatorname{Exp}(1)$。

令 $M(v)$ 为数值轴上不超过 $v$ 的变换后记录数，便有 $M$ 是速率为1的齐次泊松过程。原始计数满足 $N(t)=M(H(t))$（几乎必然）。由于 $H$ 是确定的单调不减函数，不相交区间变换后仍不相交（允许长度为0），所以 $N$ 保留独立增量，且

$$
N(b)-N(a)\sim\operatorname{Poisson}(H(b)-H(a)).
$$

又因为 $H'(t)=f(t)/(1-F(t))$，得到原过程是非齐次泊松过程，其均值函数为

$$
m(t)=\int_0^t\frac{f(u)}{1-F(u)}\,du=-\log[1-F(t)].
$$

最终在 $F(t)<1$ 的范围内，

$$
\boxed{N(t)\sim\operatorname{Poisson}(-\log[1-F(t)]),\qquad
\lambda_R(t)=\frac{f(t)}{1-F(t)}.}
$$

如果原始分布有有限上端点，则上端点处 $F(t)=1$，此处累计强度可能发散；因此不能不加条件地声称在整个非负轴上都是有限计数过程。这就是试卷注明 $F(t)<1$ 的原因。

#### (b) 指数密度

若 $f(t)=\lambda e^{-\lambda t}$，则 $1-F(t)=e^{-\lambda t}$，于是

$$
\lambda_R(t)=\frac{\lambda e^{-\lambda t}}{e^{-\lambda t}}=\lambda.
$$

因此记录值计数过程为速率为 $\lambda$ 的齐次泊松过程：

$$
\boxed{N(t)\sim\operatorname{Poisson}(\lambda t)}.
$$

也可直接利用指数无记忆性：当前记录为 $r$ 时，下一个记录超过 $r$ 的部分仍服从速率为 $\lambda$ 的指数分布，且与过去独立，因此相邻记录值间隔为独立同分布的指数变量。

---

## 出题范围与来源核对

| 主卷大题 | 来源 | 重点 |
| --- | --- | --- |
| Problem 1 | HW6 5.30 + 5-1 Proposition 5.2 | 指数竞争、无记忆性、全期望 |
| Problem 2 | HW7 5.55 | Gamma 分布、随机时间内泊松计数 |
| Problem 3 | HW7 5.68 + 5-2 Example 5.21 | 条件到达时间、期望、同分布证明 |
| Problem 4 | HW7 / HW8 5.63 | 旧/新顾客、泊松筛选、随机观察时刻 |
| Problem 5 | HW9 5.78 | 非齐次泊松过程、强度积分 |
| Problem 6 | HW9 5.85 + 5-3 第15页 | 复合泊松过程、条件期望和全方差 |

附加原题：HW6 5.40、5.42；HW7 5.59；HW8 5.67；HW9 5.84。主卷与加练的作业核心题号不重复。

判断、填空参考 `Stochastic_Processes_Questions(5).md` 的英文分组结构和难度，同时覆盖三份第五章课件。忙期（5-3 Example 5.27）及复杂最优化不纳入本卷；混合泊松过程只作概念判断。HW8 5.66 与时间相关筛选的题型相近，没有作为第六道附加题。HW7 5.37 的条件计数知识已融入填空；HW6 5.2 的指数无记忆性知识在主卷第一部分及大题中覆盖。未另设 CTMC 计算题。题量、分值及复习优先级均为模拟安排。

---

## 考前：根据题型选公式

本表仅汇总本套主卷和五道加练涉及的方法，不增加新的考试范围。

| 题目中的数学信号 | 优先想到的方法 | 对应题目 |
| --- | --- | --- |
| 已经运行一段时间，求剩余寿命 | 指数无记忆性 | I-1、II-1、P1 |
| 哪一个事件先发生 | 指数竞争，速率之比 | II-2、P1 |
| 单窗口依次完成多次服务 | Gamma 分布 | P2 |
| 观察时间本身随机 | 条件于时间，全概率积分 | P2、P4(c)、A2 |
| 已知整个区间的总事件数 | 条件二项分布、均匀次序统计量 | II-3、P3 |
| 随时间衰减、折现或加权 | 条件于总数再对均匀点积分 | P3 |
| 固定数量的旧顾客仍然存在 | 二项分布 | P4(a)(b) |
| 泊松到达的新顾客在指定时刻仍存在 | 时间相关筛选 | P4、A4 |
| 速率随时间改变 | 强度函数积分 | II-4、P5 |
| 每个事件产生随机金额或大小 | 复合泊松过程、全期望与全方差 | II-5、P6 |
| 证明合并过程还是泊松过程 | 验证小区间定义和独立增量 | A1 |
| 分类事件及其部分总数 | 泊松拆分、条件二项分布 | A3 |
| 记录值而非记录发生的观测序号 | 条件超越分布、累计风险函数 | A5 |

### 最后应记牢的三个区别

1. **计数与等待时间：** $N(t)$ 为泊松计数，$T_n$ 为指数间隔，$S_n$ 为 Gamma 到达时刻。
2. **固定数量与随机数量的筛选：** 固定总数用二项分布，泊松总数经独立筛选后仍为泊松分布；若保留概率随到达时间改变，则对有效速率积分。
3. **普通、非齐次、复合、混合泊松过程：** 普通泊松的速率固定；非齐次的强度是确定的时间函数；复合泊松的事件大小随机；混合泊松的共享速率随机。尤其注意复合泊松方差使用 $E[Y^2]$，而混合泊松的无条件增量通常不独立。
