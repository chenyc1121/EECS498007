# EECS 498-007 / 598-005: Deep Learning for Computer Vision

这个仓库包含了我在密歇根大学 (University of Michigan) **EECS 498-007 / 598-005** 课程中完成的所有作业实现（目前仅完成A1）。该课程由 Justin Johnson 教授执教，涵盖了从基础的线性分类器到先进的计算机视觉模型（如 Transformers 和检测器）。

##  项目概览

本项目使用 **PyTorch** 实现了计算机视觉中的核心算法。

### 作业列表 (Assignments)

* **A1: 基础与 k-NN**
    * `pytorch101`: PyTorch 基础操作练习。
    * `knn`: 实现带交叉验证的 k-最近邻算法，并在 CIFAR-10 数据集上进行测试。
* **A2: 线性分类器**
    * `linear_classifier`: 实现 Linear SVM 和 Softmax 分类器。
    * `two_layer_net`: 从零实现一个双层神经网络。
* **A3: 卷积神经网络 (CNN)**
    * `fully_connected_networks`: 实现深层全连接网络及 Batch Normalization。
    * `convolutional_networks`: 实现卷积层、池化层以及简单的 CNN 架构。
* **A4: 目标检测 (Object Detection)**
    * `one_stage_detector`: 实现单阶段目标检测器 (Single-stage Detector)。
    * `two_stage_detector`: 实现双阶段目标检测器 (Faster R-CNN 风格)。
* **A5: 序列模型与 Transformer**
    * `rnn_lstm_captioning`: 使用 RNN 和 LSTM 实现图像字幕生成 (Image Captioning)。
    * `Transformers`: 实现自注意力机制 (Self-Attention) 和 Transformer 架构。

##  环境配置

1. **克隆仓库**:
   ```bash
   git clone [https://github.com/chenyc1121/EECS498007.git](https://github.com/chenyc1121/EECS498007.git)
   cd EECS498007
