## RL overview
* 就是一个agent处于一个环境中，它做出的一些action会改变环境的state，同时环境还会给它一些reward，其最终目标是最大化这个reward；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/1.png)
* 可以用一个MDP(Markov Decision Process)来描述此过程：
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture14/2.png)  
初始时t=0，有个初始状态s_0，然后系统重复以下流程：
    Agent会根据当前state s_t选择一个action a_t；  
    环境会根据这个action计算reward：r_t = R(s_t, a_t)；  
    环境同时会计算新的state：s_t+1 = P(s_t, a_t)；    
    agent会接收到r_t和s_t+1；  
最关键的就是根据当前state，agent应该采取什么action来使全局的reward：Σγ_t*r_t最大，γ_t即上面的discount factor；
