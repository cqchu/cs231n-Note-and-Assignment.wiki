# RNN
  * 基本结构：
  ![](https://github.com/cqchu/cs231n-Note-and-Assignment/blob/master/NotePicture/Lecture10/img1.png)
    * 如图，由上一时刻(time step)的输出和这一时刻输入来决定这一时刻的输出，其中每个时刻所使用的权值参数是一样的；
    * 比如：h_t = tanh(**W_h**\*h_t-1 + **W_x**\*x_t)，y_t = **W_y**\*h_t；