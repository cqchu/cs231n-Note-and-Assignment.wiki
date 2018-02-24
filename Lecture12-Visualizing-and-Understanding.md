## 可视化
* Conv layer的(filter)可视化
<div align=center>
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture12/img1.png)  
</div>
  * 上图是conv1的filter的可视化，由于此时filter的channel都为3，所以直接以RGB图像方式可视化。可以看到，其大部分都是检测有向边或者强烈色彩对比，类似于人视觉早期做的事；  
<div align=center>
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture12/img2.png)
</div> 
  * 上图是更深层次的conv layer的filter的可视化，由于此时filter channel都不为3，所以采用将每个channel作为一个灰度图的方法来显示；
* 最后一个FC layer的(feature map)的可视化  
<div align=center>
![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture12/img3.png)  
</div>
  * 以AlexNet的4096维特征向量为例，先给他降维(PCA or t-SNE)到2维并显示到2维坐标系内，上图是Mnist的可视化，每一个点对应一张测试图片，可以看出，不同数值图片对应的feature聚集在不同的区域；
  * 其他更多类型的图片，也可以将4096维feature降到2维作为坐标，然后将原图片作为点放到二维坐标系中相应位置，观察相近位置的图片的关系，参见[此网页](http://cs.stanford.edu/people/karpathy/cnnembed/)；
## 一些应用
