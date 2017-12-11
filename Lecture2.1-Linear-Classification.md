+ 主要的部分见以前的Coursera上Andrew.Ng的ML课程笔记，此处会记一些以前没有的东西；  
  
+ 对于一个基本的linear classification，f(x, W) = x*W + b，这有点类似于x和W进行correlation，所以在image classification中得到的W，变成图像形式，其类似于其要识别的类：  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img1.png)

+ Multiclass SVM：
  + 例如要将image分成10类，则f(x, W)计算出的结果是Y10*1的矩阵，分别代表sample x为这10个类的score(s1~s10)；
  + Loss function：此处的安全边界1也可以换成其他的Δ；  
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img2.png)  
  
+ 一些常见的正则化方法：
  + ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture2-3/img3.png)
