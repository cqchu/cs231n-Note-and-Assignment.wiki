+ 最基本的CNN组件:
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture5/img1.png)  
  其设计就是为了保留图像的空间信息，减少网络参数数量(降低训练难度和overfit的可能性)；
  + Fully Connected layer：
    + 就是正常的上层每个neural连接到下层每个neural上；
    + 使用卷积层产生的高维map汇聚产生我们所需要的信息(通常在最后一层)；
  + Convolution layer：
    + 保全空间结构，并非将一张图片reshape成一个vector；
    + 使用filter(depth一般和输入Channel一致)，在图像上进行Convolve，从而得到一些进一步的feature；
    + 将filter滑过image，即可得到一个activation map；深度列(depth column)是图像上的1个像素(如rgb中为1*1*3)；  
      ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture5/img2.png)
    + 和正常的卷积一样，图像边缘也可以用各种填充方式去填充，从而使卷积后的图像和卷积前的图像有着相同size，且边缘信息不快速丢失，卷积核滑动的stride也可以不为1；  
      但应注意，最后filter必需要“正好”的滑过整副图片，如果不行可以使用填充周围像素去满足此条件；
    + 最终，通过多次convolve，可以提取图像的各个level的feature，convolve次数越多，提取到的feature越复杂：  
      ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture5/img3.png)
    + 和生物上Neural的类比：每个Filter就是一个感受野(receptive field)，将一片区域的Neuron传到下一层；
    + 输入数据体的尺寸为W_1 * H_1 * D_1，filter数量K，filter的空间尺寸F，步长S，零填充数量P，输出数据体的尺寸为W_2 * H_2 * D_2 ，则：  
      W_2=(W_1-F+2P)/S+1  
      H_2=(H_1-F+2P)/S+1  
      D_2=K
    + Dilated Convolutions(卷积扩张)：可以让Image上和filter卷积的元素间有空隙，此前讨论的无空隙认为是扩张为0，如x0 * w0 + x1 * w1 + x2 * w2，现在扩张设为1，x0 * w0 + x2 * w1 + x4 * w2；这样扩大了receptive field；
			
  + Pooling layer：
    +将卷积后的activation map进行down sample，从而使之smaller and more manageable(减少参数防止overfit)，但是对于提取到的feature具有破坏性；
    + 通常采用的是Max Pooling而不是Average Pooling, L2-norm pooling等，因为卷积可以看作图像某个区域对于卷积核的激发程度，所以最大值更有代表性；
    + 输入数据体尺寸W_1 * H_1 * D_1，down sample的空间大小F，步长S，输出数据体尺寸W_2 * H_2 * D_2，则：  
      W_2 = (W_1-F)/S+1  
      H_2 = (H_1-F)/S+1  
      D_2 = D_1
    + Pooling layer上的反向传播即max(x, y)的反向传播，梯度只沿最大的数方向原值回传(类似一个router)，所以在Pooling layer前向传播时一般会记下最大元素的索引；  

+ CNN网络结构：
  + 常见形式：将若干个Conv layer和ReLU交替放在一起，之后紧跟一个Pooling layer，然后过渡成全连接层并得到输出：  
    *INPUT -> [[CONV -> RELU] * N -> POOL?] * M -> [FC -> RELU] * K -> FC；*
  + 几个小filter的组合要比单独大filter要好：如使用3个3 * 3(即第三层在原始图像上感受野为7)的Conv layer(之间交替有非线性激活函数)会比直接在原始图像上用7 * 7的filter要好：
    + Conv Layer和非线性激活层交替可以更好的提取深层次的feature；
    + 使用的参数数量会少于直接用单个filter的情况；
    + 缺点：多次Convolve，反向传播时多个卷积层会占用更多的内存；  
  
+ Summary：
  + 网络设置参数选择：
    + 输入层(即Image)应该可以被2整除很多次，如32,64,96,224,384等；
    + 卷积层应该使用小尺度的filter，可根据需要进行填充，使卷积前后数据块的维度不变；
    + 汇聚层的receptive field常为2，或3，更大的话一次丢失的信息太多了；
    + 考虑到内存，通常人们会在网络的第一个Conv Layer做出妥协，使用较大的步长，使数据块维度降低，而之后降维主要交给Pooling Layer来做；
  + 当前CNN发展趋势：
    + 更小的filter和更深的网络；
    + 更倾向于删除pooling layer：如在Conv layer中使用更大的stride；
    + 更倾向于删除fully connected layer(fc layer和Conv layer间可以相互转化)：
      + conv layer -> fc layer：作全连接，然后除了原来filter的weight，其他的weight都置为0，且大部分weight是相等的(参数共享)；
      + fc layer -> conv layer：将filter尺寸设为和源image尺寸一致；
      + 主要应用场景：一张大图像上不同区域分别都跑在一个卷积网络上，并进行score，如果使用全连接层，需要分别截取图像，并运行网络，但是将其视为卷积层，则可以以卷积的方式，在大图像上滑动，截取图像(作为receptive field)，一次前向传播中就完成运算；

