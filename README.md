这是一个基于 OpenCV 的图像处理项目，包含了多个演示程序，每个程序展示了不同的图像处理技术和算法。以下是该项目的 README 内容。

---

# OpenCV200Project

这是一个基于 OpenCV 的图像处理项目，包含了多个演示程序，每个程序展示了不同的图像处理技术和算法。
![输入图片说明](images/Fig0301.png) ![输入图片说明](images/Fig0302.png)

## 项目结构

- **images/**: 包含了各种用于测试和演示的图像文件。
- **program/**: 包含了多个 Python 脚本，每个脚本演示了不同的图像处理技术和算法。

## 功能特点

- **图像处理**: 包括滤波、边缘检测、图像增强等。
- **图像变换**: 包括傅里叶变换、Radon 变换等。
- **图像分割**: 包括区域生长、GraphCut 等。
- **特征提取**: 包括 LBP、HOG 等。
- **目标检测**: 包括非极大值抑制等。

## 使用方法

1. 安装 OpenCV:
   ```bash
   pip install opencv-python
   ```

2. 运行演示程序:
   ```bash
   python program/cvDemoXXX.py
   ```

## 示例代码

以下是一些示例代码片段：

### 鼠标交互
```python
def onMouseAction(event, x, y, flags, param):  # 鼠标交互 (左键选点右键完成)
    # Your code here
```

### 图像滤波
```python
def ideaLPF(height, width, radius=10):  # 理想低通滤波器
    # Your code here
```

### 图像分割
```python
def regional_growth(img, seeds, thresh=5):
    # Your code here
```

## 贡献指南

欢迎贡献代码和文档。请提交 Pull Request 或报告问题。

## 许可证

该项目使用 MIT 许可证。详情请查看 LICENSE 文件。