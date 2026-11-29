# Stochastic Processes — Mock Examination I — Revised

**Scope:** Chapter 4 (Parts I–III); Chapter 3 integrated into problems; Part IV of Chapter 4: basic concepts only  
**Suggested time:** 120 minutes  
**Total marks:** 100 points

All Markov chains in this examination are assumed to be discrete-time and time-homogeneous unless otherwise stated. Show your main steps in Part III. Exact fractions and expressions are acceptable. The scored examination consists of Parts I–III. Part IV is an unscored supplementary homework practice section.


## Part I. True or False (20 points)

Determine whether each of the following statements is **True or False**. Each statement is worth 1 point.

### Question 1. Markov Property and Transition Probabilities

Consider a Markov chain $\{X_n,n\ge0\}$ with one-step transition probability matrix $P$. Let $P_{ij}^{n}$ denote the $n$-step transition probability from state $i$ to state $j$.

(a) Given the current state, the conditional distribution of the next state does not depend on the earlier states.

(b) Every column of the transition probability matrix $P$ must sum to one.

(c) The $n$-step transition probability $P_{ij}^{n}$ is always equal to the $n$th power of the number $P_{ij}$.

(d) The transition probabilities satisfy the Chapman–Kolmogorov equations:

$$
P_{ij}^{n+m}=\sum_k P_{ik}^{n}P_{kj}^{m}.
$$

### Question 2. Classification of States

Consider a Markov chain with a finite or countably infinite state space.

(a) If state $j$ is accessible from state $i$, then states $i$ and $j$ must communicate.

(b) Recurrence and transience are class properties.

(c) It is possible for all states of a finite-state Markov chain to be transient.

(d) State $i$ is recurrent if and only if

$$
\sum_{n=1}^{\infty}P_{ii}^{n}=\infty.
$$

### Question 3. Stationary and Limiting Probabilities

Consider a finite irreducible Markov chain with stationary probabilities $\{\pi_j\}$. Let $m_j$ denote the mean recurrence time of state $j$.

(a) The long-run proportion of time that the chain spends in state $j$ is $1/m_j$.

(b) If $P(X_0=j)=\pi_j$ for all $j$, then $P(X_n=j)=\pi_j$ for all $n\ge0$.

(c) The $n$-step transition probability matrix of every finite irreducible Markov chain converges as $n$ tends to infinity.

(d) If $P_{ii}>0$ for at least one state $i$, then the chain is aperiodic.

### Question 4. Transient States, Branching Processes and Time Reversibility

(a) Every row of the transient submatrix $P_T$ of a finite Markov chain must sum to strictly less than one.

(b) The expected number of time periods $s_{ii}$ spent in a transient state $i$, starting from state $i$, includes the initial visit.

(c) In a branching process, if the mean number of offspring produced by an individual is greater than one, extinction is impossible.

(d) The extinction probability of a branching process starting with one individual is the smallest solution in $[0,1]$ of

$$
s=\sum_{j=0}^{\infty}P_js^j,
$$

where $P_j$ is the probability that an individual produces $j$ offspring.

(e) If a probability distribution $\{\pi_i\}$ satisfies

$$
\pi_iP_{ij}=\pi_jP_{ji}
$$

for all $i,j$, then it is a stationary distribution.

(f) For every stationary ergodic Markov chain, the reversed transition probabilities satisfy $Q_{ij}=P_{ji}$ for all $i,j$.

### Question 5. Markov Decision Processes and Hidden Markov Chains

(a) In a Markov decision process, a policy specifies how actions are chosen in different states.

(b) In a hidden Markov chain, the underlying states are directly observed, while the signals emitted by the states are unobservable.

---

## Part II. Fill in the Blanks (20 points)

Fill in each blank with the correct number or mathematical expression. Each blank is worth 2 points.

### Question 1. Transition Probabilities

Consider a Markov chain with states 0 and 1 and transition probability matrix

$$
P=\begin{pmatrix}0.7&0.3\\0.2&0.8\end{pmatrix}.
$$

Suppose $X_0=0$.

(a) The probability that the process is in state 1 after two steps is

$$
P_{01}^{2}=\underline{\qquad\qquad}.
$$

(b) The probability that state 1 is not visited during any of the next three steps is

$$
\underline{\qquad\qquad}.
$$

### Question 2. Period and Long-run Proportion

Consider a three-state Markov chain with transition probability matrix

$$
P=\begin{pmatrix}0&1&0\\0&0&1\\1&0&0\end{pmatrix},
$$

where the states are ordered as 0, 1, and 2.

(a) The period of the chain is $\underline{\qquad\qquad}$.

(b) The long-run proportion of time that the chain spends in state 0 is $\underline{\qquad\qquad}$.

### Question 3. Up and Down States

A production system is either up or down in each period. In the long run, it is up for 80% of the time. Given that it is up in the current period, the probability that it is down in the next period is 0.1. Assume the two-state chain is irreducible.

(a) The long-run proportion of transitions from up to down is $\underline{\qquad\qquad}$.

(b) The average length of time the system remains down each time it goes down is $\underline{\qquad\qquad}$ periods.

### Question 4. Mean Time Spent in Transient States

For two distinct transient states 1 and 2, suppose that $s_{12}=1.5$ and $s_{22}=3$, where $s_{ij}$ includes any visit at time zero.

(a) The probability that the chain ever visits state 2, starting in state 1, is

$$
f_{12}=\underline{\qquad\qquad}.
$$

(b) The probability that the chain ever returns to state 2 after time zero, starting in state 2, is

$$
f_{22}=\underline{\qquad\qquad}.
$$

### Question 5. Reversed Transition Probability

Consider a stationary ergodic Markov chain with

$$
\pi_1=0.2,\qquad \pi_2=0.5,\qquad P_{21}=0.12.
$$

The reversed transition probability $Q_{12}$ is $\underline{\qquad\qquad}$.

### Question 6. Gambler's Ruin

A gambler initially has 2 dollars. In each independent play, the gambler wins 1 dollar with probability 0.6 and loses 1 dollar with probability 0.4. The gambler continues playing until losing all the money, and there is no upper boundary.

The probability of eventual ruin is $\underline{\qquad\qquad}$.

---

## Part III. Problems (60 points)

### Problem 1. (10 points)

A fair coin is repeatedly flipped, with successive flips being independent. Let $N$ denote the number of flips until a run of three consecutive heads first occurs.

(a) Define a Markov chain that is useful in analyzing this problem. Give its state space and transition probability matrix. (3 points)

(b) Find $P(N=6)$ and $P(N\le6)$. (4 points)

(c) By conditioning on the next flip, find the expected number of flips necessary until a run of three consecutive heads first occurs. (3 points)

**中文场景复述：** 独立重复抛掷一枚公平硬币，直到第一次连续出现三个正面为止，$N$ 是此时的总抛掷次数。(a) 建立适合该过程的马尔可夫链，给出状态空间和转移矩阵；(b) 求恰好在第六次首次出现三个连续正面、以及在第六次或之前已经首次出现三个连续正面的概率；(c) 求首次出现三个连续正面所需的平均抛掷次数。注意是连续出现，不是累计出现三个正面。

### Problem 2. (10 points)

In a good weather year the number of storms is Poisson distributed with mean 1; in a bad weather year it is Poisson distributed with mean 3. Suppose that any year's weather conditions depend on past years only through the previous year's condition. Suppose that a good year is equally likely to be followed by either a good or a bad year, and that a bad year is twice as likely to be followed by a bad year as by a good year. Suppose that last year—call it year 0—was a good year.

Conditional on the entire weather sequence, the storm counts in different years are independent and have the specified distributions.

(a) Find the expected total number of storms in the next two years, that is, in years 1 and 2. (3 points)

(b) Find the probability there are no storms in year 3. (2 points)

(c) Find the long-run average number of storms per year. (3 points)

(d) Find the proportion of years that have no storms in the long run. (2 points)

**中文场景复述：** 每年天气分为好年份和坏年份，对应的风暴次数分别服从均值为 1 和 3 的泊松分布。天气仅依赖上一年：好年份之后出现好、坏年份的可能性相同；坏年份之后出现坏年份的概率是出现好年份概率的两倍。已知第 0 年是好年份。求第 1、2 年风暴总数的期望，第 3 年一次风暴都没有的概率，长期每年平均风暴次数，以及长期无风暴年份的比例。给定天气序列后，各年风暴次数独立。

### Problem 3. (10 points)

Suppose in the gambler's ruin problem that the probability of winning a bet depends on the gambler's present fortune. Specifically, suppose that $\alpha_i$ is the probability that the gambler wins a bet when his or her fortune is $i$. On each bet, the fortune increases by one unit if the gambler wins and decreases by one unit otherwise. The process stops on reaching 0 or $N$, where $N\ge2$, and $0<\alpha_i<1$ for $1\le i\le N-1$. Given that the gambler's initial fortune is $i$, let $P(i)$ denote the probability that the gambler's fortune reaches $N$ before 0.

(a) Derive a formula that relates $P(i)$ to $P(i-1)$ and $P(i+1)$, and specify its boundary conditions. (2 points)

(b) Using the same approach as in the gambler's ruin problem, solve the equation of part (a) for $P(i)$. (4 points)

(c) Suppose that $i$ balls are initially in urn 1 and $N-i$ are in urn 2, and suppose that at each stage one of the $N$ balls is randomly chosen, taken from whichever urn it is in, and placed in the other urn. Find the probability that the first urn becomes empty before the second. (4 points)

**中文场景复述：** 赌徒初始资金为 $i$，每次赢则增加 1、输则减少 1，到达 0 或 $N$ 时停止。与普通赌徒破产不同，资金为 $i$ 时的获胜概率是 $\alpha_i$，随当前资金变化。$P(i)$ 指先达到 $N$ 而不是先达到 0 的概率。(a) 建立递推关系及边界条件；(b) 求一般表达式；(c) 两个球箱共有 $N$ 个球，第一箱最初有 $i$ 个，第二箱有 $N-i$ 个。每次从全部 $N$ 个球中等概率选一个，将其从所在球箱移到另一箱，求第一箱比第二箱更早变空的概率。注意 (c) 的目标是第一箱变空。

### Problem 4. (10 points)

For the Markov chain with states 1, 2, 3, and 4, the transition probability matrix is

$$
P=\begin{pmatrix}
0.4&0.2&0.1&0.3\\
0.1&0.5&0.2&0.2\\
0.3&0.4&0.2&0.1\\
0&0&0&1
\end{pmatrix}.
$$

(a) Specify its communicating classes and determine whether the states in each class are transient or recurrent. (2 points)

(b) Find $s_{i3}$ for $i=1,2,3$, where $s_{ij}$ denotes the expected number of time periods spent in state $j$, given that the process starts in state $i$, including the period at time zero. (5 points)

(c) Find $f_{i3}$ for $i=1,2,3$, where $f_{ij}$ is the probability that the chain visits state $j$ at some strictly positive time, starting from state $i$. (3 points)

**中文场景复述：** 给定按状态 1、2、3、4 排列的一步转移矩阵。(a) 划分互通类，并判断每类状态为暂态还是常返；(b) 分别从状态 1、2、3 出发，求整个过程中处于状态 3 的期望时期数 $s_{i3}$，包含时刻 0；(c) 求从这三个初态出发，在严格大于 0 的某个时刻曾经进入状态 3 的概率 $f_{i3}$。所以从状态 3 出发时，(c) 问的是再次返回的概率，而不是已经处于该状态的概率。

### Problem 5. (10 points)

Consider a branching process starting with one individual. The numbers of offspring produced by all individuals are independent and identically distributed. Let $P_j$ be the probability that an individual produces $j$ offspring, and let $X_n$ be the size of generation $n$. In each of the following cases, all unspecified offspring probabilities are zero.

Calculate the eventual extinction probability $\pi_0$ when:

(a) $P_0=1/4,\quad P_2=3/4$. (2 points)

(b) $P_0=1/4,\quad P_1=1/2,\quad P_2=1/4$. (2 points)

(c) $P_0=1/6,\quad P_1=1/2,\quad P_3=1/3$. (2 points)

(d) For the offspring distribution in part (a), find the mean and variance of the number of offspring of one individual. By conditioning on $X_1$, find $E[X_2]$ and $\operatorname{Var}(X_2)$. (3 points)

(e) For the distribution in part (a), find the eventual extinction probability if the process starts with three individuals instead of one. (1 point)

**中文场景复述：** 种群初始有一个个体，各个体独立繁殖，后代数具有相同分布。前三问是三种不同的后代数分布，未列出的取值概率均为 0，分别求最终某一代人数变为 0 的概率，而不是下一代立即灭绝的概率。(d) 仅使用 (a) 的分布，求单个个体后代数的均值和方差，以及第二代人数的期望和方差；(e) 仍使用 (a) 的分布，但初始人数改成三个，求整个种群最终灭绝的概率。

### Problem 6. (10 points)

A total of $m$ white and $m$ black balls are distributed among two urns, with each urn containing $m$ balls, where $m\ge2$. At each stage, one ball is drawn uniformly at random from each urn, independently of the other draw, and the two drawn balls are interchanged. Let $X_n$ denote the number of black balls in urn 1 after the $n$th interchange.

(a) Give the transition probabilities of the Markov chain $\{X_n,n\ge0\}$. (3 points)

(b) Without computations, what are the limiting probabilities? (2 points)

(c) Find the limiting probabilities and show that the chain is time reversible. Justify that the limiting probabilities exist. (5 points)

**中文场景复述：** 一共有 $m$ 个白球和 $m$ 个黑球，分装在两个球箱，每箱始终有 $m$ 个球，其中 $m\ge2$。每一步从两个箱中各独立、等概率抽取一个球，再把抽出的两球交换。$X_n$ 记录第 $n$ 次交换后第一箱中的黑球数量。(a) 求一步转移概率；(b) 不进行平衡方程等计算，直接根据模型直观给出极限概率；(c) 正式计算或验证极限概率，证明时间可逆，并说明极限概率存在。注意两个箱每步交换的是两个球，不是只移动一个球。

**End of scored examination.**

---

## Part IV. Supplementary Homework Problems (Unscored)

本部分精选 5 道有代表性的作业原题，不计入主卷 100 分，重点补充状态建模、矩阵幂证明、限制路径概率、平稳分布验证以及综合建模与等待时间。保留原题的数据、问法和题目结构，仅补充必要的独立性、非退化条件及少量表述澄清。每道题均附中文场景复述，不给出答案。

### A1. Players in an Ordered Line (Homework 2, Chapter 4, Q3)

There are $k$ players, $k\ge2$, with player $i$ having value $v_i>0$, $i=1,\ldots,k$. In every period, two of the players play a game, while the other $k-2$ players wait in an ordered line. The loser of a game joins the end of the line, and the winner then plays a new game against the player who is first in line. Whenever players $i$ and $j$ play, player $i$ wins with probability

$$
\frac{v_i}{v_i+v_j},
$$

independently of the past conditional on the current players.

(a) Define a Markov chain that is useful in analyzing this model.

(b) How many states does the Markov chain have (using an ordered representation that records the incumbent winner and the challenger separately)?

(c) Give the transition probabilities of the chain.

**中文场景复述：** $k$ 位选手，每轮两人比赛，其余人按顺序排队。输家排到队尾，赢家下一轮与队首挑战者比赛。选手 $i$ 与 $j$ 对战时，$i$ 的胜率为 $v_i/(v_i+v_j)$。要求定义合适的状态，采用区分上一轮赢家和当前挑战者的有序表示，求状态总数和转移概率。若 $k=2$，输家直接成为下一轮挑战者。

### A2. Matrix Powers (Homework 3, Q6)

Let the transition probability matrix of a two-state Markov chain be given by

$$
P=\begin{pmatrix}p&1-p\\1-p&p\end{pmatrix},\qquad 0\le p\le1.
$$

Show by mathematical induction that for all integers $n\ge1$,

$$
P^{(n)}=\begin{pmatrix}
\frac12+\frac12(2p-1)^n&\frac12-\frac12(2p-1)^n\\
\frac12-\frac12(2p-1)^n&\frac12+\frac12(2p-1)^n
\end{pmatrix}.
$$

**中文场景复述：** 给出一个两状态马尔可夫链的转移矩阵，要求用数学归纳法证明题目给出的 $n$ 步转移矩阵公式对所有正整数 $n$ 成立。

### A3. Gary's Mood (Homework 3, Q10)

On any given day Gary is either cheerful (C), so-so (S), or glum (G). His mood follows a Markov chain with states ordered as C, S, G and transition matrix

$$
P=\begin{pmatrix}0.5&0.4&0.1\\0.3&0.4&0.3\\0.2&0.3&0.5\end{pmatrix}.
$$

Gary is currently in a cheerful mood. What is the probability that he is not in a glum mood on any of the following three days?

**中文场景复述：** Gary 每天的情绪为开心、一般或沮丧，其变化由上述矩阵决定。已知今天开心，求从明天开始的连续三天中，每一天都不沮丧的概率；不是只要求第三天不沮丧。

### A4. Move-to-front List (Homework 4, Q43)

Each day, one of $n$ possible elements is requested, the $i$th one with probability $P_i>0$, $\sum_{i=1}^nP_i=1$, independently of previous requests. These elements are at all times arranged in an ordered list that is revised as follows: the element selected is moved to the front of the list with the relative positions of all the other elements remaining unchanged. Define the state at any time to be the list ordering at that time and note that there are $n!$ possible states.

(a) Argue that the preceding is a Markov chain.

(b) For any state $i_1,\ldots,i_n$ which is a permutation of $1,2,\ldots,n$, let $\pi(i_1,\ldots,i_n)$ denote the limiting probability. In order for the state to be $i_1,\ldots,i_n$, it is necessary for the last request to be for $i_1$, the last non-$i_1$ request for $i_2$, the last non-$i_1$ or $i_2$ request for $i_3$, and so on. Hence, it appears intuitive that

$$
\pi(i_1,\ldots,i_n)=P_{i_1}\frac{P_{i_2}}{1-P_{i_1}}\frac{P_{i_3}}{1-P_{i_1}-P_{i_2}}\cdots\frac{P_{i_{n-1}}}{1-P_{i_1}-\cdots-P_{i_{n-2}}}.
$$

Verify when $n=3$ that the preceding are indeed the limiting probabilities.

**中文场景复述：** 有 $n$ 个元素排列成一个有序列表，每天独立请求一个元素，概率为 $P_i$。被请求的元素直接移到列表最前面，其他元素的相对顺序不变。以整个排列为状态，说明马尔可夫性，并在 $n=3$ 时证明题目给定的极限概率表达式正确。注意这里是直接移到最前面，不是只向前交换一个位置。

### A5. Replacing Balls in an Urn (Homework 5, Q67)

At all times, an urn contains $N$ balls—some white balls and some black balls. At each stage, a coin having probability $p$, $0<p<1$, of landing heads is flipped. If heads appears, then a ball is chosen at random from the urn and is replaced by a white ball; if tails appears, then a ball is chosen from the urn and is replaced by a black ball. The coin flips are independent and the ball at each stage is chosen uniformly at random, independently of the coin flip. Let $X_n$ denote the number of white balls in the urn after the $n$th stage.

(a) Is $\{X_n,n\ge0\}$ a Markov chain? If so, explain why.

(b) What are its classes? What are their periods? Are they transient or recurrent?

(c) Compute the transition probabilities $P_{ij}$.

(d) Let $N=2$. Find the proportion of time in each state.

(e) Based on your answer in part (d) and your intuition, guess the answer for the limiting probability in the general case.

(f) Prove your guess in part (e) either by showing that Theorem 4.1 is satisfied or by using the results of Example 4.37.

(g) If $p=1$, what is the expected time until there are only white balls in the urn if initially there are $i$ white and $N-i$ black?

**中文场景复述：** 一个球箱始终装有 $N$ 个球，每轮抛硬币，正面概率为 $p$。正面时随机选出一个原球并替换成白球，反面时随机选出一个原球并替换成黑球；选择球与硬币结果独立。状态为白球数。(a)–(c) 判断马尔可夫性，求互通类、周期、常返性和转移概率；(d) 当 $N=2$ 时求长期状态比例；(e)–(f) 推测并证明一般 $N$ 的极限概率；(g) 单独改设 $p=1$，从 $i$ 个白球开始，求第一次全部变为白球的平均轮数。

**End of supplementary practice.**
