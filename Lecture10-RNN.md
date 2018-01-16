# RNN
  * 基本结构：
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img1.png)
    * 如图，由上一时刻(time step)的hidden layer输出和这一时刻输入来决定这一时刻的输出，其中每个时刻所使用的权值参数是一样的；
    * 比如：h_t = tanh(**W_h**\*h_t-1 + **W_x**\*x_t)，y_t = **W_y**\*h_t；
  * Many to Many类型(如每个time step都有输入和输出)：
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img2.png)
    * 其中h_0一般是0，所有地方共用一个**W**，loss是所有输出上的loss的总和；
    * 反向传播时，按照计算图 dL/d**W** 就是L沿每个输出的loss如L1等方向传播回去得到的梯度的值的和；
  * 此外还有其他诸如many to one(Encode，只保留最后一个输出y，其余输出都删掉)，one to many(Decode，保留上图中X1，其余输入都删掉)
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
 