## Semantic Segmentation
* 传统方法 - sliding window
  * 具体方法：
    * 对一张图片进行高密度的均采样，将得到的小的区域(fixed size)输入分类CNN中，把得到的分类结果作为这个小区域中所有像素的分类结果
    * 将每个区域得到的分类结果映射回原图像，对于两个区域间的重叠像素对它们的分类scores vector进行求和，最后可能性最大的那一类作为输出
  * 缺点：
    * 只是节选了很小的区域，图片中的context information并没有被充分利用
    * 这些小区域中很多像素是重叠的，在送入CNN计算时有很多像素被重复计算，使计算效率低下
    * 这些问题造就了FCN的出现
* [FCN方法](https://github.com/cqchu/Object-Detection-and-Segmentation/wiki/5.FCN) - 见链接