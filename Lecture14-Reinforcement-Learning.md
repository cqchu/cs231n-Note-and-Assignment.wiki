## RL overview
* 就是一个agent处于一个环境中，它做出的一些action会改变环境的state，同时环境还会给它一些reward，其最终目标是最大化这个reward；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/1.png)
* 可以用一个MDP(Markov Decision Process)来描述此过程：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/2.png)  
  * 初始时t=0，有个初始状态s_0，然后系统重复以下流程：
    * Agent会根据当前state s_t选择一个action a_t；  
    * 环境会根据这个action计算reward：r_t = R(s_t, a_t)；  
    * 环境同时会计算新的state：s_t+1 = P(s_t, a_t)；    
    * agent会接收到r_t和s_t+1；  
  * 最关键的就是根据当前state，agent应该采取什么action来使全局的reward：Σ(γ^t)*r_t最大，γ即上面的discount factor；
## Q Learning
### 基本思路
* 我们最根本的目标即获得一个最优的策略π*满足：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/3.png)
* 现在定义两个函数：
  * value function：衡量当前这个状态有多好，基于这个状态进行无限次action后可以到达什么程度的奖励  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/4.png)
  * Q-value function：衡量在当前状态s采取动作a之后，其在接下来的action转移过程中能达到的奖励期望；  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/5.png)
* 我们所想获得的最优的策略π*，即应该满足对于每个s，都找到那个能使Q-value function最大的a。而根据Bellman equation有：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/6.png)  
所以我们对于所有的state，计算其执行每一种action的Q即可，最终得到一个state-action表，称为Q-table；
### 迭代
1. 初始化Q-table，其通常是全零的，即每个状态随便乱动都不会有正的和负的反馈，此外还有一个人为设置的R-table，其通常是人为设置的，即这一个状态进行了一个动作能得到的奖励，显然R-table是比较短视的，而利用R-table更新的Q-table在迭代初期，其也是比较短视的，但最终会看的比较"长远"；
2. 选择一个起始state和起始state(s)对应的action(a)(比如说新开一局游戏)；
3. 转移到下一个state(s')，并选择一个对应的action(a')；
4. 使用Bellman Equation更新Q-table：Q(s,a)=Q(s,a)+α(R_{t+1} + λmaxQ(s', a')-Q(s, a))  
其中discount factor γ则表明是眼前的利益更重要还是长远的利益更重要，一直重复2-4迭代尽可能多次，并得到一个最终的Q-table；
### 结合neural network-DQN(deep Q-learning network)
* 上述方法的弊端在于，计算量太大了，尤其是state非常多的情况；
* 所以采用神经网络拟合这个函数Q(s, a)，即f(s, a, w)和Q(s, a)之间的回归问题，可采用Square Loss：L = (Q(s, a)-f(s, a, w))^2；其中Q(s, a)使用传统的Q-learning算法去计算得到作为label；
* 回忆其梯度下降中梯度的更新，我们都是计算完各个维的更新值之后再统一做一次更新，而非逐维的更新。此处也是一样的思想，由于Q_t和Q_{t+1}存在一个序列间的连续性问题，若得到一个Q马上就更新网络，会导致效果不好。
* 作为解决的方法，会使用一个experience replay，即Q-learning先反复试验，然后存储数据。接下来数据存到一定程度，就每次随机采用数据，进行梯度下降！
