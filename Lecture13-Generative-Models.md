## Unsupervised Learning
* 相对于supervised learning，其只有data而无label，其最终是要学习一些隐藏在data背后的structure(分布)；
* 常见的Unsupervised learning有Clustering, dimentionality reduction, feature learning, density estimation等；
## Generative Models(a kind of unsupervised learing algorithm)
* 就是根据一组无标注的训练数据，去生成新的一组sample数据，其和训练数组有着相同的分布(density)；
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
* Autoencoders - 用于学习训练集数据的低维特征表示
