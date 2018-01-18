## 工程中组织网络
* layer文件:定义实现了网络中各种层(如affine层，ReLU层，softmax层)的前向传播和反向传播
* net文件:使用layer中定义的各种层，像搭积木一样搭出各种网络，计算其前向传播得到的scores，loss和反向传播得到的grads；
* solver文件:用于训练/测试net定义的网络，可以设定各种诸如学习率等超参数；