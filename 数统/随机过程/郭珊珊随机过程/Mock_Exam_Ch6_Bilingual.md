# Stochastic Processes — Mock Examination III

## Chapter 6: Continuous-Time Markov Chains

**Time allowed:** 120 minutes (suggested)  
**Total marks:** 100 points

**Instructions:** Answer all questions in Parts I–III. Supplementary problems are not included in the 100 marks. Show the main steps of your calculations and proofs in Part III. Exact expressions are acceptable. Unless otherwise stated, assume that the continuous-time Markov chains are time-homogeneous and nonexplosive, and that the relevant arrival, operating and service mechanisms are independent as specified in each problem. All rate parameters are positive unless stated otherwise.

**Notation:** Following the lecture slides, $v_i$ is the total rate out of state $i$, $P_{ij}$ is the embedded-chain transition probability, $q_{ij}$ is the instantaneous transition rate for $i\ne j$, $P_{ij}(t)$ is the transition probability function, $R$ is the generator matrix, and $P_j$ is the limiting probability when a limiting probability distribution independent of the initial state exists.

---

## Part I. True or False (20 points)

Determine whether each statement is **True or False**. Each statement is worth 1 point.

### Question 1. Basic Parameters of a Continuous-Time Markov Chain

For a nonabsorbing state $i$ of a CTMC:

(a) The transition rate $v_i$ is the probability that the process leaves state $i$ within one unit of time.

(b) The holding time in state $i$ and the next state visited are independent random variables, given the current state $i$.

(c) For $i\ne j$, the instantaneous transition rate satisfies $q_{ij}=v_iP_{ij}$.

(d) Every row of the generator matrix $R$ sums to one.

### Question 2. Transition Probability Functions and Kolmogorov Equations

Let $P_{ij}(t)$ be the transition probability function of a finite-state CTMC.

(a) $P_{ii}(t)$ may include sample paths in which the process leaves state $i$ and subsequently returns to state $i$ before time $t$.

(b) For $i\ne j$, $P_{ij}(t)$ is always the probability that the first transition out of state $i$ occurs within time $t$ and is directly into state $j$.

(c) The initial conditions for the transition probability functions are $P_{ij}(0)=\delta_{ij}$, where $\delta_{ij}=1$ if $i=j$ and zero otherwise.

(d) The Kolmogorov backward equations are derived by conditioning on the state at time $t$ before the last small time interval $(t,t+h]$.

### Question 3. Birth and Death Processes

Consider a birth and death process with birth rates $\lambda_n$ and death rates $\mu_n$.

(a) The total transition rate out of state $n$ is $v_n=\lambda_n+\mu_n$.

(b) In an M/M/$s$ queue with $n$ customers in the system, the total service completion rate is always $n\mu$, where $\mu$ is the service rate of each server.

(c) At a state with positive birth and death rates, multiplying both rates by the same positive constant leaves the probabilities of the next jump direction unchanged.

(d) Every pure birth process starting at state 0 is a homogeneous Poisson process.

### Question 4. Limiting Probabilities

(a) A finite irreducible CTMC has a unique limiting probability distribution, even if its embedded chain is periodic.

(b) The stationary probabilities of the embedded chain are always equal to the long-run proportions of time spent in the states of the continuous-time chain.

(c) The limiting probability distribution of an ergodic CTMC satisfies the balance equations

$$
v_jP_j=\sum_{k\ne j}P_kq_{kj},\qquad \sum_jP_j=1.
$$

(d) An M/M/1 queue with a finite capacity $N$ and positive arrival and service rates has a limiting probability distribution only if $\lambda<\mu$.

### Question 5. Time Reversibility and Output Processes

(a) For a stationary CTMC with positive stationary probabilities, the reversed transition rate from state $i$ to state $j$ ($i\ne j$) is

$$
q_{ij}^*=\frac{P_jq_{ji}}{P_i}.
$$

(b) If a CTMC is time reversible, its instantaneous transition rates must satisfy $q_{ij}=q_{ji}$ for every pair of distinct states.

(c) In stationarity, the output process of an M/M/$s$ queue satisfying $\lambda<s\mu$ is a Poisson process with rate $\lambda$.

(d) If a finite irreducible time reversible CTMC is truncated to a nonempty subset of states and remains irreducible, the limiting probabilities of the truncated chain are obtained by renormalizing the original limiting probabilities over that subset.

---

## Part II. Fill in the Blanks (20 points)

Fill in each blank with the correct number or mathematical expression. Each blank is worth 2 points.

### Question 1. Holding Time and the Embedded Chain

Suppose that the only possible transitions out of state 0 of a CTMC have instantaneous rates

$$
q_{01}=2,\qquad q_{02}=6.
$$

(a) The expected holding time in state 0 is

$$
\underline{\qquad\qquad}.
$$

(b) The probability that the next state visited is state 2, given that the process is currently in state 0, is

$$
P_{02}=\underline{\qquad\qquad}.
$$

### Question 2. An M/M/3 Queue

Customers arrive at an M/M/3 queue with unlimited waiting space at a Poisson rate of 4 per hour. The service rate of each server is 2 per hour. There are currently five customers in the system.

(a) The total service completion rate is

$$
\underline{\qquad\qquad}\ \text{per hour}.
$$

(b) The probability that the next transition of the queue-length process is a departure is

$$
\underline{\qquad\qquad}.
$$

### Question 3. A Repairable Machine

A machine operates for an exponential amount of time with rate 0.2 per hour before breaking down. Its repair time is exponential with rate 0.3 per hour. The machine is working at time 0.

(a) The long-run proportion of time that the machine is working is

$$
\underline{\qquad\qquad}.
$$

(b) The probability that the machine operates continuously without a breakdown during the first five hours is

$$
\underline{\qquad\qquad}.
$$

### Question 4. Stationary Probabilities of the Embedded Chain

The embedded chain of a two-state CTMC has stationary probabilities $\pi_0=\pi_1=1/2$. The holding rates are $v_0=2$ and $v_1=4$.

The limiting probability of state 0 in the continuous-time chain is

$$
P_0=\underline{\qquad\qquad}.
$$

### Question 5. First Passage Time

Consider a birth and death process with $\mu_0=0$ and

$$
\lambda_0=2,\qquad \lambda_1=4,\qquad \mu_1=2.
$$

Starting from state 0, the expected time until the process first reaches state 2 is

$$
\underline{\qquad\qquad}.
$$

### Question 6. Reversed Transition Rate

Consider a stationary CTMC with

$$
P_1=0.2,\qquad P_2=0.5,\qquad q_{21}=0.8.
$$

The reversed transition rate from state 1 to state 2 is

$$
q_{12}^*=\underline{\qquad\qquad}.
$$

### Question 7. Output Process of a Queue

A stable M/M/2 queue has an arrival rate of 3 per hour and a service rate of 2 per hour for each server. The queue is in stationarity.

The probability that no customers depart during an interval of length two hours is

$$
\underline{\qquad\qquad}.
$$

---

## Part III. Problems (60 points)

Show your main steps. Each problem is worth 10 points.

### Problem 1. A Pure Birth Model (10 points)

There are $N\ge2$ individuals in a population, some of whom have a certain infection. Contacts between two members of the population occur according to a Poisson process with rate $\lambda$. At each contact, any of the $\binom{N}{2}$ unordered pairs of individuals is equally likely to be selected, independently of previous contacts. If the contact involves an infected and a noninfected individual, the noninfected individual becomes infected with probability $p$, where $0<p\le1$. Once infected, an individual remains infected throughout. The infection trials at contacts are independent given the selected pairs and their infection statuses.

Let $X(t)$ denote the number of infected members of the population at time $t$.

(a) Is $\{X(t),t\ge0\}$ a continuous-time Markov chain? Justify your answer and specify its state space. (3 points)

(b) Specify its type and determine its birth and death rates. Identify the absorbing states. (4 points)

(c) If $1\le i<N$ and $X(0)=i$, find the expected time until the number of infected individuals first reaches $i+1$. (3 points)

**老师的中文场景复述：** 总共有 $N$ 个人，人与人之间的接触事件以总速率 $\lambda$ 发生，每次从所有可能的两人配对中等概率选择一对。只有感染者和未感染者接触时，才可能以概率 $p$ 使未感染者感染，而且感染后不会恢复。判断感染人数过程是不是 CTMC，确定其状态空间、类型及速率，找出吸收状态；最后求从已有 $i$ 名感染者到第一次出现 $i+1$ 名感染者需要的平均时间。

### Problem 2. First Passage Times (10 points)

Consider a birth and death process with birth rates

$$
\lambda_i=(i+1)\lambda,\qquad i\ge0,
$$

and death rates

$$
\mu_i=i\mu,\qquad i\ge0.
$$

Let $T_i$ denote the time, starting from state $i$, until the process first reaches state $i+1$.

(a) By conditioning on the first transition, obtain a recursive expression for $E[T_i]$ with its initial condition. (4 points)

(b) Determine the expected time to go from state 0 to state 4. (3 points)

(c) Determine the expected time to go from state 2 to state 5. (3 points)

**老师的中文场景复述：** 给定一个生灭过程，其向上跳转速率和向下跳转速率都随当前状态变化。先求从状态 $i$ 出发到首次到达 $i+1$ 的平均时间递推式，再分别求从0到4、从2到5的平均首达时间。途中允许向下跳转，也允许重复访问之前的状态，并不是只考虑连续向上跳转的路径。

### Problem 3. Kolmogorov Backward Equations (10 points)

Consider two machines, both of which have independent exponential lifetimes with mean $1/\lambda$. There is a single repairman. The repair times are independent exponential random variables with rate $\mu$. The repairman works whenever at least one machine is down and can repair only one machine at a time.

(a) Define a suitable state space and determine the birth and death rates. (3 points)

(b) Write the generator matrix $R$ and the transition probability matrix of the embedded chain. (3 points)

(c) Set up the Kolmogorov backward equations, including their initial conditions. You need not solve them. (4 points)

**老师的中文场景复述：** 两台相同的机器正常工作时间都服从均值为 $1/\lambda$ 的指数分布，只有一名维修工，一次只能维修一台故障机器，维修速率为 $\mu$。建立状态模型，写出生灭速率、生成矩阵和只记录真实跳转的嵌入链转移矩阵，最后列出后向微分方程和初始条件，不需要解方程。

### Problem 4. A Finite-Capacity Barbershop (10 points)

A small barbershop, operated by a single barber, has room for at most two customers, including the customer in service. Potential customers arrive at a Poisson rate of three per hour, and the successive service times are independent exponential random variables with mean $1/4$ hour. Arrivals finding the shop full do not enter.

(a) What is the average number of customers in the shop in the long run? (3 points)

(b) What is the long-run proportion of potential customers that enter the shop? (3 points)

(c) If the barber could work twice as fast, how much more business would he do? Express the increase in customers served per hour and as a percentage of the original business rate. (4 points)

**老师的中文场景复述：** 理发店只有一位理发师，最多容纳两名顾客，包含正在理发的那一位。潜在顾客每小时平均到达3人，平均理发时间为四分之一小时。满员时顾客直接离开。求长期平均店内人数、潜在顾客实际进入的比例，以及理发速度加倍后每小时实际完成服务的人数增加多少、相对增加百分之多少。这里的营业量是服务人数，不是营业收入或利润。

### Problem 5. Conditional Distribution in an M/M/1 Queue (10 points)

Consider a first come first serve M/M/1 queue in stationarity, with arrival rate $\lambda$ and service rate $\mu$, where $\lambda<\mu$. Let $K$ be the number of other customers present when a tagged customer $C$ arrives, and let $T$ be the total time that $C$ spends in the system.

(a) Find the probability mass function of $K$ and the conditional probability density function of $T$, given $K=n$. (3 points)

(b) Find the unconditional probability density function of $T$. (4 points)

(c) Given that $C$ spends a total of $t>0$ units of time in the system, find the conditional distribution of the number of other customers that were present when $C$ arrived. (3 points)

**老师的中文场景复述：** 一个稳定且已经处于平稳状态的单窗口排队系统，采用先到先服务。一名指定顾客到达时，店内原有的其他顾客数记作 $K$；他从到达、等待、接受服务直到离开所用的总时间记作 $T$。先求原有人数的分布及给定该人数时的总停留时间密度，再求总停留时间的无条件密度，最后已知实际总停留时间为 $t$，反过来求到达时原有人数的条件分布。这里的 $K$ 不包含指定顾客自己。

### Problem 6. Shared Repair Resources and Time Reversibility (10 points)

Consider a set of $n\ge1$ machines and a single repair facility to service these machines. Suppose that when machine $i$, $i=1,\ldots,n$, fails, it requires an independent exponentially distributed amount of work with rate $\mu_i$ to repair it.

The repair facility divides its efforts equally among all failed machines in the sense that whenever there are $k$ failed machines each one receives work at a rate of $1/k$ per unit time. If there are a total of $r$ working machines, including machine $i$, then machine $i$ fails at an instantaneous rate $\lambda_i/r$.

(a) Define an appropriate state space so as to analyze the system as a continuous-time Markov chain. (2 points)

(b) Give the instantaneous transition rates between distinct states. (2 points)

(c) Write the time reversibility equations. (2 points)

(d) Find the limiting probabilities and show that the process is time reversible. (4 points)

**老师的中文场景复述：** 有 $n$ 台机器和一个维修设施，各台机器所需维修工作量服从各自参数的指数分布。若同时有 $k$ 台机器故障，则设施同时为它们工作，每台获得总维修资源的 $1/k$；若当前有 $r$ 台正常机器，则其中机器 $i$ 的故障速率是 $\lambda_i/r$。注意这不是一次只维修一台机器的模型。要求定义合适的状态空间、写出瞬时转移速率和时间可逆方程，并求极限概率、证明该过程时间可逆。

---

**End of Main Examination**

---

## Part IV. Supplementary Homework Problems (not included in the 100 marks)

### A1. Two Machines with Different Breakdown Rates — Homework 9, Exercise 6.3

Consider two machines that are maintained by a single repairman. Machine $i$ functions for an exponential time with rate $\mu_i$ before breaking down, $i=1,2$. The repair times (for either machine) are exponential with rate $\mu$.

Can we analyze this as a birth and death process? If so, what are the parameters? If not, how can we analyze it?

Assume independent operating and repair times. Repairs begin immediately when possible and are nonpreemptive: once the repairman starts repairing one machine, he completes its repair before repairing the other. For the general CTMC model, specify the states and instantaneous transition rates.

**老师的中文场景复述：** 两台机器的故障速率分别为 $\mu_1$、$\mu_2$，不一定相同，维修任意机器的速率均为 $\mu$。只有一名维修工，且不会中途更换正在维修的机器。判断能否仅以故障机器数量建立生灭过程；若可以，写出参数，若不可以，则建立能够描述系统的一般 CTMC 并给出转移速率。

### A2. Linear Growth with Restricted Immigration — Homework 10, Exercise 6.12

Each individual in a biological population is assumed to give birth at an exponential rate $\lambda$, and to die at an exponential rate $\mu$. In addition, there is an exponential rate of increase $\theta$ due to immigration. However, immigration is not allowed when the population size is $N$ or larger.

(a) Set this up as a birth and death model.

(b) If $N=3$, $\theta=\lambda=1$ and $\mu=2$, determine the proportion of time that immigration is restricted.

**老师的中文场景复述：** 种群人数可以因原有个体繁殖和外界移民而增加，也可以因死亡而减少。当人数达到或超过 $N$ 时，只禁止外界移民，原有个体仍然可以继续繁殖。建立生灭模型，并在给定参数下求长期有多少比例的时间处于限制移民的状态。

### A3. Output Process with State-Dependent Service Rates — Homework 11, Exercise 6.27

In the M/M/$s$ queue, if you allow the service rate to depend on the number in the system (but in such a way that it is ergodic), what can you say about the output process?

What can you say when the service rate $\mu$ remains unchanged but $\lambda>s\mu$?

Assume unlimited waiting space and that potential arrivals form a Poisson process of constant rate $\lambda$. Discuss the stationary output in the first case and the long-run behavior of the output in the second case.

**老师的中文场景复述：** 考虑具有无限排队空间的多窗口系统。第一种情形允许服务速率随系统人数变化，但要求系统仍然是遍历的；第二种情形恢复每个窗口固定的服务速率 $\mu$，但到达速率超过所有窗口满负荷时的总服务速率。分别说明顾客离开过程的性质。第一种情形讨论平稳状态下的离开过程，第二种情形讨论系统长期运行后的渐近行为。

---

## 出题来源说明（做完主卷后再看）

- 判断、填空：参照 `Stochastic_Processes_Questions(6).md` 前四组判断题及后两组基础填空的形式，根据 6-1 至 6-3 补充改编。
- P1：HW9 6.5，保留核心原题并增加相邻首达时间小问。
- P2：HW10 6.6，保留两个原问，增加递推式推导小问。
- P3：HW10 6.8，保留后向方程原问，增加建模与嵌入链小问。
- P4：HW10 6.13，保留原数据及三问，明确营业量口径。
- P5：6-3 PPT 第12页 Example 6.17，拆分为三个递进小问。
- P6：HW11 6.29，保留四个原问及参数设定。
- A1–A3：HW9 6.3、HW10 6.12、HW11 6.27，均不与主卷原题重复。

部分题干补充独立性、容量、维修规则及平稳条件，中文复述用于消除英文题意歧义。试卷题量与分数为模拟设计，并非正式考试要求。
