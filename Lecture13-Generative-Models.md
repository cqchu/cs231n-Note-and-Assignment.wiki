## Unsupervised Learning
* 相对于supervised learning，其只有data而无label，其最终是要学习一些隐藏在data背后的structure(分布)；
* 常见的Unsupervised learning有Clustering, dimentionality reduction, feature learning, density estimation等；
## Generative Models(a kind of unsupervised learing algorithm)
* 此前接触的都是判别式模型，很多问题抽象到最底层都是分类问题，语义分割中每个像素属于什么类，RNN预测下一个字符是什么类；
* 产生式模型就是根据一组无标注的训练数据，去生成新的一组sample数据，其和训练数组有着相同的分布(density)；
  * explicit density estimation: 根据一组数据，直接算出这组数据的分布p(x, y)；
  * implicit density estimation: 根据一组数据，并不是计算其分布p(x, y)，而是直接生成和这组数据同种分布的另一批数据；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/1.png)
### PixelRNN and PixelCNN(explicit density model)
* PixelRNN
  * 根据原始图像数据集，计算图片像素的分布：![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/2.png)
  * 根据"前面"的像素，使用RNN来生成后面的像素值的概率分布，通过使p(x)最大来进行训练；
  * 其哪些像素定义为"前面"，具体参考论文，有多种策略；
* PixelCNN  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/3.png)
  * 思想和PixelRNN类似，只是是根据前面的像素，通过CNN的方法生成当前像素的概率分布；
  * 由于PixelRNN是序列化的而训练时PixelCNN可以并行，所以PixelCNN训练时会更快一些，但生成时同样很慢；
### Variational Autoencoders(VAE,变分自编码器)
* 这个[链接](https://zhuanlan.zhihu.com/p/22464760)系列的文章对于产生式模型，以及VAE的介绍实在太棒了；
* Autoencoders - 用于学习训练集数据的低维特征表示  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/4.png)
  * 对于输入数据，使用一个Encoder(通常是一个前馈神经网络)，将输入**X**映射到一个低维的特征表达**z**，在通过一个Decoder(通常可以是前面神经网络的逆过程)把**z**映射回源数据；
  * 通过比较真实数据和Encode-Decode过程得到结果之间差别，来训练一个Encode-Decode，以使我们得到的**z**确实含有**X**中最关键的信息；
  * 其一种应用是，使用Encode-Decode来进行initialize一些监督学习网络，再用少量的labeled的数据进行finetune：比如说取AlexNet的Softmax前面层作为encoder，使用Encode-Decode过程训练网络前面层的特征提取的能力，之后再把Encoder部分加上一个Softmax，使用少量数据进行fine-tuning即可；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/5.png)
* VAE
  * 大致思想
  * 数学手段
### GAN(Generative Adversarial Networks)
* 基本流程
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/6.png)
  * Generator Network：用于生成样本，并希望discriminator network认为这个样本是自然的；
  * Discriminator Network：用于判断输入的样本是自然的还是Generator生成的；
* 训练过程
  * MinMax objective function：![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/7.png)
    * 其中Discriminator(θ_d)希望能使D(x)尽可能大(接近1)，D(G(z))尽可能小；
    * Generator(θ_g)希望D(G(z))尽可能大；
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/8.png)
    * 但是此种优化方式的一个弊端在于优化θ_g时，D(G(z))越小越需要优化时梯度反而越小，很难训练，所以改为；  
    ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/9.png)
  * 具体训练时可以one by one的训练θ_d和θ_g，也可以先训练k次θ_d再训练k次θ_g，前者会更stable一些；
* 改进
  * 将Generator和Discriminator中z到X，以及X到True/False的变换过程用CNN来拟合；
  * Generarator中是向量Z，通过各种upsample(deconvolution)的方法，还原到图像的shape，而判断图像是否真实的discriminator也是采用一个前馈CNN；
* 应用
  * 如一组能生成笑脸女性的图片的向量z_{smileWomen}和无表情女性的向量z_{neutralWomen}，两者相减，得到的就是笑的信息，这组笑的信息加到无表情男性的向量z_{neutralMen}上，会得到笑的男性图片；

