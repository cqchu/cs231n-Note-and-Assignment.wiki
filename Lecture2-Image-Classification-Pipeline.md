+ Image Classification存在的挑战：
  + Viewpoint variation：相机换个角度，各个pixel的值就会发生变化；
  + Scale variation：同类物体，不同尺度；
  + Deformation：物体可以是柔性的，可以变形，展现不同姿势，形态；
  + Occlusion：物体部分被遮挡；
  + Illumination：光照的影响；
  + Background clutter：杂乱背景带来的干扰，比如变色龙融入环境；
  + Intra-class variation：比如就算都是猫也有不同的颜色，大小等等；
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img1.jpg)

+ Data-driven的方法的pipeline：
  + Input：即training set，一些已经标注了具体类别的Image；
  + Learning：使用training set去training一个classifier或者说是model；
  + Evaluation：使用testing set去evaluate学习而来的model，得到accuracy；

+ Nearest Neighbor Classifier(基本不用于Image Classiffication领域)：
  + 基础pipeline：
    + Train：直接将整个training set存下；
    + Predict：对于一张test image，找到整个training set中"距离"test image最近的training image，以此image的label作为该test image的label；
  + 常见Distance metric的选择：
    + I1和I2是两个P维的vector；
    + L1 Distance(Manhattan)：
      + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img2.jpg)
      + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img3.png)
    + L2 Distance(Euclidean)：
      + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img4.png)
      + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img5.png)
    + 其中L1 Distance正方形上各点到原点距离相等，而此时若是坐标系旋转，原本与原点距离相同的点现在就不同了，所以更适用于已经知道向量各个维度的重要性的情况；
  + K - Nearest Neighbor Classifier
    + 在高维空间中寻找距离test sample最近的k个training sample，将这k个training sample中最多的那个类作为预测结果；
    + 此时分类边界更加平滑，对于noise有更强抵抗力；
    + 但有时会出现诸如这k个training sample中有5个甲类，5个乙类，3个丙类这种情况；
  + 特点/Pros and Cons：
    + 时间复杂度：Train O(1)， Predict O(N)；
    + 原理简单，易于实现，算法训练不花时间，但测试需要大量时间(不满足实际需求)；
    + 不适用于Image classification等高维向量领域，原因：
      + Curse of dimensionality(维数灾难)：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img6.png)  
维度越高，想要填充这个空间用于分类，需要的train sample数量呈指数上升；
      + 并没有找到合适的diatance metric，例如下图中右边三幅与左边image的L2 distance相等：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img7.png)

+ Hyper-parameter(如kNN中的k和Distance类型)的选择：
  + 基本思想：尝试不同的Hyper-parameter，选择表现最好的那个；
  + 方法：划分dataset
    + Dataset = Train set + Test set：
      + 容易对Test set形成Overfit；
    + Dataset = Train set + validation set + Test set；(常被采用的方式)
    + 采用Cross-Validation：（经常用于小型数据集，否则计算成本太高）
      + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2/img8.png)
      + 第一次fold5作为validation set，fold1~fold4作为train set；
      + 第二次fold4作为validation set，其余的作为train set，依此类推；








