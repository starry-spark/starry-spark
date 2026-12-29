# 张京

哈尔滨理工大学 · 自动化学院 · 人工智能专业 · 2027 届  
做计算机视觉和 Python 工程，平时跟数据集、模型和推理速度打交道。

📮 zhjing299792458@foxmail.com

---

## 项目

### [arm-vision-sorting](https://github.com/starry-spark/arm-vision-sorting) · 视觉引导机械臂分拣系统
团队项目，我负责视觉端。从零采集 4 类水果数据（约 1200 张），用 YOLOv8n-cls 在 CPU 上训 60 轮，
再用 OpenCV 接 USB 摄像头做 640×480 实时推理，把类别和置信度交给分拣流程调用。

`PyTorch` `YOLOv8` `OpenCV`

### [eye-gaze-grid](https://github.com/starry-spark/eye-gaze-grid) · 视线跟踪识别系统
5 人团队，我当组长。用 MediaPipe 提取眼部区域，分左 / 右 / 上三类训练分类模型，
600 张测试集准确率 99.17%。

`MediaPipe` `YOLOv8` `Python`

### [hls-stream-downloader](https://github.com/starry-spark/hls-stream-downloader) · HLS / DASH 流媒体下载与合成
解析 m3u8 播放列表，处理 AES-128 分片解密和鉴权参数，按序下载并合并 TS；
DASH 场景下音视频分开下载再合成。

`Python` `m3u8` `ffmpeg`

---

## 技能

- **语言**：Python（熟练）、C/C++（了解）
- **视觉 / 深度学习**：PyTorch、Ultralytics、OpenCV、MediaPipe、HOG / SVM / Haar 级联、NMS
- **数据**：pandas、NumPy、Matplotlib；爬虫用 DrissionPage / requests
- **工具**：Git、Linux 基础

## 其他做过的

- 行人检测：HOG + SVM，与 Haar + AdaBoost 级联方案对比，手写 NMS 做多尺度后处理
- 双目相机标定与三维重建；Faster R-CNN + MobileNetV3 目标检测复现
- A 股交易数据复盘与策略回测：67 笔成交、35 个回合，用 pandas 做统计和可视化
