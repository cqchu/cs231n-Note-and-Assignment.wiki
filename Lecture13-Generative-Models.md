## Unsupervised Learning
* 相对于supervised learning，其只有data而无label，其最终是要学习一些隐藏在data背后的structure；
* 常见的Unsupervised learning有Clustering, dimentionality reduction, feature learning, density estimation等；
## Generative Models(a kind of unsupervised learing algorithm)
* 就是根据一组无标注的训练数据，去生成新的一组sample数据，其和训练数组有着相同的分布(density)；
  * explicit density estimation: 直接生成新的sample数据；
  * implicit density estimation:生成一个model；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture13/1.png)
### PixelRNN and PixelCNN
