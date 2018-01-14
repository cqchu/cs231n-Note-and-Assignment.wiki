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
## ResNet