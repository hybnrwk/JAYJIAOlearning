# Stochastic Processes — Mock Examination II

**Scope:** Chapter 5 (Parts I, II and III)  
**Suggested time:** 120 minutes  
**Total marks:** 100 points

Unless otherwise stated, a Poisson process is homogeneous, all rate parameters are positive, and service times and event marks are independent of the arrival process. Exponential and gamma distributions are parameterized by their rates. Show the main steps in Part III. Exact mathematical expressions are acceptable.

中文说明：主卷由判断、填空和六道大题组成，共100分。判断、填空全英文；每道大题后附中文场景复述，准确说明已知条件与所求量，不提供解法提示。附加五道作业题不计入主卷。建议先限时完成主卷，再进行加练。

## Part I. True or False (20 points)

Determine whether each of the following statements is **True or False**. Each statement is worth 1 point.

### Question 1. Properties of the Exponential Distribution

Let $X_1$ and $X_2$ be independent exponential random variables with respective rates $\lambda_1$ and $\lambda_2$. Let $T=\min\{X_1,X_2\}$.

(a) The expected value of $X_1$ is $\lambda_1$.

(b) For $s,t\geq0$, $P(X_1>s+t\mid X_1>t)=P(X_1>s)$.

(c) The failure rate function of $X_1$ is constant and equal to $\lambda_1$.

(d) The random variable $T$ is exponentially distributed with rate $\lambda_1+\lambda_2$.

(e) The probability that $X_1<X_2$ is $\lambda_2/(\lambda_1+\lambda_2)$.

### Question 2. Counting Processes and Poisson Processes

Let $\{N(t),t\geq0\}$ be a homogeneous Poisson process with rate $\lambda$. Let $T_n$ be the time between the $(n-1)$th and the $n$th events, and let $S_n$ be the time of the $n$th event.

(a) Every counting process must have independent increments.

(b) The random variables $N(s)$ and $N(t)-N(s)$ are independent for $0<s<t$.

(c) The random variable $S_n$ is exponentially distributed with rate $\lambda$ for every positive integer $n$.

(d) $T_1,T_2,\ldots$ are independent and identically distributed exponential random variables with rate $\lambda$.

(e) For a small positive $h$,

$$
P(N(t+h)-N(t)\geq2)=o(h).
$$

### Question 3. Splitting and Conditional Arrival Times

Suppose that each event of a homogeneous Poisson process with rate $\lambda$ is independently classified as type I with probability $p$ and type II with probability $1-p$, where $0<p<1$. Let $N_1(t)$ and $N_2(t)$ denote the numbers of the two types of events by time $t$.

(a) The two processes $\{N_1(t)\}$ and $\{N_2(t)\}$ are independent Poisson processes.

(b) The rate of the type I process is $\lambda p$.

(c) Given $N(t)=n$ with $n\geq1$, the counts $N_1(t)$ and $N_2(t)$ are independent.

(d) Given that $N(t)=n$ with $n\geq2$, the ordered arrival times $S_1,\ldots,S_n$ are independent uniform random variables on $(0,t)$.

(e) If an event at time $u$ is independently retained with probability $p(u)$, the number of retained events by time $t$ has a Poisson distribution with mean $\lambda\int_0^t p(u)\,du$.

### Question 4. Nonhomogeneous, Compound and Mixed Poisson Processes

For a nonhomogeneous Poisson process, let $\lambda(t)$ be its intensity function and $m(t)$ its mean value function. For a compound Poisson process, let $Y_i$ be the i.i.d. event sizes, independent of the arrival process of rate $\lambda$. Assume the required moments are finite.

(a) A nonhomogeneous Poisson process has independent increments.

(b) Every nonhomogeneous Poisson process has stationary increments.

(c) Its mean value function satisfies $m(t)=\int_0^t\lambda(u)\,du$.

(d) The variance of the compound Poisson random variable $X(t)=\sum_{i=1}^{N(t)}Y_i$ is always $\lambda t\operatorname{Var}(Y_1)$.

(e) A mixed Poisson process with a single nondegenerate random rate shared by the entire sample path generally has independent increments without conditioning on that rate.

---

## Part II. Fill in the Blanks (20 points)

Fill in each blank with the correct number or mathematical expression. Each blank is worth 2 points.

### Question 1. Lifetime of a Machine

The lifetime $X$ of a machine is exponentially distributed with a mean of 10 hours. The machine has already operated for 6 hours without failure.

(a) The probability that the machine will operate for more than another 4 hours is

$$
P(X>10\mid X>6)=\underline{\qquad\qquad}.
$$

(b) Its expected total lifetime, including the 6 hours already elapsed, is

$$
\underline{\qquad\qquad}\ \text{hours}.
$$

### Question 2. Two Independent Poisson Processes

Two independent Poisson processes have rates $\lambda_1=2$ and $\lambda_2=3$. Let $S_n^1$ and $S_m^2$ denote the times of the $n$th event of process 1 and the $m$th event of process 2, respectively.

(a) The expected time until the first event of either process is

$$
\underline{\qquad\qquad}.
$$

(b) The probability that the second event of process 1 occurs before the first event of process 2 is

$$
P(S_2^1<S_1^2)=\underline{\qquad\qquad}.
$$

### Question 3. Conditional Distribution of Arrival Times

Customers arrive according to a homogeneous Poisson process $N(t)$. Let $S_i$ denote the time of the $i$th arrival. Suppose $N(6)=3$.

(a) The conditional probability that exactly one customer arrives during the first two time units is

$$
P(N(2)=1\mid N(6)=3)=\underline{\qquad\qquad}.
$$

(b) The conditional joint density of $S_1,S_2,S_3$ at $0<s_1<s_2<s_3<6$ is

$$
f(s_1,s_2,s_3\mid N(6)=3)=\underline{\qquad\qquad}.
$$

### Question 4. Nonhomogeneous Poisson Process

Let $N(t)$ be a nonhomogeneous Poisson process with intensity function $\lambda(t)=2+t$, for $t\geq0$.

(a) The expected number of events during the interval $(1,3]$ is

$$
\underline{\qquad\qquad}.
$$

(b) The probability that no events occur during that interval is

$$
\underline{\qquad\qquad}.
$$

### Question 5. Total Sales Revenue

Orders arrive at a store according to a homogeneous Poisson process at a rate of 3 orders per hour. The values $Y_i$ of successive orders are i.i.d. and independent of the arrival process. Each order value has the following distribution.

| Order value (yuan) | 10 | 20 | 40 |
| --- | ---: | ---: | ---: |
| Probability | 0.2 | 0.5 | 0.3 |

Let $X(t)$ denote the total sales revenue during the first $t$ hours.

(a) The expected total revenue during the first two hours is

$$
E[X(2)]=\underline{\qquad\qquad}\ \text{yuan}.
$$

(b) The variance of the total revenue during the first two hours is

$$
\operatorname{Var}(X(2))=\underline{\qquad\qquad}\ \text{yuan}^2.
$$

---

## Part III. Problems (60 points)

### Problem 1. (10 points)

The lifetimes $D$ and $C$ of A's dog and cat are independent exponential random variables with respective rates $\lambda_d$ and $\lambda_c$.

(a) Find the distribution and expected value of the time until the first pet dies. (3 points)

(b) By conditioning on $D$, derive an expression for $P(D<C)$. (3 points)

(c) One of the pets has just died, and it is not known which one. Find the expected additional lifetime of the surviving pet. (4 points)

**老师的中文场景复述：** 狗和猫的寿命分别服从独立的指数分布，速率为 $\lambda_d$ 和 $\lambda_c$，从共同的时间起点计时。第一问求第一只宠物死亡的等待时间的分布和期望；第二问要求以狗的寿命为条件推导狗先死亡的概率；第三问已知第一只宠物刚刚死亡，但不告知是哪一只，求另一只从这一时刻起还能存活多久的期望，不包含之前已经度过的时间。

---

### Problem 2. (10 points)

Consider a single-server queuing system where customers arrive according to a Poisson process with rate $\lambda$, service times are independent exponential random variables with rate $\mu$, and customers are served in the order of their arrival.

Suppose that a customer arrives and finds $n-1$ other customers in the system, where $n\geq1$. Let $T$ be the total time this customer spends in the system. Let $X$ denote the number of customers remaining in the system immediately after that customer departs.

(a) Find the distribution of $T$. (3 points)

(b) Find the probability mass function of $X$. (5 points)

(c) Find $E[X]$. (2 points)

**老师的中文场景复述：** 单服务窗口系统按先到先服务的顺序接待顾客，顾客到达是泊松过程，每人的服务时间服从指数分布。指定的一名顾客到达时发现系统里已经有 $n-1$ 名其他顾客，其中可能包括正在接受服务的人。$T$ 是指定顾客从到达直至完成服务离开的总时间；$X$ 是他离开之后系统中仍剩下的顾客数，不包括他本人。求 $T$ 的分布、$X$ 的概率质量函数及其期望。

---

### Problem 3. (10 points)

Suppose that electrical shocks having random amplitudes occur at times distributed according to a Poisson process $\{N(t),t\geq0\}$ with rate $\lambda$.

The initial amplitudes $A_i$ of successive shocks are i.i.d. with distribution $F$ and finite mean $\mu$, independently of the arrival process. The amplitude of a shock decreases exponentially at rate $\alpha>0$, so that an initial amplitude $A$ becomes $Ae^{-\alpha x}$ after an additional time $x$ has elapsed.

Let $A(t)$ denote the sum of all amplitudes at time $t$:

$$
A(t)=\sum_{i=1}^{N(t)} A_i e^{-\alpha(t-S_i)},
$$

where $S_i$ is the arrival time of shock $i$.

(a) Find $E[A(t)]$ by conditioning on $N(t)$, for $t>0$. (6 points)

(b) For the same arrival rate and the same amplitude distribution, define the total discounted amount

$$
D(t)=\sum_{i=1}^{N(t)} A_i e^{-\alpha S_i}.
$$

Without any computations of their distributions, explain why $A(t)$ and $D(t)$ have the same distribution for each fixed $t$. (4 points)

**老师的中文场景复述：** 电冲击按照泊松过程发生，每次冲击的初始振幅为独立同分布的随机变量，均值为 $\mu$。冲击发生以后，经过的时间越长，振幅按照指数规律衰减。$A(t)$ 是观察时刻 $t$ 所有历史冲击剩余振幅的总和。第一问要求在给定截至 $t$ 的冲击次数的条件下计算期望；第二问比较以发生时刻 $S_i$ 为折现依据的总量 $D(t)$ 与按已经经过的时间 $t-S_i$ 衰减的总量 $A(t)$，只需说明在固定的观察时刻二者为什么同分布，不要求计算分布函数。

---

### Problem 4. (10 points)

Consider an infinite-server queuing system in which customers arrive in accordance with a Poisson process with rate $\lambda$, and the service times are independent and identically distributed exponential random variables with rate $\mu$. Every arriving customer immediately begins service. Let $X(t)$ denote the number of customers in the system at time $t$.

(a) Find $E[X(t+s)\mid X(s)=n]$. (3 points)

(b) Find $\operatorname{Var}(X(t+s)\mid X(s)=n)$. (3 points)

(c) If there is currently a single customer in the system, find the probability that the system becomes empty when that customer departs. (4 points)

**Hint (from the homework):** Divide the customers in the system at time $t+s$ into two groups, one consisting of old customers and the other of new customers.

**老师的中文场景复述：** 系统有无限个服务窗口，所有到达的顾客立即接受服务，服务时间独立且服从速率为 $\mu$ 的指数分布。已知时刻 $s$ 系统内有 $n$ 人，前两问分别求再经过 $t$ 个时间单位（即在时刻 $s+t$）系统内人数的条件期望和条件方差。第三问从当前只有一名顾客的情况开始，求该指定顾客完成服务、离开系统的那一刻，系统恰好没有其他顾客的概率。期间允许新顾客到达，也允许这些新顾客提前完成服务离开；并不是要求指定顾客离开前一直没有新到达。

---

### Problem 5. (10 points)

A store opens at 8 A.M. From 8 until 10 A.M. customers arrive at a Poisson rate of four per hour. Between 10 A.M. and 12 P.M. they arrive at a rate of eight per hour.

From 12 P.M. to 2 P.M. the arrival rate increases linearly from eight per hour to ten per hour; and from 2 P.M. to 5 P.M. the arrival rate decreases linearly from ten per hour to four per hour.

Assume arrivals form a nonhomogeneous Poisson process with these intensities, and the store closes at 5 P.M. Let $K$ be the total number of customers entering the store on a given day.

(a) Determine the probability distribution of $K$. (6 points)

(b) Find the probability that no customers arrive between 12 P.M. and 2 P.M. (2 points)

(c) Find the probability that no customers arrive between 8 and 10 A.M., but at least one customer arrives between 2 and 5 P.M. (2 points)

**老师的中文场景复述：** 商店早上8点开门、下午5点关门。8至10点的到达速率为每小时4人；10至12点为每小时8人；12至14点从每小时8人线性增加到10人；14至17点从每小时10人线性减少到4人。第一问求全天到达顾客总数的完整概率分布；第二问求中午12点到下午2点没有顾客到达的概率；第三问要求早上8至10点没有顾客到达，同时下午2至5点至少有一名顾客到达，其他时段不受限制。

---

### Problem 6. (10 points)

Let

$$
X(t)=\sum_{i=1}^{N(t)}X_i,
$$

where $X_i$, $i\geq1$, are independent and identically distributed random variables with mean $E[X_1]=\mu_Y$ and finite variance $\sigma_Y^2$, and are independent of the Poisson process $\{N(t),t\geq0\}$ with rate $\lambda$.

For $0<s<t$:

(a) Find $E[X(t)\mid X(s)]$. (3 points)

(b) Find $E[X(t)\mid N(s)]$. (3 points)

(c) By conditioning on $N(t)$, derive $E[X(t)]$ and $\operatorname{Var}(X(t))$ in terms of $\lambda,t,\mu_Y,\sigma_Y^2$. (4 points)

**老师的中文场景复述：** 每次事件到达时都会产生一个随机大小的量 $X_i$，各次事件大小独立同分布，且独立于泊松到达过程。$X(t)$ 是截至 $t$ 所有事件产生的累计总量，$N(t)$ 是截至 $t$ 的事件次数。第一问已知时刻 $s$ 的实际累计总量，第二问只知道时刻 $s$ 的事件次数，分别求未来累计总量的条件期望。第三问要求以时刻 $t$ 的事件次数为条件，推导累计总量的无条件期望和方差。

---

**End of scored examination.**

## Part IV. Supplementary Homework Problems (Unscored)

以下五道为主卷之外的精选作业原题，建议独立完成。部分题目补充了原题中隐含的独立性或初始条件，数学任务保持不变。题目来源和解法见独立答案文件。

### A1. Superposition of Poisson Processes

Show that if $\{N_i(t),t\geq0\}$, $i=1,2$, are independent Poisson processes with respective rates $\lambda_i$, then the process

$$
N(t)=N_1(t)+N_2(t)
$$

is a Poisson process with rate $\lambda_1+\lambda_2$.

Use the small-increment definition of a Poisson process (Definition 5.2 in the lecture slides).

**老师的中文场景复述：** 有两个相互独立的齐次泊松过程，速率分别为 $\lambda_1$、$\lambda_2$，将两者在每个时刻的累计事件数相加。要求依据课件中泊松过程的小区间概率定义，证明合并后的整个过程仍是泊松过程，速率等于两者之和，不仅仅是证明某个时刻的计数服从泊松分布。

### A2. A Batch-Service System

Customers arrive to a single-server system according to a Poisson process with rate $\lambda$. An arrival that finds the server idle immediately begins service; an arrival that finds the server busy waits.

When the server completes a service, it then simultaneously serves all those customers who are waiting. The time it takes to serve a group of size $i$ is a random variable with density function $g_i$, $i\geq1$. Given the size of a batch, its service time is independent of the past and future arrivals.

Let $X_n$ be the number of customers in the $n$th service batch. Is $\{X_n,n\geq0\}$ a Markov chain? If it is, give its state space and transition probabilities; if it is not, tell why not.

**老师的中文场景复述：** 只有一个服务窗口，空闲时新到达的顾客立即接受服务，忙碌时则等待。每次服务结束后，所有当时正在等待的顾客同时组成下一批接受服务。如果没有顾客等待，系统就空闲直到下一名顾客到达。人数为 $i$ 的批次服务时长的密度为 $g_i$。$X_n$ 记录第 $n$ 批实际接受服务的顾客人数。判断这是否构成马尔可夫链，并在成立时给出状态空间与转移概率。

### A3. Four Types of Cars

Cars pass an intersection according to a Poisson process with rate $\lambda$. There are four types of cars, and each passing car is independently type $i$ with probability $p_i$, where $\sum_{i=1}^4p_i=1$.

(a) Find the probability that at least one of each of car types 1, 2, and 3, but none of type 4, have passed by time $t$.

(b) Given that exactly six cars of type 1 or type 2 passed by time $t$, find the probability that four of them were type 1. Assume $t>0$ and $p_1+p_2>0$.

**老师的中文场景复述：** 车辆按照泊松过程经过路口，每辆车独立属于四种类型中的一种。第一问要求截至时刻 $t$，第一、第二、第三类每类至少有一辆，第四类一辆也没有。第二问已知第一类和第二类车的数量合计为6辆，求其中恰好4辆为第一类的条件概率；第三、第四类车辆的数量没有限制。

### A4. Satellite Lifetimes

Satellites are launched into space at times distributed according to a Poisson process with rate $\lambda$. Each satellite independently spends a random time having distribution function $G$ in space before falling to the ground. Satellite lifetimes are independent of the launch process, and no satellites are initially in space.

Find the probability that none of the satellites in the air at time $t$ was launched before time $s$, where $0\leq s<t$.

**老师的中文场景复述：** 卫星从时刻0开始按照泊松过程发射，每颗卫星在空中的持续时间独立服从分布函数 $G$ 所描述的分布。已知 $s<t$，求在观察时刻 $t$ 仍然在空中的所有卫星里，没有任何一颗是在时刻 $s$ 之前发射的概率。允许 $s$ 之后发射的卫星仍然在空中，也包括观察时刻完全没有卫星的情况。

### A5. Record Values

Let $X_1,X_2,\ldots$ be independent and identically distributed nonnegative continuous random variables having density function $f(x)$ and distribution function $F(x)$.

A record occurs at observation $n$ if $X_n$ is larger than each of the previous values $X_1,\ldots,X_{n-1}$. A record automatically occurs at observation 1. If a record occurs at observation $n$, then $X_n$ is called the record value.

Let $N(t)$ denote the number of record values that are less than or equal to $t$. Characterize the process $\{N(t),t\geq0\}$ on the range where $F(t)<1$ when:

(a) $f$ is an arbitrary continuous density function.

(b) $f(x)=\lambda e^{-\lambda x}$ for $x\geq0$.

**老师的中文场景复述：** 不断观察独立同分布的非负连续随机变量。某次观测值严格超过此前所有观测值时，就产生一项新纪录，这个数值称为记录值；第一次观测自动是新纪录。这里 $N(t)$ 不是前 $t$ 次观测中打破纪录的次数，而是无限观测序列中所有数值不超过阈值 $t$ 的记录值的数量。分别在一般连续密度及指数密度的情况下判断 $N(t)$ 属于什么随机过程，并说明其参数或强度函数及理由。

**End of supplementary practice.**
