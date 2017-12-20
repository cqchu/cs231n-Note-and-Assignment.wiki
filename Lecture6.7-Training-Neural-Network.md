## Activation Functions
常见的一些激活函数  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture6-7/img1.png)
* **Sigmoid**
  * 已饱和的神经元(输出接近1或0)，此时梯度接近于0，即梯度消失，会使训练很慢，且反向传播时通过链式法则，会使浅层的Neuron梯度也为零，难以训练；
  * Sigmoid输出全为正数，而考虑**Y** = σ(**W**\***X**+b)，所以dl/dw = (dl/d)


