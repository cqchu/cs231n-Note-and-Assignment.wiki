## RNN(vanilla)
  * 基本结构：
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img1.png)
    * 如图，由上一时刻(time step)的hidden layer输出(Hidden state)和这一时刻输入来决定这一时刻的输出，其中每个时刻所使用的权值参数是一样的；
    * 比如：h_t = tanh(**W_h**\*h_{t-1} + **W_x**\*x_t)，y_t = **W_y**\*h_t；
  * Many to Many类型(如每个time step都有输入和输出)：
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img2.png)
    * 其中h_0一般是0，所有地方共用一个**W**，loss是所有输出上的loss的总和；
    * 此外还有其他诸如many to one(Encode，只保留最后一个输出y，其余输出都删掉)，one to many(Decode，保留上图中X1，其余输入都删掉)，多hidden layer RNN等基于RNN的模型；
  * RNN梯度流：
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img6.png)
    * 如上图，一个Loss的梯度反向传播：dL_i/dh_{t-1} = (dL/dh_t) \* **W**，所以返回到起始处时，多次乘以**W**；  
      如果**W**的最大的singular value > 1，则容易导致梯度爆炸(当梯度的范数大于一个阈值时，缩放当前梯度来解决)，反之会导致梯度消失(修改RNN结构如LSTM, GRU来解决)；
    * 反向传播时，按照计算图 dL/d**W** 就是L沿每个输出的loss如L1等方向传播回去得到的梯度的值的和；
## RNN在文本预测方面的应用
  * 基本框架：
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img3.png)
    * 训练时(左图)以一段文本序列作为输入(如一个单词，一段文字等)，从实现设定的字符表中输出下一个应该出现的字符；
    * 测试时(右图)输入一个起始字符(如上图中的h)，将其预测的字符作为下一个time step的输入，生成一段字符序列；
  * Tricks：
    * 训练时输入的用以训练的文本序列往往是非常大的(接近于无限大，如维基百科上的所有文字)，这样反向传播都非常耗费时间，网络难以训练；
    * 使用mini-batch的思想，如每100个time step进行一次Gradient Descent；
  * Interpretable cells in neuron vector
    * 通过可视化，可以发现hidden layer的向量中，不同的维度往往代表不同的语义信息，如有的维度表示距离左引号出现已有多少个字符，是否该添加右引号等；
## RNN在CV领域的应用
* 图像标注(输入一张图片，输出对这幅图片的文字描述)
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img4.png)
  * 先将图片输入一个去除了最终分类层的CNN，得到一个4096维特征向量，将此特征向量乘以一个权值**Wih**后输入RNN中；
  * 此时令X0处为<START>token，当RNN输出<END>token时结束，上一个time step的输出作为下一个time step的输入；
* Image caption with attention(生成图片描述的不同词汇时，模型的注意力在词汇对应的图像的那个区域)
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img5.png)
  * 向CNN中输入一张图片，输出L\*D的feature，其中每一个1\*D都认为是一个location的feature，一共L个location；
  * 除了h0以外，每一个time step都会有两个输出：a_i+1用于生成此时model的注意力的位置，d_i是model输出的单词表的分布，即什么单词；
  * 每个a_i会和初始的Features进行Weighted Combination以生成注意力的分布；
  * 关于Attention的应用还有：Visual Question Answering/看图答题；
## LSTM - Long Short Term Memory
* 基本结构：
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img7.png)
  * 如上图所示，在基础的RNN中又添加了一个cell state(c_t)，现在并不是百分百接收上一time step传来的信息，而是根据c_t有选择的接收之前的信息(模拟遗忘的过程)
  * 其中f_gate用于控制从c_{t-1}接收的哪些输入需要遗忘，i_gate表示来自h_{t-1}的内容哪些应该被用作输入；
  * 其中图中圆圈内的乘表示矩阵逐元素相乘；
* 梯度流：
  * 现在由c_t到c_{t-1}梯度流就是逐元素的乘以f；
  * LSTM在思想上和ResNet有点像，都是创造了一条梯度反向传播的Highway