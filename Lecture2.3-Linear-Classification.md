+ 主要的部分见以前的Coursera上Andrew.Ng的ML课程笔记，此处会记一些以前没有的东西；  
  
+ 对于一个基本的linear classification，f(x, W) = x*W + b，这有点类似于x和W进行correlation，所以在image classification中得到的W，变成图像形式，其类似于其要识别的类：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img1.png)

+ Multiclass SVM：
  + 例如要将image分成10类，则f(x, W)计算出的结果是Y10*1的矩阵，分别代表sample x为这10个类的score(s1~s10)；
  + Loss function：此处的安全边界1也可以换成其他的Δ；  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img2.png)  
  
+ 一些常见的正则化方法：
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img3.png)
  + L2正则化可以视为它对于大数值的权重向量进行严厉惩罚，倾向于更加分散的权重向量(分散的小数字)，通常效果好于L1；
  + L1正则化会使权重向量在最优化的过程中变得稀疏（即非常接近0），即最终网络使用的是输入数据的稀疏子集，对于噪音输入则几乎不变；
  + 最大范式约束(Maxnorm constraints),给网络中每个权值向量设置量级上限，并使用投影梯度下降；
