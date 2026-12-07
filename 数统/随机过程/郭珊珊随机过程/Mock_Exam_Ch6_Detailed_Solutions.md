# 随机过程模拟卷 III — Chapter 6 详细参考答案与考点解析

对应试卷：`Mock_Exam_Ch6_Bilingual.md`。

主卷满分 100 分：判断 20 分、填空 20 分、大题 60 分。附加题 A1–A3 不计入主卷。评分细则为模拟设计，等价的正确数学方法均可得分。

## 符号与适用条件

本解析尽量使用 PPT 中的符号：$v_i$ 为离开速率，$P_{ij}$ 为嵌入链跳转概率，$q_{ij}$ 为非对角瞬时转移速率，$P_{ij}(t)$ 为时间转移概率，$R$ 为生成矩阵，$P_j$ 为 CTMC 极限概率，$\pi_j$ 为嵌入链平稳概率。P6 使用作业中的集合状态概率记号 $\pi(F)$，此处表示 CTMC 的平稳概率而非嵌入链概率。

默认使用试卷所给的独立性、时齐次性和非爆炸条件。涉及极限分布的结论需满足相应的不可约、正常返条件；有限不可约 CTMC 自动满足这些条件。所有速率均为正，除题目明确设定为零的边界速率外。

---

# Part I. True or False（20 分）

## 答案速查

| Question | (a) | (b) | (c) | (d) |
| --- | --- | --- | --- | --- |
| Q1 | F | T | T | F |
| Q2 | T | F | T | F |
| Q3 | T | F | T | F |
| Q4 | T | F | T | F |
| Q5 | T | F | T | T |

每小题 1 分，以下逐题给出判断依据。

## Question 1. Basic Parameters of a Continuous-Time Markov Chain

### (a) False

**原命题：** The transition rate $v_i$ is the probability that the process leaves state $i$ within one unit of time.

**考点：** Holding time（停留时间）、Transition rate（转移速率）。对应 6-1 第4–5页。

**核心公式：** 对非吸收状态，$T_i^{\mathrm{hold}}\sim\operatorname{Exp}(v_i)$，所以

$$
P(T_i^{\mathrm{hold}}\le t)=1-e^{-v_it}.
$$

令 $t=1$，离开状态的概率为 $1-e^{-v_i}$，而不是 $v_i$。$v_i$ 是单位时间的瞬时速率，可以大于 1。只有在很短的区间 $h$ 内，离开概率才近似为 $v_ih$。

### (b) True

**原命题：** The holding time in state $i$ and the next state visited are independent random variables, given the current state $i$.

**考点：** CTMC 的等价定义、Exponential race（指数竞争）。对应 6-1 第5页。

设 $J$ 为下一状态，$T$ 为本次停留时间，则

$$
P(T>t,J=j\mid X(0)=i)=e^{-v_it}P_{ij}.
$$

右侧是两个边缘概率的乘积，故在给定当前状态 $i$ 后，停留时间与下一跳方向独立。这也是第五章独立指数变量的最小值与获胜者独立的应用。

**易错点：** 这一独立性是在给定当前状态的前提下成立，并不表示不同状态的停留时间同分布。

### (c) True

**原命题：** For $i\ne j$, the instantaneous transition rate satisfies $q_{ij}=v_iP_{ij}$.

**考点：** 瞬时转移速率与嵌入链。对应 6-1 第18页。

短时间内离开 $i$ 的概率近似为 $v_ih$，离开后选择 $j$ 的概率为 $P_{ij}$，所以直接跳往 $j$ 的一阶概率为 $v_iP_{ij}h$。

$$
q_{ij}=v_iP_{ij},\qquad v_i=\sum_{j\ne i}q_{ij},\qquad P_{ij}=\frac{q_{ij}}{v_i}.
$$

最后一个式子要求 $v_i>0$。

### (d) False

**原命题：** Every row of the generator matrix $R$ sums to one.

**考点：** Infinitesimal generator（生成矩阵）。对应 6-1 第18–19、24页。

$$
R_{ii}=-v_i=-\sum_{j\ne i}q_{ij},\qquad R_{ij}=q_{ij}\quad(i\ne j).
$$

因此 $\sum_jR_{ij}=0$，而不是 1。概率矩阵 $P$ 或 $\mathbf P(t)$ 的每行之和才是 1。

## Question 2. Transition Probability Functions and Kolmogorov Equations

### (a) True

**原命题：** $P_{ii}(t)$ may include sample paths in which the process leaves state $i$ and subsequently returns to state $i$ before time $t$.

**考点：** Transition probability function（转移概率函数）。对应 6-1 第16–19页。

$$
P_{ii}(t)=P(X(t)=i\mid X(0)=i).
$$

它只限制最终观察时刻的状态，不限制中间路径。例如 $i\to j\to i$ 也可以计入。因此一般有

$$
P_{ii}(t)\ge e^{-v_it},
$$

其中 $e^{-v_it}$ 只表示到时刻 $t$ 一直没有离开 $i$ 的概率。

### (b) False

**原命题：** For $i\ne j$, $P_{ij}(t)$ is always the probability that the first transition out of state $i$ occurs within time $t$ and is directly into state $j$.

**考点：** 指定时刻的状态概率与第一次跳转事件的区别。

第一次跳转在 $t$ 内且直接进入 $j$ 的概率为

$$
P(T_i^{\mathrm{hold}}\le t,J=j\mid X(0)=i)=(1-e^{-v_it})P_{ij}.
$$

而 $P_{ij}(t)$ 允许任意多次跳转。例如第一次进入 $k$，之后才进入 $j$；或者第一次进入 $j$，却在时刻 $t$ 前再次离开。这两个事件通常不相同。

### (c) True

**原命题：** The initial conditions for the transition probability functions are $P_{ij}(0)=\delta_{ij}$, where $\delta_{ij}=1$ if $i=j$ and zero otherwise.

**考点：** 初始条件（Initial condition）。

经过零个时间单位，系统仍在初始状态：

$$
P_{ij}(0)=\begin{cases}1,&i=j,\\0,&i\ne j.\end{cases}
$$

矩阵写法为 $\mathbf P(0)=I$。

### (d) False

**原命题：** The Kolmogorov backward equations are derived by conditioning on the state at time $t$ before the last small time interval $(t,t+h]$.

**考点：** Backward / Forward equations（后向 / 前向方程）。对应 6-1 第20、22页。

后向方程分析最开始的短区间：

$$
P_{ij}(t+h)=\sum_kP_{ik}(h)P_{kj}(t),\qquad \mathbf P'(t)=R\mathbf P(t).
$$

前向方程分析最后的短区间：

$$
P_{ij}(t+h)=\sum_kP_{ik}(t)P_{kj}(h),\qquad \mathbf P'(t)=\mathbf P(t)R.
$$

原句描述的是前向方程的推导思路。

## Question 3. Birth and Death Processes

### (a) True

**原命题：** The total transition rate out of state $n$ is $v_n=\lambda_n+\mu_n$.

**考点：** 生灭速率与指数竞争。对应 6-1 第8–10页。

生灭过程只有向上和向下两种可能跳转，所以总离开速率等于二者之和。

$$
T_n^{\mathrm{hold}}\sim\operatorname{Exp}(\lambda_n+\mu_n)
$$

在总速率为正时成立。边界状态0有 $\mu_0=0$；若两个速率均为0，则该状态吸收。

### (b) False

**原命题：** In an M/M/$s$ queue with $n$ customers in the system, the total service completion rate is always $n\mu$.

**考点：** M/M/$s$ 排队系统建模。对应 6-1 Example 6.6。

只有正在接受服务的顾客可能完成服务。忙碌窗口的数量为 $\min(n,s)$，因此

$$
\mu_n=\min(n,s)\mu.
$$

当 $n>s$ 时，剩余顾客在排队，不产生额外的服务完成速率。

### (c) True

**原命题：** At a state with positive birth and death rates, multiplying both rates by the same positive constant leaves the probabilities of the next jump direction unchanged.

**考点：** 嵌入链与停留时间的区别。

$$
P_{n,n+1}=\frac{\lambda_n}{\lambda_n+\mu_n},\qquad P_{n,n-1}=\frac{\mu_n}{\lambda_n+\mu_n}.
$$

共同乘以 $c>0$ 后，分子分母中的 $c$ 抵消，方向概率不变。但平均停留时间变成 $1/[c(\lambda_n+\mu_n)]$。

### (d) False

**原命题：** Every pure birth process starting at state 0 is a homogeneous Poisson process.

**考点：** Pure birth process（纯生过程）与齐次泊松过程。对应 6-1 Example 6.2。

纯生过程只要求 $\mu_n=0$，并不要求出生速率 $\lambda_n$ 恒定。只有出生速率在所有状态都相同、且从0开始的标准纯生过程，才是齐次泊松过程。反例：$\lambda_n=(n+1)\lambda$。

## Question 4. Limiting Probabilities

### (a) True

**原命题：** A finite irreducible CTMC has a unique limiting probability distribution, even if its embedded chain is periodic.

**考点：** 极限概率存在性。对应 6-2 第8页。

有限不可约 CTMC（在标准有限速率模型下）正常返，并具有唯一的极限分布。指数停留时间打破了嵌入链按整数步振荡的现象。两状态链的嵌入链可以周期为2，但 CTMC 的时间转移概率仍会收敛。

### (b) False

**原命题：** The stationary probabilities of the embedded chain are always equal to the long-run proportions of time spent in the states of the continuous-time chain.

**考点：** 嵌入链的访问频率与连续时间占比。对应 6-2 第7页。

在相应平稳概率及有限归一化条件下，

$$
P_j=\frac{\pi_j/v_j}{\sum_i\pi_i/v_i}.
$$

$\pi_j$ 衡量跳转时访问状态 $j$ 的比例，而 $P_j$ 还取决于每次访问的平均停留时间 $1/v_j$。若所有状态的停留速率相同，两者才会相同（在正概率状态上）。

### (c) True

**原命题：** The limiting probability distribution of an ergodic CTMC satisfies the balance equations $v_jP_j=\sum_{k\ne j}P_kq_{kj}$ and $\sum_jP_j=1$.

**考点：** Global balance（全局平衡）。对应 6-2 第3–5页。

在平稳状态下流入状态 $j$ 的总速率等于流出速率：

$$
\sum_{k\ne j}P_kq_{kj}=P_j\sum_{k\ne j}q_{jk}=P_jv_j.
$$

矩阵形式为 $\boldsymbol pR=0$。概率分布另需满足非负性及归一化。

### (d) False

**原命题：** An M/M/1 queue with a finite capacity $N$ and positive arrival and service rates has a limiting probability distribution only if $\lambda<\mu$.

**考点：** 有限容量系统与无限容量系统稳定性。对应 6-3 Example 6.19。

有限容量链状态为 $0,\ldots,N$，正到达和服务速率使其不可约，因此无论 $\lambda$ 与 $\mu$ 大小关系如何都存在平稳分布：

$$
P_n=\frac{(\lambda/\mu)^n}{\sum_{k=0}^N(\lambda/\mu)^k}.
$$

$\lambda<\mu$ 是无限容量 M/M/1 的正常返条件，而不是有限容量链的必要条件。

## Question 5. Time Reversibility and Output Processes

### (a) True

**原命题：** For a stationary CTMC with positive stationary probabilities, the reversed transition rate from state $i$ to state $j$ ($i\ne j$) is $q_{ij}^*=P_jq_{ji}/P_i$.

**考点：** Reversed transition rates（反向转移速率）。对应 6-3 Proposition 6.10–6.11。

$$
q_{ij}^*=\frac{P_jq_{ji}}{P_i},\qquad i\ne j.
$$

该公式来自平稳条件下的贝叶斯公式：反向转移概率 $P(X(0)=j\mid X(h)=i)=P_jP_{ji}(h)/P_i$。两边除以 $h$ 再取极限即可。

### (b) False

**原命题：** If a CTMC is time reversible, its instantaneous transition rates must satisfy $q_{ij}=q_{ji}$ for every pair of distinct states.

**考点：** Detailed balance（细致平衡）。对应 6-3 第10页。

时间可逆要求的是长期双向概率流量相等：

$$
P_iq_{ij}=P_jq_{ji},
$$

并不要求两个瞬时速率相等。比如两状态链 $q_{01}=2,q_{10}=3$，其平稳概率 $(P_0,P_1)=(3/5,2/5)$ 满足双向流量均为 $6/5$，故可逆。

### (c) True

**原命题：** In stationarity, the output process of an M/M/$s$ queue satisfying $\lambda<s\mu$ is a Poisson process with rate $\lambda$.

**考点：** Output process（离开过程）、时间可逆性的应用。对应 6-3 Corollary 6.6。

当 $\lambda<s\mu$ 且系统已处于平稳状态，队长生灭链时间可逆。反向的到达过程是速率 $\lambda$ 的泊松过程，而反向到达正是正向离开，故平稳离开过程也是速率 $\lambda$ 的泊松过程。

**易错点：** 不是 $s\mu$，也不能无条件推广到初始为空的瞬态阶段。

### (d) True

**原命题：** If a finite irreducible time reversible CTMC is truncated to a nonempty subset of states and remains irreducible, the limiting probabilities of the truncated chain are obtained by renormalizing the original limiting probabilities over that subset.

**考点：** Truncated chain（截断链）。对应 6-3 Proposition 6.8。

当原始链时间可逆、截断后仍不可约时，若 $A$ 为保留状态集合，

$$
P_j^A=\frac{P_j}{\sum_{i\in A}P_i},\qquad j\in A.
$$

对保留的任意 $i,j$，原始细致平衡式两边除以相同的归一化常数后依然成立。原链可逆性及截断后不可约性是题目给出的重要条件。

---

# Part II. Fill in the Blanks（20 分）

## 答案速查

| 题号 | 答案 |
| --- | --- |
| Q1(a) | $1/8$ |
| Q1(b) | $3/4$ |
| Q2(a) | $6$ per hour |
| Q2(b) | $3/5$ |
| Q3(a) | $3/5$ |
| Q3(b) | $e^{-1}$ |
| Q4 | $2/3$ |
| Q5 | $1$ |
| Q6 | $2$ |
| Q7 | $e^{-6}$ |

每空 2 分，等价表达式均可。

## Question 1. Holding Time and the Embedded Chain

**考点：** $v_i$、$q_{ij}$、$P_{ij}$ 的转换（6-1 第18页）。

已知 $q_{01}=2,q_{02}=6$，没有其他离开状态0的方向。

$$
v_0=q_{01}+q_{02}=8.
$$

(a) 停留时间服从 $\operatorname{Exp}(8)$，因此

$$
\boxed{E[T_0^{\mathrm{hold}}]=\frac18}.
$$

(b) 下一跳进入状态2的概率为

$$
\boxed{P_{02}=\frac{q_{02}}{v_0}=\frac68=\frac34}.
$$

**易错点：** $6$ 是速率，$3/4$ 才是概率。

## Question 2. An M/M/3 Queue

**考点：** 多服务窗口的出生死亡速率（6-1 Example 6.6）。

五名顾客中只有三名正在接受服务。其余两名在排队。

(a) 总服务完成速率：

$$
\boxed{\mu_5=\min(5,3)\times2=6}.
$$

(b) 下一次状态改变是顾客到达或完成服务，两类事件分别以4和6的速率竞争。

$$
\boxed{P_{5,4}=\frac6{4+6}=\frac35}.
$$

**易错点：** 总离开当前状态的速率是10，而顾客离开系统的速率是6。这里 departure 指服务完成，并不是任意状态跳转。

## Question 3. A Repairable Machine

**考点：** 两状态 CTMC、平稳概率与连续不故障概率（6-1 Example 6.11、6-2 平衡方程）。

令状态0为正常，状态1为故障，$q_{01}=0.2,q_{10}=0.3$。

(a) 根据平衡方程：

$$
0.2P_0=0.3P_1,\qquad P_0+P_1=1.
$$

解得

$$
\boxed{P_0=\frac{0.3}{0.2+0.3}=\frac35}.
$$

(b) continuously without a breakdown 指整个前5小时从未故障，因此只需要使用第一次正常工作寿命 $L\sim\operatorname{Exp}(0.2)$ 的尾概率：

$$
\boxed{P(L>5)=e^{-0.2\times5}=e^{-1}}.
$$

**易错点：** 如果改问第5小时机器恰好处于正常状态，则可以中间故障再修复，答案会变成

$$
P_{00}(5)=\frac35+\frac25e^{-2.5}.
$$

这两个事件不能混淆。

## Question 4. Stationary Probabilities of the Embedded Chain

**考点：** 用嵌入链平稳概率计算 CTMC 时间比例（6-2 第7页）。

$$
P_0=\frac{\pi_0/v_0}{\pi_0/v_0+\pi_1/v_1}
=\frac{(1/2)/2}{(1/2)/2+(1/2)/4}.
$$

因此

$$
\boxed{P_0=\frac23}.
$$

虽然两个状态被访问的比例一样，但是状态0平均停留时间是状态1的两倍，因此长期时间比例更高。

## Question 5. First Passage Time

**考点：** 相邻向上首达时间递推（6-1 第14页）。

记 $a_i$ 为从状态 $i$ 首次到达 $i+1$ 的期望时间。

$$
a_0=\frac1{\lambda_0},\qquad a_i=\frac{1+\mu_i a_{i-1}}{\lambda_i}.
$$

本题

$$
a_0=\frac12,\qquad a_1=\frac{1+2(1/2)}4=\frac12.
$$

从0到2必须经过1，所以

$$
\boxed{E_0[\tau_2]=a_0+a_1=1}.
$$

**易错点：** $a_1$ 不是状态1的单次停留时间 $1/(4+2)$，因为可能先向下跳转。

## Question 6. Reversed Transition Rate

**考点：** 反向瞬时转移速率（6-3 Proposition 6.10–6.11）。

$$
q_{12}^*=\frac{P_2q_{21}}{P_1}=\frac{0.5\times0.8}{0.2}.
$$

因此

$$
\boxed{q_{12}^*=2}.
$$

**易错点：** 计算反向 $1\to2$ 时，要用正向 $2\to1$ 的速率，而不是 $q_{12}$。瞬时速率可以大于1。

## Question 7. Output Process of a Queue

**考点：** 稳定 M/M/$s$ 平稳离开过程（6-3 Corollary 6.6）。

检查稳定条件：$3<2\times2=4$。系统已处于平稳状态，离开过程为速率3的泊松过程。两小时的离开人数 $D\sim\operatorname{Poisson}(6)$，于是

$$
\boxed{P(D=0)=e^{-6}}.
$$

不能使用总服务能力4作为离开过程的泊松速率。

---

# Part III. Problems（60 分）

# Problem 1. A Pure Birth Model（10 分）

**来源：** HW9 Exercise 6.5（原题核心两问，增加首达时间小问）。

**考点：** CTMC 状态建模、Pure birth process（纯生过程）、Poisson thinning（泊松筛选）、吸收状态。对应 6-1 第3–5、8–11页，并结合第五章。

**核心公式：** 当原始泊松事件的速率为 $\lambda$，在当前状态下独立保留概率为 $p_i$，则在离开该状态之前，有效事件的速率为 $\lambda p_i$；纯生过程的单次停留时间服从 $\operatorname{Exp}(\lambda_i)$。

## (a) 判断 CTMC 并确定状态空间（3 分）

令 $X(t)$ 为感染人数，状态空间为

$$
S=\{0,1,\ldots,N\}.
$$

当 $X(t)=i$ 时，感染者有 $i$ 人，未感染者有 $N-i$ 人。所有无序两人配对共有 $\binom{N}{2}$ 种，恰好一人感染、一人未感染的配对有 $i(N-i)$ 种。

因此，每次接触产生新感染的概率为

$$
p_i=p\frac{i(N-i)}{\binom{N}{2}}.
$$

由于未来接触为泊松到达、独立于过去，且一次接触的成功概率只取决于当前感染人数 $i$，下一次有效事件的等待时间和状态转移规律都由当前状态决定，不依赖历史。故 $\{X(t)\}$ 是时齐次 CTMC。

## (b) 类型、出生死亡速率和吸收状态（4 分）

每次成功感染使人数增加1，而已感染者不会恢复，因此是纯生过程。

在状态 $i$，在成功感染发生之前，失败接触不会改变状态。根据泊松筛选，成功感染的等待时间为速率 $\lambda p_i$ 的指数等待时间。因此：

$$
\boxed{\lambda_i=\lambda p\frac{i(N-i)}{\binom{N}{2}}=\frac{2\lambda p\,i(N-i)}{N(N-1)}},\qquad \boxed{\mu_i=0}.
$$

瞬时转移速率为 $q_{i,i+1}=\lambda_i$，其余非对角速率为0。在小时间内有

$$
P(X(t+h)=i+1\mid X(t)=i)=\lambda_i h+o(h).
$$

因为 $\lambda_0=\lambda_N=0$，且 $p,\lambda>0$，吸收状态恰为 $0,N$。当 $1\le i<N$ 时，$\lambda_i>0$。

## (c) 从 $i$ 首次到达 $i+1$ 的期望时间（3 分）

由于是纯生过程，不存在向下跳转，第一次离开状态 $i$ 就到达 $i+1$。等待时间服从 $\operatorname{Exp}(\lambda_i)$，所以

$$
\boxed{E_i[\tau_{i+1}]=\frac1{\lambda_i}=\frac{N(N-1)}{2\lambda p\,i(N-i)}}.
$$

**易错点：** $\lambda$ 是所有配对接触的总速率，不是每一对人的速率。只有感染人数发生改变才算真正的状态跳转。

**评分参考：** (a) 状态空间1分、解释只依赖当前状态2分；(b) 纯生类型1分、速率2分、吸收状态1分；(c) 指数停留时间及期望3分。

---

# Problem 2. First Passage Times（10 分）

**来源：** HW10 Exercise 6.6，保留原题两个目标状态并增加递推推导。

**考点：** First passage time（首达时间）、First-step analysis（首步分析）、强马尔可夫性质。对应 6-1 第14页。

**核心公式：**

$$
a_0=\frac1{\lambda_0},\qquad a_i=\frac{1+\mu_i a_{i-1}}{\lambda_i},\qquad E_i[\tau_j]=\sum_{k=i}^{j-1}a_k\quad(j>i).
$$

这些公式的前提是到目标之前各出生速率为正，并且相关首达时间期望有限；本题到固定有限上方目标前，状态限于有限集合，且目标可达，故满足。

## (a) 推导递推式（4 分）

令 $a_i=E[T_i]$，其中 $T_i$ 是从状态 $i$ 首次达到 $i+1$ 的时间。

当 $i=0$ 时，死亡速率为0，首次离开0便到达1。由于 $\lambda_0=\lambda$，

$$
a_0=\frac1\lambda.
$$

当 $i\ge1$，首先等待一次跳转，其期望时间为 $1/(\lambda_i+\mu_i)$。之后有两种情形：向上跳转，已经完成目标；向下跳转，需要从 $i-1$ 回到 $i$，再从 $i$ 到 $i+1$。后者的额外期望为 $a_{i-1}+a_i$。

由全期望公式，

$$
\begin{aligned}
a_i&=\frac1{\lambda_i+\mu_i}+\frac{\mu_i}{\lambda_i+\mu_i}(a_{i-1}+a_i),\\
(\lambda_i+\mu_i)a_i&=1+\mu_i a_{i-1}+\mu_i a_i,\\
\lambda_i a_i&=1+\mu_i a_{i-1}.
\end{aligned}
$$

代入 $\lambda_i=(i+1)\lambda,\mu_i=i\mu$，

$$
\boxed{a_i=\frac{1+i\mu a_{i-1}}{(i+1)\lambda}},\qquad \boxed{a_0=1/\lambda}.
$$

为简化计算，记 $r=\mu/\lambda$。逐步递推：

$$
\begin{aligned}
a_1&=\frac{1+r}{2\lambda},\\
a_2&=\frac{1+2\mu(1+r)/(2\lambda)}{3\lambda}=\frac{1+r+r^2}{3\lambda},\\
a_3&=\frac{1+r+r^2+r^3}{4\lambda},\\
a_4&=\frac{1+r+r^2+r^3+r^4}{5\lambda}.
\end{aligned}
$$

可用数学归纳法得到一般式

$$
\boxed{a_i=\frac1{(i+1)\lambda}\sum_{k=0}^{i}r^k}.
$$

## (b) 从0到4的期望首达时间（3 分）

由于生灭过程只能相邻转移，要首次到达4必须先经过1、2、3。根据强马尔可夫性质，可以把整个等待时间拆成各相邻首达时间相加。

$$
\begin{aligned}
E_0[\tau_4]&=a_0+a_1+a_2+a_3\\
&=\frac1\lambda+\frac{1+r}{2\lambda}+\frac{1+r+r^2}{3\lambda}+\frac{1+r+r^2+r^3}{4\lambda}\\
&=\boxed{\frac{25+13r+7r^2+3r^3}{12\lambda}}.
\end{aligned}
$$

将 $r=\mu/\lambda$ 代回也可得到

$$
\boxed{E_0[\tau_4]=\frac{25\lambda^3+13\lambda^2\mu+7\lambda\mu^2+3\mu^3}{12\lambda^4}}.
$$

## (c) 从2到5的期望首达时间（3 分）

需要经历2到3、3到4及4到5三个相邻首达阶段，所以

$$
\begin{aligned}
E_2[\tau_5]&=a_2+a_3+a_4\\
&=\frac{1+r+r^2}{3\lambda}+\frac{1+r+r^2+r^3}{4\lambda}+\frac{1+r+r^2+r^3+r^4}{5\lambda}\\
&=\boxed{\frac{47+47r+47r^2+27r^3+12r^4}{60\lambda}}.
\end{aligned}
$$

等价地，

$$
\boxed{E_2[\tau_5]=\frac{47\lambda^4+47\lambda^3\mu+47\lambda^2\mu^2+27\lambda\mu^3+12\mu^4}{60\lambda^5}}.
$$

**易错点：** 不是把各状态单次平均停留时间直接相加，也不是只计算向上跳转的路径。虽然从2出发，计算 $a_2$ 时仍需要 $a_0,a_1$，因为在到达3前可能向下走。两问结果与 HW10 参考答案一致。

**评分参考：** (a) 初值1分、首步方程2分、正确递推1分；(b)(c) 各相邻时间分解1分、代入计算2分。准确的未合并分式同样可得满分。

---

# Problem 3. Kolmogorov Backward Equations（10 分）

**来源：** HW10 Exercise 6.8，保留后向方程原问，增加生成矩阵与嵌入链小问。

**考点：** 相同机器的生灭过程、生成矩阵、嵌入链、Kolmogorov backward equations。对应 6-1 第18–20页。

**核心公式：**

$$
R_{ij}=q_{ij}\ (i\ne j),\quad R_{ii}=-v_i,\quad P_{ij}=q_{ij}/v_i,
$$

$$
P_{ij}'(t)=\sum_{k\ne i}q_{ik}P_{kj}(t)-v_iP_{ij}(t),\qquad P_{ij}(0)=\delta_{ij}.
$$

## (a) 定义状态及速率（3 分）

令 $X(t)$ 为故障机器数量。因为两台机器故障速率相同，且只有一名维修工，所以只知道故障台数就足以确定所有转移速率。状态空间 $S=\{0,1,2\}$。

| 状态 $i$ | 正常机器数 | 出生（故障）速率 | 死亡（修复）速率 |
| --- | --- | --- | --- |
| 0 | 2 | $2\lambda$ | 0 |
| 1 | 1 | $\lambda$ | $\mu$ |
| 2 | 0 | 0 | $\mu$ |

于是

$$
\boxed{\lambda_i=(2-i)\lambda,\quad \mu_0=0,\ \mu_1=\mu_2=\mu}.
$$

## (b) 生成矩阵及嵌入链（3 分）

生成矩阵的非对角元素是瞬时速率，最后令对角元素为负的行内速率和：

$$
\boxed{R=\begin{pmatrix}-2\lambda&2\lambda&0\\\mu&-(\lambda+\mu)&\lambda\\0&\mu&-\mu\end{pmatrix}}.
$$

总离开速率分别是

$$
v_0=2\lambda,\qquad v_1=\lambda+\mu,\qquad v_2=\mu.
$$

嵌入链只记录实际状态变化。对每一行的非对角速率除以该行总离开速率，得到

$$
\boxed{P=\begin{pmatrix}
0&1&0\\
\dfrac{\mu}{\lambda+\mu}&0&\dfrac{\lambda}{\lambda+\mu}\\
0&1&0
\end{pmatrix}}.
$$

检查：$R$ 行和为0，$P$ 行和为1。

## (c) 列出后向方程（4 分）

**思路：** 分析最开始的小时间段，而不是最后的时间段。利用 CK 方程：

$$
P_{ij}(t+h)=\sum_kP_{ik}(h)P_{kj}(t).
$$

由于 $P_{ik}(h)=\delta_{ik}+R_{ik}h+o(h)$，两边减去 $P_{ij}(t)$、除以 $h$ 并取极限，得 $\mathbf P'(t)=R\mathbf P(t)$。

固定目标状态 $j\in\{0,1,2\}$，分别对初始状态 $i=0,1,2$ 写出：

$$
\boxed{\begin{aligned}
P_{0j}'(t)&=-2\lambda P_{0j}(t)+2\lambda P_{1j}(t),\\
P_{1j}'(t)&=\mu P_{0j}(t)-(\lambda+\mu)P_{1j}(t)+\lambda P_{2j}(t),\\
P_{2j}'(t)&=\mu P_{1j}(t)-\mu P_{2j}(t).
\end{aligned}}
$$

初始条件为

$$
\boxed{P_{ij}(0)=\delta_{ij},\quad\text{即 }\mathbf P(0)=I}.
$$

**易错点：** 状态2只有一名维修工在工作，维修完成速率为 $\mu$，不是 $2\mu$。后向方程固定 $j$ 改变 $i$；前向方程固定 $i$ 改变 $j$。题目不要求解微分方程。

**评分参考：** (a) 状态空间1分、两类速率2分；(b) 生成矩阵2分、嵌入链1分；(c) 三个正确的分量方程各1分、初始条件1分。正确矩阵形式与分量形式等价。

---

# Problem 4. A Finite-Capacity Barbershop（10 分）

**来源：** HW10 Exercise 6.13，保留原题数值和三问。

**考点：** M/M/1/2、Birth and death balance（生灭过程平衡）、平均人数、PASTA、Throughput（吞吐量）。对应 6-2 极限概率与 6-3 Example 6.19。

**核心公式：**

$$
P_n\lambda_n=P_{n+1}\mu_{n+1},\quad \sum_nP_n=1,\quad E_\pi[X]=\sum_nnP_n.
$$

对于潜在到达速率固定且独立的泊松到达，长期进入比例为 $1-P_N$；有效到达速率为 $\lambda(1-P_N)$，也等于长期服务完成速率。

## (a) 长期平均人数（3 分）

令 $X(t)$ 为店内人数（包括正在理发的顾客），状态为 $0,1,2$。到达率 $\lambda=3$，服务时间均值 $1/4$ 小时，所以服务速率 $\mu=4$。

满员时到达者被拒绝，故

$$
\lambda_0=\lambda_1=3,\ \lambda_2=0;\qquad \mu_0=0,\ \mu_1=\mu_2=4.
$$

这是有限不可约生灭过程，极限概率存在。相邻平衡方程：

$$
3P_0=4P_1,\qquad 3P_1=4P_2.
$$

因此

$$
P_1=\frac34P_0,\qquad P_2=\frac9{16}P_0.
$$

利用 $P_0+P_1+P_2=1$，

$$
P_0\left(1+\frac34+\frac9{16}\right)=1,\qquad \boxed{(P_0,P_1,P_2)=\frac1{37}(16,12,9)}.
$$

于是

$$
\boxed{E_\pi[X]=\frac{12}{37}+2\frac9{37}=\frac{30}{37}\approx0.8108}.
$$

## (b) 实际进入比例（3 分）

顾客只在看到店内0人或1人时能够进入。由于潜在顾客是固定速率泊松到达，PASTA（Poisson Arrivals See Time Averages）说明到达前看到的状态概率等于长期时间比例。

因此

$$
\boxed{P(\text{arrival enters})=P_0+P_1=1-P_2=\frac{28}{37}\approx0.7568}.
$$

即约75.68%的潜在顾客能够进入。

也可以直接从长期流量解释：潜在到达频率为3，状态 $i$ 中的潜在到达频率为 $3P_i$，能够进入的频率为 $3(P_0+P_1)$。两者相除也得到 $P_0+P_1$。

## (c) 服务速度加倍后的营业量（4 分）

营业量是单位时间实际服务的顾客数。在稳定有限系统内，有效进入率等于长期服务完成率。

原营业量：

$$
r=3(1-P_2)=\frac{84}{37}\approx2.2703\ \text{customers/hour}.
$$

新服务速率 $\mu'=8$，而潜在到达速率仍为3。重新使用平衡方程：

$$
3P_0'=8P_1',\qquad 3P_1'=8P_2'.
$$

得到 $P_1'=3P_0'/8,P_2'=9P_0'/64$。归一化得

$$
\boxed{(P_0',P_1',P_2')=\frac1{97}(64,24,9)}.
$$

新营业量：

$$
r'=3(1-P_2')=\frac{264}{97}\approx2.7216\ \text{customers/hour}.
$$

绝对增加：

$$
\boxed{r'-r=\frac{1620}{3589}\approx0.4514\ \text{customers/hour}}.
$$

相对增加：

$$
\boxed{\frac{r'-r}{r}=\frac{135}{679}\approx19.88\%}.
$$

**验算：** 原营业量也可写为 $4(1-P_0)=84/37$；新营业量为 $8(1-P_0')=264/97$。均小于潜在到达速率3。

**易错点：** at most two customers 指总容量为2，不是最多两人排队。服务速度翻倍不等于实际服务人数翻倍。改变服务速度后，平稳概率需要重新计算。数值与 HW10 参考答案一致。

**评分参考：** (a) 正确建模及平稳分布2分、平均人数1分；(b) PASTA或等价流量理由1分、正确比例2分；(c) 原吞吐量1分、新平稳分布和新吞吐量2分、绝对与相对增加1分。

---

# Problem 5. Conditional Distribution in an M/M/1 Queue（10 分）

**来源：** 6-3 PPT 第12页 Example 6.17，拆为三个递进小问。原例题要求最后的条件分布。

**考点：** 平稳 M/M/1、PASTA、无记忆性、Gamma 分布、全概率与贝叶斯公式。对应 Chapter 5 与 6-2、6-3 的综合应用。

**核心公式：**

$$
P(K=n)=(1-\rho)\rho^n,\quad \rho=\lambda/\mu<1,
$$

$$
f_{T\mid K=n}(t)=\frac{\mu^{n+1}t^ne^{-\mu t}}{n!},\quad t>0,
$$

$$
P(K=n\mid T=t)=\frac{P(K=n)f_{T\mid K=n}(t)}{f_T(t)}.
$$

**解题思路：** 条件给的是连续随机变量的具体取值 $T=t$，应使用密度形式的贝叶斯公式。先求先验人数分布，再求给定人数的停留时间密度，最后反推人数。

## (a) 原有人数分布及条件停留时间密度（3 分）

设 $K$ 为指定顾客到达前的其他顾客人数。稳定 M/M/1 的生灭速率为 $\lambda_n=\lambda,\mu_n=\mu$（$n\ge1$）。由局部平衡及归一化，队长平稳分布为

$$
P_n=(1-\rho)\rho^n,\qquad n=0,1,2,\ldots.
$$

由 PASTA，顾客到达时看到的人数具有相同分布，因此

$$
\boxed{P(K=n)=(1-\rho)\rho^n}.
$$

给定 $K=n$，顾客必须等待前面 $n$ 人服务完成，再完成自己的服务。若 $n\ge1$，第一段是正在接受服务者的剩余时间。根据指数无记忆性，它仍为 $\operatorname{Exp}(\mu)$，且后续服务时间相互独立。$n=0$ 时只有自己的服务时间。

所以总共要经历 $n+1$ 段同速率指数服务时间：

$$
\boxed{T\mid K=n\sim\operatorname{Gamma}(n+1,\mu)}.
$$

采用形状–速率参数化，

$$
\boxed{f_{T\mid K=n}(t)=\frac{\mu^{n+1}t^ne^{-\mu t}}{n!},\quad t>0}.
$$

## (b) 总停留时间的无条件密度（4 分）

由于 $K$ 为离散随机变量，$T$ 为连续随机变量，使用全概率公式的密度版本：

$$
\begin{aligned}
f_T(t)&=\sum_{n=0}^{\infty}P(K=n)f_{T\mid K=n}(t)\\
&=\sum_{n=0}^{\infty}(1-\rho)\rho^n\frac{\mu^{n+1}t^ne^{-\mu t}}{n!}\\
&=(1-\rho)\mu e^{-\mu t}\sum_{n=0}^{\infty}\frac{(\rho\mu t)^n}{n!}.
\end{aligned}
$$

由于 $\rho\mu=\lambda$，利用 $\sum_{n=0}^{\infty}x^n/n!=e^x$，得到

$$
\begin{aligned}
f_T(t)&=(1-\rho)\mu e^{-\mu t}e^{\lambda t}\\
&=(\mu-\lambda)e^{-(\mu-\lambda)t}.
\end{aligned}
$$

因此

$$
\boxed{f_T(t)=(\mu-\lambda)e^{-(\mu-\lambda)t},\quad t>0}.
$$

在其他位置密度为0。即 $T\sim\operatorname{Exp}(\mu-\lambda)$。

## (c) 已知总时间后的初始人数条件分布（3 分）

应用贝叶斯公式：

$$
\begin{aligned}
P(K=n\mid T=t)&=\frac{P(K=n)f_{T\mid K=n}(t)}{f_T(t)}\\
&=\frac{(1-\rho)\rho^n\mu^{n+1}t^ne^{-\mu t}/n!}{(\mu-\lambda)e^{-(\mu-\lambda)t}}\\
&=\frac{(\lambda t)^n}{n!}e^{-\lambda t}.
\end{aligned}
$$

最后一步使用 $(1-\rho)\mu=\mu-\lambda$ 与 $\rho\mu=\lambda$。

所以

$$
\boxed{K\mid T=t\sim\operatorname{Poisson}(\lambda t)}.
$$

条件期望为 $\lambda t$（不是原题必须回答的内容）。

**易错点：** $K$ 不包括指定顾客，因此 Gamma 的形状参数为 $n+1$。$T$ 包含等待与自己的服务，不只是排队等待。不能用 $P(T=t)$ 作分母，因为连续随机变量恰好取一点的概率为0，应使用概率密度。

**评分参考：** (a) 人数分布1分、条件 Gamma 分布及密度2分；(b) 全概率公式1分、化简级数2分、结果1分；(c) 贝叶斯公式1分、代入化简1分、识别泊松分布1分。

---

# Problem 6. Shared Repair Resources and Time Reversibility（10 分）

**来源：** HW11 Exercise 6.29，保留四个原问。

**考点：** 集合状态建模、资源共享下的速率、Detailed balance（细致平衡）、归一化与时间可逆性证明。对应 6-3 Proposition 6.7 和 Example 6.18 的推广。

**核心公式：** 在有限不可约 CTMC 中，若构造正的概率分布满足

$$
\pi(F)q_{F,G}=\pi(G)q_{G,F}\quad\text{for all }F,G,
$$

则对 $G$ 求和即可得到全局平衡；归一化后它是唯一的平稳分布与极限分布，且过程在平稳状态下时间可逆。

## (a) 状态空间（2 分）

令 $F(t)$ 为时刻 $t$ 所有故障机器的集合，

$$
\boxed{S=\{F:F\subseteq\{1,2,\ldots,n\}\}}.
$$

每台机器有正常和故障两种状态，因此共有 $2^n$ 个状态。记 $k=|F|$ 为故障机器数，则正常机器数为 $n-k$。

不能一般地只记录故障台数，因为不同机器的 $\lambda_i,\mu_i$ 可能不同。知道故障机器的身份，就能确定当前故障与修复速率。指数维修工作量的无记忆性也保证了无需继续记录已完成的维修工作量。

## (b) 瞬时转移速率（2 分）

**故障事件：** 若 $i\notin F$，则机器 $i$ 正常。正常机器总数为 $n-k$，根据题目，其故障速率为 $\lambda_i/(n-k)$，故

$$
\boxed{q_{F,F\cup\{i\}}=\frac{\lambda_i}{n-k}},\qquad i\notin F,\ k<n.
$$

**维修事件：** 若 $i\in F$，则机器 $i$ 已经故障。它以 $1/k$ 的资源速度获得维修工作。其剩余维修工作量服从速率为 $\mu_i$ 的指数分布，换算成时间速率为 $\mu_i/k$。具体地，若剩余工作量 $W_i\sim\operatorname{Exp}(\mu_i)$，在资源份额不改变前，完成维修所需时间为 $kW_i$，尾概率为 $e^{-\mu_it/k}$。

所以

$$
\boxed{q_{F,F\setminus\{i\}}=\frac{\mu_i}{k}},\qquad i\in F,\ k>0.
$$

其他不同状态之间的转移速率均为0。若进一步需要生成矩阵，对角元素取该状态所有非对角速率之和的负数；$k=0$ 时不含维修项，$k=n$ 时不含故障项。

## (c) 时间可逆方程（2 分）

考虑两个相邻集合 $F$ 与 $F\cup\{i\}$，其中 $i\notin F$ 且 $k=|F|$。

正向：由 $F$ 进入 $F\cup\{i\}$，故障速率为 $\lambda_i/(n-k)$。

反向：由 $F\cup\{i\}$ 恢复到 $F$，此时已经有 $k+1$ 台故障机器，所以维修速率为 $\mu_i/(k+1)$。

因此细致平衡为

$$
\boxed{\pi(F)\frac{\lambda_i}{n-k}=\pi(F\cup\{i\})\frac{\mu_i}{k+1}},\qquad i\notin F.
$$

此外 $\sum_{F\in S}\pi(F)=1$。

## (d) 求极限概率并证明时间可逆（4 分）

令 $\rho_i=\lambda_i/\mu_i$。由上式，

$$
\pi(F\cup\{i\})=\pi(F)\frac{k+1}{n-k}\rho_i.
$$

现在从空集出发，依次增加故障机器 $i_1,i_2,\ldots,i_k$：

$$
\begin{aligned}
\pi(\{i_1\})&=\pi(\varnothing)\frac1n\rho_{i_1},\\
\pi(\{i_1,i_2\})&=\pi(\varnothing)\frac1n\frac2{n-1}\rho_{i_1}\rho_{i_2},\\
\pi(F)&=\pi(\varnothing)\prod_{j=0}^{k-1}\frac{j+1}{n-j}\prod_{i\in F}\rho_i.
\end{aligned}
$$

连乘项化简：

$$
\prod_{j=0}^{k-1}\frac{j+1}{n-j}=\frac{k!(n-k)!}{n!}=\frac1{\binom{n}{k}}.
$$

因此

$$
\pi(F)=\frac{\pi(\varnothing)}{\binom{n}{|F|}}\prod_{i\in F}\rho_i.
$$

该表达式与机器加入集合的先后顺序无关。

定义归一化常数

$$
Z=\sum_{G\subseteq\{1,\ldots,n\}}\frac1{\binom{n}{|G|}}\prod_{i\in G}\rho_i,
$$

其中空乘积等于1，故 $\pi(\varnothing)=1/Z$。最终得到

$$
\boxed{\pi(F)=\frac1{Z\binom{n}{|F|}}\prod_{i\in F}\frac{\lambda_i}{\mu_i}},\qquad F\in S.
$$

**验证细致平衡：** 对任意 $i\notin F$，令 $k=|F|$，则

$$
\frac{\pi(F\cup\{i\})}{\pi(F)}=\frac{\binom{n}{k}}{\binom{n}{k+1}}\rho_i=\frac{k+1}{n-k}\rho_i.
$$

因此

$$
\pi(F\cup\{i\})\frac{\mu_i}{k+1}=\pi(F)\frac{\lambda_i}{n-k}.
$$

这说明所有相邻集合的细致平衡成立，而非相邻集合的两个转移速率都为0。所有机器的故障、维修速率为正，因此从任何集合都可以通过逐台修复回到空集，再逐台故障到达其他集合。有限状态 CTMC 不可约且非爆炸，故上式是唯一极限概率分布，并且该链在平稳状态下时间可逆。证毕。

**易错点：** 反向维修分母必须为 $k+1$，故障速率的分母为正常机器数 $n-k$。PPT Example 6.18 的故障速率不除以正常机器数，不能照搬它的平稳分布。本题与 HW11 参考答案一致。

**评分参考：** (a) 状态集合及理由2分；(b) 两类速率各1分；(c) 正确细致平衡方程2分；(d) 递推及连乘2分、归一化1分、验证细致平衡及极限存在性1分。

---

# Part IV. Supplementary Homework Problems（附加加练，不计入主卷）

# A1. Two Machines with Different Breakdown Rates

**来源：** HW9 Exercise 6.3。

**考点：** State augmentation（状态扩充）、CTMC 的马尔可夫性质、生灭过程与一般 CTMC 的区别。对应 6-1 第3–5、18页。

**核心思想：** 状态的定义必须足以确定未来的条件转移规律。记录总数是否足够，要看相同数量下不同实际配置是否产生相同的转移速率。

## 1. 为什么一般不能只记录故障机器数量？

假设当前有一台机器故障。如果坏的是机器1，则只有机器2正常运行，下一次故障的速率为 $\mu_2$；如果坏的是机器2，则下一次故障的速率为 $\mu_1$。

当 $\mu_1\ne\mu_2$ 时，同样的故障台数1，对应不同的向上跳转速率。因此故障台数通常不足以确定未来转移规律，不能直接建成只以故障台数为状态的生灭过程。

## 2. 建立一般 CTMC

由于一名维修工一次只能维修一台，且维修过程中不更换维修对象，即使知道两台机器都坏了，也需要知道此时正在修哪一台。

定义五个状态：

| 状态 | 机器1 | 机器2 |
| --- | --- | --- |
| 0 | 正常 | 正常 |
| 1 | 正在维修 | 正常 |
| 2 | 正常 | 正在维修 |
| 3 | 正在维修 | 故障并等待维修 |
| 4 | 故障并等待维修 | 正在维修 |

指数分布的无记忆性保证了给定这些状态后，无需额外记录机器正常运行或维修的已持续时间。

根据各实际事件，得到下表：

| 状态转移 | 对应事件 | 瞬时速率 |
| --- | --- | --- |
| $0\to1$ | 机器1故障 | $\mu_1$ |
| $0\to2$ | 机器2故障 | $\mu_2$ |
| $1\to0$ | 机器1修好 | $\mu$ |
| $1\to3$ | 机器2故障 | $\mu_2$ |
| $2\to0$ | 机器2修好 | $\mu$ |
| $2\to4$ | 机器1故障 | $\mu_1$ |
| $3\to2$ | 机器1修好，开始维修机器2 | $\mu$ |
| $4\to1$ | 机器2修好，开始维修机器1 | $\mu$ |

其余非对角转移速率均为0。依照各行和为0的原则，生成矩阵为

$$
\boxed{R=\begin{pmatrix}
-(\mu_1+\mu_2)&\mu_1&\mu_2&0&0\\
\mu&-(\mu+\mu_2)&0&\mu_2&0\\
\mu&0&-(\mu+\mu_1)&0&\mu_1\\
0&0&\mu&-\mu&0\\
0&\mu&0&0&-\mu
\end{pmatrix}}.
$$

特别注意 $3\to2$ 和 $4\to1$，方向由哪台机器先修好决定。

## 3. 特殊情形：两台机器故障速率相同

如果 $\mu_1=\mu_2=\nu$，那么相同故障台数下的故障总速率不再依赖机器身份。此时令 $X(t)$ 为故障台数，状态空间为 $\{0,1,2\}$，即可建成生灭过程。

出生速率为

$$
\boxed{\lambda_i=(2-i)\nu,\qquad i=0,1,2}.
$$

死亡速率为

$$
\boxed{d_0=0,\qquad d_1=d_2=\mu}.
$$

**易错点：** 不同故障速率时通常不能只用3个状态；在非抢占式维修的设定下也不能只用4个故障集合状态，因为两台均坏时需知道正在维修的对象。这里不同于 P6 的共享维修资源模型，后者可以同时维修多台机器。解法与 HW9 参考答案一致。

**自测要求：** 能独立说明状态信息为何不足、构造5个状态、写出8个非零非对角速率，并识别相同速率的生灭模型。

---

# A2. Linear Growth with Restricted Immigration

**来源：** HW10 Exercise 6.12。

**考点：** Linear growth with immigration（带移民的线性增长）、分段出生速率、无限状态生灭链平稳概率、归一化级数。对应 6-1 Example 6.4、6-2 第8–9页。

**核心公式：**

$$
P_{i+1}=\frac{\lambda_i}{\mu_{i+1}}P_i,\qquad P_i=P_0\prod_{k=0}^{i-1}\frac{\lambda_k}{\mu_{k+1}},\qquad \sum_{i=0}^{\infty}P_i=1.
$$

另需使用级数公式 $\sum_{n=1}^{\infty}x^n/n=-\ln(1-x)$（$|x|<1$）。

## (a) 建立生灭模型

令 $X(t)$ 为种群人数。题目规定达到或超过 $N$ 时只禁止移民，并没有禁止原有个体繁殖。因此状态空间仍是所有非负整数，而不是 $0,1,\ldots,N$。

有 $i$ 个个体时，原有个体总出生速率为 $i\lambda$，总死亡速率为 $i\mu$。在 $i<N$ 时还有额外移民速率 $\theta$。

所以

$$
\boxed{\lambda_i=\begin{cases}i\lambda+\theta,&0\le i<N,\\ i\lambda,&i\ge N,\end{cases}\qquad \mu_i=i\mu.}
$$

这是一个具有分段出生速率的生灭过程。

## (b) 长期限制移民的时间比例

代入 $N=3,\theta=\lambda=1,\mu=2$：

$$
\lambda_i=\begin{cases}i+1,&0\le i\le2,\\i,&i\ge3,\end{cases}\qquad \mu_i=2i.
$$

### 第一步：求低状态的概率比例

使用 $P_i\lambda_i=P_{i+1}\mu_{i+1}$：

$$
P_0=2P_1,\qquad 2P_1=4P_2,\qquad 3P_2=6P_3.
$$

依次得到

$$
P_1=\frac12P_0,\qquad P_2=\frac14P_0,\qquad P_3=\frac18P_0.
$$

### 第二步：推导高状态的概率通式

当 $i\ge3$ 时，平衡方程变为

$$
iP_i=2(i+1)P_{i+1}.
$$

于是对 $n\ge3$，

$$
\begin{aligned}
P_n&=P_3\prod_{i=3}^{n-1}\frac{i}{2(i+1)}\\
&=\frac{P_0}{8}\cdot\frac{1}{2^{n-3}}\cdot\frac3n\\
&=\frac{3P_0}{n2^n}.
\end{aligned}
$$

当 $n=3$ 时空乘积为1，该表达式同样成立。

### 第三步：检查存在性并归一化

因为尾部权重 $3/(n2^n)$ 的级数收敛，且该链不可约、速率至多线性增长（非爆炸），所以存在正常平稳分布。

$$
1=P_0\left(1+\frac12+\frac14+\sum_{n=3}^{\infty}\frac3{n2^n}\right).
$$

利用 $\sum_{n=1}^{\infty}(1/2)^n/n=\ln2$：

$$
\begin{aligned}
\sum_{n=3}^{\infty}\frac3{n2^n}&=3\left(\ln2-\frac12-\frac18\right)\\
&=3\ln2-\frac{15}{8}.
\end{aligned}
$$

所以

$$
1=P_0\left(3\ln2-\frac18\right),\qquad \boxed{P_0=\frac8{24\ln2-1}}.
$$

完整分布可以写成

$$
\boxed{P_n=\begin{cases}
P_0/2^n,&n=0,1,2,\\
3P_0/(n2^n),&n\ge3.
\end{cases}}
$$

### 第四步：计算目标事件的长期概率

限制移民的条件是人数达到或超过3，即 $X\ge3$，而不是仅处于状态3。

$$
\begin{aligned}
P_\pi(X\ge3)&=1-P_0-P_1-P_2\\
&=1-\frac74P_0\\
&=1-\frac{14}{24\ln2-1}\\
&=\boxed{\frac{24\ln2-15}{24\ln2-1}}\\
&\approx0.1046.
\end{aligned}
$$

故长期约10.46%的时间限制移民。

**易错点：** 不能将出生速率在 $i\ge N$ 时写成0；不能只计算 $P_3$；不能将全状态都按等比数列计算，因为从状态3起的出生速率变了。以上结果与 HW10 参考答案一致。

**自测要求：** 能写出分段速率、两段概率递推、尾部权重、归一化和目标事件概率。

---

# A3. Output Process with State-Dependent Service Rates

**来源：** HW11 Exercise 6.27。

**考点：** 生灭过程的时间可逆性、反向链、M/M/$s$ 稳定条件、Output process（离开过程）。对应 6-3 Corollary 6.6 和 Proposition 6.10。

**核心公式：**

$$
q_{ij}^*=\frac{P_jq_{ji}}{P_i},\qquad P_n\lambda_n=P_{n+1}\mu_{n+1}.
$$

## 第一种情况：服务速率随人数变化，但系统仍然遍历

令 $X(t)$ 为系统人数，$d_n$ 表示系统有 $n$ 人时的总服务完成速率，$d_0=0$。若每个忙碌窗口的服务速率为 $\mu_n$，则 $d_n=\min(n,s)\mu_n$。

由于外部到达速率仍为常数 $\lambda$，该系统是生灭过程：

$$
q_{n,n+1}=\lambda,\qquad q_{n,n-1}=d_n\quad(n\ge1).
$$

题目已经假设过程遍历，因此存在平稳概率，且由相邻状态平衡有

$$
P_n\lambda=P_{n+1}d_{n+1}.
$$

若需要，平稳概率可表示为

$$
P_n=P_0\frac{\lambda^n}{d_1d_2\cdots d_n},\qquad
P_0=\left(1+\sum_{n=1}^{\infty}\frac{\lambda^n}{d_1d_2\cdots d_n}\right)^{-1}.
$$

现在从反向过程观察，原过程的离开对应反向过程的向上跳转。反向的向上速率为

$$
\begin{aligned}
q_{n,n+1}^*&=\frac{P_{n+1}q_{n+1,n}}{P_n}\\
&=\frac{P_{n+1}d_{n+1}}{P_n}\\
&=\lambda.
\end{aligned}
$$

不论当前系统人数如何，反向向上跳转速率恒为 $\lambda$，所以可以用一个始终激活的速率为 $\lambda$ 的独立泊松时钟产生这些向上跳转。平稳泊松点过程的时间反转保持其分布，故

$$
\boxed{\text{The stationary output process is a Poisson process with rate }\lambda.}
$$

也就是平稳时任意长度为 $h$ 的区间内离开人数服从 $\operatorname{Poisson}(\lambda h)$，且不相交区间的离开计数独立。

## 第二种情况：服务速率固定且 $\lambda>s\mu$

当系统人数 $n\ge s$ 时，全部窗口忙碌，出生速率为 $\lambda$，死亡速率为 $s\mu$。

若存在平稳概率，就必须满足

$$
P_{n+1}=\frac{\lambda}{s\mu}P_n,\qquad n\ge s.
$$

但 $\lambda/(s\mu)>1$，尾部权重无法归一化。因此系统不存在正常平稳分布。

从跳转方向也可以理解：在 $n\ge s$ 时，向上跳转概率为

$$
\frac{\lambda}{\lambda+s\mu}>\frac12.
$$

在标准 M/M/$s$ 过载模型下，系统人数从有限初始状态出发几乎必然趋于无穷，经过有限的随机暂态阶段后，全部 $s$ 个窗口会持续忙碌。

每个窗口在持续忙碌时的服务完成间隔独立服从 $\operatorname{Exp}(\mu)$，因此其潜在服务完成时钟构成速率为 $\mu$ 的泊松过程。叠加 $s$ 个独立服务时钟后，速率为 $s\mu$。

故长期来看，离开过程渐近为

$$
\boxed{\text{a Poisson process with rate }s\mu.}
$$

更严谨地，设 $D(t)$ 为截至 $t$ 的累计离开人数，则对任意固定 $h>0$，

$$
D(t+h)-D(t)\xrightarrow{d}\operatorname{Poisson}(s\mu h),\qquad t\to\infty.
$$

多个互不重叠的固定长度区间同时平移到足够远的未来，离开计数也联合趋向相互独立的泊松计数。长期离开速率为

$$
\boxed{\lim_{t\to\infty}\frac{D(t)}t=s\mu\quad\text{a.s.}}
$$

**易错点：** 第一问不是只证明平均离开速率为 $\lambda$，而是需要借助时间反转说明离开过程具有泊松性质。第二问没有正常平稳分布，不可以直接套用平稳的时间可逆性结论；只能描述渐近离开过程。以上结论与 HW11 参考答案一致。

**自测要求：** 能用反向速率解释第一问，用归一化失败、长期满负荷和指数服务时钟解释第二问。

---

# 考前公式索引与题型识别

## 1. CTMC 的五种基本量

| 英文表述 | 对应数学量 | 公式 |
| --- | --- | --- |
| Holding time / time before a transition | 单次停留时间 | $T_i^{\mathrm{hold}}\sim\operatorname{Exp}(v_i)$ |
| The next state visited is $j$ | 下一次跳转的方向 | $P_{ij}=q_{ij}/v_i$ |
| Instantaneous transition rate | 瞬时转移速率 | $q_{ij}=v_iP_{ij}$ |
| Be in state $j$ at time $t$ | 指定时刻状态概率 | $P_{ij}(t)=P(X(t)=j\mid X(0)=i)$ |
| Long-run proportion of time in state $j$ | 长期时间比例 | $P_j=\lim_{t\to\infty}P_{ij}(t)$（遍历条件下） |

基本关系：$v_i=\sum_{j\ne i}q_{ij}$；生成矩阵 $R_{ii}=-v_i$，各行和为0；嵌入链各行和为1，非吸收状态的对角概率为0。

## 2. 短期行为公式

**小时间区间近似：**

$$
P_{ij}(h)=q_{ij}h+o(h)\quad(i\ne j),\qquad P_{ii}(h)=1-v_ih+o(h).
$$

**Chapman–Kolmogorov equations：**

$$
P_{ij}(t+s)=\sum_kP_{ik}(t)P_{kj}(s).
$$

**Backward equations：** 固定 $j$，分析最初的一小段时间。

$$
P_{ij}'(t)=\sum_{k\ne i}q_{ik}P_{kj}(t)-v_iP_{ij}(t),\qquad \mathbf P'(t)=R\mathbf P(t).
$$

**Forward equations：** 固定 $i$，分析最后的一小段时间。

$$
P_{ij}'(t)=\sum_{k\ne j}P_{ik}(t)q_{kj}-v_jP_{ij}(t),\qquad \mathbf P'(t)=\mathbf P(t)R.
$$

两种方程的初始条件均为 $\mathbf P(0)=I$。

**首达时间：** 在出生速率为正等相应条件下，

$$
a_0=1/\lambda_0,\qquad a_i=(1+\mu_ia_{i-1})/\lambda_i,\qquad E_i[\tau_j]=\sum_{k=i}^{j-1}a_k.
$$

若进一步考首达时间方差，记 $b_i=\operatorname{Var}(T_i)$，则

$$
b_0=1/\lambda_0^2,\qquad b_i=a_i^2+\frac{\mu_i}{\lambda_i}(b_{i-1}+a_{i-1}^2),
$$

$$
\operatorname{Var}_i(\tau_j)=\sum_{k=i}^{j-1}b_k.
$$

**两状态机器模型：** 若 $0\to1$ 的故障速率为 $\lambda$，$1\to0$ 的维修速率为 $\mu$，则

$$
P_{00}(t)=\frac{\mu}{\lambda+\mu}+\frac{\lambda}{\lambda+\mu}e^{-(\lambda+\mu)t},
$$

其推导是求解 $p'(t)=\mu-(\lambda+\mu)p(t),p(0)=1$（PPT Example 6.11）。这与 $e^{-\lambda t}$ 的持续无故障概率不同。

## 3. 长期行为公式

**全局平衡：**

$$
v_jP_j=\sum_{k\ne j}P_kq_{kj},\qquad \boldsymbol pR=0,\qquad \sum_jP_j=1.
$$

**生灭过程局部平衡：**

$$
P_n\lambda_n=P_{n+1}\mu_{n+1},\qquad P_n=P_0\prod_{k=0}^{n-1}\frac{\lambda_k}{\mu_{k+1}}.
$$

对有限容量模型求有限和归一化；对不可约、非爆炸的无限状态生灭链，需检查归一化级数收敛。嵌入链与 CTMC 平稳概率在相应平稳概率存在及归一化有限条件下满足

$$
P_j=\frac{\pi_j/v_j}{\sum_i\pi_i/v_i}.
$$

**排队模型：**

| 模型 | 出生速率 | 死亡速率 | 稳定条件 |
| --- | --- | --- | --- |
| M/M/1 | $\lambda$ | $\mu$（$n\ge1$） | $\lambda<\mu$ |
| M/M/$s$ | $\lambda$ | $\min(n,s)\mu$ | $\lambda<s\mu$ |
| M/M/$\infty$ | $\lambda$ | $n\mu$ | 正速率下成立 |
| M/M/1/$N$ | $\lambda$（$n<N$），否则0 | $\mu$（$n\ge1$） | 有限状态、正速率下成立 |

各模型 $\mu_0=0$。M/M/1 平稳分布为 $P_n=(1-\rho)\rho^n$，其中 $\rho=\lambda/\mu<1$；M/M/1/$N$ 平稳分布为 $P_n=\rho^n/\sum_{k=0}^N\rho^k$（任意正 $\rho$）。M/M/$\infty$ 平稳人数服从 $\operatorname{Poisson}(\lambda/\mu)$。

长期平均人数 $\sum_nnP_n$；长期 $i\to j$ 跳转频率为 $P_iq_{ij}$。对于固定速率的外部泊松到达，有限容量系统长期进入比例为 $1-P_N$，吞吐量为 $\lambda(1-P_N)$。

## 4. 时间可逆性与反向链

$$
q_{ij}^*=\frac{P_jq_{ji}}{P_i},\quad v_i^*=v_i,\quad P_iq_{ij}=P_jq_{ji}\quad\text{(detailed balance)}.
$$

遍历生灭过程可逆。对于一般有限不可约 CTMC，若找到满足细致平衡且归一化的概率，即可同时证明可逆性与极限分布。

可逆链截断至集合 $A$ 并保持不可约时，$P_j^A=P_j/\sum_{i\in A}P_i$。稳定 M/M/$s$ 的平稳离开过程为速率 $\lambda$ 的泊松过程；过载 $\lambda>s\mu$ 时离开过程渐近为速率 $s\mu$ 的泊松过程。

## 5. 大题审题与方法选择

| 看到的英文条件 | 优先思路 | 对应题目 |
| --- | --- | --- |
| Pure birth / remains infected | 筛选有效到达事件，求出生速率 | P1 |
| Time to go from state $i$ to state $j$ | 首步分析、相邻首达时间求和 | P2 |
| Set up backward equations | 先求状态速率矩阵，固定终点 $j$ 写方程 | P3 |
| At most two customers / potential customers | 有限容量生灭过程、有效到达率 | P4 |
| Given the total time in the system | Gamma 条件密度、贝叶斯反推 | P5 |
| Divides its efforts equally | 故障集合、资源分配速率、细致平衡 | P6 |
| Different machine breakdown rates | 判断是否需要状态扩充 | A1 |
| Immigration is not allowed | 注意禁止移民不等于禁止出生 | A2 |
| Output process / ergodic / overload | 检查稳定性、反向链与渐近性质 | A3 |

## 6. 错题整理建议

先检查判断、填空是否将速率与概率混淆，然后重做 P2、P4、P6。这三题分别代表首达时间、长期概率与时间可逆性，是本章最有代表性的计算与证明方法。P5 用于训练第五章与第六章的结合；A1–A3 用于补齐作业中主卷尚未覆盖的模型。无需为本卷额外准备复杂的矩阵指数计算或均匀化数值算法。

## 来源与改编说明

本解析依据 `chap6-1 (1).pdf`、`chap6-2.pdf`、`chap6-3.pdf`、`Stochastic_Processes_Questions(6).md`、Homework 9–11 题目及各自参考答案。P5 为 PPT Example 6.17 的分步改编，其余八道大题覆盖这三次作业中的全部第六章编号原题，部分增设基础小问或补足模型假设。新增小题、评分细则与易错点属于模拟复习设计，不代表老师的正式出题或评分要求。
