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
  
+ Neural Network：
  + 一些常见的Neural Activiation Function：  
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img5.png)  
  + 将神经网络等效成矩阵乘法，如一个三层的网络：s = W3\*max(0, W2\*max(0, W1\*x))，其中max()是非线性的激活函数，这是神经网络与线性分类器的最大的区别，W1, W2, W3是每一层的权值；
		

将sigmoid function作为一个node来进行计算；  
  
+ 计算上的细节(一些Calculus上的内容)：  
  + Computation Graph中的一个Node往往有多个输入多个输出(常写成vector的形式)  
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture4/img6.png)
