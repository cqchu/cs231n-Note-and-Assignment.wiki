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
## GoogLeNet
## ResNet