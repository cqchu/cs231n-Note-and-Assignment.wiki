## GPU与CPU的差别
* 结构上的差异：
  * 消费级的CPU往往有很少的core(几个到十几个)，但是每个core功能完整，可以支持CPU所有指令，拿出来都可以单独当个CPU用；
  * 消费级的GPU往往有很多的core(几千个)，但每个core比较慢，只能执行相对简单操作，所以GPU适合去做高度并行的任务；
* 使用GPU并行计算
  * CUDA，英伟达推出的一种和C语言语法很像的编程语言，其可以被编译成操纵GPU进行计算的指令，通过良好的CUDA编程技巧，可以使GPU的多个核协作完成一件事，达到并行的目的；
  * 并行编程库：cuBLAS, cuFFT, cuDNN。因为使用CUDA编程需要会分解一个计算(如矩阵乘法)到底层GPU的各个核，生手很难达到高效的并行，所以英伟达又推出一系列并行计算库，降低了并行计算的使用门槛；
  * OpenCL，一个开源的并行计算库，可以运行在包括CPU，AMD显卡等平台上，但由于没有专门的公司推，性能会低一些；
* 性能瓶颈：
  * 使用GPU进行deep learning，数据从磁盘的存取可能会成为性能瓶颈，应注意提升GPU计算与数据存取间的并行性(通常深度学习框架会帮你做好这些)，或者使用加大内存，换固态等土豪方法；  
  
## 深度学习框架  
### 概览： 
* 目前的深度学习框架：caffe(UC Berkeley) -> Caffe2(Facebook)，Torch(NYU) -> PyTorch(Facebook)， Theano(U Montreal) -> TensorFlow(Google)。可以看出，第一代主流深度学习框架大多是学术界提出的，而第二代基本上是工业界做出的；
* 深度学习框架的目的：
  * 让使用者很容易的构建一个大的computational graphs/network；
  * 让使用者可以很容易的得到computational graphs的各个节点的梯度；
  * 使程序可以在GPU上高效的并行运行；
### TensorFlow
* 其基本结构是定义一个计算图，就像一个函数一样，底下使用:with tf.Session() as sess网上面定义的computational graph中填值，进行计算；
* 注意numpy必需在CPU运行，所以使用Numpy数据类型会存在RAM上，为了解决这个问题，TensorFlow使用Variable类型来定义存在显存上的变量；
* TensorFlow上还有一些更高级的库/封装，集成了各种，Loss函数，优化器等NN中常见组件，注意根据需要使用；
* TensorFlow有一个可视化的Debug工具:TensorBoard，可以用于显示训练中诸如loss等值
### PyTorch
* 其有三个基本元素：Tensor，就是运行在GPU中的数组；Variable，计算图中的一个节点，如activition_1 = w1\*x1 + b1；Module，即神经网络中的一层，由各种权值之类的组成；
* 其他的整体和收工用Numpy写的区别不大，不过是运行在GPU上；
* PyTorch中有一个高层的集成库.nn，还有一个可视化工具Visdom；
### Static Graphs/Dynamic Graphs
* TensorFlow这种事先定义好一张计算图，之后运行时往这张图内填数据的是静态图，PyTorch这种直接运行的是动态图；
* 静态图实现结构已确定好，运行时可以做更深层次的优化，而动态图更符合我们传统的编程习惯，更简单直接，而且动态图更适合RNN，Recursive Network，Modular Networks等网络的实现；
### Caffe/Caffe2
* Caffe是用C++实现的，有python和matlab的接口，在工业界应用的更广泛；
* 通常通过两个prototxt来构建网络：
  * train.prototxt：配置神经网络每一层的参数；
  * solover.prototxt：设置网络训练时的一些总体的参数，如学习率，迭代次数等等；
* 使用编译生成的caffe.bin来训练；
* Caffe还有很多已经预训练好的model；
