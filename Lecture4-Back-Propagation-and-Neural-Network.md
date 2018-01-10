+ 神经网络intuition
  + 可以将神经网络等效成矩阵乘法，如一个三层的网络：s = W3\*max(0, W2\*max(0, W1\*x))，其中max()是非线性的激活函数，这是神经网络与线性分类器的最大的区别，W1, W2, W3是每一层的权值；
  + 已经证明，拥有至少一个隐藏层的神经网络可以拟合任何连续函数，不过实际中效果相对较差，所以通常采用较深的神经网络；
  + 普通神经网络达到一定程度后(如4层，5层等)，再增加层数，不会显著提升运行效果；但是CNN中网络越深，效果就是越好，一种解释就是图片拥有层次化结构(人包括头部、躯干、四肢，头部包括眼睛、鼻子、嘴巴等)；
  + 越复杂的网络越容易拟合复杂的函数，产生更复杂的决策边界，容易过拟合。可以使用正则化来解决过拟合问题；
  + 实际使用时：虽然小网络的loss函数局部极小值数量更少，但是更容易收敛到局部极小值，而大网络虽然局部极小值比较多，但实际效果中往往能收敛到更好的局部极小值；

+ Computation Graph
  + 绝大多数的Computation都可以用一张Computation Graph表示；
  + 在ML和DL领域，这种Computation Graph的input为一个source data，output为得到的loss，如上节Multiclass SVM的Loss Function：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img1.png)  
其中R(W)为regularization项；  
  
+ Back Propagation：
  + 原理理解：
    + 考虑Neural Network或者Computation Graph中的一个Node：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img2.png)  
只要知道L对其输出z的梯度，就可用链式法则求出L对x和y的梯度；
梯度在此节点上得到了传递；  
    + 考虑整张网络：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img3.png)  
梯度就可以一点一点的从最后往前传播，直到最终求出对w和x的梯度；  
通过此种方法可以求解很复杂的函数的梯度，同时我们也不必把函数拆分的特别细，如上图还可以：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img4.png)  
将sigmoid function作为一个node来进行计算；  
  + 梯度检查：
    + 即使用解析梯度(反向传播得到)和数值梯度:(f(x+h)-f(x-h))/2h，然后使用相对误差来比较：d = (grad_1-grad_2)/max(|grad_1|, |grad_2|)；
    + 通常d的什么值算比较好视具体层来定，浅层1e-7以下才算比较好，而深层1e-2可能就认为还不错了；
    + 注意此过程中涉及到的很多值都非常小，注意计算梯度步长h的设置，不要使计算结果超过浮点数能表示的范围；
    + 目标函数不可导点通常d会比较大；
  
+ 计算上的细节(一些Calculus上的内容)：  
  + Computation Graph中的一个Node往往有多个输入多个输出(常写成vector的形式)  
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img5.png)
