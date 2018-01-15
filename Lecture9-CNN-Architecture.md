## AlexNet(2012，在ImageNet分类上CNN第一次超越其他方法)
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img1.png)  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img2.png)
* 上图是AlexNet的整体结构；
* 一些图中未展示出的细节：
  * 使用了ReLU activation，Model ensemble(7 CNN model)，以及数据增强的手段；
  * dropout 0.5，batch size 128，SGD Momentum 0.9，Learning rate 1e-2(decay or reduced by 10)，L2 weight decay 5e-4；
* 因为训练AlexNet时，使用的GPU(GTX580)显存为3GB，比较小，所以此网络被分成两部分在两个GPU上训练(对比正常的训练又做了一些调整，以减少两个GPU间通信带来的效率损失)；
* ZFNet，ILSVRC2013的冠军，对AlexNet做了一些超参数调优，整体网络结构不变；
## VGG
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img3.png)
* VGG中所有的CONV都是：3\*3的kernel，stride 1， pad 1；所有pooling都是2\*2的MAX POOL，stride 2；
  * 使用3个3\*3的filter可以达到和7\*7的filter同样的receptive field，但是参数为3\*(3\*3)，小于7\*7；同时这样使网络具有更好的non-linearities；
  * VGG-19对VGG-16做了一点轻微的改进(deeper)，参数更多且效果跟好；
  * FC7可以根据具体的task进行修改(pretrain -> finetuning)；
  * 取消了AlexNet中的Local Response Normalization(LRN)，因为效果并不明显；
* 其中参数主要集中在前几层卷积层(未pool)，以及全连接层(最多，非常多)----卷积确实大幅度减少了参数的数量；
## GoogLeNet
GoogLeNet的网络很复杂，此处只给出模糊的简图，具体的参见[论文原文](https://arxiv.org/pdf/1409.4842.pdf)
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img4.png)
* 共有22层，同时通过使用Inception module以及最后使用AveragePool避免使用FC layer，GoogLeNet相比于AlexNet和VGG减少了大量的参数；
* Inception Module(Network within a Network)
  * Naive Inception Module  
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img5.png)
    * 同时并行的使用多个filter(conv, pool)，之后再将这些filter的结果concatenate起来作为这个Module输出的feature；
    * 这样每一个Inception Module内会产生大量的参数，是计算复杂度非常高
  * Module with bottleneck：1\*1 conv kernel
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img6.png)
    * 使用1\*1的kernel来对feature map上每一个像素各个channel的特征值进行线性组合，降低计算复杂度；
    * 由于同时并行的使用多个并行的kernel，存在信息的冗余所以使用1\*1的kernel不至于造成很严重的信息丢失，但这大大的减小了计算量；
* GoogLeNet中使用了3个softmax作为输出，其中前两个输出作为第三个的辅助，其存在的主要意义在于帮助训练：因为最末端softmax loss产生的梯度反向传播到最前端时，梯度值已基本接近0，训练十分缓慢，所以在靠前的位置添加两个输出帮助训练(具体输出的融合参见论文)
  
## ResNet
* 产生原因：
  * 理论上网络层次越深，可以表达更复杂的模型，得到的效果应该会越好，最起码不会比浅层网络差(把更深的网络中有些层参数设的和浅层网络一样，有些层设为恒等映射，即可和浅层网络等价)；
  * 但实际中，在之前的一些CNN网络结构上进一步添加卷积层，反而会导致性能的降低。目前普遍认为这是一个优化问题，即深层网络比浅层网络更难优化(梯度消失等)；
* ResNet解决思想：
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img7.png)
  * 传统CNN根据输入直接计算输出:H(x)，现在假设输出:H(x) = F(x) + x，F(x)是这个子网络中计算出来的residual，x是子网络输入处直接传过来的。作者认为计算H(x)相对x的Δ：F(x)，比直接计算H(x)要易于优化；
  * ResNet看起来很深，但是实际网络中，其是各种深度的网络的并行组合(有向无环图)，虽然ResNet最大深度很深，但是实际上运行时其中大部分是处于中间深度的并行的网络；
  * 反向传播到H(x) = F(x) + x时，梯度会通过两个路径往回传，其中x路径，梯度会直接传回去，解决了梯度消失的问题；
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture9/img8.png)
* 结构上的说明：
  * ResNet中每一个residual block由两个3\*3的conv layers构成；但为了计算的高效，ResNet也使用了类似于GoogLeNet bottleneck的结构(见上图)；
  * 每过若干个residual block会double一下filter的个数并且以stride 2来downsample/pool；
  * 在网络开始处还额外有一个conv layer，在网络结束处有一个FC layer以映射到1000个分类，此外无其他FC layer；  
  
## 一些其他网络
* Network in Network -- 提出了ResNet和GoogLeNet中使用的bottleneck；
* Identity Mappings in ResNet，Wide ResNet，ResNeXT，Stochastic Depth -- 对ResNet的改进；
* FractalNet：和ResNet类似，也是将浅层网络转化为深层网络(有向无环图)，只是此处没使用残差；
* DenseNet：网络并非像传统CNN一样是串行的，也是一个有向无环图；
* SqueezeNet：并非研究怎么增加正确率，而是想办法压缩网络模型；